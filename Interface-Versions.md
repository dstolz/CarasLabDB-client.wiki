# Interface versions

*Track: connecting a program.* `labclient.Api.Version` is a whole number that
goes up by one in every pull request that changes something a program can
call, or the meaning of a call. A program asks for the version it was written
for:

```matlab
[ok, why] = useLabClient(N)            % loads the client; never throws
[ok, why] = labclient.Api.atLeast(N)   % when it is on the path already
```

Raise `N` in a program only when it uses something newer. The list in
[`matlab/+labclient/Api.m`](https://github.com/dstolz/CarasLabDB-client/blob/main/matlab/+labclient/Api.m)
is the authority; this table mirrors it as of version 14.

| Version | Added |
|---|---|
| 1-9 | The package before the client had its own repository. Refused by `useLabClient(10)` |
| 10 | The client repository; `useLabClient`. Every record has a `tool` (`Tool=` required, `^[a-z][a-z0-9_]*$`), format `caraslabdb-bundle/2`; one outbox and hash folder per tool; a MATLAB sends only registered tools (`Sync.registerTool`). `recordEvent` writes through `lab.fn_record_event` |
| 11 | Copies: `recordArtifactCopy`, `markArtifactCopy`, `getArtifactCopies` |
| 12 | `recordArtifactMove` and `recordArtifactCopy` carry the file's current tags and variables to its new row, overwriting nothing (`TagsCarried`, `VariablesCarried`, `NotCarried`) |
| 13 | The local file cache: `labclient.FileCache`, `labclient.MemoryCache`, the `Cache` settings and the Local cache window |
| 14 | macOS and Linux client folders (`DB.folderFor`); macOS paths ignore letter case as on Windows (`labclient.caseBlind`) |

The interface version is separate from the record format
(`labclient.Bundles.Format`) and the schema version
(`CarasLabDB.SchemaVersionExpected`). See
[Architecture and contracts](Architecture-and-Contracts).
