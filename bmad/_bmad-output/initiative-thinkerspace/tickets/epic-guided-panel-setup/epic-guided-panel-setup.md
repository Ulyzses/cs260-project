---
type: epic
title: Guided panel setup
parent: initiative-thinkerspace
covers: [E02, CAP-2]
okrs: [OKR-1]
invariants: [INV-1, INV-2]
sources:
  - _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md
  - _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md
  - _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md
  - _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md
companions:
  - _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md
  - _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md
  - _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md
refined: true
---

# Guided panel setup

## Description

A signed-in user can complete intake, review the Convener's recommendation, and confirm either that panel or an edited panel. This epic uses the identity from [Account access](../epic-account-access/epic-account-access.md) and provides the intake answers and confirmed panel to [Panel discussion](../epic-panel-discussion/epic-panel-discussion.md).

## Outcome

The user gives the Convener context about the idea and chooses the three advisors who will discuss it.

## OKRs

**OKR-1 — Technical feasibility.** Record the recommendation and confirmed membership for both the unchanged and edited panel paths. For one representative intake, record the project owner's reason why each recommended advisor fits the idea.

## Invariants

- **INV-1 — Conversation ownership.** Thinkerspace shall limit access to each conversation and its history to the signed-in account that owns it.
- **INV-2 — Confirmed panel.** Thinkerspace shall require the user to confirm the panel membership before the panel discussion starts.

## Requirements

- **E02-REQ-01 — Owned setup.** When a user reads or changes panel setup, Thinkerspace shall scope the operation to the signed-in account. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access)
- **E02-REQ-02 — Intake.** When a signed-in user chooses **New conversation**, Thinkerspace shall show the three approved intake questions in order. [Initiative](../../initiative-thinkerspace.md#intake-questions)
- **E02-REQ-03 — Complete intake.** If a required answer is blank, then Thinkerspace shall stop the recommendation request. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E02-REQ-04 — Field feedback.** If an intake answer is missing, then Thinkerspace shall show a required-answer message beside its field. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E02-REQ-05 — Recommendation input.** When valid intake is submitted, Thinkerspace shall lock the three answers for that owned setup and request a recommendation using those answers and the approved advisor roster. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-3--confirmed-membership)
- **E02-REQ-06 (OKR-1) — Recommendation result.** When the Convener returns three distinct roles from the approved roster, Thinkerspace shall show those roles as its recommendation. [Initiative](../../initiative-thinkerspace.md#advisor-roster)
- **E02-REQ-07 — Recommendation progress.** While the Convener works, Thinkerspace shall show progress in text. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E02-REQ-08 — Convener deadline.** If a recommendation remains pending after 30 seconds, then Thinkerspace shall treat the attempt as timed out. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-7--convener-and-advisor-deadlines)
- **E02-REQ-09 — Recommendation recovery.** If the Convener fails, refuses, times out, or returns invalid membership, then Thinkerspace shall offer another recommendation attempt. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ai-and-probabilistic-boundaries)
- **E02-REQ-10 — Intake retention.** If the recommendation attempt fails, then Thinkerspace shall use the submitted answers for any retry of that setup. Different answers require a new setup. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E02-REQ-11 — Review selection.** When the user reviews the recommendation, Thinkerspace shall preselect the recommended roles. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#component-patterns)
- **E02-REQ-12 — Edit membership.** Before panel confirmation, Thinkerspace shall let the user replace selected roles with other roles from the approved roster. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#component-patterns)
- **E02-REQ-13 — Selection count.** While the user reviews or edits the panel, Thinkerspace shall display the current selection count. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#component-patterns)
- **E02-REQ-14 — Confirm availability.** While awaiting the user's panel choice, Thinkerspace shall enable **Confirm panel** only when three roles are selected. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#component-patterns)
- **E02-REQ-15 — Confirmation validation.** If confirmation does not name exactly three distinct approved roles, then Thinkerspace shall reject it. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-3--confirmed-membership)
- **E02-REQ-16 — Confirmation progress.** While panel confirmation is pending, Thinkerspace shall show progress in text. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E02-REQ-17 — Duplicate confirmation.** While confirmation is pending, Thinkerspace shall prevent a duplicate confirmation. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E02-REQ-18 — Confirmation recovery.** If the connection drops before the confirmation result is known, Thinkerspace shall automatically check the outcome for the same owned setup when the connection returns and open the original conversation if the save succeeded. If the save failed, Thinkerspace shall restore the confirmation action. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E02-REQ-19 — Selection retention.** If panel confirmation fails, then Thinkerspace shall retain the selected roles. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E02-REQ-20 (OKR-1) — Confirmed conversation.** When the user successfully confirms a valid panel, Thinkerspace shall save the selected membership with the intake in the owned conversation. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-3--confirmed-membership)
- **E02-REQ-21 — Discussion gate.** While the panel lacks successful user confirmation, Thinkerspace shall keep discussion unavailable for that conversation. [Initiative](../../initiative-thinkerspace.md#invariants)
- **E02-REQ-22 — Discussion handoff.** When confirmation succeeds, Thinkerspace shall open the discussion for the confirmed conversation. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)

