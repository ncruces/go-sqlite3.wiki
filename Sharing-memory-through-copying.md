SQLite requires all connections to a WAL mode database to [share memory for the WAL-Index](https://sqlite.org/wal.html#implementation_of_shared_memory_for_the_wal_index).

This can be problematic in a Wasm environment, where each connection lives in its own sandbox, and access to memory sharing primitives might not be available.

Given those restrictions I devised a scheme that shares the WAL-index memory through copying at appropriate safe points, which is used by this project's `dotlk` VFS.

The general idea is that I have a memory area that's _shared_ by all connections (but inaccessible to them), and each connection owns a _private_ copy of it (the copy handed out to SQLite). I keep these in sync through two operations which I call _acquire_ and _release_:
- after we map new memory (`xShmMap`), we _acquire_ it
- before we unmap memory (`xShmUnmap`), we _release_ it
- after we acquire a lock (`xShmLock`), we _acquire_ the memory
- before we release an exclusive lock (`xShmLock`), we _release_ the memory
- to issue a memory barrier (`xShmBarrier`), we first _acquire_, then _release_

(If a lock is not exclusive, we didn't change the memory, so there are no changes to publish.)

This works because SQLite needs to support platforms where reads/writes go to a cache and are not (necessarily) immediately visible to other connections.

How _acquire_ and _release_ synchronize memory depends on the [WAL-index format](https://sqlite.org/walformat.html#the_wal_index_file_format), as explained in [`shm_copy.go`](https://github.com/ncruces/go-sqlite3/blob/main/vfs/shm_copy.go). The WAL-index has, in order:
1. two 48-byte, checksummed, copies of the same information, accessed independently between barriers;
2. 40 bytes of checkpoint information on 32-bit aligned words;
3. hash tables, only modified under the exclusive `WAL_WRITE_LOCK`.

Together, (1) and (2) form a 136-byte header, and the index doesn't meaningfully change if the header doesn't change. If the header hasn't changed, _acquire_ and _release_ do nothing.

Sections of the header are modified under different locks, so they can change concurrently. Number (2) is the most sensitive: these are the fields SQLite uses atomics for, and I need to ensure I don't corrupt them with partial reads/writes or clobber concurrent updates. Most of (1) is also 32-bit aligned, and SQLite already keeps an additional private copy, verifies checksums, and retries behind barriers.

To merge header changes on 32-bit words, each connection keeps a 136-byte _shadow_ copy of the header:
- _acquire_ finds words that changed between _shared_ and _shadow_, and copies them to _private_ (and _shadow_).
- _release_ finds words that changed between _private_ and _shadow_, and copies them to _shared_ (and _shadow_).

Everything in (3) - the hash tables - is only modified holding `WAL_WRITE_LOCK`, and only matters once the header changes to reflect it:
- on _release_ (when the header changed), the writer copies its _private_ hash tables to _shared_.
- on _acquire_ (when the header changed), non-writers copy the hash tables from _shared_ to _private_ (for the writer, its _private_ copy is authoritative).

Because _private_ memory is only updated at locks and barriers, a reader whose _private_ copy lags behind a commit sees the two header copies in (1) differ across `xShmBarrier`, and has to retry (or briefly acquire `WAL_WRITE_LOCK`). Under heavy write concurrency, repeated retries can hit `SQLITE_PROTOCOL`, which is why moderate concurrency is recommended with `dotlk`.