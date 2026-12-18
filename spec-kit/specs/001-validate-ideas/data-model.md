# Thinkerspace data model

[Plan](plan.md) · [Web contract](contracts/web.md) · [AI contract](contracts/ai.md)

Use PostgreSQL. The server generates UUIDs for Account.id, Conversation.id,
Round.id and Outcome.id. The browser generates request UUIDs for Setup.attempt_id
and Round.send_id. Conversation.confirmation_id reuses the successful Setup.attempt_id.
Validate request IDs on the server. They never establish ownership. Scope confirmation
lookups to the authenticated owner and sends to the owned conversation. Follow the
[request identifier lifecycle](contracts/web.md#request-identifier-lifecycle).

Timestamps are UTC instants. Store intake and messages exactly as accepted. Use parameterized
queries, foreign keys and transactions. Never trust client-supplied ownership.

## Records and invariants

| Record | Fields and relationships | Constraints |
|---|---|---|
| Account | id, issuer, subject, created_at | Unique normalized Google issuer and case-sensitive subject. Email is not an identity key. |
| LoginAttempt | state_digest, browser_binding_digest, nonce, encrypted PKCE verifier, expires_at | One use, bound to initiating browser, expire after 10 minutes. Remove on consumption or expiry. |
| Session | token_digest, account_id, created_at, expires_at, revoked_at | Many per account. Store only the cookie token's digest. Reject expired or revoked sessions. |
| Advisor | code, display_name, perspective, prompt_version | Six seeded codes from the AI contract. No user-defined roles. Convener is separate. |
| Setup | attempt_id, problem, customer, idea, recommendations, receipt, selected_codes | Transient page state only. No setup table or history entry. |
| Conversation | id, owner_id, confirmation_id, confirmation_hash, problem, customer, idea, confirmed_at, last_activity_at, read_only_at, latest_sequence, model_profile | Unique owner plus confirmation ID. Sequence starts at zero. Intake and panel immutable. Index owner, last activity descending, id. |
| PanelMember | conversation_id, slot, advisor_code, prompt_version | Primary key conversation plus slot 1–3. Unique advisor per conversation. Require three at commit. |
| Round | id, conversation_id, sequence, send_id, payload_hash, owner_text, reply_outcome_id nullable, accepted_at, deadline, settled_at nullable, revision | Unique conversation plus sequence and conversation plus send ID. One unsettled round per conversation via partial unique index. |
| Outcome | id, conversation_id, round_id, slot, state, partial_text, final_text, failure_code, claimed_at, finished_at, provider_request_id | Unique round plus slot. Composite foreign keys to the same conversation's round and panel slot. Index queued jobs and pending deadlines. |

A round owns exactly one owner message and three outcomes. Enforce counts with
deferred constraint triggers on confirmation and admission. One successful outcome
is one response. Use a foreign key for reply_outcome_id and verify membership,
sequence and success on admission. Only the current message's target enters model
input. The stored reference remains available to render history.

## Validation and transitions

1. **Identity (FR-001, FR-002).** Consume the login attempt, verify Google identity,
   then upsert the account and issue a fresh session. An invalid callback creates
   neither. Restrict every conversation query, including nested stream lookups, to
   the authenticated owner. Internal worker access is limited to claimed jobs.
2. **Setup (FR-003–007).** Editing → requesting → proposed → confirmed. Before
   the first proposal, a failed request returns to editable answers. A new request
   supersedes its predecessor. Entering proposed locks intake for the rest of
   that setup, including during substitutions or receipt renewal. Restart clears
   the answers, attempt ID, receipt, proposal and selected codes and returns to
   blank editing without a history entry. Exit or refresh also clears setup. Validate
   each nonblank answer independently at 2,000 graphemes maximum. Check for an
   existing owner-scoped confirmation first. An identical replay returns the saved
   conversation and a changed payload under a committed key conflicts. For new
   confirmations verify receipt, intake and roster, then count minimum first-message
   inputs for the selected trio outside locks. Insufficient capacity or a count
   failure leaves setup proposed and writes nothing. On success recheck session,
   key and validated inputs and atomically insert the conversation and members
   using the checked profile. No automatic round.
3. **Admission (FR-007, FR-010, FR-011).** Authorize the owner and resolve any
   committed send ID before new admission checks. Reconcile timeouts before
   admitting a new send. Load latest sequence, immutable history
   and target. Reject blank messages, read-only state, pending rounds or any target
   except a success from the latest settled round of this conversation. Perform
   [capacity checks](contracts/ai.md#capacity) outside locks. Lock the conversation,
   recheck ownership, session, key, state, target and expected sequence. Reject
   stale submissions. If exhausted, persist read_only_at without appending a round.
   Otherwise insert round and three queued outcomes, advance sequence and activity
   together. Stamp acceptance using database wall time and set deadline to exactly
   60 seconds later. Never hold a database lock across a provider call.
4. **Execution (FR-008, FR-009).** Claim queued rows in deadline order using
   FOR UPDATE SKIP LOCKED and commit running state before generation. Dispatch
   the three independent requests concurrently. Use a consistent lock order for
   writes touching multiple tables (conversation, round, then outcomes). Append
   only ordered deltas to running rows. Increment revision on each visible update.
   Commit changes before notifying stream readers.
5. **Settlement.** Queued → running → succeeded or failed. Queued or running may
   time out. A success needs complete nonblank text strictly before the deadline.
   Clear provisional text on every terminal transition. Store final text only on
   success and a failure code only on failure or timeout. Terminal states never
   change. Under lock, the third terminal outcome sets settled_at and updates
   activity. Sort rounds by sequence and outcomes by panel slot, never arrival.
6. **Recovery.** For a complete answer, sample clock_timestamp() after acquiring
   all required locks, immediately before the terminal update. Use this sample
   for the deadline comparison and successful finished_at. Earlier provider
   receipt and later transaction commit do not determine eligibility.
   At or beyond the deadline, expire unfinished rows before accepting more text. Run a
   deadline timer, sweep on worker startup and reconcile on reads, streams and sends.
   Set finished_at for timeouts to the original deadline even if cleanup runs later.
   A crashed worker's running job expires without replay. Unclaimed queued work can
   still start before expiry. A disconnected browser owns no worker resources.
7. **Capacity.** After settlement check the minimum-input budget for the new
   sequence and repeat on access if unknown. Persist exhaustion only against the
   same settled sequence. Read-only is terminal. A count error is recoverable and
   cannot erase history or mark a conversation full.

## Privacy and retention

Keep confirmed history across sign-ins, including failures and empty conversations.
Never persist abandoned drafts or raw OAuth credentials in conversation records.
Clear login material after use. Restrict logs to operational metadata. Backups
require the same access controls as the database. Sharing, editing previous rounds,
and automatic regeneration are outside this design.
