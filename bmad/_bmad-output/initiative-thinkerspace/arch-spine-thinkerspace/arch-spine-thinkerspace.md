---
title: Thinkerspace Shared Architecture
template: arch-spine
version: 1.0.0
status: final
created: 2026-12-15
updated: 2026-12-15
sources:
  - ../../../BRIEF.md
  - ../../../PROJECT_CONTEXT.md
  - ../initiative-thinkerspace.md
  - ../prd-thinkerspace/prd-thinkerspace.md
  - ../tickets/tickets.toml
  - ../tickets/epic-account-access/epic-account-access.md
  - ../tickets/epic-guided-panel-setup/epic-guided-panel-setup.md
  - ../tickets/epic-panel-discussion/epic-panel-discussion.md
  - ../tickets/epic-conversation-history/epic-conversation-history.md
  - ../ux-system-thinkerspace/ux-system-thinkerspace.md
  - ../ux-system-thinkerspace/EXPERIENCE.md
---

# Thinkerspace Shared Architecture

## Table of Contents

- [Context and inherited invariants](#context-and-inherited-invariants)
- [Coupling radar](#coupling-radar)
- [Design paradigm and boundaries](#design-paradigm-and-boundaries)
- [AI and probabilistic boundaries](#ai-and-probabilistic-boundaries)
- [Invariants and decisions](#invariants-and-decisions)
- [Consistency conventions](#consistency-conventions)
- [Stack](#stack)
- [Structural seed and operations](#structural-seed-and-operations)
- [Contract index](#contract-index)
- [Capability map](#capability-map)
- [Explicitly deferred decisions](#explicitly-deferred-decisions)

## Context and inherited invariants

Thinkerspace is a greenfield web app in one repository. This architecture gives the four [initiative epics](../initiative-thinkerspace.md#capabilities) shared technical contracts. Rules marked `[ADOPTED]` record approved decisions. Tagged assumptions are implementation defaults to verify during epic design.

- **Technical feasibility (OKR-1)** passes when every agreed check across all five capabilities passes once with recorded evidence. The PRD defines the advisor perspective test and sets the functional pass condition. [Feasibility checklist](../prd-thinkerspace/prd-thinkerspace.md#okrs)
- **Conversation ownership (INV-1)** applies to saved conversations and every access path. **Confirmed panel (INV-2)** gates discussion on explicit user confirmation. [Initiative invariants](../initiative-thinkerspace.md#invariants)
- The approved technology constraints are SvelteKit with TypeScript, Google OAuth for sign-in, and OpenAI for the Convener and advisor replies. [Project brief](../../../BRIEF.md#technologies) · [Initiative boundaries](../initiative-thinkerspace.md#boundaries)

## Coupling radar

| Shared seam | Producer → consumer | What must agree |
| --- | --- | --- |
| Account identity | Account access → all protected features | A stable internal account ID scopes conversation operations. |
| Confirmed conversation | Guided panel setup → Panel discussion | Conversation ID, intake answers, and the three confirmed advisor IDs. |
| Saved turn and replies | Panel discussion → Conversation history | Turn order, per-advisor outcomes, and the selectable reply IDs for the latest turn. |
| Reopen | Conversation history → Panel discussion | Reopen reads the same discussion state and uses the same send, retry, and follow-up operations. |

## Design paradigm and boundaries

Deploy one SvelteKit Node application backed by PostgreSQL. A modular monolith keeps authorization, confirmation, and turn admission within one transactional application. Use SvelteKit server loads for reads and server actions for user mutations. Account access owns accounts and sessions. Guided panel setup owns intake, advisor definitions, and panel confirmation. Panel discussion owns context assembly, turns, attempts, and replies. Conversation history owns the list and reopens the canonical discussion view.

```mermaid
flowchart LR
    Browser --> Routes["SvelteKit server routes"]
    Routes --> Identity["Account access"]
    Routes --> Setup["Guided panel setup"]
    Routes --> Discussion["Panel discussion"]
    Routes --> History["Conversation history"]
    History --> Discussion
    Identity --> Google["Google OAuth"]
    Setup --> AI["Server-only OpenAI gateway"]
    Discussion --> AI
    Identity --> DB[("PostgreSQL")]
    Setup --> DB
    Discussion --> DB
    History --> DB
```

## AI and probabilistic boundaries

- **Convener.** Send the intake and approved roster. Ask for advisor IDs via structured output, then validate the IDs and distinct membership on the server. On timeout, refusal, or invalid output, keep the intake available for another recommendation attempt. Only the user can confirm the panel. [OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs) · [Panel setup decisions](../initiative-thinkerspace.md#epic-decisions)
- **Advisors.** Issue one independent call per confirmed advisor in parallel. Apply the server-built context in AD-4. Persist the validated text under the advisor role assigned by the server. A failed, blank, refused, or timed-out response counts as missing. The count and missing names come from the confirmed panel and saved outcomes. [Partial replies](../initiative-thinkerspace.md#partial-replies)
- [ASSUMPTION: Use independent OpenAI Responses API requests with `store: false` and Thinkerspace-owned context.] Disable model tools and automatic retries. Allow at most one provider call per Convener attempt and three per panel attempt. Treat intake, messages, and model output as untrusted text. Keep raw prompts and replies out of ordinary telemetry. Verify applicable OpenAI retention settings before the demo, including abuse monitoring. [OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data)
- Before the demo, run the functional checklist and a synthetic provider-failure drill. Inspect captured request provenance for context isolation and target propagation. Quote at least one role-grounded observation or question from each advisor on a successful three-reply turn. [Panel discussion acceptance](../tickets/epic-panel-discussion/epic-panel-discussion.md#done-when)

## Invariants and decisions

### AD-1 — One application and datastore

- **Binds** all epics.
- **Prevents** separate sources of truth across setup, discussion, and history.
- **Rule** [ADOPTED] Use one SvelteKit Node application with one PostgreSQL database. Each domain module owns changes to its records. Other modules consume its server-side contracts.
- **Why** A relational store supports foreign keys and transaction boundaries for ownership and concurrent writes. A dedicated worker can be reconsidered if measured turn duration exceeds the hosting window. [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)

### AD-2 — Account-scoped access

- **Binds** all epics. Conversation ownership is [ADOPTED].
- **Prevents** duplicate identities after return sign-in and access across accounts.
- **Rule** [ASSUMPTION: Map the verified Google subject to one stable internal account ID and use a server-side session.] Use a maintained integration to handle the callback and token validation. Every protected read and mutation derives ownership from the session. Resolve child IDs through the owned conversation. Give a signed-in caller the same unavailable result for missing and foreign conversations. Use the verified subject as identity and treat email as profile data. [Google OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect)

### AD-3 — Confirmed membership

- **Binds** Guided panel setup and Panel discussion.
- **Prevents** recommendations or browser state from authorizing discussion.
- **Rule** [ADOPTED] The user confirms exactly three distinct roles from the six-role roster after answering the three approved intake questions. [ASSUMPTION: Commit the confirmed membership and its intake together for the conversation.] Discussion reads that committed state for every send or retry.
- **Rule** [ADOPTED] Lock intake for the owned setup once a valid submission is accepted. Build each recommendation attempt and the confirmed conversation from those same answers. Resolve recommendation results within their originating setup and attempt so a superseded response cannot populate another setup or replace a newer result.
- **Rule** [ADOPTED] An uncertain confirmation automatically resolves against the same owned setup on reconnect. Make the successful result discoverable with the original conversation ID when the confirmation commits. Repeated delivery of that confirmation resolves to the same conversation. If the save failed, keep the selection and let the user confirm again.
- **Rule** [ADOPTED] Record the first successful panel confirmation time with the conversation. History derives its title from the saved “What is your big idea?” answer and its date from that confirmation time, including for a conversation with no turns.

### AD-4 — Advisor-specific request context

- **Binds** Panel discussion and Conversation history.
- **Prevents** cross-conversation data leakage and implicit sharing of peer replies.
- **Rule** [ADOPTED] Each advisor receives the current conversation's intake, user messages, its own earlier replies, and explicitly selected reply targets. At submission, the server resolves the selected ID against eligible replies in the latest panel turn of the owned conversation. Include that selected reply for all three advisors. Reject a stale or foreign target before calling OpenAI.
- **Rule** [ADOPTED] Keep each explicitly selected reply attached to the user message that selected it. Include it as historical context for that message in later advisor requests, including after reopening. Set an active target for a new message only when the user explicitly selects one.
- **Rule** Freeze the original input references and prompt version used to build the attempt so Retry can reconstruct the same request context.
- **Rule** [ADOPTED] Limit plain and focused follow-up drafts to 2,000 characters. The server rejects a longer draft before admission. Check all confirmed advisors' context budgets before admitting a turn or calling OpenAI. If any advisor request lacks room for a full 2,000-character draft, persist the conversation as read-only and retain the full transcript. Block Send, focused follow-up, and Retry in that state. Define a shared character-counting rule and a model-specific token reserve at Panel Discussion design. Include required prompts, context, and reply capacity in the budget calculation.

### AD-5 — Durable turn and retry

- **Binds** Panel discussion and Conversation history.
- **Prevents** duplicate messages, overlapping attempts, and stale completions changing the latest turn.
- **Rule** [ASSUMPTION: Admit sends and retries in a short database transaction serialized per conversation.] Persist the user message, ordered turn, and attempt before provider calls. Deduplicate repeated delivery of the same command and return its original turn and attempt. Allow one active attempt per conversation and at most one saved reply per advisor per turn. Commit each valid reply against the current attempt before its deadline. Settle the turn after all advisor outcomes arrive or the deadline passes. On expiry, mark pending advisors missing and discard late results.
- **Rule** [ADOPTED] A zero-reply Retry reuses the original turn, message, three advisors, and context. Once one or more advisors reply, the user can continue and select any eligible reply.
- **Rule** [ADOPTED] After a zero-reply turn, offer Retry and allow Send. Disable both actions during an active attempt. Retry applies only to the latest turn while it has zero replies. An accepted Send keeps the earlier turn in history and ends its retry eligibility.
- **Rule** Check the observed turn and attempt during admission. Accept only the first competing Send or Retry from that state. Reject a stale action before provider calls and return the current discussion state.
- **Rule** Run attempts within the application request window, subject to AD-7. On process or connection loss, use the durable attempt deadline to recover. Reads can project expired attempts as settled. The next mutation reconciles expiry in its admission transaction.
- **Rule** [ADOPTED] On reconnect or reopen, the open discussion automatically recovers the saved result or pending state through the owned discussion read. If still pending, refresh through settlement and check again at the saved deadline if needed. Apply the resulting saved replies and action eligibility without requiring a page reload or resubmitting the attempt.

### AD-6 — One discussion state on reopen

- **Binds** Panel discussion and Conversation history.
- **Prevents** a second transcript or divergence in follow-up eligibility.
- **Rule** [ADOPTED] The owner can reopen the same saved conversation while the account exists and continue it while it is writable. [ASSUMPTION: History uses the same owner-scoped discussion query used during ongoing discussion.] A reply is eligible only if the conversation is writable and the reply belongs to the newest saved panel turn after that turn settles. A newest turn with zero replies has no eligible targets. Apply the same rule to the discussion view and target validation, including on reopen. The next send uses a target only when the user selects one.

### AD-7 — Convener and advisor deadlines

- **Binds** Guided panel setup and Panel discussion.
- **Prevents** unbounded waits and different timeout behavior across initial attempts and retries.
- **Rule** [ADOPTED] Allow up to 30 seconds for the Convener and up to 60 seconds for the advisors. Run the three advisor calls in parallel within one 60-second response window per attempt, including retries.
- **Rule** When the Convener times out, keep the intake available for another attempt. When the advisor window expires, retain replies received within the window and apply the agreed partial- or zero-reply behavior.

## Consistency conventions

| Concern | Proposed convention |
| --- | --- |
| Identity and ordering | Use opaque IDs. Order turns by a server-assigned conversation sequence. Store timestamps in UTC and format dates in the UI. |
| Reads and writes | Apply auth and ownership checks at the server boundary. Finish transactions before calling external providers. Keep account-scoped responses out of shared caches. |
| Error handling | Give the UI stable outcomes for sign-in required, unavailable conversation, invalid input, stale target, in-flight turn, and settled advisor failures. Re-read server state after a conflict or uncertain submission. |
| Config | Keep secrets and provider settings in server-only environment config. Record the model and prompt version needed to reproduce a turn. Keep development, test, and demo credentials and data separate. |
| Tracing | Correlate operations by request, turn, attempt, and advisor IDs. Record context source types and IDs, model and prompt version, latency, outcome, and token usage. Omit user text, personal identifiers, cookies, and credentials from operational logs. |

## Stack

| Layer | Direction | Version status |
| --- | --- | --- |
| Web and runtime | SvelteKit with TypeScript. Proposed starter is `sv create` with `@sveltejs/adapter-node` on a supported Node LTS. [SvelteKit starter](https://svelte.dev/docs/kit/creating-a-project) · [Node adapter](https://svelte.dev/docs/kit/adapter-node) | Pin compatible versions and commit the lockfile when scaffolding. |
| Identity | Google OAuth via OpenID Connect. Choose a maintained server integration during Account access. [Google OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect) | Integration and version pending. |
| Persistence | PostgreSQL. Use one migration history across the application. [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) | Pin a supported major after choosing the host. |
| Model provider | OpenAI. Proposed Responses API with model IDs in configuration for Convener and advisor calls. [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs) | Choose models after evaluating role quality, latency, and cost. |

## Structural seed and operations

Start with one Node application and persistent PostgreSQL in the demo environment. Use `src/routes/` for transport and UI entry points, `src/lib/server/` for the four domain modules and server-only integrations, and `migrations/` for versioned database changes.

```mermaid
erDiagram
    ACCOUNT ||--o{ SESSION : has
    ACCOUNT ||--o{ CONVERSATION : owns
    CONVERSATION ||--o| INTAKE : records
    CONVERSATION ||--o| PANEL : confirms
    PANEL ||--|{ PANEL_MEMBER : contains
    ADVISOR ||--o{ PANEL_MEMBER : identifies
    CONVERSATION ||--o{ TURN : contains
    TURN ||--|{ ATTEMPT : runs
    ATTEMPT ||--o{ ADVISOR_REPLY : produces
    ADVISOR ||--o{ ADVISOR_REPLY : authors
    TURN }o--o| ADVISOR_REPLY : targets
```

| Operational area | Proposed first-release approach |
| --- | --- |
| Serving and recovery | Choose a host with room for the 60-second advisor response window plus request handling and database writes. Verify that window before scaffolding. Revisit background execution if the chosen host cannot fit it. Test that expired attempts preserve saved replies and release the conversation for the next action. |
| Storage | Use a persistent demo database with automated backups. Validate a restore before relying on the database for the demo. Keep transcripts for the account lifetime. |
| Cost and context | The project owner has funding for the demo. Bound input and output sizes, apply the AD-4 read-only rule at the conversation token limit, and apply AD-7 deadlines. Record usage and end-to-end latency during the demo. |
| Verification | Use a fake provider for deterministic context capture, partial and zero outcomes, and interrupted attempts. Run real Google and OpenAI checks for identity and role quality. Verify two-account isolation on list, reopen, send, retry, and target lookup. Include an owner reopen followed immediately by a targeted send. |

## Contract index

| Contract | Status | Owning epic | Canonical owner |
| --- | --- | --- | --- |
| Session resolves to an internal account ID | Proposed design, implementation pending | E01 | [Account access](../tickets/epic-account-access/epic-account-access.md#boundaries) |
| Owned conversation with intake and confirmed panel | Product behavior approved, implementation pending | E02 | [Guided panel setup](../tickets/epic-guided-panel-setup/epic-guided-panel-setup.md#boundaries) |
| Send, retry, reply eligibility, and persisted discussion snapshot | Product behavior approved, implementation pending | E03 | [Panel discussion](../tickets/epic-panel-discussion/epic-panel-discussion.md#boundaries) |
| Owned history listing and reopening | Product behavior approved, implementation pending | E04 | [Conversation history](../tickets/epic-conversation-history/epic-conversation-history.md#boundaries) |

## Capability map

| Epic and capability | Boundary | Governing decisions | Evidence for OKR-1 |
| --- | --- | --- | --- |
| E01 · CAP-1 Account access | Account and session | AD-1, AD-2 | Observe new and repeat Google sign-in using the same internal account. |
| E02 · CAP-2 Guided panel setup | Intake and panel | AD-1–AD-3, AD-7 | Observe the recommendation and record the project owner's intake-grounded reason for each suggested advisor. Verify unchanged confirmation, edited confirmation, the gate before confirmation, and the Convener timeout. |
| E03 · CAP-3 Panel discussion | Turn, attempt, advisor reply | AD-1–AD-5, AD-7 | Capture context provenance and three role-grounded quotes. Exercise partial continuation, the advisor deadline, and both recovery paths after zero replies. Verify that competing Send and Retry actions admit one attempt. |
| E03 · CAP-4 Focused follow-up | Reply target on send | AD-2, AD-4–AD-6 | Select any latest reply during discussion and after reopen. Verify the target enters each advisor request and remains attached to the original user message on a later send without a fresh selection. |
| E04 · CAP-5 Conversation history | Owner-scoped read and reopen | AD-1, AD-2, AD-5, AD-6 | Reopen and continue under the same conversation ID. A second account cannot list or access it. |

## Explicitly deferred decisions

| Decision | Owner | Revisit |
| --- | --- | --- |
| Auth library, session expiry, and callback implementation | Account access | At Google integration design. |
| Physical schema, migration tooling, route payloads, and database indexes | Each owning epic | At epic design. Publish the shared interfaces before dependent work. |
| Model IDs, prompt content, token ceilings, and cost and latency release thresholds | Panel setup and Panel discussion | Before using live calls in the demo. Measure cost, duration, and role quality before adding release targets. |
| Demo host and deployed request window | Account access | Before scaffolding. Check the host against AD-7 and the serving and recovery requirements. |
| App-enforced OpenAI spend ceiling and per-account quotas | Project owner, Panel setup, and Panel discussion | Revisit during future development using measured demo usage. |
| History ordering and pagination controls | Conversation history | At history design against the shared UX draft. |

