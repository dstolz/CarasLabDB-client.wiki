# Testing without a server

*Track: connecting a program.* Tests never use the lab's real server and
never a person's settings.

## In a program's tests (MATLAB)

```matlab
prefs  = labclient.Prefs.useTemporary();   % nothing of this computer's settings is touched
folder = labclient.DB.useTemporary();
vault  = labclient.Secrets.useFake();
manual = labclient.Sync.useManual();
fake   = labclient.FakeBackend();          % refuses what the real database refuses
stand  = labclient.DB.useBackend(@() fake);
```

Clear them in reverse order when the test ends. The fake needs settings that
say the database is on (`labclient.Settings.save` with `Enabled=true`, a
server, a login and a storage root) and the rows a record names.
`tests/matlab/GuideTests.m` in the client is a complete small example.

The program's test runner holds the door's `isolate()` for the whole run, so
no test can read a person's settings, put a record in their outbox or start
their sender.

Cover at least:

- a record goes to the outbox and is sent once;
- the server out of reach costs nothing and loses nothing;
- **the program's own results are the same with and without the client**;
- a missing submodule turns recording off with a sentence;
- **an analysis sent after its recording has an input edge to it**
  (`fake.Inputs`).

And run `tools/check_integration.py` in CI.

## The client's own tests

| Suite | Needs | Command |
|---|---|---|
| MATLAB (macOS, Linux) | MATLAB; a database only for the database tests | `addpath("tests"); run_matlab_tests` |
| MATLAB (Windows) | as above | `tests\Run-MatlabTests.ps1 [-Admin <login>] [Class[/pattern] ...]` |
| Python | a scratch database with the server's `schema.sql` and `grants.sql` | `CARASLABDB_TEST_DB=<db> python -m pytest python/tests` |
| R | as Python | `R CMD INSTALL r/caraslabdb` then `CARASLABDB_TEST_DB=<db> Rscript tests/run_r_client_tests.R` |
| Same methods in three clients | Python | `python tests/check_clients.py` |
| Integration checker | Python | `python tools/check_integration.py --self-test` |

The database tests take `schema.sql` and `grants.sql` from a checkout of the
server named by `CARASLABDB_SERVER_DIR` (default: `CarasLabDB` beside the
client). That is a test input only; nothing that ships reads it. MATLAB
database tests run when `CARASLABDB_MTEST_ADMIN` (and the other
`CARASLABDB_MTEST_*` variables) are set. On a computer that sets `PG*`
variables, set every one of them yourself.

`tests/matlab/BackendContractTests.m` runs each test twice, against
`FakeBackend` and against a scratch PostgreSQL database. When the two
disagree, the database is right: the fake (or the client) is changed, never
the assertion.

CI runs everything on Linux, and the MATLAB tests that need no database on
macOS too. What still needs a person on Windows and macOS is listed in
[`docs/matlab-first-run-checklist.md`](https://github.com/dstolz/CarasLabDB-client/blob/main/docs/matlab-first-run-checklist.md).
