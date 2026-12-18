---
type: initiative
title: Thinkerspace
okrs:
  - OKR-1
sources:
  - _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md
companions:
  - _bmad-output/initiative-thinkerspace/prd-thinkerspace/prd-thinkerspace.md
  - _bmad-output/initiative-thinkerspace/ux-system-thinkerspace/ux-system-thinkerspace.md
  - _bmad-output/initiative-thinkerspace/arch-spine-thinkerspace/arch-spine-thinkerspace.md
---

# Thinkerspace

## Description

Thinkerspace is a web app for refining an early idea or business proposal through discussion with a user-confirmed panel of AI advisors. The first release demonstrates technical feasibility across the five capabilities in the [approved PRD](prd-thinkerspace/prd-thinkerspace.md).

## Outcome

Aspiring entrepreneurs, students, and independent innovators can use distinct advisor perspectives to identify risks, explore alternatives, and decide what to improve before investing further.

## OKRs

| ID | Objective | Pass condition | How measured | Owning epics |
| --- | --- | --- | --- | --- |
| OKR-1 | Technical feasibility | Every agreed functional check across all five capabilities passes once with evidence for the project owner. | Record observable outcomes, inspect system traces for behavior the interface cannot show, and quote the role-grounded observation or question from each advisor. | E01, E02, E03, E04 |

## Capabilities

| ID | Capability | Owning epic | OKR |
| --- | --- | --- | --- |
| CAP-1 | **Account access.** Create an account and return to that same account through Google OAuth. | E01 | OKR-1 |
| CAP-2 | **Guided panel setup.** Answer intake questions and confirm the Convener's recommended panel of existing advisors or edit its membership before confirming. | E02 | OKR-1 |
| CAP-3 | **Multi-advisor discussion.** Receive role-grounded replies from the confirmed panel and continue with the replies received if only some advisors respond. | E03 | OKR-1 |
| CAP-4 | **Focused follow-up.** In a writable conversation, select any reply from the latest panel turn once it has settled, including after reopening, and share it as context with each advisor on the follow-up turn. | E03 | OKR-1 |
| CAP-5 | **Conversation history.** Reopen, read, and continue a conversation from your own history while your Thinkerspace account exists. | E04 | OKR-1 |

| Epic | Delivery order and dependencies |
| --- | --- |
| E01 — Account access | Goes first and provides the signed-in identity for guided panel setup and conversation history. |
| E02 — Guided panel setup | Needs E01 for signed-in identity and provides the confirmed panel for discussion. |
| E03 — Panel discussion | Needs E02 for the confirmed panel. Delivers multi-advisor discussion and focused follow-up. |
| E04 — Conversation history | Needs E01 for account ownership and E03 for the discussion users resume. |

## Invariants

- **INV-1 — Conversation ownership.** Thinkerspace shall limit access to each conversation and its history to the signed-in account that owns it.
- **INV-2 — Confirmed panel.** Thinkerspace shall require the user to confirm the panel membership before the panel discussion starts.

## Done when

- **Account access (CAP-1).** Observe Google OAuth account creation and a return sign-in to the same account.
- **Guided panel setup (CAP-2, INV-2).** Observe a recommendation after one representative intake and record the project owner's reason why each recommended advisor fits the idea. Multiple panel combinations can pass this check. Demonstrate that discussion starts only after confirmation and that the user can confirm either the recommended membership or an edited panel.
- **Multi-advisor discussion (CAP-3).** In a successful turn, quote at least one concrete observation or question grounded in each confirmed advisor's role. Verify in traces that each advisor request follows the [PRD context rules](prd-thinkerspace/prd-thinkerspace.md#shared-nouns-and-seams). Demonstrate plain continuation and focused follow-up from a settled partial turn in separate runs.
- **Focused follow-up (CAP-4).** Verify that any reply from the latest panel turn is selectable both during a conversation and immediately after reopening. Inspect each advisor's follow-up request trace for the selected reply.
- **Conversation history (CAP-5, INV-1).** Observe the prior exchange and a new message in the same reopened conversation. Verify that a second account cannot access it.

## Boundaries

