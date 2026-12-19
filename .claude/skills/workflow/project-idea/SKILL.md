---
name: project-idea
description: >-
  Shape a project idea into docs/IDEA.md — the backbone document that every
  later spec and task must align with. Reads what the project already says
  about itself, runs a grilling session to settle the open decisions, then
  writes a short, structured IDEA.md with numbered features and a decision
  log. Use whenever the user wants to define, shape, or pin down what they are
  building: "shape my idea", "I have an idea for an app", "what are we
  building", "define the project", "create IDEA.md", "update the idea doc" —
  when starting a new project, when documenting the idea behind an existing
  one, when the idea has changed, and before scaffolding or planning work in a
  project that has no docs/IDEA.md yet.
---

# Project Idea — grill the idea, then write docs/IDEA.md

`docs/IDEA.md` is the backbone of the project: what is being built, for whom,
why, and every decision the user made along the way. Specs and tasks written
later cite it, so it has to be short enough to read in one sitting, and every
statement in it has to be something the user actually decided — never
something Claude assumed.

The work is three steps: find out what is already known, grill the user on
the rest, write the file.

## 1. Find the starting point

Look at the project before asking anything. Which of these three cases it is
decides what the first round of questions looks like.

**`docs/IDEA.md` already exists → update.** It is the current truth. Read it,
then go to step 2 and grill on three things only: what the user wants to
change, what else in the document that change touches (a dropped feature may
leave a risk, a non-goal or a line in System shape out of date), and the open
questions already listed. Everything else it settles counts as visited — do
not re-ask it. When the update arrives from a `feature-spec` session as one
specific change, keep to that change and what it touches: leave the other
open questions alone, so the user gets back to their spec quickly.

**Existing project, no IDEA.md → recover the idea from the docs.** A project
counts as existing when any of these is true:

- `docs/` holds something other than the plugin's architecture constitutions
  (`docs/backend/ARCHITECTURE.md`, `docs/frontend/ARCHITECTURE.md`,
  `docs/mobile/ARCHITECTURE.md`). Those are generic rules copied in from the
  plugin; they say nothing about this project's idea.
- The README has real content about the project.
- There is an app folder or a manifest (`backend/`, `frontend/`, `mobile/`,
  `*.sln`, `package.json`, `docker-compose.yml`, ...).

Read `docs/`, the README, the manifests and the folder layout — through a
sub-agent when there is more than a handful of files, so the reading stays out
of the conversation; directly when the project is small. Come away knowing: what the project is, who it is for, which features
are described, which apps exist, which decisions are written down, and where
the documents contradict each other or the code layout. Read code only far
enough to confirm which apps exist — the idea lives in the docs, and
reverse-engineering features from source produces guesses.

Whatever the user typed when invoking the skill is input too; where it
disagrees with the docs, that disagreement is a question for round 1.

**Empty project → start from the user's input.** If the user gave a
description, use it. If they gave none, ask for one before anything else —
"describe the idea in a few sentences" — because the questions are only as
good as the pitch they hang on.

## 2. Grill

Load this plugin's **`grilling`** skill (`start-up-skills:grilling`, the
sibling folder `../grilling/`) and run the session by its rules:
rounds, the frontier, numbered questions each with a recommended answer,
facts looked up rather than asked. This skill only adds what to grill on.

**Root branches.** The design tree starts from these roots. Every one is
visited before the session ends; the questions under each are whatever this
particular idea needs.

| Root | What must be settled |
|---|---|
| Name and pitch | What the project is called, and one line saying what it is and for whom |
| Problem | The pain, who feels it, how they cope today |
| Target users | The primary user, and who is deliberately not served yet |
| Core value | Why this beats what exists; why now |
| MVP scope | The smallest set of features that delivers the core value |
| Non-goals | What is explicitly out, so nobody builds it by accident |
| System shape | Which apps exist (API, web UI, admin UI, mobile), key integrations, where data lives |
| Business model | Who pays, for what, roughly how much — or why it is free |
| Constraints | Time, budget, team, legal, technical givens |
| Success criteria | How the user will know the MVP worked, in observable terms |
| Risks | What could kill it, and what is done about each |

System shape stops at *which apps and integrations exist*. How they are built
belongs to the architecture constitutions, which IDEA.md links to rather than
repeats.

