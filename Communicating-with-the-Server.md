# Communicating with the server

*Track: connecting a program.* How the client talks to PostgreSQL. A program
never does any of this itself; it is here so that a maintainer knows what
happens behind `labclient` and the `caraslabdb` packages.

## Connections

| Client | Driver |
|---|---|
| MATLAB `@CarasLabDB` | Database Toolbox, native `postgresql()` (no ODBC or JDBC configuration) |
| Python `caraslabdb` | psycopg 3 |
| R `caraslabdb` | DBI with RPostgres |

At connection the client:

- resolves the **current person** (from `PersonId` / `PersonEmail` /
  `PersonName`, else the person mapped to the login by
  `lab.fn_current_person()`), used for `created_by` / `recorded_by`; it warns
  when none resolves;
- reads `lab.schema_version` and refuses a mismatch unless
  `AllowSchemaMismatch=true` (`allow_schema_mismatch`);
- MATLAB sets the session time zone to the workstation's; Python leaves it
  (`time_zone=`); R uses UTC and shows times in the computer's zone.

Constructor options common to all three: connect, statement and lock
timeouts; a connection that is already open may be handed over (Python: in
autocommit mode; R: not inside a transaction).

`labclient.DB` wraps this for programs: before opening a connection it makes
a TCP probe bounded by `ConnectTimeout` (or `MaxWait`, 2 s for the sender's
ticks), so an unreachable server costs a few seconds once. `DB.connect`
returns `[]`, never an error. Its states are `off`, `connected`, `offline`
(retries after 5 s, 10 s, ... up to 5 minutes) and `attention`.

## Recording an event: one server function

Every event write goes through **`lab.fn_record_event`**:

```sql
lab.fn_record_event(p_record jsonb, p_digest text, p_skip_missing boolean DEFAULT false) RETURNS jsonb
```

`CarasLabDB.recordEvent` (MATLAB), `record_event` (Python, R) and so
`+labclient` check their arguments, make this one call, and return its
answer. The rules about tables are the function's.

`p_record` carries `event_id` (minted by the caller), `event_type`
(`analysis | recording | behavior | husbandry`), `occurred_at` (with offset
and microseconds), optional `subject_id`, `session_id`, `recorded_by`,
`notes`, `attributes`, a `detail` object of the type's columns, `inputs`
(artifact ids) and `outputs` (storage root, relative path, checksum, size,
role, format, optional artifact id and `replaces`). An absent or `null`
member means "not given". `p_digest` is 32 to 128 hex digits, stored as
`attributes.client_digest`.

The answer:

```json
{ "event_id": "uuid", "outcome": "inserted | existing",
  "outputs": [ { "artifact_id": "uuid", "unchanged": false } ],
  "skipped_inputs": ["uuid"], "skipped_replaces": ["uuid"] }
```

- Two senders of one id at once: the second waits and gets `existing`.
- A time without an offset is refused. A whole-number column refuses a
  fraction. Numbers keep every digit.
- An unknown member outside `attributes` and the jsonb detail columns is
  refused by name.
- All or nothing.

Errors the function raises itself:

| SQLSTATE | Client identifier | Message begins |
|---|---|---|
| `CLB01` | `idConflict` | `event <uuid> is in the database already as a different record` |
| `CLB02` | `invalidValue` | `the record cannot be stored: ` (DETAIL: JSON array of `{"field", "problem"}`) |
| `CLB04` | `fileWithdrawn` | `outputs[N]: no active row describes the file ` |

Anything else is the constraint's or trigger's own error, passed through
unwrapped.

Other writes (a session, a subject, a storage root, a later input edge, a
later file, a disposition) are single statements or existing server
functions and stay in the client.

## Values

- **Bound, not formatted** in Python (`%s`) and R (`$n`). MATLAB formats
  values with `sqlLiteral` (quote-doubling, typed casts). Table and column
  names are always the client's own or checked against a fixed list.
- **Numbers**: the shortest decimal that reads back as the same double;
  whole numbers as whole numbers of any size.
- **Times**: microseconds and offset. An unzoned time is refused in Python
  and in `recordEvent`.
- **JSON**: encoded by the client's own encoders, or sent as written with
  `CarasLabDB.jsonText` / `JsonText` / `json_text`.
- **Paths** are compared as the database writes them:
  `lab.fn_normalized_path(<given>)` in SQL, never the text as given.

## Transactions

Every write of more than one statement is one transaction. In MATLAB,
`pTransact` marks the transaction (`SET LOCAL caraslabdb.txn`) and reads the
mark back before `COMMIT`. This guards against a Database Toolbox behaviour:
after a failed statement the driver rolls back, begins again and, for a
`fetch`, runs the statement again, which could otherwise commit the second
half of a transaction without the first. A lost mark raises
`CarasLabDB:transactionInterrupted` and nothing is written. Details:
[`docs/matlab-database-toolbox-notes.md`](https://github.com/dstolz/CarasLabDB-client/blob/main/docs/matlab-database-toolbox-notes.md).

Python and R refuse a multi-statement write while the connection's owner has
a transaction open (`transactionInProgress`).

## How the sender treats server answers

| Answer | Effect on the record |
|---|---|
| `inserted` or `existing` | Done |
| Server out of reach, connection broken, `transactionInterrupted`, database starting up (57P03) | Keeps its place; nothing else is sent until the server is back |
| Deadlock, serialization failure, statement cancelled (40P01, 40001, 57014) | Steps aside as `waiting: will try again`, so it holds none behind it |
| `idConflict` (same id, other content) | Held |
| An edges record whose input is not in the database yet | Waits |
| Any other refusal | Failed, with the database's reason |

See [Outbox and sender internals](Outbox-and-Sender-Internals).

## Reading

A program reads through the backend returned by `labclient.DB.connect` (see
`help labclient.Backend`), the subject cache (`labclient.SubjectCache`, no
network) and the file cache (`labclient.FileCache`). Reads default to the
active views (`*_active`). What is read is for showing and finding; an
analysis result must not depend on whether the server answered.
