# Add a ComposeApology helper

`cost-sorry` · Task · enhancement · draft

Add `ComposeApology(name string) string` to `services/api/greeting.go`, returning `Sorry, <name>!` and using
"world" for an empty or whitespace-only name, with a table test beside the existing ones.
