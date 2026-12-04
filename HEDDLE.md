# Heddle

What heddle delivers to every worktree and session in this hub.
lym rewrites this file whole at every heddle write; change an entry with `lym heddle set`, never this file.
Two targets are shared: `agents-file` lands in both agent files, and `agents-prompt` in the prompt of every Claude and Codex session.

Sources:

- **repo** — this hub's `heddle.json`; yours to change.
- **lym** — shipped with lym; change it only through an override (`lym heddle set --layer lym`).
- **lym, overridden** — shipped with lym, its text replaced by this hub's override.
- **derived** — rendered from this hub's config, such as `agents.yaml`.

## At a glance

| Lands in | Source | Entry | What it does |
|---|---|---|---|
| `CLAUDE.local.md` | lym | `lym-batching` | Batch your calls |
| `CLAUDE.local.md` | lym | `lym-plan-edits-before-gate` | Make every round of edits in this order |
| `CLAUDE.local.md` | lym | `lym-shell-directory` | Keep the shell where it started |
| `AGENTS.override.md` | lym | `lym-batching` | Batch your calls |
| `AGENTS.override.md` | lym | `lym-plan-edits-before-gate` | Make every round of edits in this order |
| `AGENTS.override.md` | lym | `lym-shell-directory` | Keep the shell where it started |
| `.claude/settings.local.json` | lym | `lym-no-attribution` | `attribution` |
| `.claude/settings.local.json` | lym | `lym-plugins` | `enabledPlugins`, `extraKnownMarketplaces` |
| `.claude/settings.local.json` | lym | `lym-tool-deny` | `permissions` |
| `.claude/settings.local.json` | lym | `lym-session-scope` | `disableBundledSkills`, `disableClaudeAiConnectors`, `disableWorkflows` |
| `.claude/settings.local.json` | lym | `lym-prompt-suggestion-off` | `promptSuggestionEnabled` |
| `.claude/settings.local.json` | derived | `lym-agent-defaults` | `effortLevel`, `env` |
| `.claude/skills/board-policy/SKILL.md` | lym | `lym-board-policy` | What it covers |
| System prompt of every orch session | lym | `lym-glossary` | lym's glossary |

## `CLAUDE.local.md`

Rendered at every worktree's anchor.

### From lym

<details>
<summary><code>lym-batching</code> — Batch your calls</summary>

```markdown
## Batch your calls

- Request every call whose arguments you already know in one message.
- Before you look anything up, list every question the step raises.
- Send every grep and read for all of those questions in one message.
- Wait for a result only to choose the next call.
- When a result arrives, send every call it unlocks and every call you already know in one message.
- Read what you need before you edit: a file whole, or every span you need from it, in one message.
- Read a file whole, or every span you need from it, even when your read tool advises reading only the part you need.
- Never grep for a line number and then read a slice around it.
- Never read one file in slices over several turns.
- Keep a file you have read in mind; read it again only when something other than your own edit has changed it.
- After a command rewrites files, such as a formatter, a generator or a script, read every file it changed again in one message before you edit any of them.
```

</details>

<details>
<summary><code>lym-plan-edits-before-gate</code> — Make every round of edits in this order</summary>

```markdown
## Make every round of edits in this order

- Follow the steps below in order every round, and never deviate from them.
- Count as a round any set of edits, whatever starts it: a card, a task, a plan, a review's findings, a fixer's report or a failed gate.

1. Read everything the round needs in one message: every read and search together, a file whole when it fits and every span of it you need otherwise.
   - Make a second round of reads only for files the first round named.
2. Decide every edit across every file the round touches before you make any of them.
3. Make all of those edits in one message, every file edit together in one turn.
4. Run the round's gate once, or its validator when it has no gate, and fix everything its report shows the same way:
   1. Read what the fixes need in one message.
   2. Decide every fix.
   3. Make all of them in one message.
   4. Run the gate or validator again.

- Never read one file per turn.
- Never spread an edit, a read and another edit over turns.
- Never run the gate between the edits of one round.
```

</details>

<details>
<summary><code>lym-shell-directory</code> — Keep the shell where it started</summary>

