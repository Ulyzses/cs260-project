---
type: epic
title: Account access
parent: initiative-thinkerspace
covers: [E01, CAP-1]
okrs: [OKR-1]
invariants: [INV-1]
sources:
  - _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md
  - _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md
  - _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md
companions:
  - _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md
  - _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md
  - _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md
refined: true
---

# Account access

## Description

A person can create an account and return to Thinkerspace through Google sign-in. This epic provides the signed-in identity used by [Guided panel setup](../epic-guided-panel-setup/epic-guided-panel-setup.md) and [Conversation history](../epic-conversation-history/epic-conversation-history.md).

## Outcome

New users can sign in through Google, and returning users can access the same Thinkerspace account.

## OKRs

**OKR-1 — Technical feasibility.** Record observable evidence of account creation and a successful return sign-in to the same account.

## Invariants

- **INV-1 — Conversation ownership.** Thinkerspace shall limit access to each conversation and its history to the signed-in account that owns it.

## Requirements

- **E01-REQ-01 — Google sign-in.** When signed out, Thinkerspace shall offer **Continue with Google**. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#information-architecture)
- **E01-REQ-02 (OKR-1) — First sign-in.** When a Google identity signs in successfully for the first time, Thinkerspace shall create its account. [PRD](../../prd-thinkerspace/prd-thinkerspace.md#e01-account-access)
- **E01-REQ-03 (OKR-1) — Return sign-in.** When the same Google identity signs in again, Thinkerspace shall open the same account. [PRD](../../prd-thinkerspace/prd-thinkerspace.md#e01-account-access)
- **E01-REQ-04 — Pending sign-in.** While waiting for Google, Thinkerspace shall indicate sign-in progress in text. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E01-REQ-05 — Interrupted sign-in.** If Google sign-in is canceled or fails, then Thinkerspace shall show an interruption message. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E01-REQ-06 — Retry sign-in.** If Google sign-in is canceled or fails, then Thinkerspace shall make **Continue with Google** available again. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E01-REQ-07 — Protected identity.** When a signed-in user makes a protected request, Thinkerspace shall supply that user's internal account ID to the protected operation. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access)
- **E01-REQ-08 — Protected access.** If a protected request lacks a valid session, then Thinkerspace shall require sign-in before performing the operation. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns) · [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access)

## Done when

- A new user signs in through Google OAuth, and the project owner observes the new Thinkerspace account.
- In a fresh browser session, the project owner observes the same Google identity regain access to the same Thinkerspace account. Compare non-sensitive evidence of the internal account ID across both sign-ins.
- Observe sign-in progress, cancel an attempt, and retry from the sign-in page. Simulate a failed sign-in and verify the same recovery path.
- Exercise a protected read and mutation with valid sessions for two accounts and without a valid session. Verify identity resolution for each account and rejection before the protected operation for the unsigned caller.
- Verify cross-account conversation isolation in the integrated [Conversation history check](../epic-conversation-history/epic-conversation-history.md#done-when).

## Boundaries

- Google OAuth supplies authentication. Thinkerspace supplies the account identity used for conversation ownership.
- Account access supplies the signed-in entry and server-side identity boundary. Conversation history owns the release's default signed-in landing content and owned conversation lookup.
- Additional sign-in methods are outside the first release.

## References

- [Parent initiative — Account access](../../initiative-thinkerspace.md#capabilities)
- [PRD — Account access](../../prd-thinkerspace/prd-thinkerspace.md#e01-account-access)
- [Shared UX — Sign-in and protected entry states](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns) · [Visual roles](../../ux-system-thinkerspace/DESIGN.md)
- [Shared architecture — Account-scoped access](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access) · [Deferred technical choices](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#explicitly-deferred-decisions)

## Notes

- Account access verifies the demo host can run the SvelteKit Node app with persistent PostgreSQL and fit the 60-second advisor window plus application and database work before scaffolding. Host selection, auth integration, session expiry, and callback design are implementation decisions at the checkpoints in the [shared architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#explicitly-deferred-decisions).
- Decision (2026-12-15). Use a minimal signed-in surface to verify account access until Conversation history provides the release landing page.
- Decision (2026-12-15). Approve both stories in the [story map](tickets/tickets.toml). Prove Google sign-in first so protected reads and mutations can reuse its signed-in session.
