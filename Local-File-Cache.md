# The local file cache

*Track: using the lab's programs.* For the format and rules in detail, see
[File cache internals](File-Cache-Internals).

## What it is for

Files registered in the database usually live on network storage (a NAS)
that can be slow or out of reach. The local cache keeps copies of those files
on this computer's own disk, so programs that read them are faster and can
work while the NAS is away.

## What you can rely on

- **It is off by default.** Turn it on in the **Local cache** window, opened
  from the Database window (**Local cache...**, Ctrl+L).
- **It only reads.** It never writes to the storage root or the database.
- **The bytes are the database's bytes.** A copy is hashed when it is fetched
  and compared with the checksum the database holds. A mismatch is kept
  nowhere, and the program is told not to use the file.
- **A program works the same with it on or off.** The cache is only faster.
- **One cache per computer**, shared by every program and MATLAB on it.
- **It works offline.** Copies already held are found without the server or
  the NAS.
- **No path on your computer is ever recorded** in the database.

## Settings (Local cache window)

| Setting | Default | Meaning |
|---|---|---|
| Enabled | off | Use the cache at all |
| Folder | `filecache` in the client folder | Where copies are kept. Not inside a storage root (refused). Avoid cloud-synced folders (OneDrive, Google Drive, Dropbox; on macOS `~/Library/CloudStorage`, `~/Library/Mobile Documents`): you are warned |
| Layers | disk | `disk`, `memory` or `both` (memory keeps values loaded by a program in this MATLAB) |
| Fetch | on demand | `on demand` (copy a file the first time it is read), or `prefetch only` (only files fetched ahead, e.g. with Fetch folder...) |
| Unit | file | `file`, or `folder` (fetching one file brings the other registered files of its folder) |
| LimitGB | 100 | Most room the cache may take |
| MinFreeGB | 20 | Free disk space to leave |
| MaxAgeDays | 0 (never) | Remove unpinned copies not used for this many days |
| Recheck | size+mtime | How a copy is checked before use: `none`, `size`, `size+mtime`, `hash` |
| RecheckEveryDays | 30 | With Recheck `hash`: hash a copy again after this many days; 0 means at every use |
| IncludeRoles / ExcludeRoles | none | Only, or never, cache files of these roles |
| MaxFileGB | 0 (any) | Largest file to cache |
| MemoryLimitGB | 0 (a quarter of memory) | Limit of the memory layer |

GB here means 2^30 bytes.

## How room is made

Copies whose file the database no longer describes (*stale*) go first, then
the least recently used. A **pinned** copy is never removed to make room or
for its age.

## Window actions and keys

On macOS, Cmd in place of Ctrl.

| Action | Key |
|---|---|
| Save | Ctrl+S |
| Pin or unpin | Ctrl+P |
| Remove (asks first) | Delete |
| Verify (re-hash, remove what no longer matches) | Ctrl+E |
| Check database (is each file still described?) | F5 |
| Tidy (apply the limits now) | Ctrl+T |
| Fetch folder... | Ctrl+F |
| Remove all... (asks first) | |
| Close | Esc or Ctrl+W |
| List the keys | Ctrl+? |

## Platform notes

- Windows and macOS treat `A.dat` and `a.dat` as the same file; Linux does not.
  The cache follows the platform.
- On Windows, a cache path longer than 259 characters is refused with the
  reason: choose a shorter cache folder.
