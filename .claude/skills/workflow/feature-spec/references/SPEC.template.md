<!--
Template for a feature spec. The same content goes in docs/specs/S-nnn-<slug>/SPEC.md
or in a GitHub Issue body. Replace every <placeholder> and delete these comments.

Always present: Goal, Scope, User flows, Rules, Edge cases and errors, Acceptance criteria.
Optional (leave the whole section out when it has nothing to say): Users and entry
points, Data, Interfaces, Permissions, Non-functional needs, Dependencies,
Spec decisions, Open questions.

In a file, keep the "# <title>" heading and the ID line.
In an issue, drop both: the issue has its own title, and its number is the ID.

Write only what the grilling session settled. Do not fill a row because the
template has one.
-->

# <Spec title>

**ID:** S-<nnn>
**Status:** <Draft | Agreed | Implemented> · **Last updated:** <YYYY-MM-DD>
**Implements:** <F-nn, F-nn> · **Bound by:** <D-nnn, D-nnn — the IDEA.md decisions that constrain this spec, or "none">

## Goal

<What the user can do once this is built, and why it matters. Two or three sentences.>

## Scope

- **In:** <what this spec covers>
- **Out:** <what it deliberately leaves to another spec or to later, including an idea raised here that would have changed IDEA.md and was set aside>

## Users and entry points

- **<User>** starts from <screen, link, notification or API call>.

## User flows

### Main flow

1. <Step, from the user's point of view.>
2. <Step.>

### <Alternative flow name>

1. <Where it leaves the main flow, and what happens instead.>

## Rules

- <One business rule, validation, limit or default per line.>

## Edge cases and errors

| Situation | What happens | What the user sees |
|---|---|---|
| <what goes wrong or is unusual> | <system behaviour> | <message or state> |

## Data

<!-- Plain language. No schemas. -->

- **<Thing>**: <what it is; the fields that matter; what creates or changes it>

## Interfaces

<!-- Which apps are touched; screens and endpoints by name and purpose only. -->

| App | Screen or endpoint | Purpose |
|---|---|---|
| <API / web UI / mobile app> | <name> | <one line> |

## Permissions

| Who | May |
|---|---|
| <role> | <action> |

## Non-functional needs

- <Only what this feature really needs: a speed target, offline behaviour, audit trail, privacy rule.>

## Acceptance criteria

<!-- One observable, testable statement each. Numbers are permanent: strike through and mark "Removed" or "Replaced by AC-nn"; never renumber. -->

- **AC-01** <Given … when … then …, or a plain statement that can be checked.>
- **AC-02** <…>

## Dependencies

- <Something that must exist before this can be built: another spec (say so if it is not written yet), an external service or account.>

## Spec decisions

<!-- Choices local to this spec. Anything that changes scope, users, system shape, price or a project constraint belongs in IDEA.md instead. -->

| ID | Decision | Why |
|---|---|---|
| SD-01 | <the choice> | <the reason> |

## Open questions

<!-- Includes any IDEA.md open question (Q-nn) this spec was written around. -->

| Question | Blocks |
|---|---|
| <what is undecided, with its Q-nn if it is an IDEA.md question> | <which acceptance criteria or work cannot be finished without it> |
