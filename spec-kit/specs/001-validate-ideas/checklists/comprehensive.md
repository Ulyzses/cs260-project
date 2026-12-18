# Comprehensive Checklist: Thinkerspace idea validation

**Purpose**: Review the clarified requirements and design together before generating tasks.

**Created**: 2026-12-11

**Feature**: [Validate ideas with an AI advisory panel](../spec.md)

**Review ownership**: This checklist belongs to the reviewer. Mark an item `[x]` only
when the cited documents support a single, objectively reviewable answer. The mark
records requirements quality and makes no claim about implementation progress.

**Review sources**: [Brief](../../../BRIEF.md) · [Constitution](../../../.specify/memory/constitution.md) ·
[Coverage](../coverage.md) · [Plan](../plan.md) · [Data model](../data-model.md) ·
[Web contract](../contracts/web.md) · [AI contract](../contracts/ai.md) ·
[Validation guide](../quickstart.md)

## Requirement completeness

- [x] CHK001 Does the coverage table account for every obligation in the five brief items, including the option to substitute advisors and the whole panel's use of a selected answer? [Completeness, Coverage §Functional coverage]
  - Coverage rows 1–5 map to FR-001–011. FR-006 covers substitutions and FR-011 sends the selection to all three advisors.
- [x] CHK002 Do the identity requirements distinguish first sign-in, returning access, cancellation and failed authorization, including the account and session state after each? [Completeness, Spec §FR-001, AT-06, AT-08]
  - AT-06 distinguishes creation from reuse. AT-08 and data model step 1 leave no new account or session after unsuccessful authorization.
- [x] CHK003 Does the history definition include confirmed discussions with zero messages, pending rounds, completed answers, failures and retained reply references? [Completeness, Spec §FR-003, AT-06, AT-17, AT-20]
  - AT-17 covers empty history entries, AT-20 restores ongoing and settled work, and FR-003 retains answers, failures and references.
- [x] CHK004 Are the three intake prompts, their order and the correction rules for each invalid field specified together? [Completeness, Spec §FR-004, AT-01, AT-26]
  - FR-004 gives the exact ordered questions and preserves every field for correction. AT-01 and AT-26 exercise each position.
- [x] CHK005 Does the roster define six distinct perspectives and separate the End User advisor, the human owner and the Convener without overlapping responsibilities? [Completeness, Spec §FR-005, §FR-008, §Key Entities]
  - The six perspective rows assign separate topics. Key Entities distinguishes the customer role from the owner and limits the Convener to recommendations.

## Requirement clarity

- [x] CHK006 Is the 2,000-character limit defined per answer with an unambiguous counting rule for compound emoji, line breaks and surrounding whitespace? [Clarity, Spec §FR-004, AT-26]
  - FR-004 counts spaces and line breaks before trimming. Research §Unconfirmed work specifies grapheme segmentation, so a composed emoji counts once.
- [x] CHK007 Does the wording distinguish an intake submission, a confirmed conversation and the first discussion message, including which event begins saved history? [Clarity, Spec §FR-003, §FR-007, AT-17, AT-25]
  - AT-25 discards unconfirmed setup. AT-17 saves the empty conversation on confirmation and starts round one only on the first send.
- [x] CHK008 Are the guaranteed roster size and permitted replacements clear before and after a substitution? [Clarity, Spec §FR-005, §FR-006, AT-03, AT-14]
  - The owner ruled out reduced rosters. At least six advisors are always available. AT-03 checks all three alternatives before and after a swap on the current roster. AT-14 covers Convener failure separately.
- [x] CHK009 Do the requirements distinguish provisional text, a completed answer and a settled round precisely enough to determine when each becomes eligible for a reply? [Clarity, Spec §FR-008, §FR-009, §FR-010, AT-21]
  - Key Entities excludes provisional text and failures. AT-21 blocks even completed answers until the last slot settles.

