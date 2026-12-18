# Project Context

## Decisions

- The project is called Thinkerspace.
- On 2026-12-11, Thinkerspace adopted Constitution v1.0.0. Planning artifacts must
  cover every requirement accurately. All project artifacts must be consistent and
  admit only one reasonable interpretation. Every requirement must have objective
  pass/fail tests.
- Use the product brief and requirements coverage document for agreed scope and
  technology decisions. Treat the specification's assumptions as proposed defaults.
- The [2026-12-11 clarifications](specs/001-validate-ideas/spec.md#session-2026-12-11)
  settle reply eligibility (FR-010), panel size and substitutions (FR-005 and FR-006),
  the required intake wording and order (FR-004), and the advisor roster (FR-005,
  FR-006, and FR-008). The final decision on fixed membership is covered by FR-006
  and AT-16. The second review settles the initial conversation state in FR-007
  and AT-17, the advisor timeout in FR-009 and AT-18, and independent advisor
  context in FR-008, FR-011, and AT-19. Background completion and recovery are
  covered by FR-003, FR-009, and AT-20. See FR-007 through FR-010 and AT-21
  for progressive display and interaction during a round.
- The third review records the conversation limit in the [specification](specs/001-validate-ideas/spec.md)
  under FR-007, FR-010, and AT-22. See AT-23 for oversized draft recovery.
  FR-005 and AT-24 cover the Convener deadline and retry behavior.
  FR-003, FR-005, and AT-25 define when unconfirmed setup is discarded.
  FR-004 and AT-26 cover the per-answer intake limit and correction flow.

- The [implementation plan](specs/001-validate-ideas/plan.md) records the proposed
  technical design. Keep the brief's required technologies distinct from the
  implementation choices documented in Phase 0.

- CHK008 — [Pre-task clarification](specs/001-validate-ideas/spec.md#clarifications).
  At least six advisors are always available for selection. The current six roles
  leave three replacements before and after each swap (FR-005–006, AT-03).
  Convener failure remains a separate retry case (AT-14).
- CHK019 — [AT-09 and SC-004](specs/001-validate-ideas/spec.md#measurable-outcomes)
  require all nine replies to name the selection and give a drawback of it from
  the advisor's perspective. Comparisons are allowed. This test does not require
  drawbacks in ordinary conversation.
- CHK021 — [FR-006 and AT-25](specs/001-validate-ideas/spec.md) lock intake
  after a recommendation appears. Changing answers requires restarting with
  blank fields, no previous choices and a fresh recommendation.
- CHK025 — [FR-005 and AT-24](specs/001-validate-ideas/spec.md) count both
  network delays from valid submission or manual retry. The [browser](specs/001-validate-ideas/contracts/web.md#recommendation-deadline)
  rejects results at or after 30 seconds even if cancellation fails.
- I1 resolved in [T043](specs/001-validate-ideas/tasks.md) and
  [AT-24](specs/001-validate-ideas/spec.md#edge-cases). Invalid intake starts no timer.
- CHK026 — [FR-009 and AT-18](specs/001-validate-ideas/spec.md) use the
  [database clock under all required locks](specs/001-validate-ideas/data-model.md#validation-and-transitions).
  A check at or beyond 60 seconds times out even if the complete answer arrived earlier.
- CHK028 — [FR-007 and AT-23](specs/001-validate-ideas/spec.md) preserve the
  exact draft and eligible selection through temporary count failures. Manual
  retry rechecks both capacity and target eligibility.
- CHK033 — [NFR-001 and AT-27](specs/001-validate-ideas/spec.md#accessibility-requirements)
  cover keyboard access, visible focus, field errors and screen reader status
  announcements. Streamed fragments remain silent unless read on demand.
- CHK038 — [FR-006, FR-007 and AT-17](specs/001-validate-ideas/spec.md) require
  capacity for a minimal first message before saving. Offer substitutions or
  restart on insufficient capacity and preserve setup for retry on count failure.

- I2 and U2 resolved in [T004, T027 and T054](specs/001-validate-ideas/tasks.md)
  and the [verification profiles](specs/001-validate-ideas/quickstart.md#deterministic-checks).
  T027 supplies partial authorization evidence. T054 completes deterministic coverage.

- A1 resolved in the [request identifier lifecycle](specs/001-validate-ideas/contracts/web.md#request-identifier-lifecycle),
  [data model](specs/001-validate-ideas/data-model.md) and [replay checks](specs/001-validate-ideas/quickstart.md#request-identifier-and-replay-checks).
  See [tasks](specs/001-validate-ideas/tasks.md) for implementation and verification.

- I3 resolved in the [implementation sequence](specs/001-validate-ideas/plan.md#implementation-sequence-and-traceability).
  Follow the [task order](specs/001-validate-ideas/tasks.md#dependencies-and-execution-order).
  Seeded history precedes intake setup. T054 repeats history checks with the worker.

- A2 resolved in the [verification guide](specs/001-validate-ideas/quickstart.md),
  [SC-001 release check](specs/001-validate-ideas/plan.md) and [T070](specs/001-validate-ideas/tasks.md).
  Keep the fixed AT-03 fixture deterministic. Test acceptance and substitution
  against each actual live recommendation.

## Open Questions

- U1 (worker maintenance access) remains open in the cross-artifact review.
- U3 — Which [capacity outcome](specs/001-validate-ideas/contracts/ai.md#capacity) takes precedence when a minimum exceeds the limit and another count fails?

No outstanding questions from the [2026-12-11 comprehensive review](specs/001-validate-ideas/checklists/comprehensive.md).
All eight pre-task decisions are recorded. Implementation and live verification remain pending.

## Relevant Artifacts

- [Design decisions and sources](specs/001-validate-ideas/research.md)
- [Data model](specs/001-validate-ideas/data-model.md)
- [Web contract](specs/001-validate-ideas/contracts/web.md)
- [AI contract](specs/001-validate-ideas/contracts/ai.md)
- [Validation guide](specs/001-validate-ideas/quickstart.md)
- [Product brief](BRIEF.md)
- [Idea validation specification](specs/001-validate-ideas/spec.md)
- [Requirements coverage and technology checks](specs/001-validate-ideas/coverage.md)
- [Requirements quality checklist](specs/001-validate-ideas/checklists/requirements.md)
- [Thinkerspace Constitution](.specify/memory/constitution.md) defines the three
  principles, review criteria, and amendment process.
