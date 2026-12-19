# Recording, the lamp and the outbox

*Track: using the lab's programs.*

## What happens when a program records

1. When a run or an analysis step **ends**, the program makes one record: one
   event (a recording, a behavior session, an analysis, a weighing) with the
   files it read and the files it wrote.
2. The record is written as one small file into that program's **outbox** on
   this computer. No server is contacted. This takes a moment and cannot fail
   because of the network.
3. A **timer** in MATLAB sends waiting records, one at a time, when the
   server answers within 2 seconds. While a program is acquiring or running
   something timing-critical, the timer waits.
4. The server writes the record once. If the same record arrives again, it
   answers "existing" and writes nothing.

What is **not** recorded: a test mode, a preview, a simulation, an autosave.
One record per thing a person would call one event, not per click.

## The lamp

Each program shows the lamp at the right end of its status bar. Clicking it
opens the Database window.

| Lamp | Colour | Meaning |
|---|---|---|
| `Database: off` | grey | Not set up, or turned off, on this computer |
| `Database: connected` | green | The connection is open |
| `Database: offline` | orange | The server is out of reach. Programs keep working; records wait here |
| `Database: attention` | red | Something on this computer must be fixed: no password stored, the login refused, the client or Database Toolbox missing. The tooltip says what |

While the database is on, the lamp adds what waits: `· 3 to send`, or
`· 2 need you` (shown red). The tooltip says why.

A grey button reading `Database: not available` means the program could not
load the client at all; its tooltip gives the reason. A missing submodule is
always: *The lab database client is missing: run git submodule update --init.*

When offline, the client tries again after a pause that grows with each
failure: 5 s, 10 s, ... up to 5 minutes.

## The words used

The lamp, the Database window and every program use the same words:

| Word | Meaning |
|---|---|
| lab database | The server's database |
| Database window | The one window for settings and waiting records |
| record | One event with its files, as the program made it |
| kept | Written to the outbox on this computer |
| sent | Delivered to the database |
| held | Waiting for a person |
| needs you | Held or failed records |

## Outbox states

Each program has its own outbox; every record is in one state.

| State | Meaning |
|---|---|
| pending | Waiting to be sent (perhaps still waiting for a large file's checksum) |
| claimed | Being sent by one MATLAB right now |
| held | Waiting for a person; a note says why |
| failed | The database refused it; the note gives its reason |
| done | Sent; kept as a local log |
| discarded | Put aside by a person, never to be sent; kept, with who and why |

A MATLAB only looks at, counts and sends the outboxes of the programs
running in it. Two MATLABs running the same program share its outbox safely.

## Large files

Every file is stored with its SHA-256 checksum. Small files are hashed at
once. Files above a size limit (256 MB by default, setting
`HashInProcessMB`) are hashed by a separate process, so the program never
waits for them; the record is sent once the checksum is known. If a file
changes between being recorded and being hashed, the record is held for a
person to look at.

## Next

- [Records that need you](Records-That-Need-You)
