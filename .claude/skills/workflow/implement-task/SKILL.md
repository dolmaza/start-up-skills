---
name: implement-task
description: >-
  Implement planned work from its ID and keep the tracker in step with
  progress. Give it a task (a GitHub issue number, or `S-001 T-02`) and it
  builds that task and opens a pull request; give it a spec (an issue number,
  or `S-001`) and it builds every remaining task of that spec, one commit per
  task, in a single pull request. Along the way it sets status labels
  (in progress, in review, blocked), comments on the issues at the moments
  that matter, and ticks the task's "Done when" boxes. Use whenever the user
  wants planned work built: "implement #23", "start task 17", "build S-002",
  "do the next task", "implement the booking spec", "continue #12" — any time
  an issue number or task ID is handed over to be worked on, or a stopped run
  should be resumed.
---

# Implement Task — build the planned work and keep the tracker honest

The planning skills leave a chain behind them: `docs/IDEA.md` → a spec with
acceptance criteria → tasks under it. This skill is the one that writes code.
It takes one ID, builds what that ID stands for, and makes sure anyone
looking at the tracker can tell what state the work is in without asking.

Two things it never does: merge, and close an issue by hand. A pull request
that says `Closes #n` closes the issue when the user merges it.

## 1. Work out what the ID is

| The user gives | It is | The run |
|---|---|---|
| An issue number carrying the `task` label, or `S-001 T-02` | a task | **Single task** — build it, open a pull request |
| An issue number carrying the `spec` label, or `S-001` | a spec | **Whole spec** — build every remaining task, one commit each, one pull request |

Read what it is with:

```bash
gh issue view <n> --json number,title,body,state,labels,assignees,closedByPullRequestsReferences
gh api repos/{owner}/{repo}/issues/<n>/parent --jq '{number, title}'       # a task's spec
gh api repos/{owner}/{repo}/issues/<n>/sub_issues --jq '.[] | {number, title, state}'   # a spec's tasks
```

(`gh` fills in `{owner}` and `{repo}`.) Anything a command takes as
`--body-file` is a temporary file kept outside the repository and removed
afterwards, so it can never end up in a commit. For files, the task is
`docs/specs/S-nnn-<slug>/tasks/T-nn-<slug>.md` and the spec is `SPEC.md`
beside the `tasks/` folder.

An issue with neither label is not planned work: say so, and point to
`feature-spec` and `spec-tasks`. A spec with no tasks needs `spec-tasks`
first. A task that is closed, `Done` or `Cancelled` has nothing to build.

## 2. Read before building

For each task about to be built, read: the task itself; its spec
(`gh issue view <spec-number>`, or `SPEC.md`), at least the acceptance
criteria the task covers and the rules and flows around them; the IDEA.md
decisions the spec is bound by; and the code the task touches. In a
whole-spec run, read the spec and every remaining task up front — the order,
the dependencies, and any task that cannot start are all visible before the
first line of code.
The task says what to build, the spec says how it must behave, and the
plugin skills the task lists say how to build it — load those skills when you
reach the work they cover.

**Check that the task can start**, and if not, tell the user and ask before
going on — they may know something the tracker does not, such as a dependency
finished on a branch that is not merged yet:

- a task under "Depends on" is not finished. Finished means closed, or its
  pull request merged, or — in a whole-spec run — already committed on this
  branch. A dependency that is only `in review` on another, unmerged branch
  is not finished;
- the spec is `Draft` and an open question holds up a criterion this task
  covers;
- the task is already assigned to someone else, or has an open pull request.

One more thing can be seen at this point: **a task that needs something the
spec does not contain** ("apply the notice period the spec gives", when the
spec gives none). That task is blocked before it starts — treat it as step 5
straight away, without labelling it `in progress` first.

## 3. Start

**Branch**, following the `git-workflow` skill (clean tree, fresh default
branch, never work on main):

- single task → `feat/<n>-<task-slug>` (files: `feat/s001-t02-<slug>`);
- whole spec → `feat/<n>-<spec-slug>` (files: `feat/s001-<slug>`).

The slug is the title in kebab-case, shortened to a few words.

If that branch already exists with work on it, this is a resumed run — see
step 7.

