# Implementation Plan: Thinkerspace idea validation

**Branch**: `main` | **Feature**: `001-validate-ideas` | **Date**: 2026-12-11

**Input**: [Clarified specification](spec.md) · [Product brief](../../BRIEF.md) ·
[Requirements coverage](coverage.md) · [Constitution v1.0.0](../../.specify/memory/constitution.md)

## Summary

Build one SvelteKit application and a separate worker from the same TypeScript
repository. A signed-in owner answers three questions and chooses three of six
advisors with help from a Convener. Confirmation alone saves the discussion.
Each accepted message creates one durable round. Three independent OpenAI calls
stream into named slots, and the owner can return later or direct the whole panel
to one eligible answer. PostgreSQL owns history, access relationships, pending
work and deadlines. The browser can disconnect without interrupting the round.

## Technical Context

| Area | Implementation choice |
|---|---|
| Language and runtime | Strict TypeScript 5, Svelte 5, SvelteKit 2, Node.js 24 LTS, npm lockfile |
| Primary dependencies | adapter-node, openid-client, official OpenAI Node SDK, pg, Zod for boundary validation |
| Storage | PostgreSQL 17 with SQL migrations and seeded, versioned role definitions |
| Testing | Vitest, PostgreSQL integration and contract tests, Playwright browser journeys, separate Google and OpenAI smoke checks |
| Target platform | Modern browsers with EventSource and Intl.Segmenter. Long-running Node web and worker processes behind a streaming HTTPS proxy |
| Project type | One web application, one independently supervised background process, one database |
| Performance | Convener expires 30 seconds from valid submission or manual retry, including both network delays. Round expires at 60 seconds from acceptance, including queue time. Deliver partial text before completion. |
| Constraints | Private owner access, no saved setup, no automatic generation retries, no truncation, no cross-advisor history beyond a current explicit target |
| Scale | Six roles, three concurrent generations per round, one pending round per conversation. Start with one web instance and one worker able to service all three slots concurrently. Measure contention before scaling. |

See [Phase 0 research](research.md) for the decisions, rejected alternatives and
provider documentation. Hosting vendor and production traffic volumes are unspecified.
The initial deployment can run locally or on a host supporting both processes.
Keep secrets in server-only runtime configuration. Apply migrations before starting
either process. Disable buffering and allow SSE connections beyond the round deadline.

## Constitution Check

| Principle | Before research | After design |
|---|---|---|
| I. Complete and accurate planning | Pass. Five brief capabilities and three technology constraints identified across 15 initial clarifications. | The matrix below maps all functional requirements and NFR-001 to design work and all 27 scenarios. |
| II. Consistent and unambiguous artifacts | Pass after correcting the stale checklist note about intake and membership. The clarified specification governs. | Pass. Contracts distinguish setup from history, provisional text from answers, deadline from receipt, and oversized drafts from exhausted capacity. |
| III. Objective tests | Pass. Every requirement has scenario IDs and technology checks have observable outcomes. | Pass for design. The validation guide defines fixtures, boundaries, live checks and evidence. Execution awaits implementation. |

No exceptions. For task generation, carry forward the IDs in each row and include
implementation and test work. A passing design review does not establish that
the application passes its tests.

## Project Structure

### Documentation (this feature)

- [Research](research.md) records architecture decisions and sources.
- [Data model](data-model.md) specifies constraints, transactions and state transitions.
- [Browser and server contract](contracts/web.md) defines routes, controls, payloads and recovery.
- [AI contract](contracts/ai.md) defines role isolation, capacity and provider behavior.
- [Quickstart](quickstart.md) specifies the validation environment and evidence.
- [Specification checklist](checklists/requirements.md) records requirements quality.

### Source Code (repository root)

Proposed paths for implementation:

```text
src/
  hooks.server.ts                 session resolution
  routes/
    +page.svelte                  sign-in
    auth/                         Google start, callback and logout
    conversations/                history, new/ and [id]/ discussion
    api/                          recommendations, conversations, rounds and events
  lib/
    components/                   intake, panel, transcript, composer
    shared/                       schemas, role codes and display types
    server/                       auth, ownership, persistence and SSE
  core/                           server-only domain, admission, projections, OpenAI
worker/
  main.ts                         claims, parallel dispatch and deadline sweep
db/
  migrations/                     schema, constraints and roster seed
tests/
  fixtures/                       fake clock, identity and scripted provider
  unit/  integration/  contract/  e2e/  live/
```

