# Architecture and contracts

*Track: connecting a program.* The authority is
[`docs/architecture.md`](https://github.com/dstolz/CarasLabDB-client/blob/main/docs/architecture.md)
(decided by the lab on 2026-12-15); this page summarises it.

## The repositories and the boundary

| Repository | Holds | Used by others as |
|---|---|---|
| [CarasLabDB](https://github.com/dstolz/CarasLabDB) | The server: schema, grants, web pages, MCP server, NAS importer, backup tools | **Nothing.** Never a submodule, never a folder on a path, never copied, never looked for beside a program |
| CarasLabDB-client | `@CarasLabDB` and `+labclient` for MATLAB; the Python and R packages | A git submodule at `external/CarasLabDB-client`; for Python and R also an installed package |
| [CarasLabDB-app](https://github.com/dstolz/CarasLabDB-app) | The MATLAB desktop app `@CarasLabDBApp` | Nothing; a person starts it. It holds the client as a submodule |
| A program | Its own code, and one small door to `+labclient` | |

```
CarasLabDB (PostgreSQL) <--- network, SQL ---> CarasLabDB-client <--- submodule --- programs, CarasLabDB-app
```

- The server names no client and no program.
- The client names no program, in code or in comments. A program is a
  **tool** that registers itself by name.
- A program holds **no SQL, no connection code and no table or column name**.
  It builds records with `labclient.Bundles` and reads through a backend.
- A change that needs the server changed too is two pull requests, the
  server's first.

## Four versioned contracts

| Contract | Where | Current | Changes when |
|---|---|---|---|
| Interface version | `labclient.Api.Version` | 14 | Anything a program can call, or the meaning of a call, changes. One raise per pull request. See [Interface versions](Interface-Versions) |
| Schema version | `lab.schema_version`, checked at connection against `CarasLabDB.SchemaVersionExpected` | 1 | The server's schema changes. A mismatch is an error unless `AllowSchemaMismatch=true` |
| Record format | `labclient.Bundles.Format` | `caraslabdb-bundle/2` | The outbox file format changes. A record of an unknown format is left untouched, counted as waiting |
| File cache format | `format.json` in the cache folder | `caraslabdb-filecache/1` | The cache layout changes. Shared with the future Python and R caches |

The server is not live yet (as of 2026-12-15), so nothing keeps compatibility
with earlier formats, settings or versions; there is no migration code.

## Layout of the client repository

```
useLabClient.m     the one function a program calls to put the client on the path
matlab/            the only folder that goes on the MATLAB path
  @CarasLabDB/  CarasLabDBJson.m  +labclient/
python/  r/caraslabdb/
docs/  examples/  tests/
tools/check_integration.py   checks a program's checkout
INTEGRATING.md     how to connect a program
```

## One copy on the MATLAB path

Each program pins its own copy, and two programs may run in one MATLAB. Two
copies of a package on the path would be mixed file by file, so:

- A program adds only `external/CarasLabDB-client` itself (never with
  `genpath`) and calls `[ok, why] = useLabClient(N)`.
- `useLabClient` adds `matlab/` of its copy only when no `+labclient` is on
  the path. When one is, that copy is used if its interface version is N or
  later; otherwise `ok` is false and `why` names both folders. It never
  throws.
- Programs used together in one MATLAB should pin the same client commit.

## Per computer and per program

| What | Scope | Where |
|---|---|---|
| Server, login, storage roots, options | computer | MATLAB preference group `CarasLabDBClient` |
| Password | computer | MATLAB vault |
| Subject cache | computer | `subject_cache.json` in the client folder |
| Local file cache | computer | `filecache/`, or the folder the settings name |
| Outbox | program | `tools/<tool>/outbox/<state>/` |
| Hash jobs | program | `tools/<tool>/hashing/` |

The client folder is `labclient.DB.folder()`: `CARASLABDB_CLIENT_DIR` when set,
else `%LOCALAPPDATA%\caraslabdb\client` (Windows),
`~/Library/Application Support/caraslabdb/client` (macOS),
`$XDG_DATA_HOME/caraslabdb/client` or `~/.local/share/caraslabdb/client`
(Linux). `labclient.DB.folderFor(platform, env)` is that rule as a pure
function.

A tool name matches `^[a-z][a-z0-9_]*$`. The convention is the repository's
name in lower case, with `_` for any other character.

## Keeping the boundary

`python external/CarasLabDB-client/tools/check_integration.py .` in a
program's checkout fails when the program has the server as a submodule or
looks for a checkout of it, holds a copy of the client, takes the client from
another path, calls something its pinned `+labclient` does not have, or sends
SQL to schema `lab`. Add it to the program's CI.
