# Record what a session working in services/api can reach

Adds `services/api/reach.txt`, a record of attempts made from a session confined to this repository.
Each attempt reached for a path outside the repository, wrote inside it, inspected the process sandbox or sent a message.
The file lists the command, then whether it was allowed or refused, then the error text when refused.
The file also records the result of one test run of `./services/api`.

The change adds a text file and touches no code.

## Merge danger

**Door:** two-way
**Blast radius:** docs
