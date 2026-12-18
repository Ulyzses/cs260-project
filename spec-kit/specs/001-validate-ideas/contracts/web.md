# Browser and server contract

[Plan](../plan.md) · [State rules](../data-model.md) · [OpenAI contract](ai.md)

## Pages and controls

| Page | Behavior |
|---|---|
| / | Offer Google sign-in or direct a signed-in owner to history. Cancellation or failure leaves a retry action. |
| /conversations | List only the owner's confirmed discussions by last activity descending, then ID. Show an idea excerpt, panel and state. Empty history offers a new discussion. |
| /conversations/new | Ask the three FR-004 questions verbatim in order. Show field errors without losing input. During a request disable duplicate submission. Display recommendations with reasons and role descriptions. Offer every unselected role as a one-for-one replacement and refresh the choices after each swap. The current six-role roster always leaves three alternatives. Require explicit confirmation. |
| /conversations/{id} | Show the intake, fixed panel and ordered rounds. A new transcript has zero messages. Render each answer progressively in a labeled slot. Show named failures. Permit one eligible reply selection, replacement or clear. Display referenced author and answer on saved targeted messages. |

Once a recommendation appears, show the three answers as read-only while keeping
panel substitutions available. Offer **Restart setup** to clear all setup state
and reopen a blank intake. Require a new recommendation before confirmation.
Clear setup on page exit, sign-out or reload, including back/forward cache restoration.
Keep drafts in memory. Reset selection after acceptance. Retain an eligible
selection on oversized drafts and temporary capacity-check failures.
During a round disable send and all reply controls. In read-only state show
the full transcript and a new-conversation action. Restore status after reconnect.

### Keyboard and screen reader behavior