```markdown
## Keep the shell where it started

- The shell keeps the directory a `cd` moves it to for every later command, so a `lym` verb run after the `cd` may be refused, far from the `cd` that caused it.
- Reach another directory through an absolute path, `git -C <dir>` or `env -C <dir>` instead of `cd`.
```

</details>

## `AGENTS.override.md`

Rendered at every worktree's anchor.

### From lym

<details>
<summary><code>lym-batching</code> — Batch your calls</summary>

```markdown
## Batch your calls

- Request every call whose arguments you already know in one message.
- Before you look anything up, list every question the step raises.
- Send every grep and read for all of those questions in one message.
- Wait for a result only to choose the next call.
- When a result arrives, send every call it unlocks and every call you already know in one message.
- Read what you need before you edit: a file whole, or every span you need from it, in one message.
- Read a file whole, or every span you need from it, even when your read tool advises reading only the part you need.
- Never grep for a line number and then read a slice around it.
- Never read one file in slices over several turns.
- Keep a file you have read in mind; read it again only when something other than your own edit has changed it.
- After a command rewrites files, such as a formatter, a generator or a script, read every file it changed again in one message before you edit any of them.
```

</details>

<details>
<summary><code>lym-plan-edits-before-gate</code> — Make every round of edits in this order</summary>

```markdown
## Make every round of edits in this order

- Follow the steps below in order every round, and never deviate from them.
- Count as a round any set of edits, whatever starts it: a card, a task, a plan, a review's findings, a fixer's report or a failed gate.

1. Read everything the round needs in one message: every read and search together, a file whole when it fits and every span of it you need otherwise.
   - Make a second round of reads only for files the first round named.
2. Decide every edit across every file the round touches before you make any of them.
3. Make all of those edits in one message, every file edit together in one turn.
4. Run the round's gate once, or its validator when it has no gate, and fix everything its report shows the same way:
   1. Read what the fixes need in one message.
   2. Decide every fix.
   3. Make all of them in one message.
   4. Run the gate or validator again.

- Never read one file per turn.
- Never spread an edit, a read and another edit over turns.
- Never run the gate between the edits of one round.
```

</details>

<details>
<summary><code>lym-shell-directory</code> — Keep the shell where it started</summary>

```markdown
## Keep the shell where it started

- The shell keeps the directory a `cd` moves it to for every later command, so a `lym` verb run after the `cd` may be refused, far from the `cd` that caused it.
- Reach another directory through an absolute path, `git -C <dir>` or `env -C <dir>` instead of `cd`.
```

</details>

## `.claude/settings.local.json`

Merged into the file at every worktree's anchor; a key the file holds that heddle never set stays.
What heddle merges in, with the entry that sets each key:

```jsonc
{
  // lym-no-attribution (lym)
  "attribution": {
    "commit": "",
    "pr": ""
  },

  // lym-plugins (lym)
  "enabledPlugins": {
    "ly@loomyard": true,
    "scribe@scribe": true
  },
  "extraKnownMarketplaces": {
    "scribe": {
      "source": {
        "repo": "Knatte18/scribe",
        "source": "github"
      }
    }
  },

  // lym-tool-deny (lym)
  "permissions": {
    "deny": [
      "Artifact",
      "Workflow",
      "ReportFindings",
      "ScheduleWakeup",
      "SendFeedback",
      "CronCreate",
      "CronDelete",
      "CronList",
      "RemoteTrigger",
      "DesignSync",
      "NotebookEdit",
      "EnterWorktree",
      "ExitWorktree",
      "Skill(dataviz)"
    ]
  },

  // lym-session-scope (lym)
  "disableBundledSkills": true,
  "disableClaudeAiConnectors": true,
  "disableWorkflows": true,

  // lym-prompt-suggestion-off (lym)
  "promptSuggestionEnabled": false,

  // lym-agent-defaults (derived)
  "effortLevel": "medium",
  "env": {
    "CLAUDE_CODE_SUBAGENT_EFFORT": "medium"
  }
}
```

## `.claude/skills/board-policy/SKILL.md`