**Say the plan, then begin.** Give the plan — to the user in the
conversation, and in the started comment below — and start working; do not
wait for approval. The breakdown was agreed when the tasks were written, and
a second sign-off on every task only slows the loop. The only reasons to stop
and ask first are the start checks in step 2. A behaviour question that turns
up later is not asked in the conversation and waited on: it follows step 5.

**Make sure the status labels exist.** They are `in progress`, `in review`
and `blocked`. Check with `gh label list` and create any that are missing:

```text
gh label create "in progress" --color FBCA04 --description "Being worked on"
gh label create "in review"   --color 1D76DB --description "Pull request open"
gh label create "blocked"     --color D93F0B --description "Cannot continue without an answer"
```

An issue carries at most one of them at a time, so a change of status is a
swap: `gh issue edit <n> --add-label "in review" --remove-label "in progress"`.

**Mark it started** — on GitHub:

```bash
gh issue edit <n> --add-assignee @me --add-label "in progress"
gh issue comment <n> --body-file <file>
```

In a single-task run, also give the task's spec issue the `in progress` label
if it has no status label yet — no comment — so the list of specs shows that
work on it has begun.

The started comment is short — the branch, and what will be done:

```markdown
**Started** on branch `feat/23-booking-form`.

Plan:
- Booking form screen with date, time and dentist pickers
- Client-side validation for the rules in the spec
- Component tests for the form and the error states
```

In files mode, set the task's Status line to `In progress`; there is nowhere
to comment, so the plan is only said in the conversation.

## 4. Build

Build the task with the skills it lists, in the project's own conventions.
What counts as finished is the task's "Done when" list: the acceptance
criteria it cites hold, its tests are written and pass, and anything else it
names.

**Build and tests must pass before every commit.** Run the project's own
commands for the app being changed — whatever it has: a build, tests, a
linter. Where there is no build step, the tests are the gate. A commit that
does not pass makes the whole pull request harder to review and impossible to
bisect.

**When the spec does not say.** Sooner or later a question comes up that the
task and spec do not answer. Which kind it is decides what happens:

- **A technical choice** — how to structure something, which existing helper
  to reuse. Decide it, follow the architecture rules and the skills, and
  mention anything non-obvious in the pull request.
- **A case the spec does not spell out but its rules settle** — the rules say
  slots start on the half hour, so an opening time of 09:15 gives a first
  slot at 09:30. Follow the rules, and list it in the pull request under
  "Interpretations" so the user can check the reading.
- **A behaviour a user would notice that the spec gives no basis for** —
  what happens in a case no rule reaches, what a message says, which of two
  readings is meant when they give different results. Do not guess: a guess here becomes undocumented behaviour that the spec and
  the code silently disagree about. Stop work on this task and mark it
  blocked (step 5).

## 5. Blocked

A task is blocked when it needs an answer from the user to continue, or when
its build or tests fail and you cannot make them pass.

- Put the tree back to the last good commit for this task's unfinished
  changes — nothing half-built is committed. (If the work is worth keeping,
  say so and leave it uncommitted for the user to look at instead.)
- Swap the label to `blocked` and comment with exactly what is needed:

  ```markdown
  **Blocked.** The spec does not say what happens when a patient books a slot
  that another patient took a moment earlier (AC-04 covers a full day, not a
  taken slot).

  To unblock: decide the behaviour and update the spec (`feature-spec`), then
  run `implement-task` on this issue again.
  ```

- In files mode, the Status line stays `In progress` and the question goes to
  the user in the conversation and into the pull request body.

In a single-task run, that ends the run: push what is committed, open a
**draft** pull request if there is anything to show, and report. In a
whole-spec run, carry on with the other tasks (step 6).

## 6. Finish

### Single task

1. Commit at logical checkpoints as `git-workflow` describes, with the task
   number in each message — `feat(booking): booking form (#23)`. The whole
   pull request is this one task, so several commits are fine, and a small
   task is honestly one commit.
2. Push and open the pull request against the default branch, titled like
   the task (`feat(booking): booking form (#23)`). Its body says what was
   built, what was verified (build, tests, which acceptance criteria), any
   interpretations and technical choices worth knowing, and ends with
   `Closes #<n>`.
