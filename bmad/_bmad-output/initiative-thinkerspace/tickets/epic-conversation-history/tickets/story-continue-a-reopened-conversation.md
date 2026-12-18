---
id: 2
type: story
title: "Continue a reopened conversation"
parent: epic-conversation-history
covers: [E04-REQ-15, E04-REQ-16, E04-REQ-17, E04-REQ-18, E04-REQ-19, E04-REQ-20]
okrs: [OKR-1]
invariants: [INV-1]
context: [_bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#component-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-6--one-discussion-state-on-reopen, _bmad-output/initiative-thinkerspace/tickets/epic-account-access/tickets/story-use-the-signed-in-account-on-protected-surfaces.md, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/wireframes/thinkerspace.html, _bmad-output/initiative-thinkerspace/tickets/epic-panel-discussion/tickets/story-continue-when-advisor-replies-are-missing.md, _bmad-output/initiative-thinkerspace/tickets/epic-panel-discussion/tickets/story-follow-up-on-a-saved-advisor-reply.md, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry, _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#e03-panel-discussion]
after: [1, '1.2', '3.3']
refined: true
hitl: false
risk: high
---

# Continue a reopened conversation

## Description

A returning user sends a plain message or a focused follow-up through the reopened discussion. The conversation retains the same transcript and uses the saved turn state for available actions.

## Requirements

- **E04-REQ-15 (OKR-1) — Continue discussion.** When a plain send is accepted after reopening, Thinkerspace shall append the new turn to the reopened conversation ID.
- **E04-REQ-16 (OKR-1) — Latest replies.** When a writable discussion opens from History, Thinkerspace shall expose follow-up actions on every received reply in the latest saved turn once that turn settles.
- **E04-REQ-17 (OKR-1) — Explicit reply target.** When the user sends a targeted follow-up after reopening, Thinkerspace shall include the chosen reply in all three advisor requests.
- **E04-REQ-18 — Untargeted continuation.** Unless the user makes a fresh reply selection, Thinkerspace shall send the next message without an active target.
- **E04-REQ-19 — Historical targets.** When building subsequent requests, Thinkerspace shall include persisted reply targets as historical context for their original user messages.
- **E04-REQ-20 — Saved discussion actions.** When the owner reopens a conversation, Thinkerspace shall reuse the existing discussion’s Send, focused follow-up, and Retry eligibility. A read-only conversation shall reopen with the full saved exchange and all three actions unavailable.

## Invariants & Boundaries

- INV-1 — Conversation ownership.
- Reuse the history link and the existing owner-scoped Panel Discussion reads and actions. Panel Discussion owns request construction, persistence, and turn admission.

## Verification

| Case | Input | Expected result | Check |
| --- | --- | --- | --- |
| E04-REQ-15, E04-REQ-18–19 (OKR-1) | Reopen an owned discussion with a previously targeted message, then send a plain message | New turn appends under the original conversation ID. There is no active target. The saved target remains attached to its original message and appears as historical context in advisor requests. | Browser, persistence, and provider provenance check |
| E04-REQ-16–17 (OKR-1) | In separate runs, reopen saved full and partial latest turns. Follow up immediately on a received reply. | All received latest-turn replies are selectable immediately. Older replies remain readable. The next turn is saved in the same conversation and all three requests include the newly selected reply. | Browser and controlled provider check |
| E04-REQ-16, E04-REQ-20 | Reopen a pending attempt with one saved reply. Separately reopen a settled, eligible zero-reply turn with older replies. | While pending, the saved reply is readable and Send, Retry, and follow-up are unavailable. A settled zero turn allows Send and Retry but offers no follow-up on older replies. Retry appends results under the original message, without creating another turn. | Controlled outcome and persistence check |
| E04-REQ-16, E04-REQ-20 | Reopen a pending attempt with one saved reply before its deadline. Keep the discussion open through expiry. | The view automatically shows the settled partial turn, preserves the reply, and offers Send and follow-up while writable. | Controlled outcome and browser check |
| E04-REQ-20 | Reopen from History after the conversation can no longer accommodate a 2,000-character draft | The original conversation ID and full saved exchange are visible. The discussion explains why it is read-only and exposes no Send, focused follow-up, or Retry action. | Browser and persistence check |
| INV-1 | Use account B to exercise discussion operations against A’s saved discussion, including send, retry, and reply-target lookup | No foreign discussion data returns, no turn state changes, and no provider calls are made. | Two-account integration check |

Verify: Reopen a saved full, partial, and zero-reply turn. Send a plain message and a targeted follow-up in separate runs and compare the conversation ID and advisor request context.

## References

- parent — _bmad-output/initiative-thinkerspace/tickets/epic-conversation-history/epic-conversation-history.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#component-patterns
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-6--one-discussion-state-on-reopen
- parent contract — _bmad-output/initiative-thinkerspace/tickets/epic-account-access/tickets/story-use-the-signed-in-account-on-protected-surfaces.md
- design — _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/wireframes/thinkerspace.html
- parent contract — _bmad-output/initiative-thinkerspace/tickets/epic-panel-discussion/tickets/story-continue-when-advisor-replies-are-missing.md
- parent contract — _bmad-output/initiative-thinkerspace/tickets/epic-panel-discussion/tickets/story-follow-up-on-a-saved-advisor-reply.md
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry
- PRD — _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#e03-panel-discussion

## Notes

- High risk because a reopened view could lose state or share another conversation’s data. Also compare the reopen result before and after expiry of an interrupted attempt.
