---
type: epic
title: Conversation history
parent: initiative-thinkerspace
covers: [E04, CAP-5]
okrs: [OKR-1]
invariants: [INV-1]
sources:
  - _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md
  - _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md
  - _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md
  - _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md
  - _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md
companions:
  - _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md
  - _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md
  - _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md
refined: true
---

# Conversation history

## Description

A returning user can reopen their own conversation, read the prior exchange, and send a new message in that conversation. This epic uses the identity from [Account access](../epic-account-access/epic-account-access.md) and the exchange and latest replies from [Panel discussion](../epic-panel-discussion/epic-panel-discussion.md).

## Outcome

Returning users can pick up their own discussions where they left off.

## OKRs

**OKR-1 — Technical feasibility.** Record the prior exchange and a new message in the reopened conversation, and verify that a second account cannot access it.

## Invariants

- **INV-1 — Conversation ownership.** Thinkerspace shall limit access to each conversation and its history to the signed-in account that owns it.

## Requirements

- **E04-REQ-01 — History entry.** When a signed-in user enters the workspace or chooses **History**, Thinkerspace shall open conversation history. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#information-architecture)
- **E04-REQ-02 (OKR-1) — Owned list.** Thinkerspace shall list only saved conversations owned by the signed-in account. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access)
- **E04-REQ-03 — Conversation retention.** While the account exists, Thinkerspace shall keep its saved conversations available in its history. [PRD](../../prd-thinkerspace/prd-thinkerspace.md#e04-conversation-history)
- **E04-REQ-04 — History links.** When rendering a history row, Thinkerspace shall use the submitted answer to “What is your big idea?” as the title link to that discussion, including for conversations with no messages. [Initiative](../../initiative-thinkerspace.md#conversation-history-title-and-date)
- **E04-REQ-05 — History dates.** When showing a history row, Thinkerspace shall display the panel confirmation date beside or below the title. [Design](../../ux-system-thinkerspace/DESIGN.md#components)
- **E04-REQ-06 — Loading feedback.** While the conversation list loads, Thinkerspace shall display **Loading conversations…**. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E04-REQ-07 — Empty feedback.** When history has no saved conversations, Thinkerspace shall display **No conversations yet**. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E04-REQ-08 — New conversation entry.** When history is empty, Thinkerspace shall offer **New conversation**. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E04-REQ-09 — History recovery.** If loading history fails, then Thinkerspace shall offer **Try again** on the history page. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E04-REQ-10 — Signed-out gate.** If a history or reopen request lacks a valid session, then Thinkerspace shall require sign-in before returning conversation data. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access)
- **E04-REQ-11 (OKR-1) — Unavailable conversation.** If a signed-in user requests a missing or foreign conversation, then Thinkerspace shall show **Conversation unavailable** without revealing conversation details. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E04-REQ-12 — Return to history.** When a conversation is unavailable to a signed-in user, Thinkerspace shall offer a link to **History**. [Experience](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns)
- **E04-REQ-13 (OKR-1) — Same discussion.** When the owner opens a history entry, Thinkerspace shall open the existing discussion with the same conversation ID. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-6--one-discussion-state-on-reopen)
- **E04-REQ-14 (OKR-1) — Saved exchange.** When the owner reopens a conversation, Thinkerspace shall restore its saved messages and role-labeled replies in turn order. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#coupling-radar)
- **E04-REQ-15 (OKR-1) — Continue discussion.** When the reopened discussion can accept a message, Thinkerspace shall append the accepted message as a new turn in that same conversation. [PRD](../../prd-thinkerspace/prd-thinkerspace.md#e04-conversation-history)
- **E04-REQ-16 (OKR-1) — Latest replies.** When the owner reopens a writable conversation, Thinkerspace shall offer follow-up on each saved reply in its latest panel turn once it settles. [PRD](../../prd-thinkerspace/prd-thinkerspace.md#e03-panel-discussion)
- **E04-REQ-17 (OKR-1) — Explicit reply target.** When the owner sends a focused follow-up after reopening, Thinkerspace shall include the explicitly selected reply in each confirmed advisor’s request. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context)
- **E04-REQ-18 — Untargeted continuation.** When a reopened discussion receives a message without a fresh selection, Thinkerspace shall send it without an active reply target. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-6--one-discussion-state-on-reopen)
- **E04-REQ-19 — Historical targets.** When assembling later requests after reopening, Thinkerspace shall preserve saved targets as context for their original messages. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context)
- **E04-REQ-20 — Saved discussion actions.** On reopen, Thinkerspace shall use the same saved conversation and attempt state as the active discussion to determine Send, focused follow-up, and Retry availability. A read-only conversation shall show the full saved exchange with all three actions unavailable. [Architecture](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-6--one-discussion-state-on-reopen)

## Done when

- After signing in again, the owner can find and reopen a saved conversation from history and read the prior exchange. Saved conversations remain in the owner's history while their Thinkerspace account exists.
- Send a new message in the reopened conversation. Observe it in the same exchange and verify that any reply from the latest panel turn is selectable for focused follow-up immediately after reopening.
- Sign in with a second account. Verify that it cannot see the owner's conversation in its history or open the owner's conversation directly.
- Open the history landing page and verify its loading, empty, and failed states. Retry a failed list load and verify recovery.
- Reopen saved partial, zero-reply, and pending turns. Verify that the same discussion applies the current Send, Retry, and reply eligibility rules.
- Open history and a discussion while signed out. Verify the sign-in gate. Compare the signed-in response for a missing conversation with the response for another account's conversation.
- Exercise plain and focused sends after reopening. Verify the same conversation ID, the selected target in all three requests for the focused send, and no new active target on the plain send. Verify that saved targets remain attached to their original messages.

## Boundaries

- Conversation history owns finding, reopening, and restoring the owner's saved conversation. Panel discussion owns message handling and focused follow-up.
- History is the release's default signed-in landing. It uses the [Account Access session](../epic-account-access/tickets/story-use-the-signed-in-account-on-protected-surfaces.md) and opens Panel Discussion's existing view and actions using the saved conversation ID.
- The release scope covers read and resume. Account management and new conversation management features remain outside this epic.

## References

- [Parent initiative — Conversation history](../../initiative-thinkerspace.md#capabilities)
- [PRD — Conversation history](../../prd-thinkerspace/prd-thinkerspace.md#e04-conversation-history)
- [Shared experience — History entry and recovery](../../ux-system-thinkerspace/EXPERIENCE.md#state-patterns) · [Low-fidelity walkthrough](../../ux-system-thinkerspace/wireframes/thinkerspace.html#history)
- [Shared architecture — Account-scoped access](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access) · [Reopen contract](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-6--one-discussion-state-on-reopen)

## Notes

- Decision (2026-12-15). Approve both stories in the [story map](tickets/tickets.toml). First deliver the owned history list and reopen the saved exchange. Then verify continuation, focused follow-up, and recovery on that same discussion surface.
- History design owns ordering and pagination controls at the [architecture's deferred decision checkpoint](../../arch-spine-thinkerspace/arch-spine-thinkerspace.md#explicitly-deferred-decisions). Both choices must preserve access to saved conversations throughout the account lifetime.