3. Tick the "Done when" boxes that now hold — edit the issue body, changing
   `- [ ]` to `- [x]` for each (`gh issue edit <n> --body-file <file>`). Leave
   unticked any that do not, and say why in the comment.
4. Swap the label to `in review` and comment:

   ```markdown
   **Pull request opened:** #41

   Built: the booking form with date, time and dentist pickers.
   Verified: build passes; 14 component tests pass; AC-01, AC-03, AC-04 hold.
   ```

5. If this was the last open task of its spec, add a comment on the spec
   issue saying that every task now has its work in and listing the pull
   requests. Leave the spec open and its status as it is: the last pull
   request may still change in review, so marking the spec `Implemented` and
   closing it waits for the user's word.

Files mode: set the Status line to `Done` and tick the boxes in the task
file, in the same pull request as the code.

### Whole spec

Work through the tasks in their recommended order — sub-issue order, or
`T-nn` order — skipping any that are closed, cancelled, or already have an
open pull request of their own. Say which are skipped in the started comment,
which goes on the **spec** issue and lists the branch and the order. Assign
the spec issue too and give it the `in progress` label.

If more than about eight tasks remain, tell the user how large the pull
request will be before starting and offer to split the run into two or three
pull requests along the task order. They choose.

For each task:

1. Label it `in progress` (and assign it).
2. Build it; build and tests pass.
3. **One commit for the task**, with its number in the message:
   `feat(booking): create a booking (#16)` — files: `(S-001 T-02)`. One
   commit per task is what lets the pull request be read task by task. When
   a later task has to change what an earlier one built (a return shape, its
   tests), that change belongs to the later task's commit; say so in the
   pull request.
4. Tick its "Done when" boxes, swap its label to `in review`, and leave one
   short comment naming the commit:
   `**Built** in a1b2c3d on branch feat/14-sms-reminder; part of the spec's pull request.`
5. If it blocks (step 5), skip it and every task that depends on it, and
   continue with the tasks that do not. A task skipped only because of its
   dependency gets no label and no comment — it is not blocked itself, and
   the summary on the spec issue records why it was left.

Then push and open **one** pull request against the default branch, titled
like the spec (`feat(booking): available slots (#20)`):

- **Nothing blocked, every remaining task built** → a ready pull request
  whose body lists each task with its commit and ends with a `Closes #<n>`
  line for every task in it. If that covers every task of the spec, also
  `Closes #<spec>` — and in this same run set the spec's status line to
  `Implemented` and bump its "Last updated" date (edit the issue body; or
  `SPEC.md` in files mode, in the pull request). Label the spec `in review`.
- **Something blocked or skipped** → a **draft** pull request. Its body leads
  with what is blocked and what would unblock it, closes only the tasks that
  were built, and does not close the spec. The spec stays `in progress`.

Finish with a comment on the spec issue: the pull request link and one line
per task — built (with commit), blocked (with the question), or skipped (with
the reason).

## 7. Resuming

Running the skill again on the same ID continues the same work; it does not
start over.

- Check out the existing branch and merge the default branch into it if that
  has moved. Do not cut a new branch.
- Find the open pull request:
  `gh pr list --head <branch> --json number,isDraft,url`.
- Re-read the spec and the tasks — they may have changed since the last run —
  and work out where things stand from the tracker and the branch together:
  - labelled `in review`, with its commit on the branch → built;
  - labelled `blocked` → check its question again; if the spec now answers
    it, swap the label to `in progress` and build it;
  - open, with no status label and no commit → not started (it was skipped
    behind a blocked task, or is new) → build it once its dependencies are
    built.
- Leave a short **Resumed** comment where the started comment went, saying
  what this run will pick up.
- Push to the same branch; the open pull request updates itself. Add the
  newly built tasks' `Closes` lines to its body
  (`gh pr edit <pr> --body-file <file>`), and when nothing is blocked any
  more, flip it with `gh pr ready <pr>` and apply the "nothing blocked"
  ending from step 6.

## 8. Report

Tell the user: what was built, the pull request link and whether it is ready
or a draft, what was verified, and anything blocked with the question that
would unblock it.

End with one **next step** line: review and merge the pull request; or answer
the blocking question (`feature-spec`) and run this skill again; or, after a
single task, the next task of the spec by ID and title. Suggest it; do not
start it.
