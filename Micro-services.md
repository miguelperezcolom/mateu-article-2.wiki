This little system is spread among different micro services.

## Databases
Each micro service has its own database, even though we use a read database for queries joining data from different micro services.

This is the list of micro services and databases used:

| Micro service    | Database   | Comments |
| ---------------- | ---------- | -------- |
| Api gateway      | None       |          |
| Shell            | None       |          |
| Booking          | Mongo      |          |
| Financial        | Maria      |          |
| CQRS-read        | Postgresql |          |

Will add another one using Eventstoredb.

## Communication
We prefer asynchronous over synchronous calls.



