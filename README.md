# start-up-skills

**37 skills you invoke yourself, when you decide you want them.** No agents, no
slash commands, no orchestration, no requirements pipeline. You drive the work;
a skill supplies the patterns, templates, and checklists for the thing you are
doing right now, and then gets out of the way.

## Install

```text
/plugin marketplace add C:/Projects/start-up-skills
/plugin install start-up-skills@start-up-skills
```

## Use

Invoke a skill by name whenever you want its know-how in context:

```text
/start-up-skills:ddd-modeling
/start-up-skills:cqrs-result-pattern
/start-up-skills:feature-architecture
```

Or just describe the work — the skill descriptions are written so Claude loads
the right one on its own ("add a query handler for open orders", "this endpoint
is slow", "wire TanStack Query for the orders list").

Skills compose. A backend feature slice is typically `ddd-modeling` →
`cqrs-result-pattern` → `hybrid-persistence` → `minimal-api-endpoints` →
`dotnet-testing`, invoked one at a time as you work through the layers. Before launch, pair
`digitalocean-infrastructure` (what each tier costs) with `saas-unit-economics`
(what each customer must pay to cover it).

## The project layout the skills produce

Initializing a project with the scaffolder skills always yields this structure
(`<name>` is the project name in kebab-case):

```text
<repo>/
├── backend/
│   ├── <name>-api/          # the API solution — solution-scaffolder
│   └── <name>-<service>/    # a separate service / microservice, only when you ask for one
├── frontend/
│   ├── <name>-ui/           # the main UI — frontend-scaffolder
│   └── <name>-<ui>-ui/      # a separate UI under the name you ask for (admin, portal, ...), only on request
├── mobile/
│   └── <name>-app/          # the React Native + Expo app, only when you ask for one — mobile-scaffolder
├── docs/                    # all documentation and related files
│   ├── IDEA.md              # the project idea and its decision log — project-idea
│   └── specs/               # one folder per spec (SPEC.md + tasks/), unless specs live in GitHub Issues — feature-spec, spec-tasks
└── docker-compose.yml       # one stack for the whole system
```

## Start with the idea

`project-idea` is the one skill worth running before any other. It reads what
the project already says about itself (or takes your pitch, if the project is
empty), grills you until the open decisions are settled, and writes
`docs/IDEA.md`: problem, users, MVP features numbered `F-01…`, system shape,
and a decision log numbered `D-001…`.

```text
/start-up-skills:project-idea a booking tool for small dental clinics
```

That file is the backbone of the project. Specs and tasks cite its feature and
decision IDs, and when the idea changes you run the skill again: it updates the
file in place and marks superseded decisions instead of rewriting history.

### Then spec each feature

`feature-spec` takes one feature from `docs/IDEA.md` and grills it into a spec:
user flows, rules, edge cases, and acceptance criteria numbered `AC-01…` that
tasks and tests can cite. The spec names the `F-nn` and `D-nnn` IDs it
implements, and a choice that would change the idea itself is sent back to
`project-idea` instead of being buried in a spec.

```text
/start-up-skills:feature-spec online booking
```

Each project keeps its specs in one of two places, and the skill asks once:

| Home | Where | ID |
|---|---|---|
| Files | `docs/specs/S-001-<slug>/SPEC.md` | `S-001` |
| GitHub Issues | one issue per spec, labelled `spec` | the issue number |

### Then break each spec into tasks

`spec-tasks` turns one spec into pull-request-sized tasks. It looks at what
the project already has, proposes a breakdown with a coverage table (every
acceptance criterion against the task that covers it), and after your OK
writes the tasks in a recommended order. Each task names the `AC-nn` it
covers, the plugin skills to use, and what it depends on.

```text
/start-up-skills:spec-tasks S-001
```

Tasks live under their spec, wherever the spec lives:

| Spec is | Tasks are | ID |
|---|---|---|
| A file | `docs/specs/S-001-<slug>/tasks/T-01-<slug>.md` | `S-001 T-01` |
| A GitHub Issue | sub-issues of the spec issue, labelled `task` | the issue number |

That closes the chain: a task cites acceptance criteria, a spec cites
features and decisions, and `docs/IDEA.md` holds those. When the spec
changes, run the skill again and it reconciles the tasks instead of starting
over.

### Then build it

`implement-task` takes one ID and builds what it stands for, keeping the
tracker in step with progress.

```text
/start-up-skills:implement-task 23      # a task: build it, one pull request
/start-up-skills:implement-task 12      # a spec: every remaining task, one commit each, one pull request
```

| While it works | On GitHub |
|---|---|
| Starts | assigns the issue, labels it `in progress`, comments with the branch and plan |
| Hits a question the spec does not answer | labels it `blocked`, comments with the question, opens a draft pull request |
| Opens the pull request | labels it `in review`, ticks the task's "Done when" boxes, comments with what was built and verified |

The pull request says `Closes #n`; merging is yours, and the skill never
closes or merges anything itself. Run it again on the same ID to resume a
stopped or blocked run on the same branch and pull request. For specs kept as
files it takes `S-001` or `S-001 T-02` and records progress in each task's
Status line.

Spec issues carry GitHub's **Feature** type and task issues the **Task**
type, next to their `spec` and `task` labels.

## The constitutions (optional but recommended)

`docs/backend/ARCHITECTURE.md`, `docs/frontend/ARCHITECTURE.md` and
`docs/mobile/ARCHITECTURE.md` are the full architecture rules. Each skill is a self-contained cheat sheet and works without
them, but several point at a section for the authoritative detail.

Copy them into a project once to make those pointers resolve:

```powershell
# PowerShell
Copy-Item -Recurse C:\Projects\start-up-skills\docs .\docs
```
```bash
# bash
cp -R /c/Projects/start-up-skills/docs ./docs
```

Then edit them — they are yours, and the skills read whatever they say.

## The skills

### Backend — .NET 10 Clean Architecture + DDD

| Skill | For |
|---|---|
| `clean-architecture` | Which layer a type belongs in; the inward dependency law |
| `ddd-modeling` | Aggregates, entities, value objects, typed IDs, domain events |
| `cqrs-result-pattern` | Commands, queries, handlers, validators, the `Result` type |
| `minimal-api-endpoints` | Endpoint groups, `Result`→HTTP mapping, `Program.cs` composition |
| `hybrid-persistence` | EF Core for writes, Dapper for reads, Redis/S3/RabbitMQ behind interfaces |
| `api-security` | JWT + refresh rotation, roles/scopes/resource policies, OAuth, OWASP |
| `dotnet-testing` | The pyramid with xUnit, FluentAssertions, Moq, WireMock, Testcontainers |
| `observability-stack` | Serilog, OpenTelemetry traces + metrics over OTLP |
| `grafana-dashboards` | Audience-driven dashboards, RED/USE PromQL, SLO alerts as code |
| `performance-optimization` | Baseline → find the root cause → fix → prove it with numbers |
| `llm-provider-abstraction` | LLM/agent features without vendor lock-in |
| `local-dev-environment` | One-command docker-compose stack + Swagger with JWT auth |
| `containerization-cicd` | Multi-stage Dockerfiles and a build/test/image/deploy pipeline |
| `solution-scaffolder` | Bootstrap the solution layout, projects, references, DI skeleton |

### Frontend — feature-based React + TypeScript

| Skill | For |
|---|---|
| `feature-architecture` | Vertical slices, colocation, the `index.ts` boundary |
| `data-state-management` | TanStack Query / Zustand / URL params / local state, and which to use |
| `react-component-patterns` | Logic in hooks, presentational components, composition, a11y |
| `frontend-testing` | Vitest + RTL + MSW + Playwright |
| `frontend-scaffolder` | Bootstrap Vite + TS + Tailwind + boundary lint rules |

### Mobile — React Native + Expo (iOS and Android)

These cover what a phone adds. The shared React patterns — `feature-architecture`,
`data-state-management`, `react-component-patterns` — apply to mobile as written.

| Skill | For |
|---|---|
| `mobile-scaffolder` | Bootstrap the Expo app: dev builds, app variants, NativeWind, boundary lint rules, generated API client |
| `mobile-navigation` | Expo Router with thin routes, the auth guard, validated params, deep links |
| `mobile-auth` | Secure token storage, single-flight refresh, system-browser OAuth, Sign in with Apple |
| `mobile-data-offline` | Connectivity-aware TanStack Query, persisted cache, storage roles, offline states |
| `mobile-ui-patterns` | Primitives, safe areas, keyboard-safe forms, lists, platform differences, accessibility |
| `mobile-device-capabilities` | In-context permissions, push notifications, Universal/App Links, native modules |
| `mobile-testing` | Jest + React Native Testing Library + MSW + Maestro on both platforms |
| `mobile-release` | EAS build / submit / update, versioning, Sentry gate, store-readiness checklist |

### Infrastructure

| Skill | For |
|---|---|
| `digitalocean-infrastructure` | Compose → DO mapping, sizing, cost estimation, `doctl` provisioning |
| `release-pipeline` | Version-driven GitHub Actions: ci / release / deploy / rollback |

### Business

| Skill | For |
|---|---|
| `saas-unit-economics` | Cost per customer (hosting, AI tokens, fees, tax, FX) and the least subscription price that never runs at a loss, including after the next infra upgrade; YAML cost model + tested calculator (Node ≥ 22.6) |

### Research and process

| Skill | For |
|---|---|
| `provider-research` | Researching an external site or API as a data source |
| `project-idea` | Grilling an idea into `docs/IDEA.md`: numbered features and a decision log that later specs and tasks cite |
| `feature-spec` | Grilling one IDEA.md feature into a spec with numbered acceptance criteria, as a file or a GitHub Issue labelled `spec` |
| `spec-tasks` | Breaking a spec into pull-request-sized tasks that cite its acceptance criteria, as files beside the spec or GitHub sub-issues labelled `task` |
| `implement-task` | Building a task, or every task of a spec, from its ID — with status labels, progress comments and a pull request that closes the issues |
| `grilling` | Stress-testing a plan by working the design tree one round of questions at a time |
| `git-workflow` | Branch-and-PR discipline; main stays merge-only |

