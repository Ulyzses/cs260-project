---
description: "Implementation and verification tasks for Thinkerspace idea validation"
---

# Tasks: Thinkerspace idea validation

**Input**: [Specification](spec.md) · [Plan](plan.md) · [Coverage](coverage.md) · [Research](research.md)

**Prerequisites**: [Data model](data-model.md) · [Web contract](contracts/web.md) · [AI contract](contracts/ai.md) · [Validation guide](quickstart.md)

**Tests**: The [constitution](../../.specify/memory/constitution.md) requires objective evidence.
Use every variant of each cited AT scenario, including negative cases. Write each
story's tests first, run them and establish that missing behavior causes failure.
Use synthetic data for deterministic checks. Run live checks separately.

## Format and paths

Paths start at the repository root. Documentation links are relative to this file.
Tasks run in numerical order. Consecutive [P] tasks in one subsection can run
together once the preceding work is complete. Join each group before continuing.
Story numbers match the specification. US2 and US1 both have P1 priority.

## Phase 1: Setup

**Goal**: Establish a reproducible web, worker and test environment.

- [ ] T001 Scaffold SvelteKit 2, Svelte 5, strict TypeScript 5 and adapter-node for Node 24 in `package.json`, `svelte.config.js`, `vite.config.ts`, `tsconfig.json` and `src/app.html`. Install the plan's dependencies, Vitest and Playwright, pin `package-lock.json` and expose every script in the quickstart (TC-001).
- [ ] T002 [P] Configure the PostgreSQL 17 db service, readiness probe and isolated test database in `compose.yaml`.
- [ ] T003 [P] Document local and live variables, separate secret generation and safe exclusions in `.env.example` and `.gitignore`. Exclude local credentials, traces and unredacted evidence.
- [ ] T004 [P] Configure unit, contract, database and browser suites with scenario ID reporting in `vitest.config.ts` and `playwright.config.ts`. Use isolated fixtures in both end-to-end profiles. The history profile (`npm run test:e2e:history`) builds and starts only the web app against a disposable database and selects only the seeded history suite. The full profile (`npm run test:e2e`) builds and starts both web and worker and includes history regressions.
- [ ] T005 [P] Configure worker compilation and prevent browser imports of server, worker or provider modules in `tsconfig.worker.json` and `scripts/check-boundaries.mjs`. Include the boundary check in the existing check script via its configured entry point.
- [ ] T006 Wire shared local configuration and fail-fast production validation into `src/core/config.ts` and `scripts/start.mjs`. Reject missing secrets and test adapters in production. Verify clean install, type checking and scaffold build via `package.json` (TC-001).

## Phase 2: Foundation

**Goal**: Supply durable records, trusted boundaries and deterministic fixtures for all stories.