## Consistency across artifacts

- [x] CHK010 Do the specification, data model and web contract agree that exactly three distinct advisors remain fixed from confirmation onward, including before the first message and after reopening? [Consistency, Spec §FR-006, AT-03, AT-04, AT-16]
  - Data model steps 2–3 and the web confirmation endpoint enforce three distinct immutable slots. AT-16 covers all three attempted changes.
- [x] CHK011 Does the AI contract preserve the same permitted history as the specification for ordinary rounds, including each advisor's own earlier answers and excluding peer answers? [Consistency, Spec §FR-008, AT-19]
  - AI §Advisor projection steps 1–4 match AT-19, including the current message and excluding prior and in-progress peer output on ordinary sends.
- [x] CHK012 Do the history and AI requirements distinguish a permanent reply reference for the owner from a one-round exception to advisor isolation? [Consistency, Spec §FR-003, §FR-011, AT-09, AT-19]
  - Web §Pages preserves the referenced author and answer. AI §Advisor projection drops the annotation and peer content on the next ordinary send.
- [x] CHK013 Do all documents use the same rule for reply eligibility after refresh, a new sign-in, a newer round or permanent exhaustion of conversation capacity? [Consistency, Spec §FR-010, AT-11, AT-15, AT-22]
  - AT-11 and AT-15 define expiry and persistence within one conversation. AT-22 and data model step 7 make exhaustion terminal.
- [x] CHK014 Does the plan distinguish the brief's mandatory technologies from proposed design choices, with a separate evidence requirement for each mandatory constraint? [Traceability, Coverage §TC-001, §TC-002, §TC-003]
  - Research identifies the four required technology names. Plan release checks separate build and route evidence, Google authorizations and OpenAI records.

## Acceptance criteria quality

- [x] CHK015 Does each functional requirement retain every linked acceptance scenario in the plan, including shared scenarios that address more than one obligation? [Traceability, Plan §Implementation sequence and traceability, Constitution §Requirement Traceability]
  - All 49 functional links match across 11 FR rows and 26 distinct tests. The plan also links NFR-001 to AT-27.
- [x] CHK016 Are the two panel-selection paths, three prohibited changes and expired recommendations separately measurable in the first success criterion? [Measurability, Spec §SC-001, AT-03, AT-16, AT-24]
  - SC-001 requires both exact panels, zero changes across three attempts and zero expired results with retry at 30 seconds from submission.
- [x] CHK017 Does the quality rubric distinguish advice specific to the example idea from generic role keywords and define what qualifies as a risk, alternative and next action? [Measurability, Spec §SC-002, AT-05]
  - AT-05 requires both a role topic and a lunch-service connection. SC-002 requires quotable harm, a delivery alternative and an action to test the idea.
- [x] CHK018 Does the privacy criterion specify the complete expected history for both owners and the absence of disclosure or mutation for unauthorized visitors? [Measurability, Spec §SC-003, AT-06, AT-07]
  - AT-06–07 and the quickstart ownership exercise require exactly two histories for A and one for B, with no unauthorized content or changes.
- [x] CHK019 Are the three selected proposals and nine expected answers defined precisely enough to judge a reply that names the right proposal but discusses a different proposal's drawback? [Measurability, Spec §SC-004, AT-09]
  - AT-09 explicitly fails the vouchers example when only subscriptions receive criticism. SC-004 and the live rubric require a directly applicable drawback in each of nine answers and allow comparisons.

## Scenario coverage and recovery

- [x] CHK020 Do the retry rules distinguish preserving answers during an open setup from discarding them after exit, including a recommendation that arrives after abandonment? [Recovery, Spec §FR-005, AT-14, AT-24, AT-25]
  - AT-14 and AT-24 retain all answers for manual retry. AT-25 discards setup on exit and ignores even an on-time abandoned result.
