> [!NOTE]
> Status: **Draft**. Design specification for a pure-Go SQLite VFS backed directly by cloud object storage (Amazon S3, Google Cloud Storage, and compatible stores) for [`ncruces/go-sqlite3`](https://github.com/ncruces/go-sqlite3).

## Motivation

Running SQLite directly against cloud object storage faces three fundamental constraints:

1. **Per-request latency**: Standard S3 and GCS PUT/GET requests take ~20–80 ms. Holding SQLite's exclusive write lock across a cloud PUT caps write throughput at ~15–20 transactions/second.
2. **Write amplification vs. read locality**: Coarse content-addressed block stores (such as [Cloud Backed SQLite](https://sqlite.org/cloudsqlite/doc/trunk/www/index.wiki)) give strong read locality and compact metadata, but dirtying 1–4 MiB blocks on small OLTP transactions forces large uploads or explicit batching (`PRAGMA bcv_upload`). Conversely, storing every 4 KiB page individually hurts range-scan locality and inflates reader metadata.
3. **Per-object mutation rate limits**: GCS throttles overwrites to a single object key (such as a lone `manifest` file) to ~1 mutation/second (`429 Too Many Requests`).

This specification describes a focused **2-tier VFS** built on standard object-storage conditional writes (`If-None-Match` / `If-Match` on S3; `ifGenerationMatch` on GCS) and adapted from [`vfs/mvcc`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/vfs/mvcc):

- **VFS-level group commit (headline advantage)**: Decouple in-process writer execution from cloud PUT latency using a dual-root `mvcc` overlay, allowing a single writer process with concurrent connections to sustain high TPS over 30–80 ms cloud RTTs while keeping readers strictly isolated.
- **2-tier storage layout**: Immutable content-addressed base blocks + a compact `manifest` (read locality and bounded metadata), paired with a short tail of immutable sequential commit segments `tx/<txid>` created via 1-RTT conditional PUTs (low write amplification, zero per-object mutation hotspot, and no external coordinator).
- **100-byte SQLite header separation**: Store SQLite's 100-byte database header in `manifest` and `tx/` metadata (zeroing bytes `0..99` in stored Page 1) so ordinary writes neither dirty Base Block 0 nor emit Page 1 in delta segments.

### Goals

- **High TPS from a single primary writer**: Pipelined VFS-level group commit across concurrent in-process connections, with WAL-equivalent reader-writer concurrency (non-blocking readers, writer not blocked by readers).
- **Read replicas & safe warm failover**: Support a primary writer + $N$ read replicas, scale-to-zero, and safe failover across instances on one simple, verifiable format.
- **Safety from object storage alone**: Linearizable commit history and zero corruption under process crashes, timeouts, or competing writers, using only S3/GCS conditional writes (no external lock service or coordinator DB).
- **Minimal novel configuration**: Drive durability from standard `PRAGMA synchronous` and reader freshness from SQLite transaction isolation (`BEGIN` vs. `BEGIN EXCLUSIVE` / `sql.LevelLinearizable`) rather than inventing custom pragmas.
- **Bounded memory & fast cold start**: Open multi-GB databases lazily without downloading the entire database or keeping a full per-page index in RAM.

### Non-Goals

- **High-contention multi-master OLTP**: SQLite is fundamentally single-writer; concurrent multi-instance writes are safe (fenced by conditional PUTs), and an optional lease (such as [`gmutex`](https://pkg.go.dev/github.com/ncruces/go-gcp/gmutex)) can smooth handoffs or occasional multi-writer contention, but sustained multi-node write traffic should route to a primary.
- **VFS-level optimistic page merging (read-set tracking)**: Synthetically busting SQLite's pager cache to track read-sets pays a permanent read-performance tax, and SQLite still collides on sequential page allocations (`db_pages + 1`) and shared freelist trunks (header bytes `32..39`).
- **Built-in time-travel / PITR**: Retaining historical manifest graphs complicates GC significantly. Users who want point-in-time disaster recovery can enable native S3/GCS bucket Object Versioning.
- **Composing `cksumvfs` or page-level encryption VFSes (`adiantum` / `xts`)**: Separating the 100-byte header assumes plaintext SQLite pages. Object integrity is handled by per-object hashes/CRC32C, and encryption at rest should use cloud-native encryption (SSE-S3, SSE-KMS, SSE-C on S3; Google-managed, CMEK, CSEK on GCS).

## Packaging

To keep cloud dependencies out of the core `go-sqlite3` module, split into separate Go modules:

- **Core VFS module**: Format codecs, `mvcc` overlay, group commit, compaction, `ObjectStore` interface, and an in-memory fault-injecting test store (pure Go, minimal dependencies).
- **Cloud backend adapters**: Separate adapter modules implementing `ObjectStore`: a GCS adapter (thin direct XML HTTP client like [`gmutex`](https://pkg.go.dev/github.com/ncruces/go-gcp/gmutex) for exact request visibility, or the official GCS SDK) and an S3 adapter (`aws-sdk-go-v2/service/s3` to avoid hand-rolling SigV4 and credential chains).

## Cloud Storage Interface

The core VFS talks exclusively to a minimal `ObjectStore` interface whose primitives map 1:1 onto both standard Amazon S3 and standard Google Cloud Storage:

| Operation | Amazon S3 | Google Cloud Storage | Semantics |
| --- | --- | --- | --- |
| `Get(ctx, key)` | `GetObject` | `GET` (XML) / `Object.NewReader` | Read full object + version token (`ETag` / `Generation`). |
| `Head(ctx, key)` | `HeadObject` | `HEAD` (XML) / `Object.Attrs` | Check existence, size, and version token. |
| `PutIfAbsent(ctx, key, data)` | `PutObject` with `If-None-Match: *` | `x-goog-if-generation-match: 0` | Create strictly if absent; returns `ErrPreconditionFailed` (`412`) on collision. |
| `PutIfMatch(ctx, key, token, data)` | `PutObject` with `If-Match: <etag>` | `x-goog-if-generation-match: <gen>` | Atomic compare-and-swap overwrite; returns `ErrPreconditionFailed` (`412`) on mismatch. |
| `PutImmutable(ctx, key, data)` | `PutIfAbsent` (treat `412` as OK) | `PutIfAbsent` (treat `412` as OK) | Idempotent upload for content-addressed blocks. |
| `List(ctx, prefix, startAfter)` | `ListObjectsV2` | `GET` bucket (`prefix`, `start-after`) | Lexicographic listing of keys after `startAfter`. |
| `Delete(ctx, key)` | `DeleteObject` | `DELETE` / `Object.Delete` | Used only by GC after the reader grace period. |

### Cloud Rate Limits & Optional Leases

- **GCS per-object mutation limit**: GCS limits mutations on a *single object name* to ~1/second (`429`). Because every commit creates a distinct sequential key (`tx/000...01`, `tx/000...02`, ...) rather than overwriting `manifest`, normal commits never hit this limit; `manifest` is updated infrequently during compaction.
- **Optional writer lease**: `PutIfAbsent` on `tx/<txid>` guarantees **safety** with zero reliance on locks or clocks. An optional advisory lease (such as [`gmutex`](https://pkg.go.dev/github.com/ncruces/go-gcp/gmutex) on GCS or a conditional-write lease object on S3) is useful as a **liveness** aid during warm failover or occasional multi-writer overlap to reduce `412` retries, while `PutIfAbsent` remains the hard fencing barrier.

## Storage Format

All objects for a database live under a bucket prefix `<prefix>/`:

```text
<prefix>/
├── manifest                      # Mutable root pointer (updated via PutIfMatch on compaction)
├── blocks/
│   ├── <sha256-hex>              # Immutable compressed fixed-size base blocks
│   └── ...
├── tx/
│   ├── 00000000000000000001      # Immutable sequential commit segments (created via PutIfAbsent)
│   ├── 00000000000000000002
│   └── ...
└── lease                         # Optional advisory writer lease
```

All fixed-width integers are **little-endian**. Block IDs are **SHA-256** (Go standard library) and object checksums are **CRC32C** (Castagnoli).

### 100-Byte Database Header Separation

SQLite writes Page 1 on every write transaction solely to update the 100-byte database header (notably the 4-byte file change counter at bytes `24..27` and version-valid-for at bytes `92..95`). To avoid unnecessary churn:

- The full 100-byte SQLite header (`db_header[100]`) is stored directly in `manifest` and every `tx/<txid>` header.
- Bytes `0..99` of Page 1 are **zeroed** before hashing/storing `blocks[0]` and before diffing Page 1 for `tx/<txid>` deltas.
- On write, if only bytes `0..99` of Page 1 changed (i.e., `sqlite_schema` in bytes `100..pageSize` is unchanged), Page 1 is **not** included in `tx/<txid>` at all, cutting single-row OLTP deltas from 2 pages to 1 page and leaving Base Block 0 untouched during compaction.
- On read of bytes `0..99`, the VFS overlays `snap.header[0:100]` on top of Page 1. Because history is linear (`tx/1 → tx/2 → ...`), preserving SQLite's exact header keeps `change_counter` monotonic across instances while keeping a single writer's SQLite pager cache warm.
- Storing `db_header` in metadata also lets the VFS inspect and validate `page_size` (bytes `16..17`) and rollback-mode format version (bytes `18..19` = `1, 1`) without fetching Block 0.

### Base Blocks (`blocks/<sha256-hex>`)

Each base block holds an aligned slice `[b*block_size, (b+1)*block_size)` of the database file (with bytes `0..99` of block 0 zeroed). `block_size` is a configurable per-database creation parameter (power of two `>= page_size` in `[4 KiB, 4 MiB]`, stored in `manifest`):

- **Default (`256 KiB` blocks with standard `4 KiB` SQLite pages)**: Keeps `manifest` small (~128 KiB per GiB of DB), amortizes GETs on sequential scans, and keeps uncompressed single-row `tx/` deltas at `4 KiB`.
- **`64 KiB` pages + `64 KiB` blocks (`block_size == page_size`)**: Eliminates read-modify-write during compaction (every dirty page is a complete block) and yields shallower B-trees for cold cloud lookups, at the cost of a 4x larger `manifest` (~512 KiB per GiB), 4x more GETs on sequential scans, and `64 KiB` uncompressed single-row `tx/` deltas.

```text
byte[4]  magic          = "CSBK"
uint16   version        = 1
uint8    codec          // 0 = raw, 1 = zstd, 2 = s2, 3 = flate (pure Go, no cgo)
uint8    reserved       = 0
uint32   raw_len        // uncompressed length (<= block_size; last block may be shorter)
byte[]   payload        // encoded block bytes
uint32   crc32c         // CRC32C over header + payload
```

The object key `<sha256-hex>` is the SHA-256 hash of the encoded block object. An all-zero 32-byte hash in `manifest` represents an all-zero sparse block and requires no object in storage.

### Compression: Format-Level vs. HTTP `Content-Encoding`

Compression belongs inside the binary object format (`codec` byte) rather than relying on cloud `Content-Encoding: gzip`:

- **Asymmetry between GCS and S3**: GCS supports server-side decompressive transcoding only for `gzip` (which also strips `Content-Length`, disables range requests, and bills egress on uncompressed bytes unless `Accept-Encoding: gzip` or `Cache-Control: no-transform` is sent). Amazon S3 performs no server-side decompression at all, treating `Content-Encoding` purely as metadata.
- **Opaque storage & local caching**: Keeping `codec` inside `blocks/` and `tx/` keeps `ObjectStore` completely opaque across S3, GCS, test stores, and local disk caches (allowing the local disk cache to store the exact compressed block files without re-compressing).
- **Pure-Go codecs (no `cgo`)**: Avoids locking the format to `gzip` while staying 100% pure Go: [`klauspost/compress`](https://pkg.go.dev/github.com/klauspost/compress) provides fast, well-maintained pure-Go `zstd` (best ratio) and `s2` (ultra-fast Snappy successor), alongside Go stdlib `compress/flate` if zero external dependencies are preferred.

### Manifest (`manifest`)

Binary encoded for compactness and consistency with `blocks/` and `tx/` (99% of `manifest` is high-entropy SHA-256 hashes, so `manifest` itself is essentially incompressible):

```text
byte[4]   magic          = "CSMF"
uint16    version        = 1
uint16    flags          = 0
uint32    block_size     // Base block size (power of two >= page_size)
uint64    base_txid      // Highest txid incorporated into blocks[]
uint64    db_size        // Database byte size at base_txid
byte[100] db_header      // SQLite 100-byte header at base_txid (all-zero if db_size == 0)
uint32    block_count    // ceil(db_size / block_size)
byte[32]  blocks[block_count]  // SHA-256 block IDs (32 zero bytes = sparse zero block)
uint32    crc32c         // CRC32C over all preceding bytes
```

### Commit Delta Segments (`tx/<020d-txid>`)

Each committed transaction (or group-commit batch) creates one immutable object keyed by its zero-padded 20-digit `txid`:

```text
byte[4]   magic          = "CSTX"
uint16    version        = 1
uint8     kind           // 1 = inline page delta, 2 = block-reference delta
uint8     codec          // 0 = raw, 1 = zstd, 2 = s2, 3 = flate (pure Go, no cgo)
uint64    txid           // Must equal numeric value of object key
uint64    prev_txid      // Must equal txid - 1
uint64    db_size        // Database byte size after this commit (handles Truncate/VACUUM)
uint32    entry_count    // Number of page deltas (kind=1) or block refs (kind=2)
byte[16]  batch_id       // Random UUID written by creator (for ambiguous-timeout verification)
byte[100] db_header      // SQLite 100-byte header after this commit
--- body (depends on kind) ---
uint32    crc32c         // CRC32C over header + body
```

- **`kind = 1` (Inline Page Delta, normal OLTP commits)**: Compressed payload of sorted `(pgno uint32, page_bytes [page_size]byte)` entries (with bytes `0..99` zeroed if `pgno == 1`). Typical OLTP commits produce a 2–64 KiB object that commits in 1 PUT and applies in 1 GET.
- **`kind = 2` (Block-Reference Delta, bulk writes / `VACUUM`)**: When a commit dirties more than a threshold (e.g., `> 4 MiB`), dirty base blocks are first uploaded via `PutImmutable` to `blocks/<hash>`, and `tx/<txid>` stores only `[(block_idx uint32, block_hash [32]byte), ...]`. This avoids creating giant `tx/` objects on `VACUUM` or bulk loads.

### Safety Invariants

1. **Immutability**: Objects under `blocks/` and `tx/` are never overwritten.
2. **Contiguous Linearizable History**: `txid` increments strictly by 1 (`1, 2, ...`). Because every `tx/<k>` is created with `PutIfAbsent`, history cannot fork.
3. **Write-Before-Reference**: Every `blocks/<hash>` referenced by `manifest` or a `kind = 2` segment must be durably uploaded before the referencing object is written.
4. **Monotonic Deterministic Compaction**: A `PutIfMatch` update to `manifest` only advances `base_txid` from `A` to `B > A`, and its `blocks[]` and `db_header` are the exact deterministic result of applying `tx/(A+1) .. tx/B` to the prior base state.
5. **Grace-Period Garbage Collection**: Old `tx/<k>` (`k <= manifest.base_txid`) and blocks not referenced by the current `manifest` (or any post-`base_txid` `kind = 2` segment) are deleted only after a grace period $G$ strictly longer than the maximum read-snapshot lifetime (e.g., 15–60 minutes).

## Local Engine & VFS Design

### Sparse `mvcc` Snapshot Model

Adapting [`vfs/mvcc`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/vfs/mvcc), each local snapshot pairs an immutable `manifest` pointer with a persistent [`wbt.Tree`](https://pkg.go.dev/github.com/ncruces/wbt) sparse overlay rather than holding the full database in RAM:

```go
type snapshot struct {
    txid    uint64
    dbSize  int64
    header  [100]byte                // SQLite 100-byte header at txid
    base    *manifest                // immutable base block table (up to base.baseTxID)
    overlay *wbt.Tree[int64, string] // dirty page/block overrides for txids (base.baseTxID .. txid]
}
```

- **`ReadAt(b, off)`**:
  1. Overlay `snap.header[0:100]` for any bytes in `[0, 100)`.
  2. Serve remaining bytes from `snap.overlay` where present.
  3. For uncovered ranges, map to `blockIdx = off / blockSize` and look up `hash := snap.base.blocks[blockIdx]` (zero hash → zero-fill locally without I/O).
  4. Look up `hash` in a local two-tier cache: an in-process RAM LRU over an optional local disk block cache (`<cacheDir>/<hash[:2]>/<hash>`, storing the immutable block files verbatim via atomic temp-write + rename, with LRU size eviction). Because blocks are content-addressed and immutable, **cached blocks never need invalidation**.
  5. On cache miss, fetch `blocks/<hash>` via `ObjectStore.Get`, deduplicating concurrent misses with `singleflight`.
- **`WriteAt(b, off)` / `Truncate(size)`**:
  Mutate connection-private `m.overlay` (splitting out bytes `0..99` into `m.header` and zeroing them in Page 1), tracking dirty page numbers and `m.dbSize`.

### SQLite VFS Integration Details

Unlike in-memory `vfs/mvcc`, this VFS must **not** return `vfs.OPEN_MEMORY` from `Open()`, because `OPEN_MEMORY` causes SQLite to skip `xSync` and atomic-write commit callbacks.

- **Journals stay in RAM**: For `OPEN_MAIN_JOURNAL`, `OPEN_SUBJOURNAL`, `OPEN_TEMP_DB`, and `OPEN_TEMP_JOURNAL`, return `&vfsutil.SliceFile{}` (zero disk I/O for rollback journals).
- **Atomic commit hooks**: On `OPEN_MAIN_DB`, implement [`vfs.FileBatchAtomicWrite`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/vfs#FileBatchAtomicWrite) (`IOCAP_BATCH_ATOMIC`), [`vfs.FileCommitPhaseTwo`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/vfs#FileCommitPhaseTwo), [`vfs.FileLockState`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/vfs#FileLockState), [`vfs.FilePragma`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/vfs#FilePragma), and `Sync()`:
  - Normal transactions bracket writes with `BeginAtomicWrite` → `WriteAt`... → `CommitAtomicWrite` (no rollback journal needed).
  - Cache-spilling or savepoint transactions use the in-memory `SliceFile` rollback journal and commit via `Sync()`.
- **No WAL files**: Do not implement `FileSharedMemory` (and reject `PRAGMA journal_mode = WAL` via `FilePragma`). The `mvcc` layer already provides non-blocking snapshot readers concurrent with an active writer.
- **Write-intent hint**: Preserve `experimental_pragma_20251114` handling from [`vfs/mvcc/mvcc.go`](https://github.com/ncruces/go-sqlite3/blob/main/vfs/mvcc/mvcc.go) so `BEGIN IMMEDIATE` acquires writer ownership upfront instead of failing later with `BUSY_SNAPSHOT`.

## Commit Protocol & VFS-Level Group Commit

To hide cloud PUT latency across concurrent in-process writers, `cloudDB` maintains **two snapshot pointers**:

- **`durable`**: Latest snapshot confirmed persisted at `tx/<durable.txid>`. **Read-only transactions always snapshot `durable`** (zero dirty reads, zero blocking on cloud PUTs).
- **`staged`**: Latest locally sequenced write snapshot queued for upload. **Write transactions snapshot `staged`**, allowing Writer B to execute immediately in microseconds while Writer A's cloud PUT is in flight.

```mermaid
sequenceDiagram
    participant A as Conn A
    participant B as Conn B
    participant DB as cloudDB
    participant S as ObjectStore

    A->>DB: Lock(RESERVED/EXCLUSIVE) -> acquires owner, reads staged(N)
    A->>A: WriteAt(...) into private overlay
    A->>DB: CommitAtomicWrite / Sync -> staged = S_A, add to Batch 1, release owner
    DB->>S: PutIfAbsent("tx/(N+1)", Batch 1) [async]
    Note over A: Conn A blocks waiting on Batch 1

    B->>DB: Lock(RESERVED/EXCLUSIVE) -> acquires owner, reads staged(S_A)
    B->>B: WriteAt(...) into private overlay (bumps change_counter)
    B->>DB: CommitAtomicWrite / Sync -> staged = S_B, add to Batch 2, release owner
    Note over B: Conn B blocks waiting on Batch 2

    S-->>DB: 200 OK (tx/(N+1) durable)
    DB->>DB: durable = S_A, wake Conn A
    DB->>S: PutIfAbsent("tx/(N+2)", Batch 2) [async]
    DB-->>A: CommitAtomicWrite returns nil

    S-->>DB: 200 OK (tx/(N+2) durable)
    DB->>DB: durable = S_B, wake Conn B
    DB-->>B: CommitAtomicWrite returns nil
```

### Double-Buffered Pipelining

- **Zero artificial delay for a lone writer**: If no cloud PUT is in flight, Batch 1 uploads immediately (no artificial linger timer).
- **Automatic batching under concurrency**: While Batch 1's single PUT is in flight (~50 ms), any number of concurrent in-process writers acquire `owner` sequentially in microseconds, execute against `staged` (bumping SQLite's `change_counter` sequentially so connection pager caches stay coherent), merge their dirty pages into Batch 2 (last writer wins per page within the batch), release `owner`, and block on `batch2.done`. As soon as Batch 1 completes, Batch 2 uploads as a single `tx/<N+2>` PUT.

### Durability via `PRAGMA synchronous`

Rather than introducing custom durability pragmas, `cloudFile` observes SQLite's standard `PRAGMA synchronous` via `FilePragma` (returning `sqlite3.NOTFOUND` so SQLite handles the pragma normally) and `SyncFlag`:

| `PRAGMA synchronous` | Behavior | Trade-off |
| --- | --- | --- |
| `FULL` (default) | **Durable pipelined group commit**: `CommitAtomicWrite` / `Sync` blocks until the batch's `PutIfAbsent` succeeds, while pipelining subsequent writers into the next batch. | Full cloud durability + high concurrent TPS. |
| `EXTRA` | **Strict non-pipelined durability**: Serializes cloud batches (no speculative reads against an in-flight batch's `staged` state). | Avoids cascading aborts / speculative mid-tx reads, at lower peak TPS. |
| `NORMAL` / `OFF` | **Async background flush**: Advances `staged` and returns immediately from commit while the background flusher uploads batched deltas periodically (similar to WAL-mode `synchronous = NORMAL`). | Sub-millisecond local commits with bounded RPO on process crash. |

### Reader Freshness via Transaction Isolation

Similarly, reader freshness maps onto SQLite's existing transaction types (which [`go-sqlite3/driver`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/driver) already drives from `sql.TxOptions.Isolation`):

- **`BEGIN` (deferred / `sql.LevelDefault` read-only)**: Reads the local `durable` snapshot immediately (**0 cloud RTT**), kept fresh by a background poller on read replicas.
- **`BEGIN IMMEDIATE` (`sql.LevelSerializable`)**: Acquires writer `owner` upfront on `staged`.
- **`BEGIN EXCLUSIVE` (`sql.LevelLinearizable`)**: Before taking the snapshot, issues `Head("tx/" + (durable.txid + 1))` (1 cheap `HEAD` RTT); a `404` proves `durable` is the global head, while a `200` pulls newer remote segments first. Note that SQLite disallows `BEGIN EXCLUSIVE` on strictly `OPEN_READONLY` handles (`mode=ro`), so linearizable reads use a normal connection with `TxOptions{Isolation: sql.LevelLinearizable, ReadOnly: true}` (which `driver` executes as `BEGIN EXCLUSIVE ; PRAGMA query_only=on`).

### Failure Handling & Edge Cases

1. **Ambiguous network errors / timeouts**: Before declaring a batch failed after a timeout or dropped connection, the flusher calls `Get("tx/<target>")` and checks `batch_id`. If the object landed with our `batch_id`, the commit succeeded and `durable` advances normally.
2. **Confirmed failure or `412 Precondition Failed` (remote writer won `tx/(N+1)`)**:
   - **Cascading abort**: Because pipelined Batch 2 was built on Batch 1's `staged` state, both Batch 1 and Batch 2 fail with `SQLITE_BUSY_SNAPSHOT` (on `412`) or `SQLITE_IOERR` (on unrecoverable I/O error).
   - **State reset & catch-up**: Reset `staged = durable`. On `412`, pull remote `tx/(N+1)...` to advance both `durable` and `staged` to the remote head.
   - **Safe rollback after releasing `owner`**: When `CommitAtomicWrite()` / `Sync()` returns an error, SQLite invokes `RollbackAtomicWrite()` (or replays its in-memory rollback journal via `WriteAt`) before `Unlock()`. Aborted connections are flagged `m.aborted = true` so rollback writes touch only private `m.overlay` (discarded on `Unlock`), and `Unlock` only clears `db.owner` when `db.owner == m`.
3. **Speculative-read caveat under `FULL`**: In pipelined mode, if Conn B starts a multi-statement `BEGIN IMMEDIATE` transaction, reads a value written by Conn A's still-uploading Batch 1, and triggers an *external* side effect before calling `COMMIT`, that read is speculative until Conn B's `COMMIT` succeeds. Workloads needing non-speculative intermediate reads can set `PRAGMA synchronous = EXTRA`.

## Compaction & Garbage Collection

### Lock-Free Compaction

Triggered when `head_txid - manifest.base_txid >= max_tail_segments` (e.g., `64`), tail bytes exceed `max_tail_bytes` (e.g., `16 MiB`), or age exceeds `max_tail_age` (e.g., `60s`):

1. Read current `manifest` (recording version token `tok`) and tail segments `tx/(base+1) .. tx/K`.
2. Group final dirty pages by block index `b` (taking the latest `db_header` and `db_size` from `tx/K`).
3. For each touched block `b`: load the prior base block (usually hot in local cache; skipped entirely if `block_size == page_size` and the full block was overwritten), apply dirty pages, zero bytes `0..99` for block 0, encode, hash, and upload `blocks/<newHash>` via `PutImmutable` in parallel.
4. Encode `newManifest` (`base_txid = K`, updated `db_size`, `db_header`, and `blocks[]`) and call `PutIfMatch("manifest", tok, newManifest)`.
5. On `412` (another instance compacted concurrently), discard and reload `manifest`.
6. Adopt `newManifest` locally and prune compacted entries from `overlay`.

### Grace-Period Garbage Collection

Without time-travel, GC stays simple and only tracks references from the single current `manifest` (plus any post-`base_txid` `kind = 2` segments):

- Delete `tx/<k>` where `k <= manifest.base_txid` and `object.ModTime < now - grace_period`.
- Delete `blocks/<hash>` where `object.ModTime < now - grace_period` and `hash` is not referenced by `manifest` or any retained post-`base_txid` `kind = 2` segment.

## Testing & Verification Strategy

Correctness comes before performance tuning:

1. **Fault-injecting in-memory `ObjectStore`**: Simulates realistic RTT latency/jitter, `412` races, dropped responses *after* server-side commit (ambiguous timeouts), transient `5xx` errors, and **GCS's 1/s per-object `429` throttle** (verifying the commit path never triggers it).
2. **SQLite `mptest` suite**: Run `go-sqlite3`'s existing `mptest` concurrency suite against both single-instance connection pools and multiple independent VFS instances sharing the fault-injecting `ObjectStore`.
3. **Linearizability & crash-recovery property tests**: Drive $M$ concurrent VFS instances checking monotonic-counter and transfer invariants under random kills, network faults, `412` storms, and concurrent compactions. Assert zero dirty reads, zero lost committed transactions, strict serializability, and `PRAGMA integrity_check = ok` on a fresh cold-opened instance after every run.
4. **Live backend conformance tests**: Validate S3 and GCS `ObjectStore` implementations against real buckets (plus MinIO / `fake-gcs-server` in CI), specifically verifying conditional-write headers and `412` mapping.

## Incremental Delivery Plan

| Milestone | Scope | Exit Criteria |
| --- | --- | --- |
| **M1: Format & Read-Only VFS** | `ObjectStore` interface, `manifest`/`blocks`/`tx` codecs with 100-byte header separation, in-memory store, sparse `snapshot` (`manifest + wbt.Tree`), RAM LRU + `singleflight` block cache, read-only VFS, import helper for `.db` files. | Cold-open multi-MB DBs with lazy block loading; `PRAGMA integrity_check` and read benchmarks pass. |
| **M2: Single-Writer Durable Commits** | Replace `OPEN_MEMORY` with `SliceFile` journals + `FileBatchAtomicWrite` + `Sync`; 1-RTT `PutIfAbsent` commits (`kind = 1`); rollback, savepoint, and cache-spill tests; ambiguous-timeout recovery. | `mptest` passes on a single instance under injected faults and timeouts. |
| **M3: Compaction, Bulk Deltas & GC** | Lock-free compaction (`tx/` → `blocks/` → CAS `manifest`), `kind = 2` block-reference segments for `VACUUM`/bulk loads, grace-period GC. | Sustained write + `VACUUM` + concurrent compaction stress tests pass with bounded tail and memory. |
| **M4: VFS Group Commit & `PRAGMA synchronous`** | Split `durable` vs. `staged`, double-buffered pipelined group commit, cascading abort handling, `PRAGMA synchronous` mapping (`FULL` / `EXTRA` / `NORMAL` / `OFF`). | Throughput scales linearly with concurrent goroutines under simulated 50 ms RTT; cascading-abort and dirty-read tests pass. |
| **M5: Read Replicas, Failover & Multi-Instance Safety** | Background polling, `BEGIN EXCLUSIVE` (`sql.LevelLinearizable`) `HEAD` refresh, `412` catch-up & `BUSY_SNAPSHOT`, optional lease adapter (`gmutex` / S3 lease), multi-instance linearizability suite. | Multi-instance fault-injected property tests pass with zero lost commits or corruption. |
| **M6: Cloud Adapters & Disk Cache** | S3 and GCS `ObjectStore` adapters (XML/REST or SDK), persistent local disk block cache, observability hooks. | End-to-end integration tests pass against live S3 and GCS buckets. |

## Open Questions

1. **Default pure-Go compression codec**: `klauspost/compress` (`zstd` for ratio or `s2` for speed; pure Go, zero `cgo`, actively maintained) vs. Go stdlib `compress/flate` (zero external dependencies, slower compression)?
2. **GCS adapter style**: Thin direct XML HTTP client (matching [`gmutex`](https://pkg.go.dev/github.com/ncruces/go-gcp/gmutex)) vs. the official `cloud.google.com/go/storage` SDK (while using `aws-sdk-go-v2/service/s3` for S3)?
