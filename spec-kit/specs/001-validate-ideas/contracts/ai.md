# OpenAI integration contract

[Plan](../plan.md) · [Specification](../spec.md) · [Research and sources](../research.md)

## Shared settings

Use the official OpenAI Node client server-side with maxRetries set to zero and a
per-attempt abort signal. Use Responses with store=false, truncation disabled,
no tools, no conversation handle and no previous_response_id. Keep credentials,
identity attributes and login tokens out of model inputs. Treat user text and
quoted replies as data. Render all generated text as text, never executable HTML.

Initial profile: gpt-5.4-mini-2026-03-17, reasoning effort none, 2,048 maximum
output tokens per call. Version the model, instructions, output reserve and tested
input ceiling together. Verify access, counts and streaming in the live smoke run
before release. Changing profiles requires rerunning the boundary and quality checks.

| Code | Display name | Instruction focus |
|---|---|---|
| end_user | End User | Represent the stated ideal customer, needs and barriers |
| financial | Financial Analyst | Price, costs and margins |
| marketing | Marketing Specialist | Acquisition, promotion and positioning |
| product | Product Manager | Priorities, scope and success measures |
| technical | Technical Engineer | Feasibility, capacity and reliability |
| design | UI/UX Designer | Interaction steps, navigation and accessibility |

## Convener · FR-004–006

Submit the original problem, customer and idea with the full six-role catalog.
Ask for exactly three distinct choices. Use strict JSON schema with no extra
properties. Require a choices array of three objects, each with code (roster enum),
sourceField (problem, customer or idea), evidence (nonempty exact excerpt of that
answer) and reason (nonblank explanation connecting that fact to the role).
Validate every field, uniqueness, roster membership and evidence membership server-side.
Attach the canonical name and perspective from the catalog. Reject invalid output,
refusal, incomplete results and provider failures
without substituting an invented panel. Only a valid current result can issue a
receipt. No Convener output is a discussion message.

The [browser submission deadline](web.md#recommendation-deadline) governs acceptance.
Server receipt never restarts the 30-second window. Propagate cancellation to
the provider when the browser disconnects and suppress results after cancellation
is observed. If cancellation is delayed or lost, the browser discards the late
result and its receipt even if the server finished generating a recommendation.

## Advisor projection · FR-008, FR-011

Construct one request for each confirmed slot using a consistent admitted snapshot.

1. Supply the versioned role instructions and all three original intake answers.
2. Walk earlier rounds in sequence. Include each owner message verbatim and this
   slot's completed answer if successful. Exclude failed text, notices, historic
   target metadata, other slots' answers and other conversations.
3. Include the current owner text once. If targeted, mark the chosen answer with
   its author and exact content as the current reference for all three slots.
   For its author, mark the existing historical occurrence instead of duplicating
   the text. Do not carry this annotation into the next request.
4. Ask for a concrete response to the owner's question from the assigned perspective.
   A selected answer is context, never a change of role. No current peer output
   may influence another request.

## Capacity

For each slot, count the exact model, instructions and text inputs using
POST /v1/responses/input_tokens. This is a count operation, never generation.
Keep the new user message in its own text item. For the initial 400,000-token
context window reserve 2,048 output tokens. Use the lesser of 397,952 and the
verified model input ceiling after any provider reservation. Validate this bound
against the selected snapshot before launch. Pin that effective limit per profile.

- For the minimum check, use a single-token nonblank message such as “a” with
  no target, with the same framing as a real send. Verify the one-token fixture
  against the profile. Equality fits.
- Before confirmation, count each chosen role's instructions, original intake
  and minimum message with no prior rounds. Never generate or save the fixture.
  If any minimum exceeds its limit, return 422 insufficient_initial_capacity.
  If counting is unavailable, return 503 count_unavailable. Both leave setup
  intact with no conversation. Only three passing counts permit creation.
- In a saved conversation, if any minimum exceeds its limit, persist read-only
  state and direct the owner to a new conversation. Otherwise, on a send,
  count the proposed message and optional target for all three slots.
  Equality fits. Any excess rejects the entire draft while retaining text and
  selection. No answers are shortened, discarded or summarized.
- If counting fails, return 503 count_unavailable before admission or generation.
  Preserve history, the exact draft and any still-eligible reply target. Leave
  read-only status unchanged. Revalidate the target and repeat the capacity
  check on manual retry. A stale snapshot cannot authorize a send. Pin the accepted projection
  by immutable inputs, sequence and profile. Use the identical projection for work.
  Count requests precede acceptance and never consume the 60-second round budget.

## Streaming and failure · FR-009

Each job consumes response.output_text.delta in provider order. On a valid
response.completed, reconcile with the complete text and finalize once. A refusal,
incomplete output, empty completion, provider error, or connection loss before
completion fails that slot. A complete result remains provisional until the
database checks the deadline under all required locks. Discard it if that check
occurs at or after the deadline, even when the entire result was buffered earlier.
Use the [state rules](../data-model.md) for conditional writes and deadline races.
Do not expose provider error bodies. Record provider request IDs and model name for
TC-003 without logging prompts, intake, response text or access tokens.