- [x] CHK021 Do the requirements define which earlier proposal and panel choices remain valid after the intake changes? [Coverage, Spec §FR-005, §FR-006, Data model §Validation and transitions]
  - FR-006 locks intake once a recommendation appears. AT-25 checks that restart clears all answers and substitutions and requires a fresh recommendation before confirmation.
- [x] CHK022 Are the permitted next actions specified separately for one, two and three failed advisors, including a round with no selectable response? [Exception coverage, Spec §FR-009, §FR-010, AT-13]
  - AT-13 permits another send in each run and leaves two, one or zero selectable answers respectively, subject to FR-007 capacity.
- [x] CHK023 Is the expected state on return defined both before and after the original deadline, including which partial text and completed answers remain visible? [Recovery, Spec §FR-003, §FR-009, AT-20, AT-21]
  - AT-20 preserves the original deadline and completed answers. Web §Stream lifecycle restores cumulative running text, and AT-21 replaces failed partials with notices.
- [x] CHK024 Does the selection lifecycle distinguish replacing, clearing, rejecting and successfully sending a targeted draft? [Alternate flows, Spec §FR-010, §FR-011, AT-10, AT-11, AT-23]
  - AT-10 covers replacement, clearing and reset. AT-11 rejects stale targets and AT-23 retains valid selections through correction.

## Boundaries and conflicting events

- [x] CHK025 Is the event that starts the Convener's 30-second clock defined consistently when submission and receipt occur at different times? [Ambiguity, Spec §FR-005, AT-24, AI contract §Convener]
  - FR-005 and both contracts count from valid submission or manual retry. AT-24 tests both network directions and rejects late results even if cancellation fails.
- [x] CHK026 Is the definition of an on-time answer consistent for a response that starts before 60 seconds but finishes or is recorded at the deadline? [Clarity, Spec §FR-009, AT-18, AT-21, Data model §Validation and transitions]
  - FR-009 and data model step 6 use database time under all required locks. AT-18 and the validation guide cover receipt at 59 seconds followed by timeout when the lock delays the check to 60 seconds or later.
- [x] CHK027 Do the requirements distinguish an oversized draft, a reply target that consumes the remaining capacity and a conversation unable to fit any nonblank message? [Boundary coverage, Spec §FR-007, AT-22, AT-23]
  - FR-007 tests minimum untargeted input first. If it fits, an excessive draft or target can be shortened or cleared without locking the conversation.
- [x] CHK028 Is temporary uncertainty about remaining capacity distinguished from permanent read-only status, with explicit draft and selection preservation rules? [Recovery, Spec §FR-007, AI contract §Capacity]
  - FR-007 and both contracts preserve the exact draft and eligible target on a temporary count failure. AT-23 checks ordinary and targeted retries, with no automatic send or permanent lock.
- [x] CHK029 Are duplicate submissions and competing messages from two tabs distinguished, including which message and target may enter the permanent history? [Conflict, Spec §FR-007, AT-12, Web contract §JSON endpoints]
  - Web §JSON endpoints replays identical keys and rejects changed payloads. Data model step 3 rechecks sequence and target under lock so only the winning message and its target persist.
- [x] CHK030 Are the recovery rules explicit about whether a failed confirmation or interrupted round creation can leave incomplete history or a duplicate discussion? [Gap, Spec §FR-003, §FR-007, Data model §Validation and transitions]
  - Data model steps 2–3 commit each operation atomically. Web §JSON endpoints returns the existing resource on identical retries and reconciles uncertain sends through history.

## Privacy, accessibility and service quality

- [x] CHK031 Does the owner-only rule explicitly cover direct access, pending response text, reconnection and loss of authorization during a round? [Security, Spec §FR-002, AT-07, Web contract §Stream lifecycle]
  - AT-07 and web §Stream lifecycle cover direct access, snapshots and authorization before each emission. The quickstart requires zero private events after revocation.
