<!--
Template for one task. The same content goes in
docs/specs/S-nnn-<slug>/tasks/T-nn-<slug>.md or in a GitHub Issue body.
Replace every <placeholder> and delete these comments. Keep it to about half a screen.

In a file, keep the "# <title>" heading, the ID line and the Status line.
In an issue, drop all three: the issue has its own title and number, and its
open/closed state is the status.
-->

# <Task title>

**ID:** <S-nnn T-nn>
**Status:** <Todo | In progress | Done | Cancelled>
**Spec:** <S-nnn or #spec-issue> · **Covers:** <AC-nn, AC-nn — or "enabling: unblocks T-nn, T-nn"> · **App:** <API | Web UI | Mobile app | Whole stack — for setup and end-to-end tasks>

## Goal

<What exists when this task is done. One or two sentences.>

## What to build

<!-- Name the pieces; do not design them. No class names, file paths or code. -->

- <A piece of behaviour or a named screen / endpoint.>

## Skills to use

- `<plugin-skill-name>` — <what it is for in this task>
- <or: "No plugin skill covers <part>." when nothing fits>

## Depends on

- <T-nn or #issue that must be finished first; something not yet planned, by name; or "nothing">

## Done when

- [ ] <The cited acceptance criteria hold: AC-nn, AC-nn — or "the API side of AC-nn" when another task delivers the rest.>
- [ ] <This task's tests pass (say which kind: unit, component, integration).>
- [ ] <Anything else specific to this task that a reviewer can check.>

## Out of scope

- <What belongs to a neighbouring task, named by its ID (by title, in an issue, if that task is created later).>
