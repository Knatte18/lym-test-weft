# Waiting on the parent for a decision on an overtaken entry

`lym creel post --parent --expect-reply` reported `lyt:orch` as not live and queued the message (#204).
The same message then came back to this session as incoming mail expecting a reply.
`lyt:CREEL` then chased this session to answer its own question.
Replying (#209) was the only way to clear the chase, and that reply also came back to this session.

It looks like a `--parent` question to a parent that isn't live is routed back to the sender.
The sender then can't tell its own question from an answer, and the chase asks it to settle a call only the parent may make.
