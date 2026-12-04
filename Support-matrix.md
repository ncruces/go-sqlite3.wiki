### Tested configurations

The following configurations are tested in [CI](../blob/main/.github/workflows/test.yml).

GOOS      | GOARCH  | Tags          | File locks | Shm WAL
--------- | ------- | ------------- | ---------- | -------
linux     | amd64   |               | 🟢         | 🟢
linux     | arm64   |               | 🟢         | 🟢
linux     | 386     |               | 🟢         | 🟢
linux     | arm     |               | 🟢         | 🟢
linux     | riscv64 |               | 🟢         | 🟢
linux     | loong64 |               | 🟢         | 🟢
linux     | ppc64le |               | 🟢         | 🟢
linux     | s390x   |               | 🟢         | 🟠
darwin    | arm64   |               | 🟢         | 🟢
darwin    | amd64   |               | 🟢         | 🟢
windows   | amd64   |               | 🟢         | 🟢
windows   | arm64   |               | 🟢         | 🟢
freebsd   | amd64   |               | 🟡         | 🟢
freebsd   | arm64   |               | 🟡         | 🟢
netbsd    | amd64   |               | 🟡         | 🟢
netbsd    | arm64   |               | 🟡         | 🟢
openbsd   | amd64   |               | 🟡         | 🟢
dragonfly | amd64   |               | 🟡         | 🟢
illumos   | amd64   |               | 🟡         | 🟢
solaris   | amd64   |               | 🔴         | 🔴
plan9     | amd64   |               | 🔴         | 🔴
js        | wasm    |               | 🔴         | 🔴
darwin    | arm64   | sqlite3_flock | 🟡         | 🟢
linux     | amd64   | sqlite3_flock | 🟠         | 🟢
darwin    | arm64   | sqlite3_dotlk | 🟠         | 🟠
linux     | amd64   | sqlite3_dotlk | 🟠         | 🟠
wasip1    | wasm    | sqlite3_dotlk | 🟠         | 🟠

### Other configurations

The following configurations are not tested but are expected to work.

GOOS      | GOARCH  | Tags          | File locks | Shm WAL
--------- | ------- | ------------- | ---------- | -------
windows   | 386     |               | 🟢         | 🟢
linux     | _other_ |               | 🟢         | 🟠
_other_   | _other_ |               | 🔴         | 🔴
_any_     | _any_   | sqlite3_dotlk | 🟠         | 🟠

#### GOOS and GOARCH

You need a working [Go toolchain](https://gist.github.com/asukakenji/f15ba7e588ac42795f421b48b8aede63).

#### Build tags

These [customize](../blob/main/vfs/README.md#build-tags) the [Go SQLite VFS](../blob/main/vfs/README.md).

#### File locking

Use [`vfs.SupportsFileLocking`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/vfs#SupportsFileLocking)
to check if your build supports file locking:

- 🟢 **full support**
- 🟡 **reduced concurrency**:
  `BEGIN IMMEDIATE` behaves like `BEGIN EXCLUSIVE`
  ([docs](https://sqlite.org/lang_transaction.html#immediate))
- 🟠 **incompatible locking**:
  accessing databases concurrently with _other_ SQLite libraries risks data corruption
- 🔴 **no support**:
  can only open databases with
  [`nolock=1`](https://sqlite.org/uri.html#urinolock)
  (or [`immutable=1`](https://sqlite.org/uri.html#uriimmutable));
  WAL mode not supported

#### Shared memory WAL

Use [`vfs.SupportsSharedMemory`](https://pkg.go.dev/github.com/ncruces/go-sqlite3/vfs#SupportsSharedMemory)
to check if your build supports shared memory:

- 🟢 **full support**
- 🟠 **in-process**:
  WAL databases cannot be shared across processes; cross-process access may fail with `SQLITE_BUSY`, `SQLITE_PROTOCOL`, `SQLITE_IOERR`, or `SQLITE_CANTOPEN`
- 🔴 **no support**:
  can only open WAL databases with [`EXCLUSIVE` locking mode](https://sqlite.org/wal.html#use_of_wal_without_shared_memory)

#### Custom VFS

Where support is lacking 🔴, you may be able to [implement your own VFS](../blob/main/vfs/README.md).
For example, [`go-sqlite3-opfs`](https://github.com/danmestas/go-sqlite3-opfs)
uses the browser's [OPFS](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system)
for `js/wasm`.

Third-party VFSes are not supported by this project, but the VFS API is tested on all configurations above
(e.g. with the [`memdb`](../blob/main/vfs/memdb), [`mvcc`](../blob/main/vfs/mvcc),
and [`readervfs`](../blob/main/vfs/readervfs) VFSes).