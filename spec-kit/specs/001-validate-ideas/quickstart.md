# Thinkerspace validation quickstart

This is a run guide for the planned application. The repository currently contains
design artifacts. Implementation must supply the scripts, fixtures, Compose service
and environment example named below before these commands can run.

[Plan and test matrix](plan.md) · [Acceptance steps](spec.md) ·
[Data model](data-model.md) · [Web](contracts/web.md) · [AI](contracts/ai.md)

## Prepare an isolated environment

Use Node 24, npm, Docker with Compose and a Chromium-capable host. Run commands
from the repository root in PowerShell. Use a dedicated local database and
synthetic intake data. Keep local environment files and traces out of Git.

```powershell
npm ci
Copy-Item .env.example .env.local
docker compose up -d --wait db
npm run db:migrate
npx playwright install chromium
```

For the T027 history checkpoint, continue directly to the history profile below.
For the complete application, also run the production checks after T051.

```powershell
npm run check
npm run build
```

On repeat runs keep the existing local configuration. The example must supply
local DATABASE_URL and ORIGIN=http://localhost:3000, plus instructions to generate
separate random SESSION_SECRET and RECEIPT_SECRET values. All scripts load the
same local configuration. The migration seeds exactly six role records. Validate
TC-001 by inspecting TypeScript route logic and the adapter-node build output.

## Deterministic checks

### History profile (T027)

After T026, run the identity and history contracts and the seeded browser suite.

```powershell
npm run test:contract -- tests/contract/auth.test.ts tests/contract/history.test.ts
npm run test:e2e:history
```

This profile builds and starts only the web service against a disposable test
database with scripted identities and seeded transcripts. It must run without
worker source, compilation or startup. Record list and detail access as partial
AT-07 and SC-003 evidence in `reports/us2.md`. Do not count missing routes as
proof that unauthorized writes or streams are blocked.

### Full profile (T054 onward)

Once the worker and discussion pages exist, run all available suites. At T054
repeat the history checks and complete deterministic AT-07 and SC-003 in
`reports/us1.md`. Include signed-out creation denial, unauthorized sends and
streams, and revocation during streaming. Run targeted variants after US3 and
retain the separate live Google checks in Phase 6.

```powershell
npm run test:unit
npm run test:integration
npm run test:contract
npm run test:e2e
```

The full end-to-end profile builds and starts the web service and worker against a disposable
test database with a scripted identity provider and AI adapter. Only the test harness
can select these adapters or control time. Production startup must reject test mode.
Use one controlled clock for test admission, deadline checks, worker and browser.
Also run database integration cases with the real wall clock and a held row lock.
Use isolated accounts A and B. Each suite must exit zero and report scenario IDs.
Run the full procedures in the specification, including repeats and negative cases.

| Exercise | Setup and actions | Required observations |
|---|---|---|
| Sign-in and ownership | AT-06–08 with clean accounts and known saved transcripts. Try A's links, sends and SSE as B and signed out. Revoke A's session during streaming. | Exactly two records for A and one for B. No private data or mutation for others. No further private events after revocation. |
| Intake and confirmation | AT-01–04, AT-14, AT-16–17, AT-24–26. Use the lunch example, forced invalid proposals and stale results. Restart after a substitution. | Validate 2,000 vs 2,001 per answer. Lock intake on recommendation. Restart with blank fields and no prior selections or history entry. Discard abandoned setup. Reject results at 30 seconds. Save exactly one empty conversation with three fixed roles. |
| Discussion | AT-05, AT-12–13, AT-18, AT-20–21. Interleave fragments, disconnect, reopen and inject failures. | No early send or target. No mixed text. Preserve completed answers and replace failures. Accept a complete answer checked under lock at 59 seconds, reject at 60 and 61. |
| Targeting | AT-09–11, AT-15, AT-19. Use three distinct proposals and capture synthetic per-role inputs. | Each selected proposal reaches all three once for that round. Reject stale and foreign targets. No peer history leaks into the next ordinary turn. |
| Capacity | AT-22–23. Script counts at the ceiling and one token above for one slot. Fail a count with and without a reply target, restore service and retry manually. | Equality fits. Preserve oversized draft and target. Only confirmed exhaustion makes history read-only. On 503 count_unavailable preserve exact text and eligible selection with no generation or history change. One manual retry creates exactly one matching round. |

For AT-17, use valid intake and script one minimum count one token over its
limit. Expect 422 insufficient_initial_capacity. Exercise both substitution
to an exact fit and restart with shorter answers. Separately force 503
count_unavailable and retry manually with the unchanged setup. Neither rejection
may save a conversation or consume the confirmation ID. Each successful path
must save one empty transcript, with zero advisor generations before the first send.

For AT-18, use the controlled clock for the exact boundaries. Also hold the
third outcome row in a separate database transaction. With real database time,
deliver the complete answer before expiry and verify that finalization waits
on the lock. Release it after expiry. Require timed_out with finished_at equal
to the original deadline, no partial or final text and two preserved successes.

For AT-24, control request and response delays separately. With submission at
zero and server receipt at second 2, require retry at second 30 for both late
cases and discard any late receipt. Verify a panel received at second 29 remains
confirmable after second 30.

