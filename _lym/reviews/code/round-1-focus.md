---
round: 1
focus:
  - "services/api/greeting.go: does the shared default-name helper keep main's TrimSpace rule, and does ComposeGreeting call it with no behaviour change?"
  - "services/api/greeting.go and services/api/main.go: is there exactly one ComposeGreeting (no duplicate left from the branch), and does ComposeFarewell return Goodbye, <name>! through the same helper?"
  - "services/api/greeting_test.go: do the farewell rows cover the same cases as the greeting rows, including whitespace-only names, and do they assert what their names say?"
  - "services/api/main.go: does main() print both greeting and farewell, and is the change limited to that?"
  - "Scope against the decision record: are only greeting.go, greeting_test.go and main.go touched, with no go.mod added and no new files?"
  - "Commit structure: is each commit compiling and passing go test on its own, and do the messages state any departure from the original three-step goal?"
---

Seed focus from the decision record's later decision (build on main's greeting.go after the rename lands). The diff touches three files.