- [x] CHK032 Are the boundaries for sharing idea text with external services, keeping diagnostic records and retaining confirmed history stated separately? [Privacy, Spec §FR-002, §FR-003, Data model §Privacy and retention]
  - AI §Shared settings and projections limit provider inputs. Data model §Privacy and retention separates operational logs from confirmed history across sign-ins.
- [x] CHK033 Are keyboard access, field-error identification and accessible status announcements defined for panel substitution, streaming and reply selection? [Accessibility, Web contract §Pages and controls]
  - NFR-001 names each required announcement and excludes automatic fragment narration. AT-27 and the validation guide cover keyboard access, visible focus, associated errors and spoken outcomes.
- [x] CHK034 Do the requirements give a measurable meaning to progressive display for three interleaved answers, including attribution and the treatment of interrupted text? [Measurability, Spec §FR-008, AT-21, §SC-002]
  - AT-21 pauses three named streams, reverses the second delivery order and checks replacement on interruption. SC-002 permits zero duplicated or misplaced phrases.
- [x] CHK035 Are the 30-second and 60-second deadlines clearly distinguished from any uncommitted targets for first visible text, concurrency or service availability? [Non-functional clarity, Plan §Technical Context, Spec §SC-001, §SC-002]
  - Plan §Technical Context fixes the two deadlines and per-conversation limits. Research §Verification treats first text and throughput as measurements and sets no uptime target.

## Dependencies, assumptions and unresolved conflicts

- [x] CHK036 Do the evidence requirements distinguish outcomes that demand live provider evidence from those established by controlled examples? [Dependency, Coverage §TC-002, §TC-003, Validation guide §Live provider verification]
  - Quickstart §Live provider verification requires Google sign-ins and OpenAI request records. Controlled clocks establish expiry and interleaving, and live answers use prepared AT-09 history.
- [x] CHK037 Are the exclusions for custom advisors, sharing, concurrent rounds in one conversation and automatic retries consistent with the recovery rules? [Assumption, Spec §Assumptions, §FR-005, §FR-009]
  - Spec assumptions, the seeded roster, owner checks, single-pending-round constraint and disabled generation retries agree. Reconnection and key replay reuse existing work.
- [x] CHK038 Is the outcome defined if three individually valid intake answers still leave insufficient space for a first discussion message? [Coverage, Spec §FR-004, §FR-006, §FR-007, AT-17, AT-22, AT-26]
  - FR-006 and FR-007 require the minimum check before saving. AT-17 covers rejection, substitution, restart and temporary failure recovery. AT-22 covers exhaustion after confirmation.
- [x] CHK039 Do the criteria distinguish a failed advisor from an unavailable recommendation when the external service becomes unavailable at different stages? [Exception coverage, Spec §FR-005, §FR-009, AT-13, AT-14]
  - AT-14 keeps setup editable without confirmation. AT-13 and web §Error responses record individual failures after admission without removing successful answers.
- [x] CHK040 Does the review record distinguish the 15 agreed clarifications from remaining assumptions and identify where conflicting wording must be resolved before task generation? [Traceability, Spec §Clarifications, Constitution §Compliance Reviews]
  - The specification separates the 15 initial decisions, eight pre-task decisions and remaining assumptions. Each resolved item cites its supporting requirements or tests.

## Notes

**2026-12-11 review.** All 40 criteria satisfied. The eight pre-task decisions are recorded in the [specification](../spec.md#clarifications). The [plan](../plan.md#implementation-sequence-and-traceability) is ready for task generation. Implementation and live verification remain pending.

- Record the supporting passage or unresolved question beside the relevant item.
  A gap or ambiguity label identifies a review question, not a confirmed defect.
- Leave unresolved and unreviewed items unchecked. `$speckit-implement` reads
  checklist status as a gate and must not change these markers.
- The [built-in specification checklist](requirements.md) has a separate lifecycle
  managed by `$speckit-specify` and `$speckit-clarify`.
