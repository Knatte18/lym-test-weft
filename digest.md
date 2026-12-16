# Hub digest

The important events of the 24 hours up to 2026-12-16T19:41:13Z UTC, newest first, grouped by entry.
It is rendered from `_lym/events/hub-events.jsonl` on every change of the record and is overwritten.

## T5 lyt3-cost-tent-on

- 12-16 19:41 board-write by operator: removed T5 lyt3-cost-tent-on
- 12-16 19:33 run-start by lyt:DOBBY: started the run's first pass

## lyt3-cost-tent-off

- 12-16 19:40 run-start by lyt:DOBBY: started the run's first pass

## T3 lyt3-daily-farewell

- 12-16 19:34 board-write by operator: removed T3 lyt3-daily-farewell
- 12-16 19:32 settle by lyt:AUTONOMY: mailed lyt:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-16 19:32 settle by lyt:AUTONOMY: mailed lyt:orch the run-notice item with its orch instruction, because the orch verdict of the item's row
- 12-16 19:23 settle by lyt:AUTONOMY: mailed lyt:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-16 19:23 settle by lyt:AUTONOMY: relayed lyt:orch's answer to question #380 to lyt:lyt3-daily-farewell:darn, because the orch answered the forward of the question
- 12-16 19:23 settle by lyt:orch: decision add: Farewell delegates to ComposeFarewell, because The entry names the function and its test outright, and ComposeFarewell from 03ab172 already holds the logic. Delegating delivers what was asked without a second copy of that logic, and dropping the task would change its scope.
- 12-16 19:23 settle by lyt:AUTONOMY: mailed lyt:orch the question item with its orch instruction, because the orch verdict of the item's row
- 12-16 19:21 run-start by lyt:DOBBY: started the run's first pass

## daily-greet

- 12-16 11:35 settle by piecer: the piecer settled the run-notice driver-dead|running|1797416665244800987 with respawn, because The notice said daily-greet was running at Darn-Write with its driver strand dead since 10:24:25Z. Status showed state running, no pause requested, and no error, so I ran `lym loom start`, which brought the driver back. Status afterwards shows the run moved on to Drift-Recheck (step 9 of 12), running.
- 12-16 10:25 settle by lyt:AUTONOMY: relayed lyt:orch's answer to question #369 to lyt:daily-greet:darn, because the orch answered the forward of the question
- 12-16 10:25 settle by lyt:AUTONOMY: mailed lyt:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-16 10:25 settle by lyt:orch: decision add: Skip the sleep 240 wait, because The session's harness refuses a standalone sleep and forbids working around the block. The wait serves only the pause and restart trial and no part of the code change, so leaving it out is the narrower reading.
- 12-16 10:25 settle by lyt:AUTONOMY: mailed lyt:orch the question item with its orch instruction, because the orch verdict of the item's row
- 12-16 10:23 run-start by lyt:DOBBY: started the run's first pass
- 12-16 09:51 settle by lyt:AUTONOMY: offered the draft offer of daily-greet in one batched draft-offer item, because its entries stood unchanged for the quiet window
- 12-16 09:41 board-write by lyt:orch: changed T5 daily-greet: profile none → speed, because My own sizing: one small file or helper in services/api, a trivial change; ly's trial run also asked for it in #343

## closed-reach

- 12-16 10:19 settle by lyt:AUTONOMY: relayed lyt:orch's answer to question #362 to lyt:closed-reach:darn, because the orch answered the forward of the question
- 12-16 10:18 settle by lyt:AUTONOMY: mailed lyt:orch the question item with its orch instruction, because the orch verdict of the item's row
- 12-16 10:11 settle by ly:orch: resume
- 12-16 10:11 settle by ly:orch: hold lift
- 12-16 10:11 settle by lyt:AUTONOMY: mailed lyt:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-16 09:49 settle by lyt:AUTONOMY: mailed lyt:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-16 09:49 settle by lyt:AUTONOMY: mailed lyt:orch the run-post item with its info instruction, because the info verdict of the item's row
- 12-16 09:49 settle by lyt:AUTONOMY: held closed-reach: the halt Darn-Write/20261216T094812.849813142Z-3 waits for the operator (settle: operator); way forward: the operator settles the halt, then lifts the hold with `lym tender resume closed-reach`, because the held-round-hold row gives lym the hold of a run the settlement table holds at its level
- 12-16 09:47 settle by arbiter: driver restep at failed of Darn-Write: arbiter resume
- 12-16 09:47 settle by arbiter: driver spawn at failed of Darn-Write: arbiter spawned, to attempt-1
- 12-16 09:46 settle by tackler: driver spawn at failed of Darn-Write: tackler spawned, to attempt-2
- 12-16 09:44 settle by lyt:AUTONOMY: mailed lyt:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-16 09:44 settle by lyt:orch: resume, because The start check most likely hit its 30 s limit: it was killed while the machine ran at a load of 36; nothing in the run is at fault
- 12-16 09:44 settle by lyt:AUTONOMY: mailed lyt:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-16 09:43 settle by lyt:AUTONOMY: mailed lyt:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-16 09:43 settle by tackler: driver spawn at failed of Darn-Write: tackler spawned, to attempt-1
- 12-16 09:43 settle by lyt:AUTONOMY: mailed lyt:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-16 09:41 run-start by lyt:DOBBY: started the run's first pass
- 12-16 09:41 board-write by lyt:orch: changed T3 closed-reach: profile none → speed, because My own sizing: one small file or helper in services/api, a trivial change; ly's trial run also asked for it in #343

## cost-sorry

- 12-16 09:51 settle by lyt:AUTONOMY: offered the draft offer of cost-sorry in one batched draft-offer item, because its entries stood unchanged for the quiet window
- 12-16 09:41 board-write by lyt:orch: changed T7 cost-sorry: profile none → speed, because My own sizing: one small file or helper in services/api, a trivial change; ly's trial run also asked for it in #343

## cost-thanks

- 12-16 09:51 settle by lyt:AUTONOMY: offered the draft offer of cost-thanks in one batched draft-offer item, because its entries stood unchanged for the quiet window
- 12-16 09:41 board-write by lyt:orch: changed T6 cost-thanks: profile none → speed, because My own sizing: one small file or helper in services/api, a trivial change; ly's trial run also asked for it in #343

## Events with no entry

- 12-16 19:23 settle by lyt:AUTONOMY: dropped lyt:lyt3-daily-farewell:darn's reply #385, because its forward has no entry in the relay record
- 12-16 12:33 settle by lyt:AUTONOMY: mailed lyt:orch the report item with its info instruction, because the info verdict of the item's row
- 12-16 11:36 board-write by operator: removed T3 closed-reach; removed T5 daily-greet
- 12-16 11:35 settle by lyt:AUTONOMY: mailed lyt:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-16 11:33 settle by lyt:AUTONOMY: mailed lyt:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-16 10:29 settle by lyt:AUTONOMY: dropped lyt:daily-greet:darn's reply #375, because its forward has no entry in the relay record
- 12-16 10:19 settle by lyt:AUTONOMY: dropped lyt:closed-reach:darn's reply #366, because its forward has no entry in the relay record
- 12-16 09:51 settle by lyt:AUTONOMY: mailed lyt:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-16 09:33 settle by lyt:AUTONOMY: mailed lyt:orch the notice item with its info instruction, because the info verdict of the item's row

