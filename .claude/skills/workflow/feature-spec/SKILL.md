---
name: feature-spec
description: >-
  Turn a feature from docs/IDEA.md into a spec that work can be built and
  checked against: user flows, rules, edge cases and numbered acceptance
  criteria, citing the feature (F-nn) and decision (D-nnn) IDs it implements.
  Runs a grilling session to settle the behaviour, then writes the spec either
  as a Markdown file under docs/specs/ or as a GitHub Issue labelled `spec` —
  the project's choice. Use whenever the user wants to specify, detail, or
  define a feature before building it: "write a spec for F-02", "spec out the
  booking flow", "let's detail this feature", "what exactly should checkout
  do", "create a spec issue", "update the spec" — and before breaking a
  feature into tasks or starting to implement one that has no spec yet.
---

# Feature Spec — from an IDEA.md feature to something buildable

A spec says exactly how one feature behaves, precisely enough that tasks can
be cut from it and a finished build can be checked against it. It never
decides *what the project is* — that is `docs/IDEA.md`, written by the
`project-idea` skill. A spec implements features and decisions that IDEA.md
already holds, and cites them by ID.

The work: check the backbone, find where specs live, read what exists, grill,
write once.

## 1. Check the backbone

Read `docs/IDEA.md`. The spec must implement at least one of its `F-nn`
features, so settle which before anything else.

- **No IDEA.md**, or **the request fits no feature**: IDEA.md's own rule is
  that work fitting no feature does not start. Say so and offer to run the
  `project-idea` skill first (to create the file, or to add the feature), then
  carry on with the spec once it has. Do not write a spec against a feature
  that is not there.
- **The feature is `Dropped`**: tell the user; reviving it is a `project-idea`
  update, not a spec.
- **One spec, usually one feature.** Split a feature that is too big for one
  spec into several; let one spec serve several features when the piece is
  shared (sign-in, notifications). Either way every spec names its `F-nn`.

Note every active `D-nnn` that bears on this feature, and every open `Q-nn`
whose "Blocks" names it. Both matter in round 1.

## 2. Find where specs live

A project keeps its specs in one place — Markdown files or GitHub Issues,
never both, because two homes means nobody knows where the current spec is.

Detect before asking:

- `docs/specs/` holds spec folders → **files**.
- The repo has issues labelled `spec`
  (`gh issue list --label spec --state all --limit 1`) → **issues**.
- Neither → ask the user once which they want. Both → say so and ask which is
  the real one before doing anything else.

If the user wants issues, check it can work first: a GitHub remote, `gh`
installed, `gh auth status` clean. When something is missing, say what and
offer files instead — the user chooses; do not switch silently. On a public
repository (`gh repo view --json visibility`), point out once, before the
first spec issue, that the spec will be public.

## 3. Read what exists

A spec that ignores what is already built or already specified creates
conflicts that only surface during implementation. Before grilling, read:

- the existing specs (the folders in `docs/specs/`, or
  `gh issue list --label spec --state all`) — at least their titles and cited
  features, and in full any that touch the same feature or flow;
- on a project with code, the parts of the apps this feature touches —
  enough to know what exists (screens, endpoints, data), not a code review;
- the architecture constitutions under `docs/`, only to know which apps and
  conventions the outline must fit.

Use a sub-agent when this is more than a handful of files, and read directly
when it is small.

## 4. Grill

Load this plugin's **`grilling`** skill (`start-up-skills:grilling`, the
sibling folder `../grilling/`) and run the session by its rules. This skill
adds what to grill on.

**Root branches**

| Root | What must be settled |
|---|---|
| Goal and scope | What the user can do when this is built; what is deliberately left out of this spec |
| Flows | The main path step by step; each alternative path |
| Rules | Business rules, validations, limits, defaults |
| Edge cases and errors | What can go wrong, and what the user sees when it does |
| Data | What is created or changed, and the fields that matter |
| Interfaces | Which apps are touched; the screens and endpoints by name and purpose |
| Permissions | Who may do what |
| Non-functional needs | Speed, offline, audit, privacy — only where this feature has a real need |
| Acceptance criteria | The testable statements that define done |
| Dependencies | Other specs, external services, anything that must exist first |

Flows, rules, edge cases and acceptance criteria are where a spec earns its
keep — push hardest there. The other roots are visited, but "nothing special
here" is a fine answer and the section is then left out.

**Round 1** opens with what steps 1–3 turned up: the feature as IDEA.md words
it, the decisions that constrain it, anything existing code or earlier specs
already fix, and any open `Q-nn` that blocks the feature. For a blocking
question the user chooses: answer it now (a `project-idea` update), or spec
around it — in which case it is listed under Dependencies and the spec stays
`Draft`.

