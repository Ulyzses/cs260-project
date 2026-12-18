---
id: 1
type: story
title: "Send a message to the confirmed panel"
parent: epic-panel-discussion
covers: [E03-REQ-01, E03-REQ-02, E03-REQ-03, E03-REQ-04, E03-REQ-05, E03-REQ-06, E03-REQ-07, E03-REQ-08, E03-REQ-09, E03-REQ-10, E03-REQ-11, E03-REQ-12, E03-REQ-13, E03-REQ-14, E03-REQ-15, E03-REQ-16, E03-REQ-17]
okrs: [OKR-1]
invariants: [INV-1, INV-2]
context: [_bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#component-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/wireframes/thinkerspace.html, _bmad-output/initiative-thinkerspace/tickets/epic-guided-panel-setup/tickets/story-review-and-confirm-the-advisor-panel.md, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-3--confirmed-membership, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-7--convener-and-advisor-deadlines, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#consistency-conventions, _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#e03-panel-discussion]
after: ['2.2']
refined: true
hitl: true
risk: high
---

# Send a message to the confirmed panel

## Description

The owner of a confirmed conversation sends a message and sees the panel’s role-labeled replies grouped under the saved turn. The project owner observes a live OpenAI turn and records the feasibility evidence.

## Requirements

- **E03-REQ-01 — Owned discussion.** If a signed-out user opens discussion, then Thinkerspace shall prompt for sign-in.
- **E03-REQ-01 — Owned discussion.** If a signed-in user requests a missing or foreign conversation, then Thinkerspace shall return the same unavailable result.
- **E03-REQ-02 — Panel gate.** If the conversation has no saved confirmed panel, then Thinkerspace shall reject discussion entry and sends before any advisor call.
- **E03-REQ-03 — Discussion entry.** When the owner enters a confirmed discussion, Thinkerspace shall display the confirmed roles with an empty labeled composer for the first turn.
- **E03-REQ-04 — Durable admission.** When a send is accepted, Thinkerspace shall persist an ordered turn and its attempt before any provider request begins.
- **E03-REQ-05 — Duplicate commands.** If the same command is redelivered, then Thinkerspace shall recover its saved turn and attempt without starting a second attempt.
- **E03-REQ-06 — Single active attempt.** Thinkerspace shall admit at most one active attempt per conversation.
- **E03-REQ-07 — Parallel requests.** When an attempt starts, Thinkerspace shall call each of the three confirmed advisors independently and in parallel.
- **E03-REQ-08 — Advisor deadline.** When an attempt starts, Thinkerspace shall apply a single 60-second window across all three advisor calls.
- **E03-REQ-08 — Settlement.** Thinkerspace shall settle the attempt when all advisor outcomes arrive or the window expires.
- **E03-REQ-09 — Timely replies.** Thinkerspace shall associate each saved valid reply with its server-assigned advisor role and originating turn.
- **E03-REQ-09 — Timely replies.** If a reply is blank, refused, failed, or late, then Thinkerspace shall count it as missing.
- **E03-REQ-10 — Labeled replies.** When a saved discussion loads, Thinkerspace shall show the turns in their saved order with role-labeled replies under the originating messages.
- **E03-REQ-11 — Pending turn.** While an attempt is active, Thinkerspace shall show progress in text within its turn.
- **E03-REQ-12 — Send availability.** While an attempt is pending, Thinkerspace shall disable **Send to panel**.
- **E03-REQ-13 (OKR-1) — Allowed advisor context.** When building a request, Thinkerspace shall include the current intake, conversation messages, receiving advisor’s earlier replies, and any explicit reply targets.
- **E03-REQ-14 (OKR-1) — Peer-reply isolation.** Thinkerspace shall exclude other advisors’ replies from a request unless the user explicitly selected them in that conversation.
- **E03-REQ-15 (OKR-1) — Role-grounded reply.** On a successful turn, each advisor shall contribute a concrete observation or question about the idea grounded in their role.
- **E03-REQ-16 (OKR-1) — Context evidence.** During the demo, Thinkerspace shall record context source types and IDs for each advisor request.
- **E03-REQ-17 — Draft length and conversation capacity.** Thinkerspace shall enforce a 2,000-character draft limit for plain sends and focused follow-ups. Before admitting a turn, check whether every confirmed advisor's request budget can accommodate a full 2,000-character draft. If any cannot, persist a read-only state, keep the saved exchange readable, and block Send, focused follow-up, and Retry before provider invocation.

## Invariants & Boundaries

- INV-1 — Conversation ownership.
- INV-2 — Confirmed panel.
- Guided Panel Setup supplies the owned conversation, saved intake, and confirmed advisors. This story supplies the saved turn and attempt state used by recovery and follow-ups.

## Verification

| Case | Input | Expected result | Check |
| --- | --- | --- | --- |
| E03-REQ-01–03 | Open an owned confirmed conversation, then check signed out, foreign, missing, and unconfirmed cases | Only the confirmed owner sees the confirmed members and labeled composer. Missing and foreign get the same unavailable result. Unauthorized or unconfirmed sends make no calls. | Browser and integration check |
| E03-REQ-04–12 | Send with concurrent simulated replies, including a blank, a refusal, or a late callback in separate runs | Save the message, turn, and attempt before one call per confirmed role. Settle when all outcomes arrive or the 60-second window expires. Announce progress, block a second send while pending, and group each timely reply once in its saved turn. | Controlled provider, clock, persistence, and browser check |
| E03-REQ-13–14, E03-REQ-16 (OKR-1) | Send twice with different seeded advisor replies and a separate conversation. | Each advisor receives the allowed context only. Provenance distinguishes the receiving advisor and context sources. | Capture inputs with a fake provider and inspect safe traces |
| E03-REQ-17 | Submit 2,000- and 2,001-character drafts in a writable conversation. Separately, use a short draft when two advisor budgets can fit a full draft and the third cannot. | A 2,000-character draft fits in the writable case. A longer draft is rejected without admitting a turn. Insufficient capacity for any advisor makes the entire conversation read-only, with its full saved exchange visible and Send, follow-up, and Retry unavailable. No provider calls or new turn result from either rejection. | Browser, persistence, and provider capture check |
| E03-REQ-15 (OKR-1) | Send a real demo message through the confirmed panel | Save one reply from each of the three confirmed roles. Record a concrete role-grounded observation or question from each. | Project owner observes the demonstration |

Verify: Send two messages to a confirmed panel. Observe the saved turns and capture role-grounded quotes and advisor-specific request provenance.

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
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-3--confirmed-membership
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-7--convener-and-advisor-deadlines
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#consistency-conventions
- PRD — _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#e03-panel-discussion

## Notes

- High risk because a wrong conversation, panel, or context would invalidate the entire exchange. Also confirm isolation with two signed-in accounts on the discussion read and send.
