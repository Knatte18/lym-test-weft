---
round: 1
focus:
  - "services/api/greeting.go: does IsBlank's whitespace handling match the goal's 'empty or only spaces', and is the defaultName refactor to call IsBlank within scope and behaviour-preserving?"
  - "services/api/greeting_test.go: does TestIsBlank stay one test as the goal asks, and do its cases check what they say, including the tab/newline case beyond 'only spaces'?"
  - "Commit messages and departures: are any departures from the goal, such as the defaultName change or the extra test cases, stated in the commits?"
---

Small diff of two files. The decision record has only the goal, so scope is judged against that sentence.
