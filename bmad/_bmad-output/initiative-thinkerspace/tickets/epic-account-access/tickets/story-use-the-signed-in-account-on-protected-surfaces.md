---
id: 2
type: story
title: "Use the signed-in account on protected surfaces"
parent: epic-account-access
covers: [E01-REQ-07, E01-REQ-08]
okrs: [OKR-1]
invariants: [INV-1]
context: [_bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access]
after: [1]
refined: true
hitl: false
risk: high
---

# Use the signed-in account on protected surfaces

## Description

A signed-in user reaches protected surfaces with the Thinkerspace account established by Google sign-in. A signed-out user is prompted to sign in before protected work runs.

## Requirements

- **E01-REQ-07 — Session identity.** When a protected read or mutation has a valid session, Thinkerspace shall pass the account ID resolved by that session.
- **E01-REQ-08 — Sign-in gate.** If a protected read or mutation lacks a valid session, then Thinkerspace shall stop it before the protected operation runs.
- **E01-REQ-08 — Signed-out entry.** When a signed-out visitor opens a protected page, Thinkerspace shall prompt the visitor to sign in with Google.

## Invariants & Boundaries

- INV-1 — Conversation ownership.
- Guided panel setup and Conversation history consume the session identity. Conversation history owns the release landing content and the integrated two-account conversation check.

## Verification

| Case | Input | Expected result | Check |
| --- | --- | --- | --- |
| E01-REQ-07 | Account A and account B each make a protected read and mutation | Each operation receives its own stable internal account ID. The two accounts resolve to distinct IDs. | Integration check with safe test operations |
| E01-REQ-08 | Protected page visit without a session | Sign-in prompt appears and the response exposes no protected data. | Browser check |
| E01-REQ-08 | Protected read and mutation without a valid session | Both operations stop at the sign-in gate. The read returns no protected data and the mutation changes no state. | Integration check |

Verify: Use two signed-in accounts and a signed-out browser to exercise a protected read and mutation. Confirm the signed-in operations use distinct account IDs and the signed-out operations are denied.

## References

- parent — _bmad-output/initiative-thinkerspace/tickets/epic-account-access/epic-account-access.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access

## Notes

- High risk because an incorrect identity boundary can grant access across accounts. Also verify that a session that has expired requires Google sign-in again.
