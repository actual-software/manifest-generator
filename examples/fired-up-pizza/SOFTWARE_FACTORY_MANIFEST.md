# Software Factory Manifest: web-factory

## Factory Overview

web-factory builds full-stack TypeScript web apps: a React and Vite client with a Node.js and Express REST API in one repository, PostgreSQL with Redis, real-time updates over WebSockets, card payments through a payment provider's webhooks, and hosting on Railway and Vercel. It is a Gas City city with four agents, two formulas and one order, from one local pack on top of Gas City's built-in core and bd packs. A person approves every plan and every release; the work between those two points runs on its own, with two automated gates.

## Components

| Kind | Name | Purpose | Source |
|------|------|---------|--------|
| Agent | mayor | Takes new work, slings each item to a formula, answers questions about the queue | `gc agent list --json` |
| Agent | planner | Turns a work item into an implementation plan | `gc agent list --json` |
| Agent | implementer | Writes code and tests in a worktree of the rig, then merges | `gc agent list --json` |
| Agent | reviewer | Reviews each diff and returns a verdict with findings by severity | `gc agent list --json` |
| Formula | plan-build-review | Plan, approve, implement, test, review and merge one work item | `gc formula show plan-build-review` |
| Formula | fix-bug | Reproduce with a failing test, fix, test, review and merge | `gc formula show fix-bug` |
| Order | nightly-dependency-audit | At 02:00 every night, runs the dependency audit script and files a work item for each finding | `gc order show nightly-dependency-audit` |
| Gate | plan-approval | A person approves the plan before any code is written | `gc formula show plan-build-review` |
| Gate | tests-pass | Unit and browser suites must pass before review | `gc formula show plan-build-review` |
| Gate | review-approved | The reviewer's verdict must be approve before merge | `gc formula show plan-build-review` |
| Gate | release sign-off | A person checks the release and deploys it by hand | from you |
| Pack | web-stack | The four agents' prompts, both formulas, the order and the check scripts | `gc import list` |
| Pack | core, bd | Gas City's built-in packs: base agent roles and the bead store | `gc import list` |
| Rigs | 1 rig | The repository the factory works in | `gc rig list` |
| Gate | migration-check (proposed) | Applies and rolls back database migrations on staging before release sign-off | proposed |
| Gate | performance-budget (proposed) | Runs Lighthouse on a throttled 4G profile before release sign-off | proposed |
| Gate | webhook-replay (proposed) | Replays signed payment-provider test events against the branch after tests-pass in plan-build-review | proposed |
| Gate | viewport-check (proposed) | Screenshots changed screens at phone and landscape-tablet sizes before review | proposed |

## Required Capabilities

| Capability | Needed because | Provided by | Status |
|------------|----------------|-------------|--------|
| Build a TypeScript client and server workspace and run its Vitest unit suites | Unit tests gate every release | implementer, tests-pass | covered |
| Run Playwright browser suites, locally and against a staging deploy | Browser suites must pass against staging before release | tests-pass (local runs only); a staging run in tests-pass (proposed) | partial |
| Check that real-time clients recover current state after a dropped WebSocket connection | Real-time state must survive reconnects | tests-pass runs a reconnect scenario locally | partial |
| Apply PostgreSQL migrations on staging from the previous release, and roll them back | Migrations must run cleanly before release | migration-check (proposed) | gap |
| Replay a payment provider's signed webhook events in test mode and check idempotency | Card payments arrive through webhooks that may repeat | webhook-replay (proposed) | gap |
| Measure page load and Lighthouse scores on a throttled 4G profile | A page-load budget is a release criterion | performance-budget (proposed) | gap |
| Check layouts at phone and landscape-tablet viewport sizes | Device targets are hard constraints | viewport-check (proposed) | gap |
| Review diffs for injection, token validation and personal data in logs | Security rules apply to every change | reviewer, review-approved | covered |
| Deploy the client to Vercel and the API to Railway | Hosting targets | release sign-off (a person deploys) | covered |

## Workflows

### plan-build-review

Starts: the mayor slings a new work item to it, or a person does with `gc sling`.

1. **plan**: run by planner. Reads: the work item; Overview, Domain Model, Key Flows and Constraints in PROJECT_MANIFEST.md. Writes: an implementation plan in the work item's notes.
2. **plan-approval**: gate, a person approves the plan or returns it with notes.
3. **implement**: run by implementer, in a worktree of the rig. Reads: the approved plan; Tech Stack, Project Structure and Conventions in PROJECT_MANIFEST.md. Writes: commits on a feature branch.
4. **tests-pass**: gate, runs the unit and browser suites.
5. **review**: run by reviewer. Reads: the diff; Review Standards in PROJECT_MANIFEST.md. Writes: a verdict with findings by severity.
6. **review-approved**: gate, reads the verdict.
7. **merge**: run by implementer. Writes: the feature branch merged into main in the rig, with nothing pushed.

### fix-bug

Starts: a work item filed by the nightly-dependency-audit order, or a person.

1. **reproduce**: run by implementer. Reads: the work item; Conventions in PROJECT_MANIFEST.md. Writes: a failing test on a feature branch.
2. **fix**: run by implementer. Reads: the failing test. Writes: the fix on the same branch.
3. **tests-pass**: gate, runs the unit and browser suites.
4. **review**: run by reviewer. Reads: the diff; Review Standards in PROJECT_MANIFEST.md. Writes: a verdict.
5. **review-approved**: gate, reads the verdict.
6. **merge**: run by implementer. Writes: the branch merged into main in the rig, with nothing pushed.

## Gates

| Gate | Position | Kind | Pass condition |
|------|----------|------|----------------|
| plan-approval | After plan, in plan-build-review | Human approval | A person approves the plan in the work item |
| tests-pass | After implement in plan-build-review, after fix in fix-bug | Automated check | Unit and browser suites pass with none skipped, per Release Criteria in PROJECT_MANIFEST.md |
| review-approved | After review, in both formulas | Automated check | The verdict is approve with no High severity finding open, per Review Standards in PROJECT_MANIFEST.md |
| release sign-off | After merge, outside both formulas | Human approval | A person confirms every Required item in Release Criteria in PROJECT_MANIFEST.md, then deploys |

## Agent Roles

**mayor:** "You are the mayor in this factory. You take new work, sling each item to plan-build-review or fix-bug, and answer questions about the queue, reading Overview of PROJECT_MANIFEST.md for project detail."

**planner:** "You are the planner in this factory. You turn a work item into an implementation plan a person can approve, reading Overview, Domain Model, Key Flows and Constraints of PROJECT_MANIFEST.md for project detail."

**implementer:** "You are the implementer in this factory. You write the code and tests for an approved plan or a reproduced bug, reading Tech Stack, Project Structure and Conventions of PROJECT_MANIFEST.md for project detail."

**reviewer:** "You are the reviewer in this factory. You review each diff and return a verdict with findings by severity, reading Review Standards and Constraints of PROJECT_MANIFEST.md for project detail."

## Orchestration

- Starts work: a person or the mayor slings work items; the nightly-dependency-audit order (cron, 02:00) files dependency findings as work items for fix-bug.
- Failure handling: a step that fails its gate goes back to the step before it; after the last attempt the work item is marked blocked for a person.
- Retries: tests-pass allows two attempts and review-approved two rounds; no other step retries.
- Branch and merge strategy: one feature branch per work item in a worktree of the rig, merged into main locally once review-approved passes.
- Never automated: approving plans, pushing to the remote, production deploys, and changes to payment-provider settings.