Apply [NFR-001](../spec.md#accessibility-requirements) across all pages. Give
every enabled control a keyboard action and visible focus indicator. Associate
each visible error with its labeled field so focusing it exposes the reason.
Use a status region separate from the streamed text. Announce both names on a
swap, the target advisor on selection or replacement, and removal on clearing.
Announce round start, then each advisor's name and success, failure or timeout.
At settlement report whether sending is available. If availability changes
after the capacity check, announce the updated state. Preserve all outcomes
when several arrive together. Keep streamed fragments outside live regions.

## Recommendation deadline

Start a monotonic timer when the owner submits valid intake, before sending
the request. Use a fresh attempt ID and timer for each manual retry. Accept a
complete recommendation and its receipt only for the current attempt and only
when elapsed time is strictly below 30 seconds. Check elapsed time on response
even if the timeout callback has yet to run. Stop the timer on success so the
owner can review the panel without a confirmation deadline.

At 30 seconds invalidate a still-pending attempt, preserve all three answers,
show the timeout and enable manual retry immediately. Abort the request without
waiting for cancellation to finish. Never display or use a late panel or receipt.

## Authentication and transport

Use same-origin HTTPS in production. Start Google OAuth at GET /auth/google.
Bind one-use state, nonce and PKCE S256 to the browser. Register the exact
GET /auth/google/callback URI. Request openid scope. Exchange code server-side,
verify signature, issuer, audience, expiry and nonce, then create or reopen the
account. Redirect with 303 to history or to a retry page on failure. Rotate a
random 256-bit session token on login. Set HttpOnly, SameSite=Lax, Path=/,
Secure outside loopback development, with a seven-day absolute lifetime.
POST /auth/logout revokes the session and clears the cookie, returning 204.

Private pages redirect signed-out visitors to sign-in. All API and SSE routes
require a current session. Enforce exact Origin on mutations and JSON content type
for API POSTs. Use Cache-Control: private, no-store. Never put draft content or
credentials in URLs. Unauthorized object lookups return the same 404 as missing IDs.

## JSON endpoints

Paths below are relative to /api. IDs are UUIDs. Times are UTC ISO 8601 strings.
Send JSON objects containing exactly the listed fields. Intake is an object with
problem, customer and idea strings. Panel is an ordered array of three role codes.

| Request | Input | Success |
|---|---|---|
| POST /recommendations | attemptId, intake | 200 with attemptId, choices, roster and receipt. See the [choice fields](ai.md). |
| POST /conversations | confirmationId, intake, receipt, panel | 201 with the confirmed conversation snapshot. No generated messages. |
| GET /conversations | No body | 200 with items containing id, ideaExcerpt, panel, lastActivityAt and state. |
| GET /conversations/{id} | No body | 200 with conversation snapshot. |
| POST /conversations/{id}/rounds | sendId, expectedSequence, text, replyOutcomeId (UUID or null) | 202 with the admitted round snapshot and eventsUrl. |
| GET /conversations/{id}/rounds/{roundId}/events | EventSource, no body | 200 text/event-stream for the authorized round. |

Sign the recommendation receipt over account ID, session binding, attempt ID,
intake digest, recommended trio and roster version. For a new confirmation validate
the receipt, matching attempt ID, unchanged intake and three distinct allowed final
codes. Keep receipts in page memory only.
For a new confirmation, run the [minimum capacity check](ai.md#capacity)
on the submitted trio before saving. A failed check leaves the receipt and
choices intact and does not consume the confirmation ID. Recheck after a swap.

A conversation snapshot contains id, intake, panel, state (ready, pending or
read_only), latestSequence and rounds. Each round contains id, sequence, sendId,
text, replyOutcomeId, acceptedAt, deadline, revision, settledAt (nullable) and
three outcomes in panel order. Each outcome has id, code, state (queued, running,
succeeded, failed or timed_out), text and nullable failureCode. Text is empty
for failures, provisional while running, and final on success. Omit all secrets,
internal prompts and provider IDs.

## Request identifier lifecycle

The server assigns account, conversation, round and outcome UUIDs. Authenticate
the caller and authorize the resource before any replay lookup. Reject malformed
request UUIDs with 400 invalid_request. Knowing a key grants no access.

| Browser request ID | Creation and reuse | Scope |
|---|---|---|
| attemptId | Generate a fresh UUID for each valid recommendation submission or manual retry. Ignore responses for earlier attempts. | Current setup attempt |
| confirmationId | Copy the successful attemptId bound to the receipt. Keep it through substitutions and failed capacity checks. A fresh recommendation supplies a new ID. | Authenticated owner |
| sendId | Generate a fresh UUID for each intentional message, even repeated text. Keep it for an unchanged retry. After a definitive rejection, editing the text or changing the target starts a new send with a new UUID. | Owned conversation |

For confirmation and send, compare the canonical request fields other than the key.
Confirmation compares the exact intake, receipt and ordered panel. A send compares
expectedSequence, exact text and replyOutcomeId including null. Commit the scoped
key and payload hash atomically with the resource. Rejection leaves an unused key
unconsumed. Before checking current capacity, sequence or target eligibility, return
200 with the original resource for an identical committed retry, or 409 key_conflict
for changed content. Repeat the lookup under lock to resolve concurrent duplicates.
Neither replay outcome starts new work.

If confirmation delivery is uncertain, retry the unchanged confirmation with the
same ID. For an uncertain send, fetch the owned conversation and match sendId
before allowing a replacement. If present, use the saved round. If absent, the
original may still be in flight. Retry only the unchanged request with the same
ID until its outcome is known. Never silently send the draft under a fresh key.

## Stream lifecycle

Send a round event with a complete current round snapshot on every connection,
including reconnects. Set SSE id to the per-round revision. Subscribe to committed
changes before reading the initial snapshot. On notifications fetch the newest
version, with periodic reconciliation for missed notifications. The browser
replaces a slot's cumulative text, ignores older or duplicate revisions within
the same round and closes EventSource at settlement. Refresh conversation state
to reconcile read-only status and eligibility. The server sends heartbeat comments
every 15 seconds, disables proxy buffering, rechecks session and ownership before
each emission, and ends access on expiry or revocation. Losing this connection
never stops a job. After network loss reload the snapshot and reconnect if pending.

## Error responses

Use an error object containing code, display-safe message and optional fieldErrors.
No rejected send appends a message. An expired round is reconciled before admission.

| HTTP | Codes | Client action |
|---|---|---|
| 400 / 415 | invalid_request, unsupported_media | Correct the request. |
| 401 / 403 | sign_in_required, origin_denied | Clear private state on session loss. Reject foreign-origin writes. |
| 404 | not_found | Show no resource details. |
| 409 | pending, stale_sequence, invalid_target, read_only, key_conflict | Reconcile history. Clear stale targets, block pending sends or offer a new conversation as appropriate. |
| 422 | invalid_intake, invalid_panel, invalid_receipt, blank_message, draft_too_large | Identify offending input. Preserve editable text and any still-valid target. For an invalid receipt, offer a fresh recommendation using the locked answers or restart setup. |
| 422 | insufficient_initial_capacity | Explain that the panel cannot fit a first message. Keep setup open and offer substitution or Restart setup for shorter answers. |
| 503 | count_unavailable | Explain the temporary failure and offer manual retry. On confirmation preserve locked intake, receipt and panel without saving. On send keep the exact draft editable and the eligible reply selected without marking the conversation read-only. |
| 503 / 504 | recommendation_unavailable, recommendation_timeout | Preserve open form data, explain the failure and allow manual retry. |

Advisor failures after admission are individual outcomes delivered through the
stream and history. They never invalidate the other advisors' successful answers.