- [ ] T007 Implement parameterized queries, transaction rollback and ordered versioned migrations in `src/core/db.ts` and `db/migrate.ts`. Provide a shared database clock abstraction in `src/core/clock.ts` with production wall time.
- [ ] T008 [P] Create account uniqueness, one-use login and revocable session storage in `db/migrations/001_identity.sql` (FR-001, FR-002). [data-model.md](data-model.md#records-and-invariants) — `Account.id`, `Account.issuer`, `Account.subject`, `Account.created_at`. [data-model.md](data-model.md#records-and-invariants) — `LoginAttempt.state_digest`, `LoginAttempt.browser_binding_digest`, `LoginAttempt.nonce`, `LoginAttempt.encrypted PKCE verifier`, `LoginAttempt.expires_at`. [data-model.md](data-model.md#records-and-invariants) — `Session.token_digest`, `Session.account_id`, `Session.created_at`, `Session.expires_at`, `Session.revoked_at`.
- [ ] T009 [P] Define typed role catalog and seed values in `src/lib/shared/roster.ts` and `db/migrations/002_advisors.sql` from the AI contract (FR-005, FR-008). [data-model.md](data-model.md#records-and-invariants) — `Advisor.code`, `Advisor.display_name`, `Advisor.perspective`, `Advisor.prompt_version`.
- [ ] T010 [P] Define strict request, snapshot, error and event schemas in `src/lib/shared/contracts.ts` per the web contract, including nullable target and outcome variants. Validate browser request UUIDs separately from server resource IDs and reject malformed keys. Accept role codes through an injected roster validator.
- [ ] T011 [P] Build an isolated harness with two identities, scripted counts, delayed proposals, interleaved streams and a shared controlled clock in `tests/fixtures/harness.ts` and `tests/fixtures/providers.ts`. Keep the real database clock available for lock tests.
- [ ] T012 Create ownership, activity ordering, confirmation replay keys, immutable membership and deferred panel checks in `db/migrations/003_conversations.sql` (FR-002, FR-003, FR-006). [data-model.md](data-model.md#records-and-invariants) — `Conversation.id`, `Conversation.owner_id`, `Conversation.confirmation_id`, `Conversation.confirmation_hash`, `Conversation.problem`, `Conversation.customer`, `Conversation.idea`, `Conversation.confirmed_at`, `Conversation.last_activity_at`, `Conversation.read_only_at`, `Conversation.latest_sequence`, `Conversation.model_profile`. [data-model.md](data-model.md#records-and-invariants) — `PanelMember.conversation_id`, `PanelMember.slot`, `PanelMember.advisor_code`, `PanelMember.prompt_version`.
- [ ] T013 Create the circular reply reference after both tables exist, same-conversation foreign keys, deferred outcome counts, uniqueness and job/deadline indexes in `db/migrations/004_rounds.sql` (FR-007, FR-008, FR-009, FR-010, FR-011). [data-model.md](data-model.md#records-and-invariants) — `Round.id`, `Round.conversation_id`, `Round.sequence`, `Round.send_id`, `Round.payload_hash`, `Round.owner_text`, `Round.reply_outcome_id`, `Round.accepted_at`, `Round.deadline`, `Round.settled_at`, `Round.revision`. [data-model.md](data-model.md#records-and-invariants) — `Outcome.id`, `Outcome.conversation_id`, `Outcome.round_id`, `Outcome.slot`, `Outcome.state`, `Outcome.partial_text`, `Outcome.final_text`, `Outcome.failure_code`, `Outcome.claimed_at`, `Outcome.finished_at`, `Outcome.provider_request_id`.
- [ ] T014 [P] Exercise clean and repeat migration, invalid relationships, duplicate slots, concurrent pending rounds and incomplete transaction rollback in `tests/integration/schema.test.ts`. Seed known private transcripts and three proposal fixtures in `tests/fixtures/history.ts`.
- [ ] T015 [P] Implement safe error envelopes, exact-origin and media checks, private cache headers and redacted request correlation in `src/lib/server/http.ts` and `src/core/telemetry.ts` (FR-002).
- [ ] T016 [P] Build keyboard focus styles, associated field errors and a queued status region separate from streamed content in `src/app.css`, `src/lib/components/FieldError.svelte` and `src/lib/components/Status.svelte` (NFR-001).
- [ ] T017 Run the migration and fixture smoke checks with `tests/integration/schema.test.ts` and `tests/fixtures/harness.ts`. Require six seeded roles, no partial records and isolation from production configuration.

**Checkpoint**: All stories require the foundation. No production provider credentials are needed for deterministic suites.

## Phase 3: User Story 2 — Access private discussion history (P1)

**Goal**: Sign in, recover the owner's discussions and prohibit cross-account access.
**Independent test**: Use accounts A and B and seeded history without AI calls.
A recovers exactly two discussions, B sees only one, and denied requests expose
no private content or changes. Recheck sends and streams once US1 supplies them.

### Tests for User Story 2

- [ ] T018 [P] [US2] Write login, callback, cancelled authorization, session rotation, expiry, replay and logout contract cases in `tests/contract/auth.test.ts` (FR-001, AT-06, AT-08, TC-002).
- [ ] T019 [P] [US2] Write list and detail contracts for authorized, signed-out, unknown and foreign IDs in `tests/contract/history.test.ts` (FR-002, FR-003, AT-06, AT-07).
- [ ] T020 [P] [US2] Write first and returning sign-in, empty history, exact transcript recovery and keyboard navigation journeys in `tests/e2e/history.spec.ts` (FR-001, FR-002, FR-003, NFR-001, AT-06, AT-07, AT-08, AT-27, SC-003).

### Implementation for User Story 2

- [ ] T021 [US2] Implement Google authorization code exchange, browser-bound state, PKCE, nonce, token verification, attempt cleanup and identity upsert in `src/lib/server/google.ts` using the web contract (FR-001, TC-002).
- [ ] T022 [US2] Issue, rotate, hash and revoke session cookies in `src/lib/server/session.ts`. Resolve the session in `src/hooks.server.ts` and declare locals in `src/app.d.ts`. Require the current owner for nested resource lookups in `src/lib/server/ownership.ts` (FR-001, FR-002).
- [ ] T023 [P] [US2] Expose Google initiation, callback redirects, retry and sign-out in `src/routes/auth/google/+server.ts`, `src/routes/auth/google/callback/+server.ts`, `src/routes/auth/logout/+server.ts` and `src/routes/+page.svelte` (FR-001, NFR-001).
- [ ] T024 [P] [US2] Implement owner-scoped list and ordered detail snapshots including empty transcripts, failures, saved reply references and current round state in `src/core/history.ts`. Exclude private provider fields (FR-002, FR-003).
- [ ] T025 [US2] Implement authenticated list and detail GETs in `src/routes/api/conversations/+server.ts` and `src/routes/api/conversations/[id]/+server.ts` with safe missing-resource responses (FR-002, FR-003).
- [ ] T026 [US2] Build the protected page layout, sign-out control, empty and populated history, new-discussion link and read-only transcript view in `src/routes/conversations/+layout.server.ts`, `src/routes/conversations/+layout.svelte`, `src/routes/conversations/+page.svelte`, `src/routes/conversations/[id]/+page.svelte` and `src/lib/components/Transcript.svelte`. Use keyboard controls and plain text (FR-001, FR-002, FR-003, NFR-001).
- [ ] T027 [US2] Run the US2 contracts and `npm run test:e2e:history` for `tests/e2e/history.spec.ts` with scripted identities and seeded transcripts. Require no worker build or process. Record AT-06, AT-08, the history portion of AT-27 and exact account and transcript comparisons in `reports/us2.md`. Mark AT-07 and SC-003 partial for list and detail access only. Defer creation, send and stream authorization to T054.

**Checkpoint**: Seeded private history is independently reviewable. New discussion creation follows in US1.

## Phase 4: User Story 1 — Choose a panel and discuss an idea (P1, MVP)

**Goal**: Move from three intake answers to a fixed panel and independent streamed advice.
**Independent test**: Use a signed-in fixture and the campus lunch example. Confirm
both panel paths, reopen an empty conversation, then collect twelve attributed
answers across the two AT-05 discussions. Exercise failure and recovery without
a reply target. Complete the targeted variants in US3.

### Tests for User Story 1

- [ ] T028 [P] [US1] Write intake and Convener contracts for exact prompts, blank and grapheme boundaries, evidence, invalid outputs, cancellation and delayed delivery in `tests/contract/recommendations.test.ts` (FR-004, FR-005, AT-01, AT-02, AT-14, AT-24, AT-26).
- [ ] T029 [P] [US1] Cover signed-out creation denial, receipts, attemptId binding, malformed keys, lost confirmation responses, owner-scoped replay, changed-panel conflicts, forged receipts, duplicate roles, substitutions, capacity equality, insufficient capacity and unavailable counts in `tests/contract/confirmation.test.ts` (FR-002, FR-003, FR-006, FR-007, AT-03, AT-04, AT-07, AT-16, AT-17, AT-25).
- [ ] T030 [P] [US1] Write round POST and stream contracts for malformed sendId, cross-account key reuse, foreign access denial, revocation, cumulative snapshots, reconnects and duplicate revisions in `tests/contract/rounds.test.ts` (FR-002, FR-007, FR-009, AT-07, AT-12, AT-20, AT-21).
- [ ] T031 [P] [US1] Write admission, lost-response recovery, concurrent and post-settlement same-key replay, changed-payload conflicts, fresh-key repeated text, two-tab race, exact-fit, exhausted and unavailable count cases in `tests/integration/admission.test.ts` (FR-007, AT-12, AT-17, AT-22, AT-23).
- [ ] T032 [P] [US1] Cover independent role inputs, model settings, exact count-to-generation parity and malformed provider output in `tests/unit/advisors.test.ts` (FR-008, FR-009, AT-05, AT-13, AT-19, TC-003).
- [ ] T033 [P] [US1] Write worker restart, claimed-job loss, partial failures, 59/60/61-second boundaries and real held-lock cases in `tests/integration/worker.test.ts` (FR-009, AT-13, AT-18, AT-20, AT-21).
- [ ] T034 [P] [US1] Write Playwright setup journeys including network delays both ways, fresh retry, locked answers, restart, abandoned setup, substitutions and first-send capacity recovery in `tests/e2e/setup.spec.ts` (FR-003, FR-004, FR-005, FR-006, FR-007, AT-01, AT-02, AT-03, AT-04, AT-14, AT-16, AT-17, AT-24, AT-25, AT-26, AT-27, SC-001).
- [ ] T035 [P] [US1] Write ordinary discussion journeys for progressive delivery, blocked sends, restored rounds, failed slots, exhausted capacity and editable drafts in `tests/e2e/discussion.spec.ts` (FR-003, FR-007, FR-008, FR-009, AT-05, AT-12, AT-13, AT-18, AT-20, AT-21, AT-22, AT-23, AT-27, SC-002).

### Implementation for User Story 1

- [ ] T036 [P] [US1] Implement verbatim FR-004 prompts, grapheme counting before trimming, blank detection and field-level errors shared by browser and server in `src/lib/shared/intake.ts` (NFR-001).
- [ ] T037 [P] [US1] Build the server-only OpenAI client and pinned profile in `src/core/openai.ts` with explicit input budget, disabled retries, truncation and provider storage, isolated requests and abort support per the AI contract (FR-005, FR-008, TC-003).
- [ ] T038 [P] [US1] Implement signed owner/session-bound recommendation receipts and canonical payload hashes in `src/lib/server/receipts.ts` (FR-002, FR-005, FR-006).
- [ ] T039 [US1] Implement strict Convener schema and validation against original intake excerpts and the six-role catalog in `src/core/convener.ts`. Expose authenticated POST, disconnect cancellation, receipt issuance and safe failures in `src/routes/api/recommendations/+server.ts` (FR-004, FR-005).
- [ ] T040 [US1] Build per-slot projections using versioned prompts, intake, all owner messages and only that advisor's successful history in `src/core/projection.ts`. Reserve the current-target input for US3. Exclude notices and peer text (FR-008).
- [ ] T041 [US1] Implement shared minimum and proposed-message counts outside locks in `src/core/capacity.ts`. Count exact projected inputs, distinguish equality, insufficient initial room, full history, oversize and transient failure, and never truncate or summarize (FR-006, FR-007).
- [ ] T042 [US1] Implement confirmation replay lookup before counts, receipt and trio validation, profile pinning, post-count revalidation and atomic insert in `src/core/confirm.ts`. Add POST to `src/routes/api/conversations/+server.ts` with the web contract's 201/200/409/422/503 outcomes (FR-003, FR-006, FR-007).
- [ ] T043 [US1] Implement transient setup and attempt lifecycle in `src/lib/components/setup-state.ts`. Generate a fresh browser attemptId for each valid submission or recommendation retry. Use the successful attemptId as confirmationId and reuse it for unchanged confirmation retries. Start a new 30-second monotonic timer at the moment the owner submits valid intake or manually retries, immediately before dispatching the request. Include both outbound and return network delays. Reject recommendations and receipts received at or after the deadline or belonging to abandoned attempts. Preserve recommendations received before the deadline without imposing a confirmation deadline. Lock proposed intake through receipt renewal and clear on restart, exit, session loss or page restoration (FR-003, FR-004, FR-005, FR-006). [data-model.md](data-model.md#records-and-invariants) — `Setup.attempt_id`, `Setup.problem`, `Setup.customer`, `Setup.idea`, `Setup.recommendations`, `Setup.receipt`, `Setup.selected_codes`.
- [ ] T044 [US1] Build the intake, panel editor and confirmation flow in `src/routes/conversations/new/+page.svelte` and `src/lib/components/PanelPicker.svelte`. Show reasons, refresh three alternatives per swap, announce both names, support keyboard restart and preserve setup on count failures. Offer swaps or blank restart on insufficient room (FR-004, FR-005, FR-006, FR-007, NFR-001).
- [ ] T045 [US1] Implement ordered conditional writes, provisional text clearing, terminal immutability, revision notifications and third-outcome settlement in `src/core/outcomes.ts`. Compare the database wall clock under all locks immediately before finalization. Assign expired jobs the original deadline and ignore late data (FR-009).
- [ ] T046 [US1] Implement deadline reconciliation and post-settlement minimum checks in `src/core/recovery.ts`. Recheck the settled sequence before recording permanent exhaustion, retry unknown capacity on access and reconcile reads in `src/core/history.ts` (FR-003, FR-007, FR-009).
- [ ] T047 [US1] Build admission in `src/core/admission.ts`. Authorize the owner and look up sendId within the conversation before new admission checks. Return the original round on an identical replay or 409 on changed payload, including under lock. Reconcile expiry, validate text and sequence, reject pending or read-only sends and initially reject non-null targets. Count before locking, revalidate under lock, then atomically create one round and three jobs with the original acceptance time (FR-002, FR-007, FR-009).
- [ ] T048 [US1] Implement authenticated round POST in `src/routes/api/conversations/[id]/rounds/+server.ts` with the web contract's snapshot, events URL, replay and error envelopes. Enforce ownership again after counting (FR-002, FR-007).
- [ ] T049 [P] [US1] Implement independent OpenAI delta consumption, completion reconciliation, refusals, interrupted streams and safe request ID evidence in `src/core/generate.ts` (FR-008, FR-009, TC-003).
- [ ] T050 [P] [US1] Build the owner-authorized SSE endpoint in `src/routes/api/conversations/[id]/rounds/[roundId]/events/+server.ts` and `src/lib/server/events.ts`. Subscribe before snapshot, reconcile missed events and expiry, heartbeat, reauthorize each emission and detach listeners on disconnect (FR-002, FR-003, FR-009).
- [ ] T051 [US1] Implement the supervised worker in `worker/main.ts` and `worker/claims.ts`. Claim queued jobs by deadline using SKIP LOCKED, commit before parallel calls, sweep at startup and expiry, abort timed-out work and never replay a running job (FR-008, FR-009).
- [ ] T052 [US1] Implement cumulative per-round snapshot replacement, stale revision suppression, reconnect, settlement refresh and revoked-session cleanup in `src/lib/components/round-stream.ts` (FR-002, FR-003, FR-009).
- [ ] T053 [US1] Integrate the empty transcript, ordinary composer, draft correction, uncertain-send reconciliation, pending controls, attributed streams and read-only recovery in `src/routes/conversations/[id]/+page.svelte`, `src/lib/components/Composer.svelte` and `src/lib/components/Transcript.svelte`. Generate a new browser sendId for each intentional send or edited rejected draft. Resolve uncertain sends against history before replacement and retry only with unchanged payload and key. Announce start, every named outcome and updated availability without speaking fragments (FR-007, FR-008, FR-009, NFR-001).
- [ ] T054 [US1] Run US1 suites and the full profile (`npm run test:e2e`) with the implemented worker, including `tests/e2e/history.spec.ts`, `tests/e2e/setup.spec.ts` and `tests/e2e/discussion.spec.ts`. Rerun list and detail access checks. Verify signed-out creation denial with `tests/contract/confirmation.test.ts` and unauthorized sends, streams and revocation during streaming with `tests/contract/rounds.test.ts`. Record complete deterministic AT-07 and SC-003 evidence in `reports/us1.md` alongside SC-001, SC-002, ordinary-message AT-27 and the real deadline race. Reserve targeted checks for US3 and live evidence for Phase 6.

**Checkpoint**: A signed-in owner can save and resume a fixed panel discussion and receive ordinary advice. Targeted follow-up is still pending.

## Phase 5: User Story 3 — Follow up on one advisor's point (P2)

**Goal**: Let an owner direct the next round to one eligible response while preserving independent advisor histories.
**Independent test**: Seed the three AT-09 proposals. Run each selection from
the same starting state. All nine answers must name the selected proposal and
give a drawback of that proposal from the answering role's perspective.

### Tests for User Story 3

- [ ] T055 [P] [US3] Write contract cases for current, stale, failed, pending, foreign, exhausted and replayed targets in `tests/contract/targets.test.ts` (FR-010, FR-011, AT-09, AT-11, AT-12, AT-13, AT-22).
- [ ] T056 [P] [US3] Capture per-slot input histories and compare target counts to generated inputs in `tests/integration/target-context.test.ts`. Cover author deduplication, next-turn isolation, stale retry and count failures (FR-007, FR-008, FR-011, AT-09, AT-19, AT-23).
- [ ] T057 [P] [US3] Write browser cases for selecting, replacing, clearing, reopening across sign-ins, eligibility after failures and retained drafts in `tests/e2e/replies.spec.ts` (FR-010, FR-011, NFR-001, AT-09, AT-10, AT-11, AT-12, AT-13, AT-15, AT-21, AT-22, AT-23, AT-27, SC-004).

### Implementation for User Story 3

- [ ] T058 [US3] Resolve eligible response IDs from the latest settled round in `src/core/targets.ts`. Enforce ownership, same conversation, successful outcome and open state. Preserve historical references independently of eligibility (FR-010, FR-011). [data-model.md](data-model.md#records-and-invariants) — `Round.reply_outcome_id`, `Outcome.id`, `Outcome.state`.
- [ ] T059 [US3] Extend `src/core/projection.ts` and `src/core/capacity.ts` with the selected author's name and exact answer for this round only. Annotate its original occurrence for its author and omit past annotations on subsequent turns (FR-007, FR-008, FR-011).
- [ ] T060 [US3] Replace the temporary target rejection in `src/core/admission.ts` with preflight and locked validation. Compare the target in committed replay hashes before eligibility checks. Revalidate uncommitted retries, persist the reference and reject stale targets without creating work. In `src/lib/components/Composer.svelte` start a fresh sendId when the target changes after rejection (FR-007, FR-010, FR-011).
- [ ] T061 [US3] Integrate eligible answer controls and persistent references in `src/lib/components/Transcript.svelte` and `src/lib/components/Composer.svelte`. Announce selection, replacement and clearing. Keep valid targets on draft or count rejection, clear after acceptance and disable targeting during pending or read-only states (FR-010, FR-011, NFR-001).
- [ ] T062 [US3] Run all target cases and ordinary-round regressions via `tests/e2e/replies.spec.ts` and `tests/integration/target-context.test.ts`. Record per-role input differences, cross-session evidence and the nine SC-004 verdicts for scripted answers in `reports/us3.md`.

**Checkpoint**: All three journeys are integrated. Scripted evidence alone cannot establish live provider quality.

## Phase 6: Polish and cross-cutting verification

**Goal**: Validate the complete application against the contracts, accessibility requirements and technology constraints.

- [ ] T063 [P] Finalize redacted measurements for queue age, first visible text, admission latency, timeouts, reconnects, failure categories and throughput in `src/core/telemetry.ts` and `src/lib/components/round-stream.ts`. Exercise simultaneous owners in `tests/integration/operations.test.ts` and reject private content in logs (FR-002, FR-009).
- [ ] T064 [P] Document supervised services, migrations before startup, HTTPS origin, unbuffered streaming, proxy timeouts and restricted backup access in `docs/operations.md`. Update `specs/001-validate-ideas/quickstart.md` to match the delivered scripts and configuration.
- [ ] T065 [P] Prepare a keyboard-only journey and status assertion suite in `tests/e2e/accessibility.spec.ts` covering every NFR-001 event, simultaneous outcomes, failed fields, visible focus, retry controls and silent fragments (AT-27).
- [ ] T066 [P] Prepare opt-in live provider fixtures and evidence templates in `tests/live/providers.ts` and `tests/live/evidence.md`. Validate profile access, minimum fixture, effective input ceiling, streaming and request attribution without exposing secrets (TC-002, TC-003).
- [ ] T067 Follow `specs/001-validate-ideas/quickstart.md` from a clean database. Run check, production build, TypeScript route inspection and all four deterministic suites. Record AT-01 through AT-27 results, schema rollback, isolation, recovery and SC-001 through SC-004 evidence in `reports/validation.md` (TC-001). Track manual and live portions separately.
- [ ] T068 Perform the full keyboard and screen reader exercise in `specs/001-validate-ideas/quickstart.md` with scripted services. Record browser and reader versions, each control, spoken status, visible error and absence of automatic fragment announcements in `reports/accessibility.md` (NFR-001, AT-27).
- [ ] T069 Run the Google checks in `specs/001-validate-ideas/quickstart.md` with dedicated identities. Document repeat authorization, stable ownership and zero unauthorized reads or changes in `reports/live-google.md` (TC-002, FR-001, FR-002, AT-06, AT-07, SC-003).
- [ ] T070 Run the OpenAI checks in `specs/001-validate-ideas/quickstart.md` with synthetic inputs. Accept any valid recommended trio in each live run. In `reports/live-openai.md`, record each redacted recommendation request ID, proposed panel, confirmed panel and responding advisors. For the substitution run, record replacement options before and after the swap. Require the confirmed panel to match the owner's choice and exactly those three advisors to answer once each in both runs. Reference the deterministic AT-03 results for the fixed trio. Also record the twelve redacted AT-05 generation IDs, role-topic scores, risk, alternative, action and nine individually scored targeted drawbacks (TC-003, AT-02, AT-03, AT-05, AT-09, SC-001, SC-002, SC-004).
- [ ] T071 Reconcile `reports/validation.md` against `specs/001-validate-ideas/plan.md` and the story reports. Record revision, date, environment, expected and observed outcomes, and verdict per ID. Resolve failures and rerun affected cases. Leave any skipped or blocked verification open.

## Dependencies and execution order

```text
Setup T001–T006 → Foundation T007–T017 → US2 T018–T027
  → US1 T028–T054 → US3 T055–T062 → Final verification T063–T071
```

- US2 supplies trusted identity and history. Its seeded acceptance checks require no live AI.
- US1 uses US2's owner checks and transcript shell. Implement the initial capacity check before confirmation, then reuse it for sends. Rerun history checks against actual rounds.
- US3 extends admission and projection together. Verify ordinary projections still exclude previous targets. Use seeded conversations for repeatable selection tests.
- For every story, complete its test-writing group and observe the expected failures before starting its implementation group. Shared-file edits follow task order.

### Parallel examples

| Story | Independent work after prerequisites | Join before |
|---|---|---|
| US2 | T018–T020 cover identity and history. After T022, T023 and T024 split routes from queries. | T021 and T025 respectively |
| US1 | T028–T035 cover contracts, database and browser cases. T036–T038 separate input, provider and receipt code. T049 and T050 separate generation from event delivery. | T036, T039 and T051 respectively |
| US3 | T055–T057 cover target validation, isolated context and browser controls in separate suites. | T058 |

## Implementation strategy

Deliver the two P1 stories through T054 for the first usable MVP. Demonstrate
Google sign-in, private history, intake, panel selection, streamed discussion and
recovery. US2 alone is a useful identity and history checkpoint with fixtures.
US3 completes the brief. Phase 6 validates the integrated result.

## Notes

Use the plan's requirement matrix for the full scenario-to-requirement mapping.
Record evidence against each scenario ID even when a shared test covers multiple
requirements. Keep private traces and secrets out of commits. A missing live
credential or unavailable screen reader leaves the corresponding task unchecked.
