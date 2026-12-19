# File cache internals

*Track: connecting a program.* `labclient.FileCache` (interface version 13 or
later). The user's view is on [The local file cache](Local-File-Cache). The
authority is
[`docs/architecture.md` §7](https://github.com/dstolz/CarasLabDB-client/blob/main/docs/architecture.md#7-the-local-file-cache)
and `help labclient.FileCache`.

## Using it from a program

```matlab
[p, info] = labclient.FileCache.pathOf(row);   % row: a row of getArtifacts, or an artifact id
if p ~= "", x = readmatrix(p); end             % info.Where: "cache", "nas" or "none"
v = labclient.FileCache.load(row, @loadSession);   % a loaded value kept in memory
```

- `p` is the local copy when there is one, else the path on the storage root,
  else `""`. The program must work the same with the cache off.
- Errors: `labclient:FileCache:Mismatch` (the file on the storage root is not
  the bytes the database describes: do not analyse it; from `pathOf`,
  `fetch`, `load`, `bytes`), `labclient:FileCache:NotAvailable` (`load`,
  `bytes`: readable from nowhere), `labclient:FileCache:BadArtifact` (an
  argument that names no artifact). Nothing else throws.
- An artifact argument is an id, or a 1-row table or struct with any of
  `artifact_id`, `storage_root` / `storage_root_id`, `relative_path`,
  `checksum`, `checksum_algo`, `size_bytes`, `role`, `subject_id`,
  `session_id`. What is not given is found in the cache by id, else asked of
  the database when it answers within 2 seconds.

Other calls: `fetch`, `folder`, `prefetch`, `entryAt`, `bytes`, `pin`,
`unpin`, `remove`, `removeAll`, `tidy`, `verify`, `list`, `status`,
`refresh`, `config`, `folderProblem`.

A program never has cache settings or a cache window of its own, never writes
into the cache folder and never records a path inside it.

## Layout: format `caraslabdb-filecache/1`

```
<cache>/format.json                         {"format":"caraslabdb-filecache/1"}
<cache>/files/<root name>/<relative_path>   the version in force of a path (mirrors the storage root)
<cache>/versions/<first 16 hex of checksum>/<root name>/<relative_path>   another version of the same path
<cache>/index/<key(1:2)>/<key>.json         one entry per cached file
<cache>/byid/<id(1:2)>/<artifact_id>        text file holding the key (lookup by artifact id, offline)
<cache>/locks/<key>/owner.json              fetch claim: the directory is the lock (atomic mkdir)
<cache>/tmp/<token>.partial                 a copy in progress (same volume, so the rename is atomic)
<cache>/roots.json                          storage root id -> name, as the database last said
```

`key` = SHA-256 (lower-case hex) of `<root>|<relative_path>|<algo>|<checksum>`,
with forward slashes and the checksum in lower case. It is built from the root
and path as the database has them, never from a local spelling.

An entry is one JSON object, written atomically, with `key`, `root`,
`root_id`, `relative_path`, `checksum`, `algo`, `size`, `role`, `subject_id`,
`session_id`, `artifact_ids`, `local`, `local_bytes`, `local_mtime` (ms since
1970 UTC; 2 s or more difference fails the time check), `fetched_at`,
`verified_at`, `last_used_at`, `checked_at` (UTC `yyyy-MM-dd'T'HH:mm:ss'Z'`,
`""` when never), `pinned`, `stale`, `stale_why`, `source` (`nas` or
`local copy`).

The format is a contract shared with the future Python and R caches: a change
to it is a new format number.

## Rules

- **Off by default; read-only.** The storage root and the database are never
  written.
- **Bytes enter only by a fetch**: copied to `tmp/`, hashed, compared with the
  row's checksum, renamed into place. A mismatch keeps nothing and writes
  nothing to the database. A fetch may copy from a version already in the
  cache, so the storage root need not be reachable.
- **One fetcher per file**: the first to `mkdir locks/<key>` fetches; another
  is told "busy". A claim whose MATLAB stopped is taken over.
- **Recheck** before use: `none`, `size`, `size+mtime` or `hash` (again after
  `RecheckEveryDays`). A copy that fails is removed and fetched again.
- **Eviction**: stale entries first, then least recently used. A pinned entry
  is never removed to make room or for its age.
- **Stale**: `refresh` marks an entry stale when no present row describes its
  file. A stale copy is served only to a request that names one of its
  artifact ids.
- **Offline**: the entries, `byid/` and `roots.json` are enough to find a copy.
- **No local path** is recorded, in the database or in a record.
- **Folder**: refused inside a storage root; warned when it looks
  cloud-synced (on macOS anything under `~/Library/CloudStorage` or
  `~/Library/Mobile Documents`).
- **Letter case**: ignored on Windows and macOS (a case-sensitive macOS volume
  is still taken as ignoring case), significant on Linux;
  `labclient.caseBlind` is the one place that decides. Files the system
  leaves in the folder (`.DS_Store`) are never entries.
- **Windows**: a destination path over 259 characters is refused with the
  reason.

## Memory layer

`labclient.MemoryCache` holds values loaded by `FileCache.load` in this
MATLAB, least recently used first out, within `MemoryLimitGB` (0 = a quarter
of the memory).
