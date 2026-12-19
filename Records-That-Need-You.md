# Records that need you

*Track: using the lab's programs.*

A record the database would refuse, or that the client cannot send without a
decision, is **held**, never dropped. The lamp shows `· N need you`; the
Database window lists each one with its reason. There is no dialog when a
record is kept, held or refused.

## Common reasons

| Reason | What to do |
|---|---|
| The subject is not in the database | Create the subject in the database, or use **Assign subjects...** to point the record at the right one. The data folder is never renamed |
| A file is outside every storage root | Map the root on this computer ([Setting up a computer](Setting-Up-a-Computer)), or move the file under a root |
| Recorded under another login | Choose **Send as me** if you are sending it on that person's behalf. The database still stamps the real login |
| A file changed after it was recorded | Look at the file; the bytes recorded are no longer the bytes on disk |
| The record is a copy of an event that was retracted, or belongs to another subject | Decide which is right; the client does not guess |
| The database refused it (failed) | Read the reason; it comes from the database |

## Actions in the Database window

| Action | Effect |
|---|---|
| Send now | Sends what waits, now (Ctrl+R) |
| Retry | Puts a failed record back to be sent |
| Hold / Release | Stops or resumes a record |
| Send as me | Releases a record captured under another login |
| Discard | Asks first; the record is kept, marked discarded, with who and why |
| Details | Shows the record as written |
| Assign subjects... | Re-targets records waiting for a subject |

## What not to do

- Do not edit or delete files in the outbox folder by hand.
- Do not put data into notes or attributes to get a record past a refusal.
- If a field, event type or option you need does not exist, raise it with
  the lab: it is a change to the client, and perhaps to the server.
