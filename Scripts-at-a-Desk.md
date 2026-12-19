# Scripts in MATLAB, Python and R

*Track: using the lab's programs.*

For a script run by a person while the server is up. These have no outbox:
if the server is unreachable, the call fails. A program that records during
acquisition or analysis uses `+labclient` instead
([Integrating a program](Integrating-a-Program)).

## One interface, three languages

The MATLAB class `CarasLabDB`, the Python package `caraslabdb` and the R
package `caraslabdb` have the same methods. Python and R use the MATLAB names
in `snake_case`:

| MATLAB | Python | R |
|---|---|---|
| `db = CarasLabDB(Username="jdoe", Password=pw, Server="nas-main.lab", DatabaseName="lab")` | `db = CarasLabDB(user="jdoe", password=pw, host="nas-main.lab", dbname="lab")` | `db <- CarasLabDB$new(user = "jdoe", password = pw, host = "nas-main.lab", dbname = "lab")` |
| `db.getArtifacts(SubjectId="G-0421", Tags="stage:raw")` | `db.get_artifacts(subject_id="G-0421", tags="stage:raw")` | `db$get_artifacts(subject_id = "G-0421", tags = "stage:raw")` |
| `db.retractEvent(eid, "entered twice")` | `db.retract_event(eid, "entered twice")` | `db$retract_event(eid, "entered twice")` |

The MATLAB help of a method (`help CarasLabDB/supersedeEvent`) describes the
Python and R method too.

## Installing

Python:

```sh
pip install "caraslabdb @ git+https://github.com/dstolz/CarasLabDB-client.git#subdirectory=python"
```

R:

```r
remotes::install_github("dstolz/CarasLabDB-client", subdir = "r/caraslabdb")
```

MATLAB: add `matlab/` of the client to the path (a program's copy is loaded
with `useLabClient`; see [Integrating a program](Integrating-a-Program)).

## Logging in

Each lab member uses their own login. In Python and R, any connection setting
left out comes from the standard PostgreSQL environment variables (`PGHOST`,
`PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`) and the password file
(`~/.pgpass`; on Windows `%APPDATA%\postgresql\pgpass.conf`), so a script need
not contain a password.

## Things to know

- **Reads show current data by default.** `get_*` methods read the active
  rows (neither superseded nor retracted); `active_only=False` gives the full
  history.
- **Corrections never edit in place.** `supersede_event` writes a new row that
  supersedes the old one; `retract_event` withdraws one with a reason.
- **Times carry their zone.** Python refuses a `datetime` without a time zone;
  use `datetime.now().astimezone()`.
- **Numbers keep their digits.** `71.9` is stored as `71.9`.
- **Recording an event safely twice:** `record_event` with an id and a digest
  of your own; running the script again writes nothing new.

Full reference: [`docs/python-r-clients.md`](https://github.com/dstolz/CarasLabDB-client/blob/main/docs/python-r-clients.md).
Walkthroughs: [`examples/`](https://github.com/dstolz/CarasLabDB-client/tree/main/examples).
The data model (what an event, artifact, tag or variable is) is documented in
the server repository, [CarasLabDB](https://github.com/dstolz/CarasLabDB)
(`design_docs/`), and will be in the [CarasLabDB wiki](https://github.com/dstolz/CarasLabDB/wiki).
