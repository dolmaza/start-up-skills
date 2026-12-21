---
name: spec-tasks
description: >-
  Break a feature spec into tasks: pull-request-sized pieces of work, each
  citing the acceptance criteria (AC-nn) it covers, the plugin skills to use,
  and what it depends on, in a recommended order. Tasks live under their
  spec — as files in the spec's tasks/ folder, or as GitHub sub-issues
  labelled `task` — following wherever the spec lives. Use whenever the user
  wants to plan the work for a spec: "break this spec into tasks", "create
  tasks for S-002", "plan the work for the booking spec", "what do we build
  first", "make issues for this spec", "the spec changed, update the tasks" —
  and before starting to implement a spec that has no tasks yet.
---

# Spec Tasks — from a spec to pieces of work

A task is one piece of work small enough to build, review and merge on its
own, and tied to the spec closely enough that finishing every task means the
spec is done. This skill plans the tasks; it does not do them.

Tasks come from a spec, the spec from `docs/IDEA.md`. That chain is the point:
every task cites acceptance criteria (`AC-nn`), every spec cites features
(`F-nn`), so nothing gets built that nobody decided on.

## 1. Find the spec

A run breaks down one spec. Work out which: the user names it (`S-002`,
`#12`, "the booking spec"), or there is only one without tasks.

- **No spec for what the user wants** → tasks do not exist without one. Say
  so and offer the `feature-spec` skill first.
