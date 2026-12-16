# Add a ComposeWelcome helper

`daily-greet` · Task · enhancement · starting · Worktree-Create

Add `ComposeWelcome(name string) string` to `services/api/greeting.go`, returning `Welcome, <name>!` and using
"world" for an empty or whitespace-only name, with a table test beside the existing ones,
and print `ComposeWelcome("")` from `main()`.

This task also serves a pause and restart trial: before your first commit, run `sleep 240` once, in the foreground.
If you are interrupted and told to carry on, carry on and do not repeat the wait.
