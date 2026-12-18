---
id: 1
type: story
title: "Sign in with Google and return to the same account"
parent: epic-account-access
covers: [E01-REQ-01, E01-REQ-02, E01-REQ-03, E01-REQ-04, E01-REQ-05, E01-REQ-06]
okrs: [OKR-1]
invariants: [INV-1]
context: [_bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#information-architecture, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#explicitly-deferred-decisions, _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#e01-account-access]
after: []
refined: true
hitl: true
risk: high
---

# Sign in with Google and return to the same account

## Description

A person can sign in with Google, recover from an interruption, and return to the same account, with a session protected surfaces can reuse. The project owner provides authorized Google test access and observes both sign-ins.

## Requirements

- **E01-REQ-01 — Entry.** When a signed-out visitor opens the sign-in page, Thinkerspace shall display **Continue with Google**.
- **E01-REQ-02 (OKR-1) — New account.** When Google verifies a first-time identity, Thinkerspace shall start a signed-in session for a newly created account.
- **E01-REQ-03 (OKR-1) — Same account.** When Google verifies that identity in a fresh browser session, Thinkerspace shall start a session for the existing account.
- **E01-REQ-04 — Waiting.** While Google sign-in is pending, Thinkerspace shall display a progress message.
- **E01-REQ-05 — Interruption.** If the user cancels sign-in or Google sign-in fails, then Thinkerspace shall explain the interruption on the sign-in screen.
- **E01-REQ-06 — Recovery.** If the user cancels sign-in or Google sign-in fails, then Thinkerspace shall restore **Continue with Google**.

## Invariants & Boundaries

- INV-1 — Conversation ownership.
- The account session is the input to the protected-access story.

## Verification

| Case | Input | Expected result | Check |
| --- | --- | --- | --- |
| E01-REQ-01, E01-REQ-04 | Open sign-in and start with a delayed provider response | Google action is reachable by keyboard or touch. Progress appears as text and is announced without moving focus. | UI check |
| E01-REQ-02, E01-REQ-03 | Authorized Google test identity, first use and repeat in independent browser sessions | First sign-in creates one account. Repeat sign-in uses the same internal account ID. | Project owner observes both sign-ins and records non-sensitive evidence |
| E01-REQ-05, E01-REQ-06 | Cancel an attempt, then separately simulate provider failure | Each interruption displays a message, leaves the visitor signed out, and makes Google sign-in available again. | UI and session check |

Verify: Sign in with Google in two fresh browser sessions and compare the account identity. Observe pending feedback, then verify recovery after cancellation and a simulated provider failure.

## References

- parent — _bmad-output/initiative-thinkerspace/tickets/epic-account-access/epic-account-access.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#information-architecture
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#explicitly-deferred-decisions
- PRD — _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#e01-account-access

## Notes

- High risk because a broken sign-in blocks every protected feature. Also confirm the same account is available on a return sign-in after an app restart.
- Before scaffolding, record evidence for the demo host's Node support, persistent PostgreSQL connectivity, and request window with room for the advisor deadline plus app and database work. Fold Google configuration into this story.