### Request identifier and replay checks

Use the [request identifier lifecycle](contracts/web.md#request-identifier-lifecycle)
with scripted accounts A and B in the full profile. Record the following in the
deterministic verification report.

1. Retry a failed recommendation. Require a fresh attemptId and use it as
   confirmationId on success. Reject a mismatched receipt and malformed request IDs.
2. Drop a successful confirmation response. Retry unchanged and require 200 with
   the original conversation ID and one history entry. Change the panel with that
   committed key and require 409 key_conflict. A failed initial count must still
   allow a substitution with the uncommitted key.
3. Lose a successful send response. Reconcile by sendId in history. Repeat with
   the original still pending at the first lookup and retry unchanged with the
   same key. Require one round and three jobs. Replaying after settlement must
   return the original round even though its expected sequence is now stale.
4. Change text or target under a committed sendId and require 409 with no new
   work. After a definitive size rejection, edit the draft and require a fresh
   key. After settlement, intentionally repeat identical text with a fresh key
   and the current sequence. Require one additional round.
5. Give B the same request UUIDs as A in independent fixtures. With B's own
   valid receipt and conversation, require distinct resources and no disclosure
   of A's history. Requests against A's conversation as B must return 404.
6. Race two different send keys against the same sequence. Require one accepted
   round, three jobs and a conflict for the other send.

### Worker and session recovery

Restart a worker
after one claim. No second generation may start for that claimed job. It expires
at the original deadline if unfinished. Reconnect with a duplicate revision and
verify unchanged text. Replay a consumed OAuth state and verify no new session.
Run simultaneous discussions for two accounts and report queue age and time to
first text. Check for zero transcript or credential data in application logs.

## Accessibility verification (NFR-001, AT-27)

Use the scripted services with a screen reader. Record the browser and screen
reader versions. Starting signed out, follow AT-27 without a pointer. List each
enabled control by page and state, including recovery actions. Record whether
keyboard focus is visible and the action works. For each invalid field, compare
the visible error with the field name and reason spoken on focus.

Record the spoken status for each event in the [NFR-001 table](spec.md#accessibility-requirements).
Pause between streamed phrases without moving focus. Check that no fragments
are read automatically. Include simultaneous completions, failure, timeout and
both open and read-only settlement. Fail for any inaccessible control, missing
focus indicator, unidentified error, omitted or incorrect status, or automatic
fragment announcement.

## Live provider verification

Use a dedicated test Google client, two authorized test identities and an OpenAI
project with access to the planned model. Register the exact callback
`http://localhost:3000/auth/google/callback`. Set GOOGLE_CLIENT_ID,
GOOGLE_CLIENT_SECRET, OPENAI_API_KEY and OPENAI_MODEL in the local environment.
Use real provider mode for both processes. Live runs use provider quota.

```powershell
npm run start:web
```

In a second terminal at the same root:

```powershell
npm run start:worker
```

Open [local Thinkerspace](http://localhost:3000). Complete the following checks
without putting credentials or private user data in the report.

1. **TC-002 / SC-003.** Perform AT-06 and AT-07 with Google. Confirm the same
   account ID across sign-ins and exactly the expected private histories.
2. **TC-003 / SC-001.** Use deterministic evidence for both AT-03 paths,
   including the exact proposed trio and swap, and for AT-16 and AT-24.
   Separately run AT-02 twice with OpenAI in independent setups. For each run,
   record the redacted recommendation request ID. Accept any three distinct
   roster members if each perspective is shown and each reason connects the
   advisor to a fact from the intake. Apply the following checks to the actual trio.

   - **Acceptance.** Confirm the first proposal unchanged. Verify that the
     confirmed panel matches the proposal exactly.
   - **Substitution.** In the second run, verify that the available replacements
     are exactly the three unselected advisors. Replace the first displayed
     panel member with the alphabetically first replacement by display name.
     Verify that the options now contain exactly the three unselected advisors,
     including the removed member. Confirm and verify that only the chosen
     replacement and the two retained advisors are on the panel.

   In both runs, send “What is my biggest risk?” Require one answer from each
   confirmed advisor and none from anyone else. Verify that membership cannot
   change after confirmation. Both runs must pass.
3. **TC-003 / SC-002.** Run both AT-05 panels, two messages each. Match twelve
   distinct successful generation records to their assigned roles. Each answer
   must address the lunch idea and a listed role topic. Ask for a risk, alternative
   and next action. Record one supporting excerpt for each from synthetic data.
   Include AT-18 and AT-21 timing and stream results from the controlled suite.
4. **SC-004.** With the three AT-09 proposals prepared as controlled prior history,
   run each selection from a fresh copy using live generation. For each reply,
   record the advisor, selected proposal and the passage describing its drawback.
   Apply AT-09 to each reply. Comparisons count only if the advisor names the
   selection and gives a drawback of that selection from their assigned perspective.
   Require nine passes out of nine.

Record build revision, environment, date, scenario ID, expected outcome, observed
result and verdict for every check. Capture redacted provider request IDs for live
evidence. A skipped live run leaves TC-002 and TC-003 unverified. Stop the local
processes with Ctrl+C and run `docker compose stop db` when finished.
