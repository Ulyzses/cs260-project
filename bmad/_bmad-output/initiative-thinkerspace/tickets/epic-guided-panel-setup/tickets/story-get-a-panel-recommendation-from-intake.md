---
id: 1
type: story
title: "Get a panel recommendation from intake"
parent: epic-guided-panel-setup
covers: [E02-REQ-01, E02-REQ-02, E02-REQ-03, E02-REQ-04, E02-REQ-05, E02-REQ-06, E02-REQ-07, E02-REQ-08, E02-REQ-09, E02-REQ-10, E02-REQ-11]
okrs: [OKR-1]
invariants: [INV-1, INV-2]
context: [_bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#component-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/wireframes/thinkerspace.html#setup, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access, _bmad-output/initiative-thinkerspace/tickets/epic-account-access/tickets/story-use-the-signed-in-account-on-protected-surfaces.md, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#information-architecture, _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md#intake-questions, _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md#advisor-roster, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ai-and-probabilistic-boundaries, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-7--convener-and-advisor-deadlines]
after: ['1.2']
refined: true
hitl: true
risk: high
---

# Get a panel recommendation from intake

## Description

A signed-in user answers three questions and reviews the Convener’s proposed advisors, with their answers available if they need to retry. The project owner supplies authorized OpenAI demo access and observes a live recommendation.

## Requirements

- **E02-REQ-01 — Owned setup.** When a signed-in user accesses setup, Thinkerspace shall use the account ID from the protected session.
- **E02-REQ-01 — Owned setup.** If setup belongs to another account, then Thinkerspace shall reject the operation without revealing setup details.
- **E02-REQ-02 — Intake.** When the signed-in user selects **New conversation**, Thinkerspace shall present the problem, ideal customer, and big idea questions in that order.
- **E02-REQ-03 — Complete intake.** If any required answer is blank, then Thinkerspace shall stop submission before calling the Convener.
- **E02-REQ-04 — Field feedback.** If a required answer is missing, then Thinkerspace shall associate the error with its field.
- **E02-REQ-04 — Field feedback.** If intake submission finds missing answers, then Thinkerspace shall focus the first incomplete field.
- **E02-REQ-05 — Recommendation input.** When intake passes validation, Thinkerspace shall lock the submitted answers for that owned setup and supply them and the six approved roles to the Convener.
- **E02-REQ-06 (OKR-1) — Recommendation result.** When the Convener returns a valid recommendation, Thinkerspace shall display the three validated advisor names.
- **E02-REQ-07 — Recommendation progress.** While the Convener works, Thinkerspace shall show progress in text.
- **E02-REQ-08 — Convener deadline.** If the Convener exceeds its 30-second window, then Thinkerspace shall end the attempt as a timeout.
- **E02-REQ-09 — Recommendation recovery.** If the Convener fails, refuses, times out, or returns invalid output, then Thinkerspace shall show feedback explaining that another attempt is available.
- **E02-REQ-09 — Recommendation retry.** If the recommendation attempt fails, then Thinkerspace shall offer a retry action.
- **E02-REQ-10 — Intake retention.** If the recommendation attempt fails, then Thinkerspace shall use the locked answers for any retry of that setup. Different answers require a new setup.
- **E02-REQ-11 — Review selection.** When review opens, Thinkerspace shall show the Convener's three recommended roles selected.

## Invariants & Boundaries

- INV-1 — Conversation ownership.
- INV-2 — Confirmed panel.
- Account Access supplies the protected session. This story hands the intake and validated recommendation to panel review without confirming the conversation.

## Verification

| Case | Input | Expected result | Check |
| --- | --- | --- | --- |
| E02-REQ-01 | Valid owner session, no session, and another account | Owner uses its own setup. Sign-in is required without a session. Other accounts receive unavailable with no setup details. | Protected read and mutation check |
| E02-REQ-02–04 | Start a new conversation, then omit a required answer | The three approved questions appear verbatim in order. Missing-field feedback appears by the field, focus reaches the first invalid field, and no provider call occurs. | Browser and fake provider check |
| E02-REQ-05–07, E02-REQ-11 | Submit complete intake with a delayed valid provider response | The Convener receives the three answers and the six-role roster. Progress is visible and announced. The three recommended roles are then preselected. | Provider capture and browser check |
| E02-REQ-08–10 | Simulate timeout, refusal, provider failure, malformed output, and unknown, duplicate, or wrong-count roles | A slow response times out at 30 seconds. Failed attempts produce no selectable recommendation. The answers remain ready for another attempt, and a subsequent valid response reaches review. | Fake provider and browser check |
| E02-REQ-05–06, E02-REQ-10 | After submitting valid intake, attempt to change the answers through the interface and setup request. Retry the setup, then start a new setup with different answers while an old result is delayed. | The original setup keeps its submitted answers in review and on retry. The new setup uses its own answers. The delayed result cannot overwrite its recommendation. | Browser, controlled provider, and setup integration check |
| E02-REQ-06 (OKR-1) | Authorized live demo call with one representative complete intake | A recommendation of three distinct approved roles is observable. The project owner records one short reason per recommended advisor grounded in the submitted intake. Multiple panel combinations can pass. Record the recommendation and safe usage and latency evidence. | Project owner observes and records the rationale during the demo |

Verify: Submit all three answers, observe three distinct approved advisors preselected, then simulate provider failures and verify retry with the same answers.

## References

- parent — _bmad-output/initiative-thinkerspace/tickets/epic-guided-panel-setup/epic-guided-panel-setup.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#component-patterns
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/wireframes/thinkerspace.html#setup
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access
- parent contract — _bmad-output/initiative-thinkerspace/tickets/epic-account-access/tickets/story-use-the-signed-in-account-on-protected-surfaces.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#information-architecture
- parent contract — _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md#intake-questions
- parent contract — _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md#advisor-roster
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ai-and-probabilistic-boundaries
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-7--convener-and-advisor-deadlines

## Notes

- High risk because invalid recommendations or stalled attempts block the start of every discussion. Also verify that a result arriving after the deadline cannot replace the outcome of a retry.
- Use a fake provider for failure cases. Apply the adopted server-only provider and tracing conventions before capturing demo evidence.
