---
id: 2
type: story
title: "Continue when advisor replies are missing"
parent: epic-panel-discussion
covers: [E03-REQ-18, E03-REQ-19, E03-REQ-20, E03-REQ-21, E03-REQ-22, E03-REQ-23, E03-REQ-24, E03-REQ-25, E03-REQ-26, E03-REQ-27, E03-REQ-28, E03-REQ-29, E03-REQ-30, E03-REQ-31]
okrs: [OKR-1]
invariants: [INV-1, INV-2]
context: [_bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#component-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/wireframes/thinkerspace.html, _bmad-output/initiative-thinkerspace/tickets/epic-guided-panel-setup/tickets/story-review-and-confirm-the-advisor-panel.md, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-7--convener-and-advisor-deadlines, _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md#partial-replies, _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md#retry-when-no-advisors-reply]
after: [1, '2.2']
refined: true
hitl: false
risk: high
---

# Continue when advisor replies are missing

## Description

A user can continue after a partial turn, or retry the original turn or send a new message after zero replies. Recovery operates on the saved turns created by the panel send story.

## Requirements

- **E03-REQ-18 — Partial notice.** When a turn settles with one or two replies, Thinkerspace shall show the reply count and missing advisor names below the replies.
- **E03-REQ-19 (OKR-1) — Continue after partial.** When a partial turn settles, Thinkerspace shall allow a new message.
- **E03-REQ-20 — No-reply notice.** When the latest turn settles with zero replies, Thinkerspace shall show the approved notice beneath the original message.
- **E03-REQ-21 — Retry availability.** When a latest turn settles with zero replies, Thinkerspace shall make **Retry** available again.
- **E03-REQ-22 — Send after zero replies.** When a zero-reply turn settles, Thinkerspace shall allow a new message.
- **E03-REQ-23 — Same-turn retry.** When retry starts, Thinkerspace shall reconstruct the original message, advisor membership, and context for the same turn.
- **E03-REQ-23 — Same-turn retry.** When retry receives a valid reply, Thinkerspace shall place the reply under the original message.
- **E03-REQ-24 — Retry availability while pending.** While a retry is active, Thinkerspace shall disable **Retry**.
- **E03-REQ-25 — Older failed turn.** When a new turn is admitted after a zero-reply turn, Thinkerspace shall keep the earlier turn visible.
- **E03-REQ-26 — Retry expiry.** When a new turn is admitted, Thinkerspace shall remove Retry from the earlier turn.
- **E03-REQ-27 — Competing actions.** When Send and Retry compete from the same state, Thinkerspace shall admit only one attempt.
- **E03-REQ-28 — Stale action recovery.** If a send or retry is stale, then Thinkerspace shall return current discussion state before making any provider call.
- **E03-REQ-29 — Interrupted attempt recovery.** When the owner reconnects or reopens a pending discussion, Thinkerspace shall automatically refresh saved turn state through the owned discussion read until the turn settles, including at the saved deadline if it is still pending.
- **E03-REQ-29 — Interrupted attempt recovery.** If an interrupted attempt reaches its deadline, then Thinkerspace shall settle it with replies already saved within the window.
- **E03-REQ-30 — Unaccepted send.** If a send fails before acceptance, then Thinkerspace shall retain the composer input while the page remains open.
- **E03-REQ-31 — Connection feedback.** If a discussion action fails or the connection drops, then Thinkerspace shall show feedback by the affected action.

## Invariants & Boundaries

- INV-1 — Conversation ownership.
- INV-2 — Confirmed panel.
- Reuse the owned turn and committed panel from the send path. Retry remains a new attempt on the existing turn.

## Verification

| Case | Input | Expected result | Check |
| --- | --- | --- | --- |
| E03-REQ-18–19 (OKR-1) | Settle turns with one reply and two replies | Received replies remain grouped in their turn, the notice below shows the correct count and missing names, and the user can send another message. | Controlled provider and browser check |
| E03-REQ-20–24 | Settle with zero replies, then retry through another zero outcome, a partial outcome, and a complete outcome in separate runs | “No advisors could respond this turn. You can try again.” appears below the original message. Retry uses the original turn, message, three advisors, and context, with the same 60-second attempt limit. Send and Retry are disabled during the attempt. Zero restores both actions. Replies appear under the original message and partial uses the partial notice. | Compare saved turn ID, captured inputs, deadline, and browser states |
| E03-REQ-25–28 | Send a new message after zero replies. Separately race Send and Retry from the same state and redeliver the winning command. | Old turn stays visible without Retry. One action starts an attempt. Stale action receives current state without a provider call, and repeated delivery reuses the original result. | Concurrent integration and browser check |
| E03-REQ-29–31 | Interrupt before acceptance and after acceptance. Reconnect before and after the saved deadline with zero or some saved replies. When reconnecting before expiry, keep the discussion open past the deadline without refreshing or navigating. | Feedback appears by the action and an unaccepted draft remains. The page loads and updates saved state automatically, preserves timely replies, and restores eligible actions on settlement. Recovery creates no new attempt. | Failure injection and browser check |

Verify: Simulate partial and zero-reply turns, exercise Retry and a new Send, and verify that interruption or competing actions do not duplicate a turn or attempt.

## References

- parent — _bmad-output/initiative-thinkerspace/tickets/epic-panel-discussion/epic-panel-discussion.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#component-patterns
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/wireframes/thinkerspace.html
- parent contract — _bmad-output/initiative-thinkerspace/tickets/epic-guided-panel-setup/tickets/story-review-and-confirm-the-advisor-panel.md
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-7--convener-and-advisor-deadlines
- parent contract — _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md#partial-replies
- parent contract — _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md#retry-when-no-advisors-reply

## Notes

- High risk because a duplicate or stale attempt can change the transcript. Also simulate a late callback from an expired attempt after a later attempt begins.
- Apply the owned conversation and saved panel gates to Retry. Verify that a retry without the owner's session invokes no provider calls.
- Compare the original and retry attempts' frozen context and prompt version to verify that Retry reproduces the original inputs.