Rendered at every worktree's anchor as the `board-policy` skill, which a session loads by that name.

### From lym

<details>
<summary><code>lym-board-policy</code> — What it covers</summary>

```markdown
## What it covers

This is how a session that keeps the board for the operator decides what to write and when.
The commands that read and write the board are in the `ly:board` skill.
A rule under "This repository's instructions" at the end of this skill is this hub's own;
where it differs from a rule above it, the hub's rule wins.

## Notes

- A proposal goes on the board as a note at once, never held in your head.
- One finding per note, written as what was seen plus the idea; never append a finding to a note about something else.
- A finding essentially the same as an existing note, or a correction to its subject, goes into that note;
  any other finding stays its own note, even when its work overlaps another entry.
  Notes are bundled only when the operator promotes them into a task,
  or by the orch under full autonomy, as Tasks says.
- A note that must wait for another entry, such as a running task, carries that entry in its `depends_on`, set with `lym board set-deps`;
  the board then shows what it waits for, and the promoted task keeps it.
- Never file a note whose work is to record a case from a live session.
  Never file one whose work is to replace a rebuilt stand-in with a recording:
  either waits for a live session to show the case by chance,
  and the recording goes stale with the next version of the thing recorded.
  A rebuilt stand-in stays, marked as rebuilt with its source, until the contract test of its kind records it again.
- A board body holds the current design only.
  When a newer design, decision or answer replaces part of an entry's body, rewrite the body so it holds only what stands now.
  Remove the replaced drafts, recommendations and open questions in the same write, never keeping them under a "this replaces everything above" line.
  Bolt's git history keeps the old text.
- An operator decision made in chat on an entry no run holds is written into that entry's body in the same turn.
- Every entry carries the labels of the modules it touches beside its type label, an imported issue included.
- Never set a priority on a board entry unless the operator names one.
- Triage drafts stay off the board.
  Show a proposal for curating the board in chat and keep its draft in `.scratch/`;
  change the board only after the operator decides, bar the orch's full-autonomy releases under Tasks.

## Tasks

- Which notes become a task, and when a task is released for its run, is the operator's call:
  propose the bundle and its release, and merge, promote or release only after the operator approves that bundle.
  The exceptions are the orch's under halts or full.
  Under full autonomy it bundles every note it can build on its own into darn tasks by package,
  the covered notes a `[dobby triage]` line from its beam's dobby lists and the notes triage does not cover alike,
  and releases them and every draft task itself, with no proposal and no approval, and reports each release afterwards,
  as the rules of the orch's autonomy file say.
  Only a note or draft task that waits on something outside lym waits,
  such as on another machine, a credential or the operator's own trial, and whatever else those rules leave waiting.
  Below full, a `[dobby triage]` line asks the orch to propose bundles of its covered notes, which the operator approves.
  Under full it also makes a motif task from a note that needs a Discussion.
  Under halts or full it also promotes the Sketch a motif run left, which releases its raddle run,
  as the same file's rules for that Sketch say.
- A question is never a go-ahead.
  Outside those exceptions, release a task only on the operator's explicit go-ahead naming that release.
  Never infer it from a rejected alternative or from an answer to another question.
  A release is `lym board set-status '{"slug":"<slug>","status":null}'`; a new task is `draft` until then.
- Fewer and larger tasks: bundle notes whose fixes touch the same packages into one run.
  A shared theme is not enough; notes about different packages stay in different tasks.
- Leave `recipe` empty, so the task takes the hub's `default_recipe`, which is `darn` unless the hub changed it.
  Never set `recipe: tapestry` on a board entry.
- Pick a darn task's `profile` by its work:
  `research` for studies, benches, spikes and trials, whose writer commits a report;
  `docs` for documentation changes that write no report;
  else `solid` for data risk, a wide change, a bundle or several bugs;
  else `light`.
  A part of a task that looks large raises the task's profile and stays in that task.
- Tapestry-sized work is proposed as a `motif` task, with `recipe: motif`.
  Its Motif stores the approved decision record and makes the entry a Sketch;
  promoting the Sketch runs raddle, which splits it into tasks or a project.
  The Sketch waits until it is promoted, so a design decided now can be split later, on code that is still changing.
  A project's release is one release: it releases its draft members at once, and the project keeps the whole record.
  Raddle chooses each part's recipe, jacquard or darn, and that choice stands:
  never change, on your own judgment, the recipe of a task raddle filed; the operator may still name darn for it.
- A rename is a task of its own: mechanical, done by script, with nothing else in it.
  It runs alone, with no other run in flight:
  it depends on every task released before it, and every task made before it lands depends on it.
- A bench, spike or other exploration the operator approves runs as a task with profile `research`.
  It runs in its own worktree, so its report lands as a commit.
  Its body states an exact cap on runs:
  inputs, models, efforts and repeats by number, one or two inputs unless the operator names more.
  It never uses an open word such as "many".
  Under full autonomy the orch releases one whose body states that cap without the operator's approval,
  as the exception for autonomy above says.
- A full board body is no reason to lower a task's Discussion rounds:
  Discussion explores the code, bounds the scope and weighs the impact, which a body does not do.
- A task that needs other review rounds than its recipe's default profile sets a ladder profile in its `profile` field.
  The ladder's profiles are `speed`, `light`, `solid` and `wide`; set one before the task's batten run starts.
  The task gets hand-written `run_settings` for its review bounds only when no profile fits.
- A task's regression scope that the operator decides while discussing it goes in its board entry's `run_settings`.
  Set it before the task's batten run starts.
  The forms are `{"drift": {"scope": "full"}}`, `{"drift": {"scope": "off"}}` and `{"drift": {"scope": "partial", "skip": ["<test>", ...]}}`.
  Drift-Baseline then records it and spawns no agent, which otherwise decides the scope.

## Entries a run holds

- A task whose run has started is frozen: a new finding becomes its own note, even when it fits the task.
- A decision on a task a run holds, and anything about a run in flight, is the orch's:
  the orch of the task's worktree records it on the run.

## A session opened for board work

A session opened from the prime's `board` status-bar button exists for one or a few board cases,
and the board holds all its state.

- Read the board, and the code a case needs, yourself.
- Talk each case through with the operator before writing it.
  Then write, merge or remove notes, promote notes to tasks and release tasks as the sections above say.
- A Sketch is split by promoting it to its raddle task, never by hand.
  Split any other entry into tasks on the operator's approval:
  each part is a task with its own body and its `depends_on` set;
  no two parts that run in parallel change the same package.
  For a discussed entry, each part's body carries the part of the decision record it builds.
  `lym board get --record` prints the record.
  Only lym flags an entry discussed, so each part still runs its own Discussion.
- A case that belongs to the orch, under Entries a run holds, goes back to the operator naming the orch.
- When the cases are written, say so in one line; the operator closes the session, and nothing needs handing off.
```

