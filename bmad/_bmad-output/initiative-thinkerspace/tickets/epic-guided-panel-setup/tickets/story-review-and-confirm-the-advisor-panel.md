---
id: 2
type: story
title: "Review and confirm the advisor panel"
parent: epic-guided-panel-setup
covers: [E02-REQ-01, E02-REQ-12, E02-REQ-13, E02-REQ-14, E02-REQ-15, E02-REQ-16, E02-REQ-17, E02-REQ-18, E02-REQ-19, E02-REQ-20, E02-REQ-21, E02-REQ-22]
okrs: [OKR-1]
invariants: [INV-1, INV-2]
context: [_bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#component-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/wireframes/thinkerspace.html#setup, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access, _bmad-output/initiative-thinkerspace/tickets/epic-account-access/tickets/story-use-the-signed-in-account-on-protected-surfaces.md, _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md#panel-size, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-3--confirmed-membership, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#coupling-radar, _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#e02-guided-panel-setup]
after: [1, '1.2']
refined: true
hitl: false
risk: high
---

# Review and confirm the advisor panel

## Description

A signed-in user keeps or changes the recommendation and confirms three advisors. The confirmed conversation carries the intake and selected advisors into Panel Discussion.

## Requirements

- **E02-REQ-01 — Owned setup.** If the session does not own the setup, then Thinkerspace shall refuse confirmation.
- **E02-REQ-12 — Edit membership.** Before panel confirmation, Thinkerspace shall let the user replace selected roles with other roles from the approved roster.
- **E02-REQ-13 — Selection count.** While the user reviews or edits the panel, Thinkerspace shall display the current selection count.
- **E02-REQ-14 — Confirm availability.** While awaiting the user's panel choice, Thinkerspace shall enable **Confirm panel** only when three roles are selected.
- **E02-REQ-15 — Confirmation validation.** If confirmation names a duplicate, unknown, or wrong number of roles, then Thinkerspace shall refuse to confirm the conversation.
- **E02-REQ-16 — Confirmation progress.** While panel confirmation is pending, Thinkerspace shall show progress in text.
- **E02-REQ-17 — Duplicate confirmation.** While a confirmation is pending, Thinkerspace shall block a second use of the confirmation action.
- **E02-REQ-18 — Confirmation recovery.** If the connection drops before the confirmation result is known, Thinkerspace shall automatically check the outcome for the same owned setup when the connection returns and open the original conversation if the save succeeded. If the save failed, Thinkerspace shall restore the confirmation action.
- **E02-REQ-19 — Selection retention.** If panel confirmation fails, then Thinkerspace shall retain the selected roles.
- **E02-REQ-20 (OKR-1) — Confirmed conversation.** When confirmation succeeds, Thinkerspace shall save the owned conversation ID, the locked intake from the same setup, the three confirmed advisor IDs, and the panel confirmation time. Make the intake and panel available to Panel Discussion and the idea answer and confirmation time available to Conversation History.
- **E02-REQ-21 — Discussion gate.** If the conversation lacks saved confirmation, then Thinkerspace shall deny discussion entry.
- **E02-REQ-22 — Discussion handoff.** When confirmation succeeds, Thinkerspace shall hand off to the discussion entry for that conversation.

## Invariants & Boundaries

- INV-1 — Conversation ownership.
- INV-2 — Confirmed panel.
- This story consumes the validated recommendation and protected session. Panel Discussion owns the composer and advisor replies.

## Verification

| Case | Input | Expected result | Check |
| --- | --- | --- | --- |
| E02-REQ-01, E02-REQ-21 | Signed-out or foreign account tries to read or confirm setup. Owner tries to open discussion before confirmation. | Setup access is denied to the signed-out and foreign callers. Unconfirmed discussion remains unavailable. | Integration check |
| E02-REQ-12–15 | Deselect one advisor, then select another. Submit wrong-count, duplicate, and unknown IDs separately. | Selection count updates and the action is available at three. Invalid confirmation is refused by the server with no confirmed conversation. | Browser and integration check |
| E02-REQ-16–19, E02-REQ-21 | Delay confirmation, repeat the same action, and simulate a failed save | Progress appears. Duplicate submissions cannot create extra conversations. A failed save leaves discussion closed, keeps the selection, and restores the action. | Browser and persistence check |
| E02-REQ-17–20, E02-REQ-22 | Drop the response after confirmation commits and let the connection return with the setup page open. Separately drop the response to a failed save. | After a committed save, the browser automatically opens the original conversation ID with the confirmed panel and exactly one saved conversation for that setup. After a failed save, the browser keeps the selections and restores confirmation. | Failure injection, browser, and persistence check |
| E02-REQ-20 (OKR-1), E02-REQ-22 | Confirm the recommendation unchanged, then confirm another setup with a swapped role | Each path yields one saved owned conversation with its original intake and exactly the three selected IDs. The discussion entry receives that conversation ID. | Observe both confirmation paths and inspect the server handoff |

Verify: Confirm the recommendation unchanged in one setup and swap an advisor in another. Verify the saved handoff and that invalid or failed confirmation leaves discussion unavailable.

## References

- parent — _bmad-output/initiative-thinkerspace/tickets/epic-guided-panel-setup/epic-guided-panel-setup.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#component-patterns
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/wireframes/thinkerspace.html#setup
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access
- parent contract — _bmad-output/initiative-thinkerspace/tickets/epic-account-access/tickets/story-use-the-signed-in-account-on-protected-surfaces.md
- parent contract — _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md#panel-size
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-3--confirmed-membership
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#coupling-radar
- PRD — _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#e02-guided-panel-setup

## Notes

- High risk because confirmation establishes the roster and intake for all discussion turns. Also check a failure between membership and intake writes leaves no partially confirmed record.
- Verify the handoff with a test consumer before the Panel Discussion epic delivers the discussion page and composer. Use the saved state for the integrated first-send check.