**Structure decision.** Keep SvelteKit request handling thin. Only server modules
and the worker import the shared domain and provider code. Enforce this import
boundary in checks. The worker runs independently of SvelteKit request lifetimes.
Use one database queue so accepting a message and creating its jobs cannot diverge.

## Implementation sequence and traceability

Implement the stages below in dependency order. The [numbered tasks](tasks.md)
define the detailed execution order within and across stages, including permitted
parallel work. Each stage includes its applicable tests. Run dependent scenarios
when their prerequisites are available. AT numbers refer to the exact procedures
in the [specification](spec.md).

| Stage | Requirement | Deliverable and design boundary | Acceptance scenarios |
|---|---|---|---|
| 1. Identity | FR-001 | Google login, stable account, failed callback recovery and session rotation | AT-06, AT-08 |
| 1. Identity | FR-002 | Owner filters on pages, mutations, history and streams | AT-06, AT-07 |
| 2. History | FR-003 | Owner list, empty transcript, ordered snapshots and restoration | AT-06, AT-17, AT-20, AT-22, AT-25 |
| 3. Setup | FR-004 | Shared validation of the exact questions and 2,000-grapheme boundary | AT-01, AT-02, AT-26 |
| 3. Setup | FR-005 | Convener, validated explanations, manual retry and abandoned attempts | AT-02, AT-14, AT-24, AT-25 |
| 3. Setup | FR-006 | Three distinct slots, substitutions, locked intake, blank restart and atomic confirmation after first-message capacity checks | AT-03, AT-04, AT-16, AT-17, AT-25 |
| 4. Admission | FR-007 | Nonblank sends, serialized admission, per-advisor counts, draft and target recovery on count failure, and read-only transition on exhaustion | AT-02, AT-05, AT-12, AT-17, AT-21, AT-22, AT-23 |
| 5. Execution | FR-008 | Independent projected requests, role prompts and three progressive slots | AT-03, AT-05, AT-09, AT-13, AT-19, AT-21 |
| 5. Execution | FR-009 | Worker, database deadline check under lock, timeout reconciliation, partial failures and reconnects | AT-13, AT-18, AT-20, AT-21 |
| 6. Follow-up | FR-010 | Latest-round eligibility, clear/change controls and server validation | AT-09, AT-10, AT-11, AT-12, AT-13, AT-15, AT-21, AT-22 |
| 6. Follow-up | FR-011 | Persistent reference plus one-round context shared with all slots | AT-09, AT-10, AT-19 |
| 1–6. Accessibility | NFR-001 | Keyboard operation, visible focus, associated field errors and screen reader announcements across all journeys | AT-27 |

Stage 2 verifies private history with seeded conversations and scripted identities
without building or running a worker. T027 records partial AT-07 and SC-003
evidence for list and detail access only. At the end of stage 5, T054 repeats
history checks with the worker and completes deterministic authorization checks
for creation, sends and streams. Stage 6 adds targeted reply verification.

Build the shared minimum-input check in stage 3 for FR-006 and FR-007. Reuse it
in stage 4 for saved conversations. Only saved conversations can become read-only.
Stage 1 includes the SvelteKit scaffold, environment validation, database migration
runner and deterministic test adapters. T010 and T013 define the nullable reply
target during foundation work. Stage 4 rejects non-null targets until stage 6
enables selection and validates eligibility. Rerun dependent scenarios after integration.

| Release check | Required evidence |
|---|---|
| TC-001 | Passing SvelteKit production build, TypeScript checks and route inspection |
| TC-002 | Two real Google authorizations reopening one account in AT-06 |
| TC-003 | OpenAI request records for AT-02 and all twelve answers in AT-05 |
| SC-001 | Both deterministic AT-03 paths, both live membership checks (acceptance and substitution), three rejected membership changes in AT-16 and the Convener deadline in AT-24 |
| SC-002 | Twelve role-specific answers, risk/alternative/action evidence, on-time settlement and correct streaming |
| SC-003 | Three owner-visible conversations with no cross-account disclosure or modification |
| SC-004 | All nine AT-09 answers name the selected proposal and give a drawback of it from the advisor's perspective |

## Operational validation

Run the [quickstart](quickstart.md) against a fresh database and the production
build. Reject invalid runtime configuration before serving requests. Verify startup
recovery, two-tab races and cross-account streaming. Track the measurements in
[research](research.md) without storing private content in logs. If queue age
consumes the round budget, increase worker capacity and repeat the load exercise.
Never extend a committed deadline. Record any failures against the affected IDs
before accepting implementation.
