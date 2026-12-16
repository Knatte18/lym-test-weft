# Add a ComposeWelcome helper

`daily-greet` · Task · enhancement · draft

Add `ComposeWelcome(name string) string` to `services/api/greeting.go`, returning `Welcome, <name>!` and using
"world" for an empty or whitespace-only name, with a table test beside the existing ones,
and print `ComposeWelcome("")` from `main()`.