## Done when

- A signed-in user answers the three [approved intake questions](../../initiative-thinkerspace.md#intake-questions) in order. After intake, observe the Convener recommend a panel with members from the [six approved advisor roles](../../initiative-thinkerspace.md#advisor-roster).
- Confirm the recommended panel in one run and edit the membership before confirming in another. Observe exactly three advisors at confirmation in both runs.
- Verify that panel discussion starts only after confirmation and uses the confirmed membership and current conversation's intake answers.
- Verify that incomplete intake stops before the Convener call. Simulate timeout, refusal, and invalid output. Observe that the user can retry with their answers intact.
- Verify that an invalid or unsuccessful confirmation leaves discussion unavailable. On a failed save, observe that selections remain available for retry. Verify that a repeated submission cannot create a second confirmed conversation for the same setup.
- Drop the confirmation response after the save commits. When the connection returns, verify that the setup automatically opens the original saved discussion and that exactly one conversation exists for that setup.
- Verify that signed-out users and a second signed-in account cannot read or change another account's setup.

## Boundaries

- Guided panel setup owns intake, recommendation, membership editing, and confirmation. Panel discussion owns advisor replies and focused follow-ups.
- Panel confirmation follows the [approved panel size](../../initiative-thinkerspace.md#panel-size).
- Setup hands Panel discussion the owned conversation ID, its saved intake answers, and the three confirmed advisor IDs. Verify the saved handoff in this epic and the actual discussion entry and first send with Panel discussion.

## References

- [Parent initiative — Panel setup decisions](../../initiative-thinkerspace.md#epic-decisions)
- [PRD — Guided panel setup](../../prd-thinkerspace/prd-thinkerspace.md#e02-guided-panel-setup)
- [Shared UX — Intake, recommendation recovery, and panel confirmation](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns) · [Low-fidelity walkthrough](../../ux-system-thinkerspace/wireframes/thinkerspace.html#setup)
- [Shared architecture — Confirmed membership](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-3--confirmed-membership) · [Convener deadline](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-7--convener-and-advisor-deadlines)

## Notes

- Decision (2026-12-15). Approve both stories in the [story map](tickets/tickets.toml). Use the session from [protected access](../epic-account-access/tickets/story-use-the-signed-in-account-on-protected-surfaces.md) to collect intake and recommend a panel first. Then use the intake, recommendation, and protected session to confirm the panel and save the owned conversation for Panel Discussion.
- Panel setup resolves the model, prompt, and token ceilings before live demo calls. Route payloads and physical storage choices follow the [shared architecture checkpoints](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#explicitly-deferred-decisions).
