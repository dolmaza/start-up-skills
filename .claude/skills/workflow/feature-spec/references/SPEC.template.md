<!--
Template for a feature spec. The same content goes in docs/specs/S-nnn-<slug>/SPEC.md
or in a GitHub Issue body. Replace every <placeholder> and delete these comments.

Always present: Goal, Scope, User flows, Rules, Edge cases and errors, Acceptance criteria.
Optional (leave the whole section out when it has nothing to say): Users and entry
points, Data, Interfaces, Permissions, Non-functional needs, Dependencies,
Spec decisions, Open questions.

In a file, keep the "# <title>" heading and the ID line.
In an issue, drop the "# <title>" heading (the issue has a title) and the ID line
(the issue number is the ID).
-->

# <Spec title>

**ID:** S-<nnn> · **Status:** <Draft | Agreed | Implemented> · **Last updated:** <YYYY-MM-DD>
**Implements:** <F-nn, F-nn> · **Bound by:** <D-nnn, D-nnn — the IDEA.md decisions that constrain this spec, or "none">

## Goal

<What the user can do once this is built, and why it matters. Two or three sentences.>

## Scope

- **In:** <what this spec covers>
- **Out:** <what it deliberately leaves to another spec or to later>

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

<!-- One observable, testable statement each. Numbers are permanent. -->

- **AC-01** <Given … when … then …, or a plain statement that can be checked.>
- **AC-02** <…>

## Dependencies

- <Another spec, an external service, or an IDEA.md open question (Q-nn) that must be settled or built first.>

## Spec decisions

<!-- Choices local to this spec. Anything that changes scope, users, system shape, price or a project constraint belongs in IDEA.md instead. -->

| ID | Decision | Why |
|---|---|---|
| SD-01 | <the choice> | <the reason> |

## Open questions

| Question | Blocks |
|---|---|
| <what is undecided> | <which acceptance criteria or work cannot be finished without it> |