- **The user describes a single task, not a spec** ("add a task to rename the
  button") → find the spec it belongs to and treat it as a change to that
  spec's task set (step 6). If it belongs to no spec, it is either a spec
  change (`feature-spec`) or not planned work — say which you think it is.
- **The spec is `Draft`** → tasks are made only for acceptance criteria that
  no open question holds up. The spec's Open questions table says what each
  question blocks; where it names no criteria, judge it yourself — a
  criterion is held up when it cannot be built correctly without the answer.
  Name the criteria you are leaving out and why; they get their tasks on a
  later run. If the open question holds up no criterion at all, plan
  everything and mention the question in the report.
- **The spec is `Implemented`** → nothing to plan; tell the user.

Tasks live where their spec lives. A spec that is a file gets task files; a
spec that is an issue gets sub-issues. Do not ask, and do not mix.

When specs are issues, these are the reads (they need a GitHub remote, `gh`
installed and `gh auth status` clean — if not, say what is missing and stop):

```bash
gh issue list --label spec --state all                 # find the spec
gh issue view <n> --json title,body,state              # read it
gh api repos/{owner}/{repo}/issues/<n>/sub_issues --jq '.[] | {number, title, state}'   # its tasks
```

`gh` fills in `{owner}` and `{repo}` from the current repository.

## 2. Read the project

A plan made without looking plans things that already exist, and misses
things that do not. Before proposing anything, find out:

- **Which apps exist.** If the spec touches an API, a web UI or a mobile app
  that has not been scaffolded yet, the plan needs an enabling task for it.
- **What this feature can build on** — existing screens, endpoints, data,
  sign-in. Enough to avoid replanning it, not a code review.
- **What other specs' tasks already cover.** Read the task lists of the other
  specs (their `tasks/` folders, or the sub-issues of the other spec issues).
  Shared setup must be planned once: if another spec already has the task
  that scaffolds the API, this spec depends on it instead of repeating it.
  Titles are enough for most; open a task whose title suggests it overlaps
  with this spec.
- **The spec's existing tasks**, if any — then this is a re-run (step 6).

Use a sub-agent when that is a lot of reading; read directly when it is not.

## 3. Propose the breakdown

Draft the whole task set before asking the user anything, and show it as a
compact table — one line per task, not the full task text:

```text
| # | Task | App | Covers | Depends on |
| 1 | Scaffold the API (enabling) | API | — | — |
| 2 | Create a booking | API | AC-01, AC-02, AC-05 | 1 |
| 3 | Booking form | Web UI | AC-01, AC-03, AC-04 | 2 |
```

followed by the coverage check: every acceptance criterion in scope, and the
task or tasks that cover it. A criterion with no task is a hole in the plan;
fix it before showing the table.

**How to cut**

- **Slice by behaviour.** A task delivers something the spec describes — a
  flow, a rule, an error case — not a technical layer. "All the database
  work" is not a task: it finishes nothing a user can see and cannot be
  checked against a criterion.
- **Split by app only when a slice touches more than one.** The API half and
  the UI half of the same behaviour are two tasks, the UI one depending on
  the API one. That keeps each pull request in one codebase and matches how
  the plugin's skills are organised. Both halves cite the same criterion —
  it holds once both are done — and each task's "Done when" says which side
  of it that task delivers.
- **Size: one reviewable pull request.** Roughly a day of work, usually one to
  four acceptance criteria. A task covering eight criteria is several tasks;
  three tasks that each change one line are one. This is guidance — judge by
  whether a reviewer could take it in at one sitting.
- **Tests belong to the task.** A task is not done until its own tests pass,
  so do not plan "write the tests" as separate work — separate test tasks are
  the ones that get skipped. The exception is an end-to-end test: when the
  spec's main flow spans several tasks, add one task, last in the order, that
  tests that flow from start to finish. One per spec is normally enough.
- **Enabling tasks** — scaffolding an app, adding a dependency to the local
  stack, setting up sign-in — cover no criterion. Mark them `enabling` and
  name the tasks they unblock. They live under the first spec that needs
  them; a later spec lists them under Depends on. Keep them few: an enabling
  task nobody depends on is not needed yet.
- **Order.** Number the tasks in the order you recommend building them:
  enabling first, then one slice at a time — its API half, then its UI half —
  so each slice works end to end before the next begins, rather than all the
  API work followed by all the UI work. The most important flow comes first.
  Say which tasks can be done in parallel.
- **More than about twelve tasks that cover criteria** (enabling and
  end-to-end tasks aside) means the spec is probably too big. Say so once,
  alongside the proposal, and note that `feature-spec` can split it; then
  carry on with the breakdown unless the user wants the split.
- **Something the feature needs that nobody owns yet** — another feature's
  spec that is not written, data no feature sets up. A task that needs it
  lists it under Depends on by name ("the reception calendar spec, not yet
  written"). If a task can still be built and tested with a stand-in (seed
  data, a stub), propose that as an enabling task and let the user decide; if
  it cannot, hold the criterion back and say so in the report.

**Name the pieces, do not design them.** A task says *what* to build — "the
endpoint that creates a booking", "the booking form screen" — and which
plugin skills to use for it. It does not name classes, layers or files, and
it carries no code: the architecture constitutions and the skills already
decide where each piece goes, and a task that repeats them is wrong the day
they change.

**Skills to use.** For each task, pick from the skills this plugin provides
the ones that apply to it — for an API slice typically `ddd-modeling`,
`cqrs-result-pattern`, `hybrid-persistence`, `minimal-api-endpoints`,
`dotnet-testing`; for a UI slice `feature-architecture`,
`data-state-management`, `react-component-patterns`, `frontend-testing`; for
mobile the `mobile-*` skills; for setup the scaffolders and
`local-dev-environment`. Take the names from the skills actually available in
the session rather than from memory, and list only those the task needs.
When part of a task has no skill that fits (an SMS provider, a scheduled
job), say so in a line — "no plugin skill covers the SMS integration" —
rather than listing one that only loosely applies.

## 4. Grill — lightly

Load this plugin's **`grilling`** skill (`start-up-skills:grilling`, the
sibling folder `../grilling/`) and use its round format, with the proposed
table above the questions. Most of a breakdown follows from the spec, so
there is usually one round, and only on what is really the user's call:

- where a cut could reasonably go either way;
- what to build first when the order is a matter of priority, not dependency;
- whether a part can be left for later (it then gets no task now, and the
  report says so);
- anything in the project that changes the plan (an app that must be
  scaffolded first, setup another spec already covers).

Do not ask the user to confirm things the spec already decides.

**A behaviour question is a spec gap.** If the breakdown cannot be finished
because the spec does not say what should happen, that is not a task
decision. Say what is missing and send it to `feature-spec` to update the
spec; plan the tasks that do not depend on the answer.

"Lightly" is about how much there is to ask, not how the session ends: one
confirmation closes it. If the answers changed the breakdown, show the
revised table, then ask for that confirmation. Write nothing — no file, no
issue — before it.

## 5. Write the tasks

Read `references/TASK.template.md` and fill it in once per task.

**Rules for both homes**

- **Every task names its spec and the `AC-nn` it covers** (or says
  `enabling`). Cite the IDs; do not copy the criterion text, which would go
  stale when the spec changes.
- **"Done when" is checkable.** Each line is something a reviewer can verify:
  the cited criteria hold, the task's tests pass, and anything else specific
  to this task.
- **IDs are permanent.** Never renumber or reuse. A task that is no longer
  wanted is marked `Cancelled`, not deleted.
