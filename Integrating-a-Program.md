# Integrating a program

*Track: connecting a program.* This page is an overview. Follow
[`INTEGRATING.md`](https://github.com/dstolz/CarasLabDB-client/blob/main/INTEGRATING.md)
step by step: it is the authority and holds the full code. A coding agent
working in the program follows it as well.

## Rules that hold everywhere

1. **The program works without the database.** Server off, submodule missing,
   no toolbox: everything else behaves as before. Recording never raises an
   error into the program, never opens a dialog and never makes a person wait.
2. **One door.** One class or package of the program calls the client.
   Nothing else names it.
3. **No SQL, no table names, no connection code** in the program.
4. **Nothing is guessed.** No subject, person or project is created to make a
   record go through. A checksum is computed from the file. A time carries its
   zone.
5. **Never edit files under `external/CarasLabDB-client`.** A missing feature
   is a pull request to the client, in a form any program could use, then the
   submodule is moved forward.

## MATLAB: the ten steps

| Step | What | Key call |
|---|---|---|
| 1 | Add the submodule (https address, not ssh) | `git submodule add https://github.com/dstolz/CarasLabDB-client.git external/CarasLabDB-client` |
| 2 | Load it in one function, never with `genpath` | `[ok, why] = useLabClient(N)` |
| 3 | Register the program | `labclient.Sync.registerTool("my_program")` |
| 4 | Record: build, seal, put in the outbox | `labclient.Bundles.event(...)`, `Bundles.seal`, `Outbox.put` |
| 5 | Send, and stay out of the way of runs | `Sync.start(Parent=fig, IfEnabled=true)`, `Sync.suspend()`, `Sync.flush(Budget=)` |
| 6 | Show the lamp and the Database window | `labclient.Lamp`, `labclient.Panel.open` |
| 7 | Read, only if needed | `labclient.DB.connect(MaxWait=2)`, `SubjectCache.status`, `FileCache.pathOf` |
| 8 | Test without a server | `Prefs.useTemporary`, `DB.useTemporary`, `Secrets.useFake`, `Sync.useManual`, `FakeBackend` |
| 9 | Check, in CI | `python external/CarasLabDB-client/tools/check_integration.py .` |
| 10 | Tell the next agent | Copy the block from `INTEGRATING.md` into the program's `CLAUDE.md` / `AGENTS.md` |

In GitHub Actions, `actions/checkout` needs `submodules: true` (`recursive`
if the program's own submodules have some). The program's README says that a
clone needs `--recurse-submodules`.

## The door

Every program exposes the same names. A program that needs fewer leaves some
out; it never renames or redefines one.

| Name | What it does | Without the client |
|---|---|---|
| `available()` | `[ok, why]`: loads the client and registers the tool, once per MATLAB | `false`, and `why` is one sentence |
| `start(Parent=fig)` | Starts the sender when the database is on here | Nothing |
| `suspend()` | Object to hold while a run goes | An object whose clearing does nothing |
| `flush(Budget=seconds)` | Sends now; does nothing while suspended | Says nothing was sent |
| `lamp(grid, Row=, Column=, Parent=)` | The client's lamp | A grey `Database: not available` button |
| `openWindow(Parent=fig)` | The Database window | Says `why` |
| `record<What>(...)` | One per kind of event; returns whether a record was kept | `false` |
| `isolate()` | For tests: temporary settings, folder and vault, no sender | An object whose clearing does nothing |

Each catches its own errors and never throws. Whether to record is
`labclient.Sync.enabled()`; the program has no switch of its own. What the
door could not do goes to the program's log as one line:
`Lab database: the <what> was not recorded (<reason>).`

## What a record says

- **Event types** and their detail:

  | What happened | `EventType` | `Detail` |
  |---|---|---|
  | A recording was made | `recording` | acquisition system, modality, sample rate, channels, duration |
  | A behavior session was run | `behavior` | task, paradigm, trials completed |
  | Data were analyzed | `analysis` | pipeline name, code version, parameters, status |
  | An animal was weighed or watered | `husbandry` | measure, weight in g, water in ml |

- **Subject**: the id as the person typed or chose it, never reformatted.
- **Step**: `pipeline_name` is `<tool>/<step>`; `code_version` is the commit,
  with `-dirty` when there were uncommitted changes.
- **Ids are minted once** (`labclient.Bundles.newId`) and kept with the data:
  the event id and each output's artifact id.
- **Inputs** name the files the event was made from, by `artifact_id` or
  `sha256`, so a result leads back to its raw data. An input with neither is
  only listed in `unresolved_inputs`.
- **A file written again**: compare its SHA-256 with the recorded version.
  Same bytes, same artifact id. Other bytes, a new file with `Replaces=` the
  earlier id.
- **Everything in a record comes from what is kept with the result**, never
  from the computer that queues it, so it has one digest wherever it is queued.
- **Not recorded**: a test mode, a preview, a simulation, an autosave.

## What a person sees

- The lamp at the right end of the status bar of every main window, in a
  column 190 pixels wide.
- A menu entry `Lab Database...` in the File menu (else Help), Ctrl+Shift+D
  where the program has shortcuts.
- No other windows for the server, password, roots, waiting records or cache.
- One page in the program's documentation called "Lab database", with:
  what is recorded; when it is sent; turning it on; records that need you;
  working without the client; for developers.

## Python and R programs

The packages need the server while they run (no outbox). Install from the
submodule so the program runs the version it pinned:

```sh
pip install ./external/CarasLabDB-client/python
```

```r
remotes::install_local("external/CarasLabDB-client/r/caraslabdb")
```

Record with `record_event` and an id and digest of your own, so a re-run is
harmless.

## Moving to a newer client

```sh
git -C external/CarasLabDB-client fetch origin
git -C external/CarasLabDB-client checkout origin/main
python external/CarasLabDB-client/tools/check_integration.py .
git add external/CarasLabDB-client
```

Run the program's tests, raise the number given to `useLabClient` only if the
program uses something newer, and commit the submodule alone.

## When something is in the way

| What you see | What it means |
|---|---|
| `useLabClient` names two folders | Another program loaded an older client in this MATLAB. Update that program's submodule or use a second MATLAB |
| A record is held | It needs a person. Do not work around it in code |
| The client lacks a field, event type or method | Stop and raise it: a change to the client (perhaps the server) that the lab decides on. Do not use `notes` or `attributes` to get past it |
| The server refuses something | Its message says why. Fix what makes the record |
