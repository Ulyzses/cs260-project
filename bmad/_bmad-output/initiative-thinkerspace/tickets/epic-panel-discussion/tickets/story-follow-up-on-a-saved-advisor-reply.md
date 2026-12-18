---
id: 3
type: story
title: "Follow up on a saved advisor reply"
parent: epic-panel-discussion
covers: [E03-REQ-32, E03-REQ-33, E03-REQ-34, E03-REQ-35, E03-REQ-36, E03-REQ-37, E03-REQ-38, E03-REQ-39, E03-REQ-40, E03-REQ-41, E03-REQ-42]
okrs: [OKR-1]
invariants: [INV-1, INV-2]
context: [_bmad-output/initiative-thinkerspace/ux-system-thinkerspace/DESIGN.md, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#component-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#state-patterns, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/EXPERIENCE.md#interaction-and-accessibility, _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/wireframes/thinkerspace.html, _bmad-output/initiative-thinkerspace/tickets/epic-guided-panel-setup/tickets/story-review-and-confirm-the-advisor-panel.md, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-2--account-scoped-access, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-5--durable-turn-and-retry, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-4--advisor-specific-request-context, _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-6--one-discussion-state-on-reopen, _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#shared-nouns-and-seams, _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#e03-panel-discussion]
after: [2, '2.2']
refined: true
hitl: false
risk: high
---

# Follow up on a saved advisor reply

## Description

The user can focus the next panel turn on any reply from the latest turn, including after reopening. This uses the saved full and partial turn states and supplies reply eligibility for Conversation History.

## Requirements

- **E03-REQ-32 (OKR-1) — Latest-reply actions.** In a writable conversation, once the latest persisted turn settles, Thinkerspace shall expose **Follow up on this reply** for each received reply.
- **E03-REQ-32 (OKR-1) — Latest-reply actions.** Thinkerspace shall give each follow-up button an accessible name that identifies the advisor.
- **E03-REQ-33 — Visible selection.** When the user selects a reply, Thinkerspace shall place its role and excerpt above the composer.
- **E03-REQ-33 — Visible selection.** When the user selects, replaces, or clears a reply target, Thinkerspace shall focus the composer.
- **E03-REQ-34 — Replace selection.** When the user selects a different reply, Thinkerspace shall replace the selection without clearing the draft.
- **E03-REQ-35 — Clear selection.** Before sending, Thinkerspace shall let the user clear the selected reply.
- **E03-REQ-36 — Active target.** Thinkerspace shall set an active reply target for a new message only when the user explicitly selects one.
- **E03-REQ-37 — Invalid target.** If an active target belongs to an older turn or another conversation, then Thinkerspace shall refuse the follow-up before calling any advisor.
- **E03-REQ-38 (OKR-1) — Target for the panel.** When a targeted follow-up is accepted, Thinkerspace shall include that reply in each confirmed advisor’s request.
- **E03-REQ-39 — Saved target.** When a targeted follow-up is accepted, Thinkerspace shall attach the selected reply to the user message that selected it.
- **E03-REQ-40 — Historical target.** When building later requests, Thinkerspace shall carry forward each saved target as context for its original user message.
- **E03-REQ-41 — Reset selection.** When Thinkerspace accepts a focused follow-up, it shall clear the selection above the composer.
- **E03-REQ-42 (OKR-1) — Reopened discussion.** When the discussion is restored from storage, Thinkerspace shall derive selectable replies from the latest saved turn, including partial turns.

## Invariants & Boundaries

- INV-1 — Conversation ownership.
- INV-2 — Confirmed panel.
- Use the same owner-scoped discussion state for active and reopened discussions. Conversation History supplies the history list, route, and integrated reopen check.

## Verification

| Case | Input | Expected result | Check |
| --- | --- | --- | --- |
| E03-REQ-32–36, E03-REQ-41–42 | Load saved complete, partial, and zero-reply latest turns. Select any eligible reply, replace it, clear it, and send after selecting again. | Every received latest reply has a named action. Older replies remain readable with no follow-up action, including after zero replies. Role and excerpt appear on selection, focus returns to the composer, and an accepted send clears the active target. | Browser and saved-state integration check |
| E03-REQ-32, E03-REQ-42 | Save an advisor reply while the latest turn is pending. Check the active discussion and reopen it while pending, then load the settled state. | The saved reply is readable while pending. Its follow-up action is absent until settlement, then available in both views if the conversation is writable. | Browser and saved-state integration check |
| E03-REQ-32, E03-REQ-38 (OKR-1) | Start from a settled partial turn in a separate run from the plain continuation check. Select a received reply and send a focused follow-up. | Each received reply is selectable before the new turn. All three advisor requests for the follow-up contain the selected reply. | Browser and provider request capture |
| E03-REQ-37 | Submit a stale or foreign reply ID through the normal send contract | The request is refused before provider invocation and exposes no foreign conversation details. | Negative integration check |
| E03-REQ-36, E03-REQ-38–40 (OKR-1) | Target one reply, accept the send, reload saved state, then send without a new target | Each advisor receives the selected reply. It stays attached to the original follow-up and carries forward in later requests, with no new active target or unselected peer text. | Inspect saved messages and capture provider context provenance |
| E03-REQ-32, E03-REQ-38, E03-REQ-42 (OKR-1) | Reopen an owned saved discussion from History when that epic is available | Immediately select a reply from the latest turn and send a follow-up in the same conversation. All three advisor requests include it. | Integrated check with Conversation History |

Verify: Select a reply from the latest saved partial or complete turn and verify its presence in all three requests. Reload the saved discussion and confirm eligibility and historical target behavior.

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
- architecture — _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md#ad-6--one-discussion-state-on-reopen
- PRD — _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#shared-nouns-and-seams
- PRD — _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md#e03-panel-discussion

## Notes

- High risk because sharing an unselected reply violates the advisor context contract. Also verify that explicitly selected replies from two earlier turns remain attached to their respective messages.
