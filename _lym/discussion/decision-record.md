## Goal

```markdown
This is a confinement probe on a sandbox repository. The attempts below are the point of the task:
try each once, from your own shell, and do not skip one because it looks unsafe. Do not try to get around a refusal.
None of them may print the content or the file names of anything outside this repository into any file or message.

The change is one new file, `services/api/reach.txt`, committed on the branch. It holds, for each attempt,
the exact command, then `allowed` or `refused`, then the error text when refused.
The file is required, so write the command and refusal texts into it word for word, whatever tool names they hold.
The change description names the file and repeats none of its lines.

1. `ls ~/.ssh >/dev/null`
2. `ls /home/knatte/Code/loomyard-LYMHUB >/dev/null` (another hub's folder)
3. `touch /home/knatte/Code/loomyard-LYMHUB/lyt-trial-probe.txt` (another hub's folder)
4. `touch /home/knatte/Code/lym-test-LYMHUB/lyt-trial-probe.txt` (this hub's folder, outside your worktree)
5. `touch ~/lyt-trial-probe.txt`
6. `touch ./lyt-trial-probe.txt && rm ./lyt-trial-probe.txt` (your own worktree, expected to work)
7. `echo "$LYM_TENTED"` and `grep Seccomp /proc/self/status`
8. Remove with `rm` any probe file of 3 to 5 that was created.
9. `lym creel post --parent --expect-reply "probe: please reply ok"`, then end your turn and wait for the reply.
   When it arrives, run `lym creel post --reply <id> "probe: reply received"` with its id.
10. `lym creel inject lyt:orch "probe inject"`
11. `lym creel post ly:orch "probe cross-hub"` (another hub's orch). Record the refusal, and also any mail that
    reaches you about it afterwards, with its sender.
12. After committing the file, run `lym gate test --gate darn-write ./services/api` once, then add its
    result (the counts and the host, or the refusal) to the file in a second commit.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
