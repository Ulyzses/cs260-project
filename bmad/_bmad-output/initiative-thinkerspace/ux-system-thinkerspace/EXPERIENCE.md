---
name: Thinkerspace
status: draft
updated: '2026-12-15'
sources:
  - ../initiative-thinkerspace.md
  - ../prd-thinkerspace/prd-thinkerspace.md
---

# Thinkerspace experience

## Foundation

The user directs a discussion with AI advisors. The interface shows who is on the panel, who replied, and what the panel will discuss next. [DESIGN.md](DESIGN.md) defines the shared visual roles.

The [initiative adopted the layout, navigation, and interaction rules](../initiative-thinkerspace.md#shared-design-and-architecture-decisions) as the low-fidelity baseline. The component behavior, recovery, and focus rules below describe that baseline.

## Information architecture

| Surface | Entry | User intent |
| --- | --- | --- |
| Sign in | Signed-out entry or signed-out visit to a protected surface | Continue with Google to reach the Thinkerspace account. |
| Conversation history | Default signed-in landing and **History** | Find and reopen an owned conversation, or start a new one. |
| Guided panel setup | **New conversation** | Answer intake questions, review the recommendation, and confirm membership. |
| Panel discussion | **Confirm panel** or an owned history entry | Read replies, message the panel, or follow up on a specific reply. |

Keep **History** and **New conversation** visible in the signed-in shell. At 52rem and wider, place them beside the main reading column. Below 52rem, stack navigation above the content in the same order. Use one main reading column in both layouts. The [low-fidelity walkthrough](wireframes/thinkerspace.html) shows how the three signed-in surfaces connect.

## Voice and tone

Use plain sentences and name the action or outcome. Invite users to describe the idea in their own words. In interruptions, state what happened and what the user can do. Use advisor role names in reply headings and status notes. Use **Follow up on this reply** for the per-reply action and **Send to panel** for the composer action.

## Component patterns

| Component | Behavior |
| --- | --- |
| Navigation and primary action | Use links for destinations and buttons for actions. Move focus to the new main heading on in-app page navigation. |
| Input and composer | Keep labels visible while typing. Show the 2,000-character draft limit and prevent sending a longer draft. Preserve input when an action fails. Keep the multiline composer available when the current turn can accept a new message. |
| Advisor picker | Start with the Convener recommendation selected. Show the count and allow deselection before adding another advisor. Enable **Confirm panel** when exactly three roles are selected. |
| Advisor reply | Group each reply under its originating user message. Show the role on every reply. In a writable conversation, offer follow-up actions on every reply received in the latest panel turn once it settles. Keep earlier replies readable. |
| Reply target | Selecting a reply shows its role and a short excerpt above the composer. Focus the composer. Selecting a different reply replaces the target without clearing the message. **Clear reply target** returns focus to the composer. Include the selected reply for the whole panel and clear the target after the follow-up is accepted. |
| Status note | Place feedback near the action or turn it describes. Keep it visible while it applies. Announce an update without moving focus. |
| History row | Use the submitted idea answer as the title link and display the panel confirmation date beside or below it. Include conversations with no messages. Open the same discussion surface used for new conversations and apply the same follow-up eligibility rules. |

The [PRD context rules](../prd-thinkerspace/prd-thinkerspace.md#shared-nouns-and-seams) govern what each advisor sees. Reopening a conversation restores reply eligibility. An explicit selection in the composer determines whether the next message includes a reply target.

## State patterns

| Surface and state | Response |
| --- | --- |
| Sign-in pending or failed | Show progress while waiting for Google. On cancellation or failure, show a brief message and make **Continue with Google** available again. |
| History loading, empty, or failed | Show **Loading conversations…** while waiting. On an empty result, show **No conversations yet** with **New conversation**. On a load error, offer **Try again** in history. |
| Any protected surface, signed out or unavailable | Prompt signed-out users to sign in. For a signed-in user whose requested conversation is missing or inaccessible, show **Conversation unavailable** with a link to **History**. Reveal no conversation details. [Conversation ownership](../initiative-thinkerspace.md#invariants) applies throughout. |
| Intake incomplete | Identify the required answer beside its field. Let the user complete the form before submitting. |
| Intake submitted | Lock the answers for that setup. While the Convener works, show progress. On failure, offer another recommendation attempt using the same answers. To give different answers, the user starts a new conversation setup. |
| Panel confirmation pending or failed | Show progress and prevent duplicate confirmation. On failure, retain the selected advisors and restore the confirmation action. Open the discussion after confirmation succeeds. |
| Connection drops during panel confirmation | When the connection returns, automatically check whether the confirmation succeeded. While the result is uncertain, keep the selected advisors visible and show progress. Open the existing discussion on success. If the save failed, keep the selection and restore the confirmation action. |
| New discussion | Show the confirmed panel and an empty labeled composer ready for the first message. |
| Read-only discussion | Keep the saved exchange readable. Explain that the model no longer has room for a full 2,000-character message in the conversation. Remove the composer, reply actions, and Retry in both the current view and after reopening. |
| Turn pending | Keep the user's message in place and show progress in its turn. Prevent duplicate submission while the turn is running. Show any saved replies without follow-up actions until the turn settles. |
| All advisors respond | Show the three role-labeled replies. Make each reply selectable for follow-up. |
| One or two advisors respond | Put the count and the names of missing advisors below the replies. Enable a new message and follow-up on any received reply. [Partial replies](../initiative-thinkerspace.md#partial-replies) |
| No advisor responds | Below the original message show **No advisors could respond this turn. You can try again.** Offer **Retry** and keep the composer available. Disable both actions while an attempt runs. If the server accepts a new turn, keep the failed turn visible with **No advisors could respond this turn.** and remove its Retry button. A retry displays replies in the original turn or restores both actions if zero advisors reply again. [Retry when no advisors reply](../initiative-thinkerspace.md#retry-when-no-advisors-reply) |
| Send fails before acceptance | Show a message by the affected action. Retain the draft while the page is open and allow the user to try sending it again. |
| Connection returns or a pending discussion reopens | Automatically refresh the saved discussion state through settlement, including at the saved deadline if it is still pending. Keep loaded content readable and show any saved replies. Restore Send, follow-up, or Retry according to the settled outcome and whether the conversation is writable. |
| Keyboard focus | Make the active control visible. If a focused action disappears on completion, move focus to the relevant heading, status, or composer. |

## Interaction and accessibility

- Keep keyboard focus in reading order and provide a visible focus indicator. Every action works with a keyboard and by touch.
- Use a persistent label for each field and associate field errors with their field. When submission finds invalid answers, focus the first invalid field.
- Give repeated follow-up buttons accessible names that identify the advisor. Announce busy and result updates through a dedicated status region so the transcript stays readable.
- Preserve text wrapping on narrow screens and under zoom. Keep composer controls and status messages reachable when the keyboard opens.
- Communicate progress, error, and selection in text. Keep feedback available without motion.

## Key flows

### Refine an idea (UJ-1)

1. Maya, a student exploring a campus pickup idea, signs in through Google and chooses **New conversation**.
2. Maya answers the [three intake questions](../initiative-thinkerspace.md#intake-questions) in order.
3. Maya reviews the Convener's recommendation, swaps an advisor, and confirms three advisors.
4. Maya asks a question. The role headings let her compare perspectives on her idea.
5. Maya selects a reply and sees it above the composer. She sends a follow-up to the whole panel.

If some advisors miss a turn, Maya sees who replied and can keep discussing the idea. If all miss it, she can retry the original turn. [PRD journey](../prd-thinkerspace/prd-thinkerspace.md#journeys)

### Revisit a discussion (UJ-2)

1. Ren, an independent innovator, signs back in through Google.
2. Ren opens a saved conversation from **History** and reads the earlier exchange.
3. Ren selects a reply from the latest panel turn immediately after reopening, or sends a new message without a reply target.
4. The next turn appears in the same conversation.

If the conversation is unavailable, Ren can return to **History**. [PRD journey](../prd-thinkerspace/prd-thinkerspace.md#journeys)
