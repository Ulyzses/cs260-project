---
type: epic
title: Panel discussion
parent: initiative-thinkerspace
covers: [E03, CAP-3, CAP-4]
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

# Panel discussion

## Description

A user with a confirmed panel receives role-grounded replies and can use any latest-turn reply to focus the panel's next response. This epic uses the intake and panel membership from [Guided panel setup](../epic-guided-panel-setup/epic-guided-panel-setup.md) and supplies the exchange and follow-up behavior used by [Conversation history](../epic-conversation-history/epic-conversation-history.md).

## Outcome

The user can compare the advisors' perspectives and ask the whole panel to explore a specific point.

## OKRs

**OKR-1 — Technical feasibility.** Record role-grounded quotes, advisor request traces, observed continuation after partial replies, and latest-reply selection during discussion and after reopening.

## Invariants

- **INV-1 — Conversation ownership.** Thinkerspace shall limit access to each conversation and its history to the signed-in account that owns it.
- **INV-2 — Confirmed panel.** Thinkerspace shall require the user to confirm the panel membership before the panel discussion starts.

## Requirements

- **E03-REQ-01 — Owned discussion.** Thinkerspace shall scope discussion reads and actions to the signed-in account that owns the conversation. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access)
- **E03-REQ-02 — Panel gate.** If saved panel confirmation is absent, then Thinkerspace shall keep discussion unavailable. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-3--confirmed-membership)
- **E03-REQ-03 — Discussion entry.** When a confirmed discussion opens, Thinkerspace shall show its advisor roles and a labeled composer. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E03-REQ-04 — Durable admission.** When Thinkerspace accepts a send, it shall save the user message, ordered turn, and attempt before calling advisors. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry)
- **E03-REQ-05 — Duplicate commands.** If a send or retry command is delivered again, then Thinkerspace shall return its original turn and attempt. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry)
- **E03-REQ-06 — Single active attempt.** Thinkerspace shall admit at most one active attempt per conversation. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry)
- **E03-REQ-07 — Parallel requests.** When an attempt starts, Thinkerspace shall call each of the three confirmed advisors independently and in parallel. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-7--convener-and-advisor-deadlines)
- **E03-REQ-08 — Advisor deadline.** Thinkerspace shall settle each attempt when all outcomes arrive or its 60-second advisor window ends. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-7--convener-and-advisor-deadlines)
- **E03-REQ-09 — Timely replies.** Thinkerspace shall save at most one valid reply per advisor per turn from the current attempt within its deadline. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry)
- **E03-REQ-10 — Labeled replies.** When replies are available, Thinkerspace shall group each role-labeled reply under its originating message. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#component-patterns)
- **E03-REQ-11 — Pending turn.** While an attempt is active, Thinkerspace shall show progress in text within its turn. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E03-REQ-12 — Send availability.** While an attempt is active, Thinkerspace shall disable **Send to panel**. [Initiative](../../initiative-thinkerspace.md#retry-when-no-advisors-reply)
- **E03-REQ-13 (OKR-1) — Allowed advisor context.** When preparing a request, Thinkerspace shall include current intake, user messages, that advisor’s prior replies, and explicitly selected reply targets. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context)
- **E03-REQ-14 (OKR-1) — Peer-reply isolation.** Thinkerspace shall exclude other advisors’ replies from a request unless the user explicitly selected them in that conversation. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context)
- **E03-REQ-15 (OKR-1) — Role-grounded reply.** On a successful turn, each advisor shall contribute a concrete observation or question about the idea grounded in their role. [PRD](../../prd-thinkerspace/prd-thinkerspace.md#e03-panel-discussion)
- **E03-REQ-16 (OKR-1) — Context evidence.** During the feasibility demo, Thinkerspace shall trace advisor request context provenance using source types and IDs. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#consistency-conventions)
- **E03-REQ-17 — Draft length and conversation capacity.** Thinkerspace shall enforce a 2,000-character draft limit for plain sends and focused follow-ups. If any confirmed advisor's request budget cannot accommodate a full 2,000-character draft, Thinkerspace shall persist a read-only state, keep the saved exchange readable, and block Send, focused follow-up, and Retry before provider invocation. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context)
- **E03-REQ-18 — Partial notice.** When a turn settles with one or two replies, Thinkerspace shall show the reply count and missing advisor names below the replies. [Initiative](../../initiative-thinkerspace.md#partial-replies)
- **E03-REQ-19 (OKR-1) — Continue after partial.** When a partial turn settles, Thinkerspace shall allow a new message. [Initiative](../../initiative-thinkerspace.md#partial-replies)
- **E03-REQ-20 — No-reply notice.** When the latest turn settles without replies, Thinkerspace shall show the approved zero-reply notice below its user message. [Initiative](../../initiative-thinkerspace.md#retry-when-no-advisors-reply)
- **E03-REQ-21 — Retry availability.** When the latest turn settles without replies, Thinkerspace shall offer **Retry** for that turn. [Initiative](../../initiative-thinkerspace.md#retry-when-no-advisors-reply)
- **E03-REQ-22 — Send after zero replies.** When a zero-reply turn settles, Thinkerspace shall allow a new message. [Initiative](../../initiative-thinkerspace.md#retry-when-no-advisors-reply)
- **E03-REQ-23 — Same-turn retry.** When Retry is accepted, Thinkerspace shall run a new attempt for the original turn with its original message, advisors, and context. [Initiative](../../initiative-thinkerspace.md#retry-when-no-advisors-reply)
- **E03-REQ-24 — Retry availability while pending.** While a retry is active, Thinkerspace shall disable **Retry**. [Initiative](../../initiative-thinkerspace.md#retry-when-no-advisors-reply)
- **E03-REQ-25 — Older failed turn.** When a new turn is accepted, Thinkerspace shall retain the previous zero-reply turn in the transcript. [Initiative](../../initiative-thinkerspace.md#retry-when-no-advisors-reply)
- **E03-REQ-26 — Retry expiry.** When a new turn is accepted, Thinkerspace shall end retry eligibility for the previous zero-reply turn. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry)
- **E03-REQ-27 — Competing actions.** When Send and Retry compete from the same observed state, Thinkerspace shall accept only the first eligible action. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry)
- **E03-REQ-28 — Stale action recovery.** If a send or retry is stale, then Thinkerspace shall return current discussion state before making any provider call. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry)
- **E03-REQ-29 — Interrupted attempt recovery.** On reconnect or reopening a pending discussion, Thinkerspace shall automatically refresh the owned discussion state through settlement, including at the saved attempt deadline if still pending, and restore the actions allowed by the settled state. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry)
- **E03-REQ-30 — Unaccepted send.** If a send fails before acceptance, then Thinkerspace shall retain the composer input while the page remains open. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E03-REQ-31 — Connection feedback.** If a discussion action fails or the connection drops, then Thinkerspace shall show feedback by the affected action. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E03-REQ-32 (OKR-1) — Latest-reply actions.** In a writable conversation, once the latest panel turn settles, Thinkerspace shall offer a follow-up action on every saved reply from that turn. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#component-patterns)
- **E03-REQ-33 — Visible selection.** When a reply is selected, Thinkerspace shall show its advisor role and excerpt above the composer. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#component-patterns)
- **E03-REQ-34 — Replace selection.** When the user selects a different reply, Thinkerspace shall replace the selection without clearing the draft. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#component-patterns)
- **E03-REQ-35 — Clear selection.** Before sending, Thinkerspace shall let the user clear the selected reply. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#component-patterns)
- **E03-REQ-36 — Active target.** Thinkerspace shall set an active reply target for a new message only when the user explicitly selects one. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context)
- **E03-REQ-37 — Invalid target.** If the target is stale or outside the owned conversation, then Thinkerspace shall reject it before calling any advisor. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context)
- **E03-REQ-38 (OKR-1) — Target for the panel.** When a targeted follow-up is accepted, Thinkerspace shall include that reply in each confirmed advisor’s request. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context)
- **E03-REQ-39 — Saved target.** When a targeted follow-up is accepted, Thinkerspace shall attach the selected reply to the user message that selected it. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context)
- **E03-REQ-40 — Historical target.** When building later requests, Thinkerspace shall carry forward each saved target as context for its original user message. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context)
- **E03-REQ-41 — Reset selection.** When the sender’s follow-up is accepted, Thinkerspace shall clear the active target from the composer. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#component-patterns)
- **E03-REQ-42 (OKR-1) — Reopened discussion.** When the owner reopens a conversation, Thinkerspace shall derive follow-up eligibility from the latest saved turn in the same discussion state. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-6--one-discussion-state-on-reopen)