**Keep to behaviour.** A spec says what happens, plus a thin outline of where:
which apps, which screens and endpoints by name, the data in plain language.
It does not design schemas, classes or layers — the architecture constitutions
and the plugin's domain skills decide how things are built, and a spec that
repeats them goes stale.

**When a decision belongs to IDEA.md.** While grilling, the user will make
choices. Most are local to the feature ("a booking can be cancelled up to two
hours before") and stay in the spec. But a choice that changes any of these is
not the spec's to make:

- what is in or out of the MVP, or a feature's meaning;
- who the users are;
- which apps or integrations exist;
- price or business model;
- a project constraint;
- anything that contradicts an active `D-nnn`.

When one comes up, stop the spec session, say which part of IDEA.md it
touches, and have the `project-idea` skill update IDEA.md — that skill owns
the file and its supersede rules; this one never edits it. Then resume the
spec against the updated IDEA.md. If the user declines to update IDEA.md, the
spec keeps to what IDEA.md says.

**Keep a ledger**, as in `project-idea`: after each round, list in your reply
what that round settled. The spec is written from the ledger. A user who
accepts a recommendation has decided it, and the recommendation's reasoning is
the "why".

The session ends when the frontier is empty and the user confirms the shared
understanding. Write nothing — no file, no issue — before that confirmation.
If the user stops early, unvisited roots become open questions and the spec is
`Draft`.

## 5. Write the spec

Read `references/SPEC.template.md` and fill it in from the ledger. The
content is identical in both homes; only where it lands differs.

**Rules for both homes**

- **Acceptance criteria are numbered `AC-01`, `AC-02`, …** and each is one
  observable, testable statement. Tasks and tests will cite them, so the
  numbers are permanent: never renumber or reuse; a criterion that no longer
  applies is struck through and marked `Removed`, not deleted.
- **Spec decisions are numbered `SD-01`, …** — the local choices from the
  session, each with its reason. Same permanence.
- **Cite, do not copy.** Refer to IDEA.md by ID (`F-02`, `D-007`); do not
  paste its text, which would go stale when IDEA.md changes.
- **Status**: `Draft` while open questions remain, `Agreed` when none do,
  `Implemented` once built.
- **Leave out optional sections that have nothing to say** rather than writing
  "N/A". Flows, Rules, Edge cases and errors, and Acceptance criteria are
  always present.
- **Style**: plain language, the user's own domain words, short sections. A
  typical feature fits in one or two screens. When a spec wants to grow far
  beyond that, it is probably two specs.

### Files

Each spec is a folder, so that tasks can later sit beside it:

```text
docs/specs/
  S-001-online-booking/
    SPEC.md
  S-002-reception-calendar/
    SPEC.md
```

The ID is the next free `S-nnn` (three digits, never reused, even if a spec is
abandoned); the slug is the title in kebab-case. Create `docs/specs/` if
needed. Do not commit — the `git-workflow` skill covers that if the user wants
it.

### GitHub Issues

One issue per spec; the issue body is the spec.

1. Make sure the label exists:
   `gh label list --search spec`, and if it is missing
   `gh label create spec --description "Feature specification aligned to docs/IDEA.md" --color 5319E7`.
2. Write the filled-in template to a temporary file and create the issue:
   `gh issue create --title "<spec title>" --label spec --body-file <file>`.
   The title is the plain spec title — the label is what marks it as a spec.
3. The **issue number is the spec's ID** (`#12`). In the body's header, the
   ID line reads `#<number>`; since the number is only known after creation,
   leave that line out of the first body and do not edit the issue just to add
   it — the issue already shows its own number.

The issue stays open until the spec is implemented; closing it is what
`Implemented` means here, alongside the status line in the body. Tasks will
later be created as sub-issues of this issue, so keep the spec issue a plain
issue: do not put a task checklist in its body.

## 6. Updating a spec

When the user wants to change an existing spec, it is the current truth: grill
only on the change and what else in the spec it touches, then edit in place —
keeping every `AC-` and `SD-` number, adding new ones at the end, and bumping
the date.

- **Files**: edit `SPEC.md`; git keeps the history.
- **Issues**: `gh issue edit <number> --body-file <file>` so the body is always
  the current spec, then `gh issue comment <number>` with two or three lines
  saying what changed and why. The comments are the spec's history.

The IDEA.md boundary from step 4 applies to updates just the same.

## 7. Report

Finish with a short summary: where the spec is (path, or issue number and
URL), which features and decisions it cites, how many acceptance criteria it
has, its status, and anything left open with what it blocks.
