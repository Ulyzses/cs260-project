---
title: Thinkerspace Initiative PRD
template: prd
version: 1.5.0
status: final
created: 2026-12-14
updated: 2026-12-15
sources:
  - BRIEF.md
  - PROJECT_CONTEXT.md
  - _bmad-output/initiative-thinkerspace/initiative-thinkerspace.md
---

# Thinkerspace Initiative PRD

## Table of Contents

- [Problem and users](#problem-and-users)
- [OKRs](#okrs)
- [Scope and non-goals](#scope-and-non-goals)
- [Invariants](#invariants)
- [Shared nouns and seams](#shared-nouns-and-seams)
- [Journeys](#journeys)
- [Capabilities Matrix](#capabilities-matrix)
- [Epic map](#epic-map)
- [Deferred decisions and risks](#deferred-decisions-and-risks)

## Problem and users

This PRD gives the team a shared scope for the [Thinkerspace initiative](../initiative-thinkerspace.md). It draws on the [project brief](../../../BRIEF.md) and [project context](../../../PROJECT_CONTEXT.md).

The first release starts from scratch.

Thinkerspace is a small web app for people refining an idea or business proposal. A panel of AI advisors offers different perspectives so users can identify risks, explore alternatives, and decide what to improve. The user chooses who will advise them and can direct the discussion toward a response they want to explore.

Thinkerspace will first serve people in the early stages of developing an idea or business proposal, including aspiring entrepreneurs, students, and independent innovators. They come with an initial idea and want to consider different perspectives before committing more time, effort, or resources.

## OKRs

**OKR-1 — Technical feasibility.** The first release demonstrates all five capabilities in the brief. The project owner judges success based on whether the system meets the agreed functional requirements for those capabilities.

The feasibility demonstration passes when every agreed functional check passes once and the project owner has evidence for each result. Record observable outcomes and use system traces for behavior the interface cannot show. For the agreed advisor perspective check, quote the observation or question that demonstrates each advisor's role.

The project owner uses the following acceptance checklist for the feasibility demonstration.

| Capability | Demonstration check | Evidence |
| --- | --- | --- |
| Account access | A new user creates an account through Google OAuth and can sign back into the same account. | Observe account creation and successful return sign-in. |
| Guided panel setup | After intake, the Convener recommends a panel from the existing advisors. For one representative intake, the project owner can explain why each recommended advisor fits the idea. The user can confirm the recommendation or change the membership before confirming. | Record one short reason per recommended advisor grounded in the submitted intake. Observe the recommendation and the confirmed membership for both paths. |
| Multi-advisor discussion | In a successful panel turn, every confirmed advisor replies from their own perspective. Advisor requests use the agreed [context](#shared-nouns-and-seams). From a settled partial turn, the user can send a plain message or a focused follow-up on a received reply. | Quote the role-specific observation or question from each confirmed advisor's reply. Inspect the request traces for advisor context. Verify the two partial-turn paths in separate runs. Observe the plain message in the same discussion and inspect all three focused follow-up requests for the selected reply. |
| Focused follow-up | In a writable conversation, the user can select any reply from the latest panel turn once it settles, including after reopening the conversation. The selected reply is included in the context sent to each advisor on the follow-up turn. | Verify that pending replies have no follow-up action and that the latest replies become selectable once the turn settles. Check the same behavior on reopen and inspect each advisor's follow-up request trace for the selected reply. |
| Conversation history | A returning user can reopen their prior conversation, read it, and send a new message in it. A different account cannot access that conversation. | Observe the prior exchange and the new message in the reopened conversation. Verify the second account cannot access it. |

## Scope and non-goals

The first release covers the five capabilities in the brief and the work needed to deliver and verify them. The feasibility demonstration covers all five.

- Create an account and sign in with Google OAuth. Google OAuth is the only sign-in method required for the first release.
- View your own conversations while signed in and continue writable conversations after reopening.
- Answer intake questions about an idea and submit them to lock the answers for that setup. Review the Convener’s recommended panel of existing advisors and accept or change its members before confirmation.
- Send a message and receive a response from each panel advisor, each from that advisor’s perspective.
- In a writable conversation, once the latest panel turn settles, select any reply from it and send a follow-up that uses the selected reply as context for the whole panel. This also works immediately after reopening a settled turn.

The brief specifies SvelteKit with TypeScript, Google OAuth, and OpenAI as the AI model provider. Additional features, including other sign-in methods, are deferred beyond the first release.

## Invariants

- **INV-1 — Conversation ownership**. Thinkerspace shall limit access to each conversation and its history to the signed-in account that owns it.
- **INV-2 — Confirmed panel**. Thinkerspace shall require the user to confirm the panel membership before the panel discussion starts.

## Shared nouns and seams

The table describes product ownership. The architecture determines how Thinkerspace stores these records.

| Noun | Meaning | States relevant to the journey | System that holds the record |
| --- | --- | --- | --- |
| Account | The identity a user signs in with and under which they access their own conversations. | Signed in or signed out describes the user's access. | Thinkerspace for conversation ownership. Google provides authentication. |
| Conversation | The discussion about one idea, including its exchange history. | Panel setup, active discussion, and reopening from history. | Thinkerspace |
| Advisor | An existing AI agent that contributes a distinct perspective. | Available for selection or selected on a panel. | Thinkerspace owns the available advisor set. |
| Panel | The advisors chosen for a conversation. | Recommended, optionally edited, then confirmed. | Thinkerspace |
| Advisor response | One advisor's contribution to a discussion turn. | The user can select a reply from the latest panel turn during the conversation or immediately after reopening it. | Thinkerspace |

```mermaid
flowchart LR
    Account -->|owns| Conversation
    Conversation -->|uses| Panel
    Panel -->|contains| Advisor
    Advisor -->|writes| Response[Advisor response]
    Conversation -->|includes| Response
```

| External system | What crosses the seam | External owner |
| --- | --- | --- |
| Google OAuth | Sign-in request and identity result. | Google |
| OpenAI (Convener, E02) | During guided setup, before panel confirmation, the Convener sends the submitted intake answers and approved advisor roster. OpenAI returns recommended advisor IDs, which Thinkerspace validates before showing the recommendation for user review. | OpenAI |
| OpenAI (Advisors, E03) | Advisor requests carry intake answers, user messages, the receiving advisor's own earlier replies, and explicitly selected reply targets from the current conversation. OpenAI returns advisor replies. | OpenAI |

Each advisor sees another advisor's reply only if the user explicitly selects that reply as a target.

## Journeys

| Journey | Start | Steps | Outcome |
| --- | --- | --- | --- |
| **UJ-1 — Refine an idea** | A person has an early idea or proposal and wants other perspectives before investing further. | Create an account or sign in (E01). Answer intake questions, review or edit the recommended panel, then confirm it (E02). Message the panel and optionally follow up on a reply from the latest panel turn (E03). | The user can use the advisors' perspectives to decide what to improve. |
| **UJ-2 — Revisit a discussion** | A returning user wants to review or continue a prior discussion. | Sign in (E01). Reopen a conversation from history (E04). Read the exchange, send a new message, or follow up directly on a reply from the latest panel turn (E03). | The user can pick up the prior discussion where they left off. |

## Capabilities Matrix

Each capability contributes functional checks to the feasibility demonstration.

| ID | Capability | Owning Epics | OKRs Moved |
| --- | --- | --- | --- |
| CAP-1 | **Account access** | E01 | OKR-1 |
| CAP-2 | **Guided panel setup** | E02 | OKR-1 |
| CAP-3 | **Multi-advisor discussion** | E03 | OKR-1 |
| CAP-4 | **Focused follow-up** | E03 | OKR-1 |
| CAP-5 | **Conversation history** | E04 | OKR-1 |

## Epic map

Start with account access (E01). It establishes the signed-in identity used for panel setup (E02) and conversation history (E04).

### E01: Account access

Owns CAP-1. A person can create an account and return to Thinkerspace through Google sign-in. Provides the identity used by E02 and E04. Supports OKR-1.

### E02: Guided panel setup

Owns CAP-2. A signed-in user can complete intake and confirm the Convener's recommended panel or an edited panel drawn from existing advisors. Needs E01. Supports OKR-1.

### E03: Panel discussion

Owns CAP-3 and CAP-4. A user with a confirmed panel receives a reply from each advisor, reflecting that advisor's perspective. In a writable conversation, the user can select any reply from the latest panel turn as context for the next turn once it settles, including after reopening. Needs E02. Moves OKR-1.

If only some advisors reply, the user can continue and select any reply received in that turn for a focused follow-up.

If the newest turn settles with zero replies, there are no follow-up targets. Earlier replies remain readable.

**Feasibility demo check.** Each advisor's reply passes the perspective check if it includes at least one concrete observation or question about the idea grounded in that advisor's role. Advisors may raise the same risk if each explains it from their own perspective.

### E04: Conversation history

Owns CAP-5. A returning user can reopen their own conversations and read the prior exchange. In a writable conversation, they can send a new message in the same discussion. Needs E01 for account ownership and E03 for panel discussion. Supports OKR-1.

Saved conversations stay available in the user's history while their Thinkerspace account exists. Plain message and focused follow-up drafts have a 2,000-character limit. A conversation becomes read-only when any confirmed advisor's request can no longer accommodate a full 2,000-character draft within the model's token budget. The owner can still reopen and read the full exchange. See the [initiative decision](../initiative-thinkerspace.md#conversation-token-limit).

History displays the submitted idea answer as the title and the panel confirmation date as the date, including for conversations with no messages. See the [title and date decision](../initiative-thinkerspace.md#conversation-history-title-and-date).

## Deferred decisions and risks

The following decisions are deferred to the respective epics.

| Deferred decision | Who settles it | When |
| --- | --- | --- |
| **OQ-6 — Panel setup details.** What intake questions, advisor roster, and panel size support the first audience? | E02 | At epic inception. |
| **OQ-7 — Advisor failure details.** How should the interface communicate missing replies, and how should it handle a turn with no replies? | E03 | At epic inception. |

| Risk | Check |
| --- | --- |
| Advisors may repeat one another, reducing the value of a panel. | Apply the [panel discussion demo check](#e03-panel-discussion) to each advisor's reply. |
| Additional advisor calls may increase the time and cost of each discussion turn. | Proposed check. Measure both as part of the panel discussion work before deciding whether they need release criteria. |
