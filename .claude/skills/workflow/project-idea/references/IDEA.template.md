<!--
Template for docs/IDEA.md. Replace every <placeholder>, delete these comments,
keep the section order and headings exactly — later specs and tasks link to
them. Keep each section to a few lines or a short list.
-->

# <Project name>

> <One-line pitch: what it is and who it is for.>

**Status:** <Draft | Agreed> · **Last updated:** <YYYY-MM-DD>

## How to use this document

This is the backbone of the project. It records what we are building, for
whom, why, and every decision made about it.

- Specs and tasks cite the feature (`F-nn`) and decision (`D-nnn`) they
  implement.
- Work that fits no feature or contradicts a decision does not start. Update
  this document first, then the work.
- IDs are permanent. A changed decision gets a new row and the old one is
  marked superseded; nothing is renumbered or deleted.

## Problem

<The pain, who feels it, and how they cope today. Two to four sentences.>

## Target users

- **Primary:** <who, in one line>
- **Not yet:** <who is deliberately not served in the MVP>

## Core value

<Why this beats what exists today, and why now. Two to four sentences.>

## MVP scope

<!-- The smallest set that delivers the core value. Status: Planned | Dropped (D-nnn). -->

| ID | Feature | What it does | For whom | Status |
|---|---|---|---|---|
| F-01 | <name> | <one line> | <user> | Planned |
| F-02 | <name> | <one line> | <user> | Planned |

## Non-goals

- <What is explicitly out of the MVP, one line each.>

## System shape

<!-- Which apps and integrations exist. How they are built lives in the constitutions. -->

| Part | Purpose |
|---|---|
| <API / web UI / admin UI / mobile app> | <one line> |

- **Integrations:** <external services and what each is for, or "none">
- **Data:** <where the data lives, in one line>
- **Architecture rules:** <links to docs/backend/ARCHITECTURE.md, docs/frontend/ARCHITECTURE.md, docs/mobile/ARCHITECTURE.md — only the ones that exist; "none copied into this project yet" otherwise>

## Business model

<Who pays, for what, roughly how much — or why it is free.>

## Constraints

- **Time:** <deadline or pace>
- **Budget:** <limit>
- **Team:** <who builds it>
- **Legal / compliance:** <requirements, or "none known">
- **Technical:** <givens that are not up for debate>

## Success criteria

- <An observable result that shows the MVP worked, with a number or a date where possible.>

## Risks

| Risk | What we do about it |
|---|---|
| <what could kill the project> | <mitigation, or "accepted"> |

## Decision log

<!-- Choices only, one per row, oldest first; do not restate the sections above. Status: Active | Superseded by D-nnn. -->

| ID | Decision | Why | Status | Date |
|---|---|---|---|---|
| D-001 | <the choice made> | <the reason; a rejected alternative only if it will come up again> | Active | <YYYY-MM-DD> |

## Open questions

<!-- Deferred on purpose. Remove a row when it is answered and record the answer in the decision log; never reuse its number. "Blocks" may be "nothing in the MVP". Write "None." when empty. -->

| ID | Question | Blocks |
|---|---|---|
| Q-01 | <what is undecided> | <features or work that cannot start until it is answered> |