- The first release covers the five capabilities above and the work needed to deliver and verify them. Additional sign-in methods and other features are deferred.
- The approved [technology scope](prd-thinkerspace/prd-thinkerspace.md#scope-and-non-goals) specifies SvelteKit with TypeScript, Google OAuth for sign-in, and OpenAI for advisor replies.
- **Google OAuth** supplies authentication to [Account access](tickets/epic-account-access/epic-account-access.md).
- **OpenAI** supplies the model for the Convener in [Guided panel setup](tickets/epic-guided-panel-setup/epic-guided-panel-setup.md) and advisor replies in [Panel discussion](tickets/epic-panel-discussion/epic-panel-discussion.md).

## References

- [Approved PRD and companion — scope, journeys, advisor context, feasibility evidence, epic map, and delivery risks](prd-thinkerspace/prd-thinkerspace.md)
- [Shared UX design — visual roles, layout, navigation, interaction rules, and walkthrough](ux-system-thinkerspace/ux-system-thinkerspace.md)
- [Shared architecture — cross-epic contracts, technical defaults, and verification](arch-spine-thinkerspace/arch-spine-thinkerspace.md)

## Shared design and architecture decisions

- Decision (2026-12-15). Adopt the [shared UX design](ux-system-thinkerspace/ux-system-thinkerspace.md) as the initiative's low-fidelity baseline, including its [layout and navigation](ux-system-thinkerspace/EXPERIENCE.md#information-architecture) and shared interaction rules. Use the visual tokens provisionally until styled review.
- Decision (2026-12-15). Adopt the [shared architecture](arch-spine-thinkerspace/arch-spine-thinkerspace.md) across all four epics. Verify its implementation assumptions during epic design and resolve its [deferred technical choices](arch-spine-thinkerspace/arch-spine-thinkerspace.md#explicitly-deferred-decisions) at the listed checkpoints.
- Open question: Which palette and typography should Thinkerspace adopt at the first styled review? [Shared UX questions](ux-system-thinkerspace/ux-system-thinkerspace.md#open-questions)
- Open question: Should Thinkerspace adopt a formal accessibility target or an existing UI library before finalizing the shared design? [Shared UX questions](ux-system-thinkerspace/ux-system-thinkerspace.md#open-questions)

## Epic decisions

These decisions resolve the [PRD's deferred questions](prd-thinkerspace/prd-thinkerspace.md#deferred-decisions-and-risks) on panel setup (OQ-6) and advisor failures (OQ-7).

- Decision: 2026-12-15. The [ticket map](tickets/tickets.toml) adopts the four approved epics and their dependencies in PRD order. Panel discussion and Conversation history verify focused follow-up after reopening together once history can restore the latest replies.

### Conversation token limit

Decision (2026-12-15). A plain message or focused follow-up draft can contain up to 2,000 characters. When any confirmed advisor's request can no longer accommodate a full 2,000-character draft within the model's token budget, Thinkerspace marks the whole conversation read-only. The owner can reopen and read the full saved exchange. Send, focused follow-up, and Retry become unavailable in both the active and reopened discussion. Panel Discussion owns the transition. Conversation history verifies that the state persists on reopen.

### Intake questions

Decision (2026-12-15). The first-release intake asks these questions in order before the Convener recommends a panel.

1. What problem are you trying to solve?
2. Who is your ideal customer?
3. What is your big idea?

Decision (2026-12-15). Once the user submits valid intake answers, the answers are fixed for that setup. The Convener uses the same answers on retries, and panel confirmation saves those answers with the selected membership. To give different answers, start a new setup.

### Advisor roster

Decision (2026-12-15). The Convener draws first-release recommendations from these advisor roles.

- End User
- Financial Analyst
- Marketing Specialist
- Product Manager
- Technical Engineer
- UI/UX Designer

### Panel size

Decision (2026-12-15). A first-release panel must contain exactly three advisors at confirmation, whether the user accepts the recommendation or edits its membership.

### Panel confirmation recovery

Decision (2026-12-15). If the connection drops before the result of panel confirmation is known, Thinkerspace automatically checks the saved result for the same owned setup when the connection returns. A successful confirmation opens the original conversation without creating a second one or asking the user to confirm again. A failed save leaves panel review open with the selected roles and the confirmation action available.

### Partial replies

Decision (2026-12-15). When one or two advisors reply, show the replies received. Add a note below them with the reply count and name each advisor whose reply failed or timed out. The user can send another message or follow up on any reply received.

Example copy for a partial turn with two replies. “2 of 3 advisors replied. The Financial Analyst couldn’t respond this turn.”

Decision (2026-12-15). Verify both continuation paths in the feasibility demo. Begin each run with a settled partial turn. Send a plain message in one run. In the other, select a received reply and send a focused follow-up. Inspect the three advisor requests in the second run for the selected reply.

### Follow-up availability

Decision (2026-12-15). In a writable conversation, follow-up actions become available on replies from the latest panel turn once that turn settles. Pending turns offer no follow-up actions, including when a reply has already been saved. Use the same rule in the active discussion and on reopen.

Decision (2026-12-15). The latest panel turn is the newest saved turn, including a turn that settled with zero replies. When it has zero replies, no reply is eligible for follow-up. Earlier replies remain readable in the transcript.

### Retry when no advisors reply

Decision (2026-12-15). When none of the three advisors replies, show “No advisors could respond this turn. You can try again.” and a **Retry** button beneath the original user message.

Retry sends the original message and context to the same three advisors. Any replies appear under that original message in the same turn. Disable **Retry** while the attempt is running. If one or two advisors reply, show the [partial-reply notice](#partial-replies). If none replies again, re-enable **Retry**.

The user can also send a new message after a turn with zero replies. Disable **Send to panel** and **Retry** while an attempt is running. When the server accepts a new turn, keep the failed turn in history and remove its **Retry** button.

### Interrupted attempt recovery

Decision (2026-12-15). When the connection returns or the owner reopens a pending discussion, Thinkerspace automatically refreshes the saved turn state. If the attempt is still pending, the open discussion checks the state through settlement, including at the saved deadline. Keep the saved replies and restore the actions allowed by the settled outcome and conversation state without requiring a page reload or another user action.

### Conversation history title and date

Decision (2026-12-15). Use the submitted answer to “What is your big idea?” as the conversation title and the panel confirmation date as its History date. Show the row as soon as the confirmed conversation is saved, including when it has no messages.