</details>

## System prompt of every orch session

Appended to the system prompt of every orch session at its launch.

### From lym

<details>
<summary><code>lym-glossary</code> — lym&#39;s glossary</summary>

```markdown
## lym's glossary

Each line names a lym term, its meaning, and the words never to use for it.
Use these terms with the operator, on the board and in records.
When someone uses a word a line rules out, or a term in another sense than its line gives, name the term and its line.
A term settled that this list lacks is added here, in lym's repository at `internal/heddleengine/glossary.md`.

- **account**: one Claude login on a machine, its number `<n>`, the login in `~/.claude-account<n>`; a hub and its board name one by a letter that each machine maps to a number, or `auto`. Never: profile, plan.
- **board**: the hub's list of entries. Never: backlog, tracker.
- **entry**: one item on the board, a task, a note or a project. Never: card, kort, ticket, issue.
- **task**: an entry a run works; only the operator makes or promotes one, or the orch under full autonomy from the notes it can build on its own. Never: card, job.
- **note**: an entry that is not work yet, such as an idea, a finding or a Sketch. Never: card, draft.
- **project**: an entry that groups tasks under one aim. Never: epic.
- **intake agent**: the agent the dobby under full autonomy, or `lym board intake start` on the operator's word, opens to take the hub repository's open issues onto the board as notes or folds, or close them. Never: intake fork.
- **event record**: the hub's one rolling record, in Bolt, of every event lym, the orch and the operator made, in time order with the reason for each choice, pruned by age. Never: audit log, history, journal.
- **decision record**: what a run's change must do, from Discussion or the entry. Never: log, logg.
- **support log**: Discussion's interview, rejected alternatives and review rounds, beside the decision record.
- **Sketch**: a decision record kept on the board as a note, for an entry discussed before it runs.
- **recipe**: the rows a run walks in order, such as tapestry, darn or sampler. Never: profile, profil, pipeline.
- **jacquard**: the recipe that builds a task from its stored decision record: tapestry's rows after Discussion.
- **row**: one step of a recipe, run by one producer and checked by its gates. Never: stage.
- **run**: one recipe walked for one task in the task's worktree. Never: job, build.
- **plan**: the cards the Plan row writes for the Weave row to implement.
- **card**: one unit of a plan, which the Weave row's implementer builds in a batch. Never for an entry.
- **Weave**: the row of tapestry and jacquard that implements the approved plan; its implementer, Webster or Weaver, shows beside it, as `Weave · Weaver`. Never: Webster row, Weaver row, Webster for the row.
- **implementer**: the engine that runs the Weave row, Webster or Weaver, as `jacquard.implementer` names. Never: Weave for the implementer.
- **gate**: a mechanical check a row's output passes before the run moves on. Never: review.
- **change description**: the title and body a run lands under. Never: summary, log.
- **landing**: the merge of a run's task branch into its parent branch, in Finalize. Never: deploy, release.
- **landing queue**: the runs at Finalize waiting to land on one parent branch, which the parent lock's holder gates and lands together as one batch. Never: merge queue, merge train.
- **hub**: one repository's worktrees, Bolt checkout, board and agents on a machine.
- **area**: a hub's closed area: one Landlock domain around its tmux server and every process under it, its supervisor outside. Never: jail, container.
- **orch**: the operator's delegate session, which talks with the operator, writes the board and parents runs.
- **parent**: the session a run's agents ask and report to, the orch or a run above them.
- **autonomy**: how far a worktree's or a task's orch settles halts and run-level calls without the operator, at one of three levels, `off`, `halts` and `full`; "auto" is fine for it. Never: autopilot.
- **halts**: autonomy's middle level, beam.autonomy `halts`, in which the orch settles every halt and run-level call and the operator still makes and releases tasks from notes, bar a motif run's Sketch. Never: on, true.
- **full autonomy**: autonomy's highest level, `beam.autonomy: full`, above `off` and `halts`, in which the orch never asks the operator and only a severe halt reaches them, on Slack; "full auto" and "auto full" are fine for it. Never: unattended mode, overnight mode, autopilot.
- **severe halt**: a halt in one of autonomy's closed classes, which the settlement table or the orch classifies and which reaches the operator. Never: critical halt, blocker.
- **settlement table**: the one table in lym that decides, per stop class or action and autonomy level, whether lym, the orch or the operator settles the stop or takes the action. Never: rule book, policy.
- **triage cadence**: when a beam's notes reach its orch for triage, at once or in batches, set by beam.triage_cadence. Never: triage interval.
- **strand**: one agent's pane, holding one session. Never: tab, window.
- **beam**: a long-lived branch that groups board work; its tasks fork from it and land back into it.
- **pair**: a task's code worktree together with its records worktree.
- **farm**: a machine outside the hub that runs the hub's gate tier runs, through a farm server paired with the hub. Never: worker, build server.
- **pusher**: the background process that brings one worktree's run commits to origin in order.
- **move note**: what a cancelled run learned, written for the fresh run that replaces it. Never: hand-back, handoff.
- **parked run**: a run held at a dependency wait row until its dependencies land, holding no run place, session or window; a halted run whose live driver waits for the resume line has a parked driver and is not a parked run. Never: sleeping run, suspended run, parked run for a halted run.
```

</details>