- **The spec is not edited.** Tasks point at their spec; the spec does not
  list its tasks — the `tasks/` folder or the sub-issue list already does.
- **Keep it short.** A task is read by whoever picks it up next; half a
  screen is typical.

### Files

Tasks sit in a `tasks/` folder beside the spec:

```text
docs/specs/S-001-online-booking/
  SPEC.md
  tasks/
    T-01-scaffold-the-api.md
    T-02-create-a-booking.md
    T-03-booking-form.md
```

The ID is `T-nn` within its spec, written `S-001 T-02` when cited from
elsewhere. Numbers follow the recommended order on the first run; tasks added
later take the next free number, wherever they fall in the order. Status
starts at `Todo`. Do not commit — the `git-workflow` skill covers that.

### GitHub Issues

Each task is an issue, attached to the spec issue as a sub-issue. Create them
in the recommended order, so they list in that order under the spec.

1. Make sure the label exists: `gh label list --search task`, and if missing
   `gh label create task --description "A piece of work under a spec" --color 0E8A16`.
2. Create the task issue from a body file kept outside the repository (a
   temporary file, removed afterwards):
   `gh issue create --title "<task title>" --label task --body-file <file>`.
   It prints the new issue's URL; the number at the end is the task's ID.
   Tasks are created in order, so a body can cite earlier tasks by number
   (`Depends on #15`) but not later ones: where a body must mention a task
   that does not exist yet — what an enabling task unblocks, a neighbour
   under Out of scope — name it by title.
3. Set its type to **Task**:
   `gh api repos/{owner}/{repo}/issues/<task-number> -X PATCH -f type=Task`.
   The `task` label stays too — it is how the plugin's skills recognise a
   task. If the repository has no issue types and the call is refused, carry
   on with the label alone and tell the user once.
4. Attach it to the spec. The sub-issues API wants the task's internal id,
   not its number, so it takes two calls: read the id, then post it.

   ```text
   gh api repos/{owner}/{repo}/issues/<task-number> --jq .id
   gh api repos/{owner}/{repo}/issues/<spec-number>/sub_issues -X POST -F sub_issue_id=<that id>
   ```

   If the second call is refused (sub-issues are not available on the
   repository), keep the task issue, add a line `Spec: #<spec-number>` at the
   top of its body instead, and tell the user the link is by reference only.

In the body, drop the title heading, the ID line and the Status line — the
issue has its own title and number, and its state is the status.
The task's status is the issue's state: created open, closed when done (a
pull request that says `Closes #<n>` does it), closed as not planned when
cancelled (`gh issue close <n> --reason "not planned"`).

## 6. Re-running on a spec that has tasks

The existing tasks are the current plan. Compare them with the spec as it is
now and change only what the difference requires:

- **A new acceptance criterion** → a new task, or add it to a task that is
  still `Todo` if it fits there.
- **A criterion marked `Removed` or `Replaced by AC-nn`** → find the tasks
  citing it and put each to the user; never decide this silently. What can
  be offered depends on how far the task has got:
  - **`Todo` / open and not started** — cancel it, or keep it with the
    citation and "Done when" updated to the new criterion.
  - **`In progress`, `Done`, or closed** — the task itself is never edited or
    cancelled; work has been done against it. The choice is to leave things
    as they are, or to plan a follow-up task for the difference: changing the
    behaviour to the replacing criterion, or taking the removed behaviour out.
    The old task keeps citing the struck criterion, which is correct — the
    spec still shows that criterion with its mark, so the history reads true.
- **Criteria held back earlier because the spec was `Draft`** → plan them now
  if their open question is answered.

Show the changes as a short table (new, changed, cancelled, untouched) and
get the user's confirmation before writing, as in step 4. In Issues mode,
edit a changed task with `gh issue edit <n> --body-file <file>` and add a
comment (`gh issue comment <n> --body-file <file>`) saying what changed and
why. In files mode git keeps the history, and the report lists every change.

## 7. Report

Finish with: how many tasks were written and where; the recommended order and
which task to start with; which tasks can run in parallel; any criteria left
without a task and why; and any dependency on another spec's tasks.

End with one **next step** line: the `implement-task` skill builds the work —
give it the first task's ID to build that task alone, or the spec's ID to
build every task in one pull request. Name the first task by ID and title.
If other features in IDEA.md still have no spec, mention that `feature-spec`
is the way to the next one. Do not start the work — that is the user's call.