## Done when

- Send a message to the confirmed panel and observe a reply from each advisor on a successful turn. Quote a concrete observation or question about the idea from each reply that reflects that advisor's role. Advisors may raise the same risk when each explains it from their own perspective.
- Inspect advisor request traces for current-conversation intake answers, user messages, the receiving advisor's earlier replies, and explicitly selected reply targets. Verify that another advisor's reply enters the request only when the user explicitly selects it.
- Select any reply from the latest panel turn during discussion and immediately after reopening through Conversation history. Verify that each advisor's follow-up request includes the selected reply.
- Start two separate runs with a settled turn containing one or two replies. Verify the [partial-reply notice](../../initiative-thinkerspace.md#partial-replies) in both. In one run, send a plain message and observe it in the same discussion. In the other, verify each received reply is selectable, then select one and send a focused follow-up. Inspect all three advisor requests for the selected reply.
- Observe a turn with zero replies. Verify that [Retry](../../initiative-thinkerspace.md#retry-when-no-advisors-reply) uses the same message, context, advisors, and turn. Verify that Retry is disabled during the attempt, the partial-reply notice appears if some advisors respond, and Retry is available again if none respond.
- After a zero-reply turn, verify that the composer accepts a new message. When the server accepts the new turn, verify that the earlier turn stays in history and its Retry button disappears. Verify that Send and Retry are disabled during an attempt and that competing actions from the same conversation state admit only one attempt. [Turn admission rule](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry)
- Simulate late replies, a lost connection, and a repeated submission. Reconnect before an interrupted attempt expires and leave the discussion open through its deadline. Verify that saved replies remain and eligible actions return automatically when the turn settles.
- Reject discussion requests without valid ownership or saved confirmation. Reject stale or foreign reply targets before provider calls.
- After a targeted send, send another message without a new selection. Verify that the target stays attached to the original follow-up and carries forward as historical context.

## Boundaries

- Panel discussion owns focused follow-up. Conversation history restores the exchange and latest replies for the integrated reopen check.
- OpenAI returns advisor replies through the [agreed request context](../../prd-thinkerspace/prd-thinkerspace.md#shared-nouns-and-seams).
- [Panel confirmation](../epic-guided-panel-setup/tickets/story-review-and-confirm-the-advisor-panel.md) supplies the owned conversation ID, intake, and three advisor IDs. Panel discussion supplies the ordered transcript, saved outcomes, and current turn, retry, and reply eligibility for Conversation history to reuse.

## References

- [Parent initiative — Partial replies and retry decisions](../../initiative-thinkerspace.md#partial-replies)
- [PRD — Panel discussion](../../prd-thinkerspace/prd-thinkerspace.md#e03-panel-discussion)
- [PRD — Advisor reply and provider risks](../../prd-thinkerspace/prd-thinkerspace.md#deferred-decisions-and-risks)
- [Shared experience — Composer, turn states, and reply controls](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns) · [Low-fidelity walkthrough](../../ux-system-thinkerspace/wireframes/thinkerspace.html)
- [Shared architecture — Advisor context](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context) · [Durable turns](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry) · [Reopen contract](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-6--one-discussion-state-on-reopen)

## Notes

- Decision (2026-12-15). Approve all three stories in the [story map](tickets/tickets.toml). Prove the confirmed panel send and durable turn first. Use that same turn to handle partial or zero replies, then use saved replies for focused follow-up and the history handoff.
- Resolve model settings, prompts, token ceilings, and physical storage and route contracts at the checkpoints in the [shared architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#explicitly-deferred-decisions). Apply the shared telemetry rules and keep raw user and advisor text out of ordinary logs.