**Round 1 on an existing project** opens by putting the sub-agent's findings
to the user as questions — "your README says X; is that still true?" — with
contradictions called out. Docs go stale, and a claim that enters the backbone
document unconfirmed gets cited by every spec after it.

**Deferring is allowed, assuming is not.** When the user would rather decide
something later, record it as an open question together with what it blocks.
That keeps the grilling honest without forcing invented answers. The same goes
for a fact nobody in the session knows — what a law requires, what a
competitor charges: look it up when a decision in this session hinges on it,
otherwise it is an open question, not a guess.

**Keep a ledger as you go.** After each round, list in your reply the
decisions that round settled — a few lines, in the conversation, not in a
file. A decision is settled when the user stated it or accepted your
recommendation; an accepted recommendation carries its reasoning as the "why".
When the user chooses differently and gives no reason, ask for it in the next
round, because a decision without a reason gets reopened. This ledger is the
whole input for step 3 — IDEA.md is written from the session's decisions, not
from an impression of the conversation.

The session ends the way grilling says: the frontier is empty and the user
confirms the shared understanding. Write nothing before that confirmation. If
the user wants to stop early, that is their call: confirm what is settled,
and every root not yet visited becomes an open question.

## 3. Write docs/IDEA.md

Read `references/IDEA.template.md` and fill it in from the ledger. Create
`docs/` if it is missing. Write the file once, straight after the user's
confirmation — no separate preview; the file itself is the thing to review.

**The rules that make it a backbone**

- **Every feature and decision has an ID.** Features are `F-01`, `F-02`, ...
  in MVP scope. Decisions are `D-001`, `D-002`, ... in the decision log.
  Later specs and tasks cite these IDs; that is how alignment is checked.
- **IDs are permanent.** Never renumber, never delete, never reuse — `Q-`
  numbers included. A decision that changes gets a new row, and the old row's
  status becomes `Superseded by D-nnn`. A feature dropped after it was in
  IDEA.md stays in the list marked `Dropped (D-nnn)`. Earlier specs that cite
  the old ID must stay traceable.
- **The log holds choices, not restatements.** A row belongs in the log when
  the user picked one way over another and later work could plausibly go the
  other way without it: what is in or out of scope, which apps exist, a
  price, a provider, a hard constraint. The problem statement, the success
  criteria and the risk table already say what they say in their own
  sections — repeating them as `D-` rows only buries the real choices. One
  choice per row, with its reason; mention a rejected alternative only when
  it is likely to be proposed again.
- **A feature whose meaning changes keeps its ID.** Reword the row in place
  and add a decision row saying what changed and why, so specs that cite the
  feature can see it moved.
- **Features cut before IDEA.md existed get no F-ID.** When older docs
  describe something the user has since dropped, it goes under Non-goals with
  a decision row. `Dropped` is for features this document once listed.
- **Status is `Draft` while open questions remain, `Agreed` when none do.**
- **Dates are absolute** (`2026-03-14`), both in the header and in the log.

**Style**

Plain language, in the user's own words for their domain — no jargon they did
not use. A section is a few lines or a short list. The whole document, leaving
out the decision log, should fit in two or three screens; when a section wants
to grow beyond that, the detail belongs in a spec and IDEA.md keeps the
one-line version. A reader who opens only the first screen should know what
the project is and why it exists.

Where a section has nothing settled, do not pad it: write `Not decided yet —
see Q-0n` and add the open question.

**When updating an existing IDEA.md**

Edit in place. Change the prose sections to match the new truth, append new
decision rows, mark superseded ones, add or drop features by the ID rules
above, close open questions that got answered (move the answer into the log),
and bump `Last updated`. Leave everything the session did not touch exactly as
it was.

## 4. Report

Finish with a short summary: where the file is, how many features and
decisions it records, what was deferred and what each deferred item blocks.
On an existing project, also name the documents that now disagree with
IDEA.md (a README that still promises a dropped feature) and offer to bring
them in line — do not edit them unasked.
Do not commit; if the user wants it committed, the `git-workflow` skill covers
how.

End with one **next step** line, so the user knows where the chain goes from
here: the `feature-spec` skill turns a feature into a spec. Name the feature
you would spec first — the one the others build on, or the one that delivers
the core value — or, after an update, the features whose specs the change
affects. If an open question blocks the obvious first feature, say that
instead. Suggest it; do not start it.
