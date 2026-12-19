# CarasLabDB-client

The client of the Caras Lab database: the piece that sits between a lab
program (acquisition, analysis, husbandry, scripts) and the lab's PostgreSQL
server. It is used from MATLAB, Python and R.

This wiki is a guide. The repository's own documents are the authority; where
the two differ, the repository is right
([`docs/architecture.md`](https://github.com/dstolz/CarasLabDB-client/blob/main/docs/architecture.md),
[`INTEGRATING.md`](https://github.com/dstolz/CarasLabDB-client/blob/main/INTEGRATING.md)).

## Choose your track

### I use the lab's programs

You run programs that record to the lab database, or you write scripts that
read from it. You need to know what the client does on your computer, how to
set it up once, what the status light means, and what the local file cache is.

1. [What the client is](What-the-Client-Is)
2. [Setting up a computer](Setting-Up-a-Computer)
3. [Recording, the lamp and the outbox](Recording-and-the-Outbox)
4. [Records that need you](Records-That-Need-You)
5. [The local file cache](Local-File-Cache)
6. [Scripts in MATLAB, Python and R](Scripts-at-a-Desk)
7. [Glossary](Glossary)

### I connect a program to the database

You are adding the client to a new or existing repository, or maintaining one
that already has it. You need the boundary between repositories, the steps of
integration, how records reach the server and how the cache is built.

1. [Architecture and contracts](Architecture-and-Contracts)
2. [Integrating a program](Integrating-a-Program)
3. [Communicating with the server](Communicating-with-the-Server)
4. [Outbox and sender internals](Outbox-and-Sender-Internals)
5. [File cache internals](File-Cache-Internals)
6. [Testing without a server](Testing-Without-a-Server)
7. [Interface versions](Interface-Versions)

## Related wikis

| Repository | What it is | Wiki |
|---|---|---|
| [CarasLabDB](https://github.com/dstolz/CarasLabDB) | The server: schema, grants, web pages, administration. The data model and the meaning of tags, variables and forms are defined there | [CarasLabDB wiki](https://github.com/dstolz/CarasLabDB/wiki) (not yet created) |
| [CarasLabDB-app](https://github.com/dstolz/CarasLabDB-app) | The MATLAB desktop app for browsing and entering data | [CarasLabDB-app wiki](https://github.com/dstolz/CarasLabDB-app/wiki) (not yet created) |
| CarasLabDB-client (this one) | The client: MATLAB `@CarasLabDB` and `+labclient`, Python and R `caraslabdb` | this wiki |

## Requirements at a glance

- MATLAB R2024b or later with Database Toolbox (for recording from MATLAB).
- Python 3.10 or later with psycopg 3.
- R 4.1 or later with DBI, RPostgres, R6, jsonlite and digest.
- Windows, macOS and Linux are all supported.
