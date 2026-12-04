> [!NOTE]
> Status: **Draft**. Design specification for [`github.com/ncruces/go-sqlite3-parquet`](https://github.com/ncruces/go-sqlite3-parquet), a pure-Go [Apache Parquet](https://parquet.apache.org/) virtual table module for [`ncruces/go-sqlite3`](https://github.com/ncruces/go-sqlite3) wrapping [`github.com/parquet-go/parquet-go`](https://github.com/parquet-go/parquet-go).

## Motivation

SQLite is both a query engine and a row-oriented B-tree file format. Row-oriented B-trees excel at OLTP workloads (point lookups, single-row inserts and updates), while columnar formats like Apache Parquet excel at OLAP and data-wrangling workloads (wide tables, analytical scans, heavy compression, reading subsets of columns from local or remote storage).

Wrapping `parquet-go` in a SQLite virtual table provides a pure-Go, `cgo`-free bridge from OLTP to OLAP, allowing Go applications that are **SQLite / OLTP-first** to query, join, transform, and archive data as Parquet files using SQL without pulling in `cgo`-based analytical engines.

### Goals

- **Read-optimized columnar access**: Project only referenced columns (`ColumnsUsed`) and prune files, row groups, and data pages using Hive partitions, Parquet statistics, Page Indexes, and Bloom filters.
- **Query single files or collections of immutable parts**: Read a single `.parquet` file or a multi-file dataset (glob/directory of immutable part files) as one virtual table.
- **Ergonomic SQL interface**: Follow the conventions established by [`ext/csv`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/ext/csv) (`CREATE VIRTUAL TABLE`, named arguments, `fs.FS` / `io.ReaderAt` support, `VTAB_DIRECTONLY`).
- **Idiomatic SQLite & driver type fidelity**: Align schema inference and writes with SQLite `STRICT` types, [`driver`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/driver) type hints (`BOOLEAN`, `DATE`, `TIME`, `DATETIME`, `TIMESTAMP`), SQLite affinity rules, and clean round-tripping.
- **Write-once Parquet creation from SQL**: Support building new immutable Parquet files transactionally via `INSERT INTO ... SELECT ...` (for example, exporting daily or weekly snapshots out of an OLTP SQLite database).
- **Incremental delivery**: Structure the implementation into small, independently useful milestones verifiable against existing Parquet test suites.

### Non-Goals

- **Competing with vectorized OLAP engines on CPU-bound full scans**: SQLite's virtual table interface executes row-at-a-time (`xNext` / `xColumn`). The primary wins come from avoiding unnecessary I/O, decompression, and decoding, not SIMD vectorization across SQL operators.
- **Mutating or appending to existing Parquet files (`UPDATE`, `DELETE`, or append-in-place)**: Parquet files are immutable. Growing datasets are modeled as collections of immutable part files (e.g., one exported file per day or week). If parts ever need to be merged or compacted, that can be done either via `INSERT INTO merged SELECT * FROM parts` or with external tools.
- **Dynamic-schema eponymous table-valued functions**: SQLite requires `sqlite3_declare_vtab` during `xConnect`, before `xFilter` receives table-valued function arguments. Querying arbitrary files with inferred schemas must use `CREATE [TEMP] VIRTUAL TABLE`.

## Packaging

Because `github.com/parquet-go/parquet-go` brings compression codecs and Thrift dependencies, this extension lives in a **separate repository and Go module**, `github.com/ncruces/go-sqlite3-parquet`, keeping `github.com/ncruces/go-sqlite3`'s dependency graph minimal.

## SQL & Go API

### Go Registration

Mirror [`ext/csv`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/ext/csv):

```go
// Register registers the "parquet" virtual table module
// using the local OS filesystem.
func Register(db *sqlite3.Conn) error

// RegisterFS registers the module using fsys to open files.
// Opened files should implement io.ReaderAt (and Stat for size);
// this naturally supports os.File, embedded files, and remote HTTP/S3/GCS readers.
// Buffering or range coalescing for remote backends belongs in the ReaderAt layer.
func RegisterFS(db *sqlite3.Conn, fsys fs.FS) error
```

All table modules that touch the filesystem must call `db.VTabConfig(sqlite3.VTAB_DIRECTONLY)` during `xCreate`/`xConnect` so untrusted views or triggers cannot open arbitrary paths.

### Virtual Table Declaration

```sql
-- Read an existing file (schema inferred from Parquet footer)
CREATE TEMP VIRTUAL TABLE trips USING parquet(
    filename = 'yellow_tripdata_2026-01.parquet'
);

-- Read a collection of immutable part files (with Hive partition pruning, M6)
CREATE TEMP VIRTUAL TABLE events USING parquet(
    filename          = 'events/year=*/week=*/*.parquet',
    hive_partitioning = 1
);

-- Read with an explicit SQLite schema override
CREATE TEMP VIRTUAL TABLE trips USING parquet(
    filename = 'yellow_tripdata_2026-01.parquet',
    schema   = 'CREATE TABLE x(vendor_id INTEGER, pickup TIMESTAMP, fare REAL)'
);

-- Build a new immutable Parquet file from scratch
CREATE TEMP VIRTUAL TABLE out USING parquet(
    filename       = 'events/year=2026/week=48/part.parquet',
    schema         = 'CREATE TABLE x(day DATE NOT NULL, users INTEGER NOT NULL, revenue REAL)',
    compression    = 'zstd',
    row_group_size = 65536,
    bloom_filters  = 'day'
);
INSERT INTO out
SELECT date(pickup), count(DISTINCT rider_id), sum(fare)
FROM trips
GROUP BY 1;
```

#### Named Parameters

Parsed with [`sql3util.NamedArg`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/util/sql3util#NamedArg) and [`sql3util.Unquote`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/util/sql3util#Unquote):

| Parameter | Read | Write | Description |
| --- | :---: | :---: | --- |
| `filename` | required | required | File path (or glob/directory pattern in M6) within `fsys`. |
| `schema` | optional | required | SQLite `CREATE TABLE (...)` DDL parsed via [`sql3util.ParseTable`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/util/sql3util#ParseTable). |
| `compression` | | optional | Codec for written columns: `zstd` (default), `snappy`, `lz4`, `gzip`, `uncompressed`. |
| `row_group_size` | | optional | Target rows per row group (default `65536`). |
| `bloom_filters` | | optional | Comma-separated column names to emit split-block Bloom filters for. |
| `hive_partitioning` | optional | | Extract `key=value` directory path segments as virtual partition columns (M6). |

## Type & Schema Mapping

Type mapping is a **unified bidirectional mapping** aligned with SQLite [`STRICT`](https://sqlite.org/stricttables.html) tables, [`go-sqlite3/driver`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/driver) scan/bind type hints (`BOOLEAN`, `DATE`, `TIME`, `DATETIME`, `TIMESTAMP`), and SQLite's [Determination Of Column Affinity](https://sqlite.org/datatype3.html#determination_of_column_affinity).

### Parquet → SQLite (Reads) and Round-Trip Behavior

| Parquet Physical / Logical Type | SQLite Declared Type | SQLite Value | Round-Trips on Write As | Notes |
| --- | --- | --- | --- | --- |
| `BOOLEAN` | `BOOLEAN` | `INTEGER` (`0` / `1`) | `BOOLEAN` (exact) | `driver` scans directly to `bool`. |
| `INT32`, `INT64`, `UINT8`/`16`/`32` | `INTEGER` | `INTEGER` (`int64`) | `INT64` (exact/widened) | Narrow signed/unsigned ints widen losslessly to `int64`. |
| `UINT64` | `INTEGER` | `INTEGER` or `TEXT` | `INT64` | Values `<= math.MaxInt64` as `INTEGER`; larger values as decimal `TEXT` (no silent wraparound). |
| `FLOAT`, `DOUBLE` | `REAL` | `REAL` (`float64`) | `DOUBLE` (exact/widened) | SQLite represents `NaN` as `NULL`. |
| `BYTE_ARRAY` (`STRING`, `ENUM`) | `TEXT` | `TEXT` (`string`) | `STRING` (exact) | |
| `BYTE_ARRAY`, `FIXED_LEN_BYTE_ARRAY` (raw, `BSON`) | `BLOB` | `BLOB` (`[]byte`) | `BYTE_ARRAY` (exact) | |
| `FIXED_LEN_BYTE_ARRAY(16)` (`UUID`) | `TEXT` | RFC 4122 `TEXT` | `STRING` (lossless text) | Matches [`ext/uuid`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/ext/uuid). |
| `DECIMAL(p, s)` | `TEXT` | Exact decimal `TEXT` | `STRING` (lossless text) | Declared `TEXT` (not `NUMERIC`) so SQLite never silently rounds values to float; works with [`ncruces/decimal`](https://pkg.go.dev/github.com/ncruces/decimal). |
| `DATE` | `DATE` | `YYYY-MM-DD` (`TimeFormat1`) | `DATE` (exact) | `driver` scans to `time.Time`; `BINARY`-sortable; covers wide historical ranges (`INT32` days). |
| `TIME` | `TIME` | `HH:MM:SS.000[...]` (`TimeFormat10` / unit width) | `TIME(NANOS)` (exact) | Fixed-width zeros matching Parquet unit (ms/µs/ns); `driver` scans to `time.Time`; `BINARY`-sortable. |
| `TIMESTAMP` (`isAdjustedToUTC=false`) | `DATETIME` | `YYYY-MM-DDTHH:MM:SS.000[...]` (`TimeFormat7` / unit width) | `TIMESTAMP(NANOS, local)` (exact) | Civil/local datetime with fixed-width zeros matching Parquet unit; `driver` scans to `time.Time`; `BINARY`-sortable. |
| `TIMESTAMP` (`isAdjustedToUTC=true`), `INT96` | `TIMESTAMP` | `YYYY-MM-DDTHH:MM:SS.000[...]Z` (`TimeFormat7TZ` / unit width) | `TIMESTAMP(NANOS, UTC)` (exact) | UTC instant with fixed-width zeros matching Parquet unit; `driver` scans to `time.Time`; `BINARY`-sortable without needing `COLLATE TIME`. |
| `JSON`, `STRUCT`, `LIST`, `MAP` | `JSON` | JSON `TEXT` | `JSON` (`BYTE_ARRAY`, logical `JSON`) | Nested types are serialized lazily only when projected; queryable via `->`, `->>`, `json_extract`, and `json_each`. |

> [!NOTE]
> Declaring `JSON` gives `NUMERIC` affinity under SQLite's affinity rules while storing `TEXT`. For nested types (`STRUCT`, `LIST`, `MAP`), values always begin with `{` or `[` so `NUMERIC` affinity never converts them. For Parquet's `JSON` logical type, only bare JSON numbers could be coerced to `INTEGER`/`REAL` by `NUMERIC` affinity (and Parquet has a dedicated `DECIMAL` type rather than encoding high-precision decimals as JSON).

### SQLite → Parquet (Writes)

When creating a new Parquet file from a SQLite `CREATE TABLE` schema parsed with [`sql3util.ParseTable`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/util/sql3util#ParseTable), column types are resolved in strict priority order:

1. **SQLite `STRICT` table types** (exact case-insensitive match):
   - `INT`, `INTEGER` → `INT64`
   - `REAL` → `DOUBLE`
   - `TEXT` → `STRING` (`BYTE_ARRAY`, logical `STRING`)
   - `BLOB` → `BYTE_ARRAY`
   - `ANY` → error (Parquet columns require a fixed physical type; declare a concrete type or `JSON`)
2. **`go-sqlite3/driver` special types & `JSON`** (exact case-insensitive match):
   - `BOOLEAN` → `BOOLEAN`
   - `DATE` → `DATE` (`INT32` days since 1970-01-01; input decoded via [`sqlite3.TimeFormatAuto`](https://pkg.go.dev/github.com/ncruces/go-sqlite3#TimeFormatAuto))
   - `TIME` → `TIME(NANOS, isAdjustedToUTC=false)` (`INT64`; input decoded via `TimeFormatAuto`)
   - `DATETIME` → `TIMESTAMP(NANOS, isAdjustedToUTC=false)` (`INT64`; input decoded via `TimeFormatAuto`)
   - `TIMESTAMP` → `TIMESTAMP(NANOS, isAdjustedToUTC=true)` (`INT64`; input decoded via `TimeFormatAuto`; preserves full Go `time.Time` nanosecond precision for events in years 1677–2262)
   - `JSON` → `JSON` (`BYTE_ARRAY`, logical `JSON`)
3. **SQLite column affinity fallback** ([`sql3util.GetAffinity`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/util/sql3util#GetAffinity), following [Determination Of Column Affinity](https://sqlite.org/datatype3.html#determination_of_column_affinity)):
   - `sql3util.INTEGER` → `INT64`
   - `sql3util.TEXT` → `STRING`
   - `sql3util.BLOB` (including untyped columns) → `BYTE_ARRAY`
   - `sql3util.REAL` → `DOUBLE`
   - `sql3util.NUMERIC` → `DOUBLE`
4. **Constraints**:
   - `NOT NULL` → Parquet `Required` (otherwise `Optional`)
   - `PRIMARY KEY (c1, ...)` → configures `SortingColumns` on written row groups

## Query Execution Architecture

```mermaid
flowchart LR
    SQL["SQLite Query Planner"] --> BI["BestIndex (ColumnsUsed, Constraints, OrderBy)"]
    BI --> F["Cursor.Filter"]
    F --> FP["File / Partition Pruning (M6)"]
    FP --> RG["Row-Group Pruning (Min/Max, NullCount, BloomFilter)"]
    RG --> PI["Page Pruning (ColumnIndex + OffsetIndex)"]
    PI --> LM["Filter-Column Batch Decode -> Selection Vector"]
    LM --> PM["Lazy Decode Projected Columns"]
    PM --> COL["Cursor.Next / Cursor.Column"]
```

### Column Projection & Columnar Batching

Do **not** use `parquet-go`'s row-oriented `RowReader` on the read hot path, because it materializes unreferenced columns and allocates per row.

1. **`BestIndex` captures `idx.ColumnsUsed`** (passing the mask via `IdxNum`/`IdxStr`). If bit 63 is set and the table has more than 64 columns, project all columns `>= 63`.
2. **`ColumnsUsed == 0` fast path**: For queries like `SELECT count(*) FROM t` with no predicates, skip opening all `ColumnChunk`s and advance using `RowGroup.NumRows()` alone.
3. **Batch decoding per column**: Within each surviving row group, open `ColumnChunk.Pages()` only for needed columns and decode into reusable column batch buffers (e.g., 1024 values per column). `Cursor.Column(ctx, n)` indexes directly into column `n`'s batch buffer.
4. **Late materialization**: Decode pushed-down filter columns first to build a selection vector of matching row indices within the batch/page; only read and decode non-filter projected columns for pages that have at least one matching row.

### Three-Tier Predicate Pruning

Supported `BestIndex` constraints: `=`, `<`, `<=`, `>`, `>=`, `IS NULL`, `IS NOT NULL`, `IN` (via `IndexInfo.In`), `LIMIT`, and `OFFSET`.

1. **Row-group statistics**: Compare bounds against `ColumnChunk` min/max and null counts to skip entire row groups without reading data pages.
2. **Bloom filters**: For `=` and `IN` constraints on columns with a split-block Bloom filter, call `ColumnChunk.BloomFilter().Check(...)` to prune row groups on high-cardinality columns (IDs, UUIDs, hashes).
3. **Page index**: Using Parquet's `ColumnIndex` and `OffsetIndex`, identify matching page ranges within a row group and jump past non-matching pages via `Pages.SeekToRow(...)`.

> [!IMPORTANT]
> **Correctness rule for pushdown**:
> - Push down comparisons only when `idx.Collation(i) == "BINARY"`. Non-binary collations (`NOCASE`, `RTRIM`, custom) invalidate Parquet's byte-order statistics.
> - Leave `ConstraintUsage[i].Omit = false` for pruning constraints so SQLite always enforces exact SQLite comparison, type-affinity, and mixed-type ordering rules on surviving rows.

### `ORDER BY`, `LIMIT`, `OFFSET`, and `ROWID`

- **RowID**: Monotonic 1-based ordinal across files and row groups (`rowGroupStartRow + rowInGroup + 1`). Supports direct `ROWID = ?` and `ROWID BETWEEN ? AND ?` binary search across row-group row counts, seeking straight to the target row group and page.
- **`ORDER BY` consumption**: Inspect `RowGroup.SortingColumns()`. If all surviving row groups are sorted on the requested `OrderBy` prefix and their min/max ranges are disjoint in order (with `BINARY` collation), set `idx.OrderByConsumed = true`.
- **`OFFSET` / `LIMIT`**: When no unpushed `WHERE` filters are present, skip leading row groups via cumulative `NumRows()` and stop once the limit is reached.

## Write Architecture (Write-Once Export)

Writing is intentionally **write-once** (no in-place updates, deletes, or appends), implemented via [`sqlite3.VTabUpdater`](https://pkg.go.dev/github.com/ncruces/go-sqlite3#VTabUpdater) and [`sqlite3.VTabTxn`](https://pkg.go.dev/github.com/ncruces/go-sqlite3#VTabTxn):

1. **`Begin()`**: Reject with `sqlite3.READONLY` if `filename` already exists. Create a sibling temp file (`<filename>.tmp.<rand>`) and open `parquet.NewGenericWriter[any](tmp, schema, options...)`.
2. **`Update(arg...)`**: Accept `INSERT` only (reject `UPDATE`/`DELETE` with `sqlite3.READONLY`). Convert `[]sqlite3.Value` into a reusable `[]parquet.Row` batch buffer and flush to the writer every N rows (e.g., 1024).
3. **`Sync()`**: Flush remaining buffered rows, `writer.Close()`, `tmp.Sync()`, and atomically `os.Rename(tmp, filename)`.
4. **`Commit()`**: Clear writer state and open the finalized `filename` for subsequent `SELECT` queries on the same virtual table.
5. **`Rollback()`**: Close and remove the temp file cleanly.

Subsequent writes to an already-finalized `.parquet` file return `sqlite3.READONLY`.

### Querying Collections of Parts (M6)

To accumulate data over time (for example, exporting a new immutable `.parquet` file per day or week from SQLite), point `filename` at a glob pattern or directory:

- **Schema**: Verified across matched files (initially requiring identical schemas, with optional union/missing-as-NULL schema evolution later).
- **Hive partitioning**: When `hive_partitioning = 1`, `key=value` path segments (e.g., `events/year=2026/week=48/part.parquet`) are exposed as virtual columns and pruned in `Filter()` before opening non-matching files.
- **Compaction (out of scope)**: Periodic exports of daily or weekly parts typically need no compaction. If many small part files ever need to be consolidated, either export `INSERT INTO merged SELECT * FROM parts` through this virtual table or run an external tool (such as DuckDB or a small `parquet-go` utility).

## Testing & Verification

- **Upstream conformance fixtures**: Run tests against the official Apache [`parquet-testing`](https://github.com/apache/parquet-testing) files (all encodings: `PLAIN`, `RLE_DICTIONARY`, `DELTA_BINARY_PACKED`, `DELTA_LENGTH_BYTE_ARRAY`, `BYTE_STREAM_SPLIT`; all codecs: uncompressed, Snappy, Gzip, LZ4, Zstd; v1 and v2 data pages).
- **Differential oracle tests**: Compare SQLite query results against reference outputs (or an in-memory SQLite table loaded from the same rows) across random projections, filters, `NULL`s, `IN` lists, `LIMIT`/`OFFSET`, and collations (`BINARY`, `NOCASE`).
- **Pruning assertions**: Wrap `io.ReaderAt` with a counting reader to verify that projected queries and pruned predicates actually skip unused column chunks, row groups, pages, and partitioned files.
- **Driver & write round-trip**: Write Parquet files via `INSERT INTO ... SELECT ...`, read them back through `go-sqlite3/driver` (verifying `bool`, `time.Time`, `int64`, `float64`, `string`, `[]byte`) and `parquet-go` directly, and test `Rollback()` cleanup and `READONLY` enforcement on existing files.

## Incremental Delivery Plan

Each milestone is independently shippable and verifiable against real premade Parquet files:

| Milestone | Scope | Exit Criteria |
| --- | --- | --- |
| **M1: Minimal Flat Reader** | `Register` / `RegisterFS`, `CREATE VIRTUAL TABLE`, schema inference for flat primitives (`BOOLEAN`, `INT32/64`, `FLOAT/DOUBLE`, `STRING`, `BYTE_ARRAY`), column-chunk page cursor. | Queries against premade real-world Parquet files and `parquet-testing` flat fixtures pass. |
| **M2: Projection & Row-Group Pruning** | `ColumnsUsed` projection, `COUNT(*)` zero-I/O path, `BestIndex` constraints (`=`, `<`, `<=`, `>`, `>=`, `IS [NOT] NULL`, `IN`), row-group min/max pruning, `ROWID` seeking. | Counting `ReaderAt` proves skipped chunks/row groups; wide-table benchmark beats CSV and row-store scans. |
| **M3: Page Index, Bloom Filters & Late Materialization** | `ColumnIndex`/`OffsetIndex` page skipping, Bloom filter checks, `SortingColumns` `ORDER BY` consumption, filter-first batch decoding. | Counting `ReaderAt` verifies page-level and Bloom-filter pruning; differential tests pass with `BINARY` and `NOCASE` collations. |
| **M4: Rich & Nested Types** | `DATE`, `TIME`, `DATETIME`, `TIMESTAMP`, `DECIMAL` (`TEXT`), `UUID`, `UINT64`, `INT96`, lazy `JSON` for `STRUCT`/`LIST`/`MAP`; remote `httpreadat` example. | Complex real-world Parquet datasets (Spark/Arrow/DuckDB exports) query cleanly and scan into `bool`/`time.Time` via `driver`. |
| **M5: Write-Once Export** | `VTabUpdater` + `VTabTxn`, unified SQLite-to-Parquet schema mapping via `sql3util.ParseTable`, batched `GenericWriter`, atomic commit & rollback, `READONLY` on existing files. | `INSERT INTO ... SELECT ...` round-trips cleanly through `driver` and `parquet-go`, and `Rollback()` leaves no partial files. |
| **M6: Multi-File Parts & Hive Partitioning** | Glob/directory scans over collections of immutable part files, Hive partition column extraction & file-level pruning. | Partition pruning skips unopened files; multi-part queries and `INSERT INTO merged SELECT * FROM parts` pass. |
