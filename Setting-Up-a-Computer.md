# Setting up a computer

*Track: using the lab's programs.*

A computer is set up **once**, for every lab program on it. You do this in the
**Database window**, which every program opens from its menu entry
`Lab Database...` (in the File menu, or in Help where there is no File menu;
Ctrl+Shift+D where the program has shortcuts) or by clicking the lamp in its
status bar.

## What you enter

| Setting | What it is |
|---|---|
| Enabled | Turns the database on for this computer. Off by default |
| Server, Port, Database | Where the lab's server is (port 5432 and database `lab` by default) |
| Login | Your **own** database login, never a shared one |
| Person email | Only when your login is not linked to you in the database |
| Lab time zone | The zone used to read times written without one (old files, rig clocks). Default: this computer's |
| Storage roots | Which folder on this computer each of the lab's storage roots is (see below) |

The **password** is stored in MATLAB's own vault, through MATLAB's vault
dialog. The Database window never shows or stores it.

**Test connection** (F5) checks the server, the login and the password, and
fills in which lab person you are, so work recorded while offline still names
you.

## Storage roots

The database stores a file as *(storage root, path below it)*, for example
(`nas-main`, `G-0421/2026-07-02_pen1/raw.dat`). Each computer says where each
root is mounted: `\\nas\data` on one, `/Volumes/data` on another.

- Pick a folder and the root's name. A root that is not in the database yet
  (a workstation's own data disk) can be registered from the window.
- A small marker file, `.caraslabdb-root.json`, sits at the top of each root.
  A folder that holds another root's marker is refused, so a mistyped drive
  letter cannot file data under the wrong root.
- A file written outside every root cannot be recorded as a file; the record
  is held until you sort it out ([Records that need you](Records-That-Need-You)).

## Where things are kept on this computer

| What | Where |
|---|---|
| Settings | MATLAB preference group `CarasLabDBClient` |
| Password | MATLAB vault |
| Outboxes, subject cache, file cache | The client folder (below) |

The client folder:

| Platform | Folder |
|---|---|
| Windows | `%LOCALAPPDATA%\caraslabdb\client` |
| macOS | `~/Library/Application Support/caraslabdb/client` |
| Linux | `$XDG_DATA_HOME/caraslabdb/client`, else `~/.local/share/caraslabdb/client` |

The environment variable `CARASLABDB_CLIENT_DIR` overrides it.

## Keyboard shortcuts in the Database window

On macOS, Cmd in place of Ctrl.

| Key | Action |
|---|---|
| Ctrl+S | Save |
| F5 | Test the connection |
| Ctrl+R | Send now |
| Ctrl+L | Open the Local cache window |
| Esc or Ctrl+W | Close |
| Ctrl+? | List the keys |

## Next

- [Recording, the lamp and the outbox](Recording-and-the-Outbox)
- [The local file cache](Local-File-Cache)
