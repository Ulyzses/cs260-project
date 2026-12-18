# Phase 0 research — Thinkerspace

[Plan](plan.md) · [Requirements](spec.md) · [Technology checks](coverage.md)

The brief fixes SvelteKit, TypeScript, Google OAuth and OpenAI. The following choices
resolve the remaining design questions for the initial deployment. Validate package
compatibility and commit the lockfile when scaffolding.

## Runtime and identity · FR-001–003

**Decision.** Run SvelteKit 2 with Svelte 5 and TypeScript on Node 24 LTS using
adapter-node. Use openid-client for Google authorization code flow with PKCE, a
server-side transaction and a revocable session in PostgreSQL. Resolve cookies in
the server hook, then authorize the resource in every handler.

**Rationale.** A persistent Node service can stream responses. Google subject IDs
remain stable when email changes. Opaque sessions allow revocation on sign-out.
**Alternatives considered.** Static hosting needs another trusted service. Stateless
long-lived tokens make immediate revocation harder. Separate email/password accounts
add an unrequested credential lifecycle.

[Node releases](https://nodejs.org/en/about/previous-releases) ·
[Node adapter](https://svelte.dev/docs/kit/adapter-node) ·
[SvelteKit authentication](https://svelte.dev/docs/kit/auth) ·
[Google OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect)

## Unconfirmed work and input validation · FR-003–006

**Decision.** Keep intake and proposed panel in page memory. Return a signed,
owner-bound recommendation receipt for confirmation. Count grapheme clusters with
Intl.Segmenter on client and server before any whitespace check. Preserve raw text.
**Rationale.** The server can verify the original proposal without a saved draft.
A composed emoji can occupy multiple code units but count as one visible character.
**Alternatives considered.** Browser storage can revive abandoned setup. HTML
maxlength can split or reject valid input and prevent correction of pasted text.

[Character segmentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter)

## Model behavior and capacity · FR-005, FR-007–011

**Decision.** Start with OpenAI Responses and the gpt-5.4-mini-2026-03-17 snapshot.
Use a strict structured recommendation, three isolated streamed generations and
provider input counts on the actual per-role requests. Disable provider conversation
state, truncation and SDK retries. The [AI contract](contracts/ai.md) specifies
budget calculations, inputs, refusal handling and verification.

**Rationale.** The same model supports both output modes. The provider count includes
message framing that a character estimate misses. A narrow input projection prevents
other advisors' text from entering future rounds by accident.
**Alternatives considered.** One shared conversation leaks peer answers. A single
generation for three roles couples their failures. Summaries and rolling windows
violate the clarified history rule. Counting adds requests before acceptance, so
measure count latency and cache only identical immutable inputs if needed.

[Model capabilities](https://developers.openai.com/api/docs/models/gpt-5.4-mini) ·
[Structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs) ·
[Streaming](https://developers.openai.com/api/docs/guides/streaming-responses) ·
[Input counts](https://developers.openai.com/api/reference/resources/responses/subresources/input_tokens/methods/count/) ·
[Responses options](https://developers.openai.com/api/reference/resources/responses/methods/create/) ·
[SDK retries](https://github.com/openai/openai-node#retries)

## Durable rounds and browser recovery · FR-003, FR-007–011

**Decision.** Use PostgreSQL 17 with pg and versioned SQL migrations. A separate
Node worker claims committed outcome rows with SKIP LOCKED. Store the original
absolute deadline, use database wall time for terminal writes and expose versioned
round snapshots over same-origin server-sent events (SSE).

**Rationale.** Admission, history and job creation commit together. A browser can
close without cancelling model work. Replacing a snapshot avoids duplicated text
after reconnect. A start-of-transaction clock can misclassify late results.
**Alternatives considered.** Request-bound generation fails on disconnect. Redis
would require coordinating two stores. A bidirectional socket adds recovery work
when only the server needs to push. Polling the entire transcript wastes bandwidth.

[PostgreSQL locking](https://www.postgresql.org/docs/17/sql-select.html#SQL-FOR-UPDATE-SHARE) ·
[Partial indexes](https://www.postgresql.org/docs/17/indexes-partial.html) ·
[Database clocks](https://www.postgresql.org/docs/17/functions-datetime.html) ·
[SSE reconnect semantics](https://html.spec.whatwg.org/multipage/server-sent-events.html)

## Verification and operations · all requirements

**Decision.** Combine Vitest, real PostgreSQL integration tests, Playwright, a
controllable service clock, scripted provider adapters and a separate live smoke run.
Measure queue age, admission latency, first visible text, deadlines, stream reconnects,
failures by category and accepted rounds per minute. Correlate by opaque request ID.
**Rationale.** Browser time alone cannot drive database expiry. Deterministic cases
exercise races and exact boundaries. Live checks establish provider provenance and
actual response quality. **Alternatives considered.** Live-only tests cannot reliably
reproduce partial failures. Mock-only tests cannot prove the technology constraints.

[Vitest timers](https://vitest.dev/guide/mocking/timers) ·
[Playwright clock](https://playwright.dev/docs/clock)

No unresolved design choices block Phase 1. The brief supplies no concurrency or
uptime target. Establish a baseline before setting capacity or service commitments.
