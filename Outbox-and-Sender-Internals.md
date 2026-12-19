# Outbox and sender internals

*Track: connecting a program.* The MATLAB package `+labclient`. Its rule:
**nothing waits for the database and nothing fails because of it.** Every
record is written to the outbox first and sent once; the database keeps id
and digest, so a double send is harmless.

## A record (bundle)

A bundle is one JSON file, format `caraslabdb-bundle/2`
(golden example: `tests/matlab/testdata/bundle_event_v2.json`).

| Member | Meaning |
|---|---|
| `format` | `caraslabdb-bundle/2` |
| `tool` | The program that recorded it; required |
| `bundle_id` | The event's id (a uuid the program minted) |
| `type` | `event`; `edges` (inputs of an event already sent, whose files were not in the database yet); `files` (copies of files an event produced, and what became of files) |
| `captured_at` | When, zoned, microseconds |
| `captured_by` | host, OS user, database login, person id, person email |
| `after` | Bundles to send before this one |
| `digest` | SHA-256 of the record's canonical JSON; `""` until every output's SHA-256 is known (sealed) |
| `record` | dataset, subject, event, inputs, outputs |

JSON detail columns (`parameters`, `environment`, `hardware_config`,
`attributes`) are kept as JSON text (`*_json`) and sent as captured.

```matlab
b = labclient.Bundles.event(Tool="my_program", EventId=id, EventType="analysis", ...)
b = labclient.Bundles.seal(b);
[status, problems] = labclient.Outbox.put(b);   % added | unchanged | replaced
```

## Records the database would refuse

`labclient.Bundles.problems(b)` is the one judgment of what the database
would refuse (no time, a `Detail` field that is not a column of the event
type, a bad analysis `status`, a husbandry event with no measure, a bad
`recording_start`, an output path that breaks `Roots.pathProblem`).
`Outbox.put` writes such a record as `held`, with the sentences as its
reason, and returns them. It is never dropped and never thrown back to the
program. `Bundles.event` stays permissive and `problems` never throws.

## Outbox layout and states

`tools/<tool>/outbox/<state>/<bundle_id>.json` in the client folder, with
`<bundle_id>.note.json` beside it saying when and why it moved.

`pending` → `claimed` → `done`, or `held`, `failed`, `discarded`.

- Files are written to a temporary name and renamed into place: a crash never
  leaves half a file.
- **A claim is an atomic rename**, which only one process can win.
- A claim keeps a **heartbeat** file. `recoverStale` returns a claim that
  shows no life for `MaxAge` seconds to pending; the old owner then neither
  finishes nor beats it (a claim is owned only while its heartbeat names it).
- `Outbox.put` of a record not yet sent replaces it through a take, never
  half old, half new.
- A file of a format this client does not know is left where it is, counted
  as waiting, never changed.

## The sender (`labclient.Sync`)

One timer per MATLAB. Every few seconds it finishes hashes still needed,
recovers stale claims, and, when the database answers within 2 s, sends one
record (oldest first, after those it names in `after`).

```matlab
labclient.Sync.start(Parent=fig)       % once per MATLAB
busy = labclient.Sync.suspend();       % no sending until cleared
res = labclient.Sync.flush(Budget=10)  % send now, within a time budget
```

Sending a record:

- **Session**: found by the id its dataset's session file holds, or created
  in the folder's storage root for the subject the session file or folder
  name gives. An unknown subject holds the record.
- **Person**: the record's performer; else, for a record captured under this
  computer's login, the connection's person. One captured under another login
  is held until "Send as me".
- **Inputs**: every input whose file the database has is an edge; one it
  does not have yet becomes a later `edges` record; one the computer cannot
  name is listed in `attributes.unresolved_inputs`, never guessed from its
  path.
- **Copies**: a record whose raw files are byte for byte files of a recording
  or behavior event already in the database is recorded as a copy of that
  event. It is held when that event is not in force or is another subject's.
- **Replacement files**: a `files` record with `Replaces=` follows earlier
  replacements to the version present at the path, never applying a
  replacement later than the record's `captured_at`.

Server answers and their effect: see
[Communicating with the server](Communicating-with-the-Server#how-the-sender-treats-server-answers).

## Hashing

Files up to `HashInProcessMB` (default 256) are hashed in MATLAB. Larger ones
are hashed out of process (PowerShell/.NET on Windows, `shasum -a 256` on
macOS, `sha256sum` on Linux), writing to `tools/<tool>/hashing/`. A hash is
kept only if the file's size and time are unchanged before and after;
otherwise the record is held.

## Tools and hooks

```matlab
labclient.Sync.registerTool("my_program")
```

Hooks (`readSession`, `copyOfSession`, `assignSubject`) are needed only by a
program whose records name a dataset **folder** with a session file
(`help labclient.Sync.registerTool`).

## Subject cache

`labclient.SubjectCache` keeps what the database last said about each subject
(`lab.subject_current`, the `baseline weight` variable, current tags and
variable values, with as-of times) in `subject_cache.json`, for a rig that
must not wait. `status`, `tags` and `variables` read only the file;
`refresh(ids, Budget=)` probes first and never throws. "None" and "never
asked" are told apart by the as-of time.
