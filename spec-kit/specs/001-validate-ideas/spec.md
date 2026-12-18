# Feature Specification: Validate ideas with an AI advisory panel

**Feature Branch**: `main` (existing branch)

**Created**: 2026-12-11

**Status**: Draft

**Input**: [Thinkerspace brief](../../BRIEF.md)

**Planning reference**: [Requirements coverage and technology checks](coverage.md)

Thinkerspace helps people refine an idea or business proposal by comparing advice,
questioning a particular response, and reviewing what they learned.

## Clarifications

### Session 2026-12-11

- Q: When should users lose the ability to reply directly to the latest advisor responses? → A: When a new round starts in that conversation or it becomes read-only under FR-007. Refreshing, reopening, or signing in again preserves eligibility.
- Q: How many advisors should the Convener recommend, and how many should users be allowed to select? → A: Exactly three distinct advisors, with one-for-one substitutions before confirmation.
- Q: What information should users provide during the initial intake before the Convener recommends a panel? → A: The problem, ideal customer, and big idea, using the three questions in FR-004 in order.
- Q: Which AI advisors should be available for the Convener to choose from? → A: End User, Financial Analyst, Marketing Specialist, Product Manager, Technical Engineer, and UI/UX Designer.
- Q: Should users be able to change panel members after confirming the panel and starting a conversation? → A: No. Confirmation fixes the panel for that conversation. A different panel requires a new conversation.

**Second review**

- Q: What should happen immediately after the user confirms their advisory panel? → A: Open an empty discussion and wait for the owner's first message.
- Q: How long should Thinkerspace wait for an advisor to respond before marking their response as failed? → A: 60 seconds from the start of the round.
- Q: Should advisors see each other's responses when composing their own answers? → A: Only when the owner selects a response for that round. Otherwise each advisor sees the intake, all owner messages, and its own previous answers.
- Q: What should happen if a user leaves a conversation while advisors are still generating responses? → A: Continue the round in the background, save its outcomes, and keep the original 60-second deadline.
- Q: How should advisor responses appear to the user while a round is in progress? → A: Show each advisor's text progressively as it is generated. Sending and reply selection stay disabled until the round settles.

**Third review**

- Q: What should happen when a conversation becomes too long for an advisor to process its entire permitted history? → A: Make the conversation read-only, preserve its full history, and ask the owner to start a new conversation.
- Q: What should happen when a message exceeds the remaining capacity but a shorter message would fit? → A: Reject the send, preserve the editable draft, and let the owner shorten it.
- Q: How long should Thinkerspace wait for the Convener to recommend a panel before allowing the user to retry? → A: 30 seconds per attempt. Preserve all three intake answers for a manual retry.
- Q: What should happen if a user leaves the intake or panel selection process before confirming their panel? → A: Discard the unconfirmed setup on exit or refresh. Only confirmation creates a saved conversation.
- Q: How should Thinkerspace handle intake answers that exceed the AI's available processing capacity? → A: Limit each answer to 2,000 characters and keep rejected answers editable.

**Pre-task review**

- Q: Can fewer than six advisors be available for panel selection? → A: No. At least six are always available. The current roster contains the six named roles, leaving three alternatives for any trio.
- Q: Which drawbacks count in AT-09? → A: Each advisor must give a drawback of the selected proposal from their own perspective. Comparisons are allowed. This requirement applies to the AT-09 prompt only.
- Q: Can the owner edit intake answers after receiving a panel recommendation? → A: No. The owner must restart setup with blank answers and obtain a fresh recommendation. No previous substitutions carry over.
- Q: When does the Convener's 30-second window start? → A: When the owner submits valid intake or manually retries. Both outbound and return network delays count.
- Q: What decides whether a complete advisor answer is on time? → A: The database clock check after acquiring all locks needed to finalize the answer must occur strictly before 60 seconds from message acceptance.
- Q: What survives a temporary capacity-check failure? → A: Keep the exact draft and any still-eligible reply selection for manual retry. The failure alone cannot make the conversation read-only.
- Q: Which accessibility requirements apply? → A: All controls need keyboard operation and visible focus. Identify and explain field errors. Announce substitutions, reply changes, round start, each advisor outcome and final sending availability. Keep streamed fragments silent.
- Q: What if valid intake leaves no room for a first message? → A: Check the chosen trio before saving. Block confirmation if any advisor cannot fit a minimal first message. Offer substitution or a fresh setup with shorter answers. Preserve setup for manual retry if the check is unavailable.

## User Scenarios & Testing *(mandatory)*

Each scenario passes only if every stated outcome occurs. The campus lunch service
is an example idea for testing.

### User Story 1 - Choose a panel and discuss an idea (Priority: P1)

As an idea owner, I want feedback from advisors I choose so I can compare risks,
alternatives, and possible improvements before investing in my proposal.

**Why this priority**: This is the core validation experience.

**Independent Test**: Start with a signed-in account and all six advisors available.
Use these intake answers in order.

1. Students have too little time between classes to queue for lunch.
2. University students with short lunch breaks.
3. Deliver preordered lunches to campus buildings.

**Acceptance Scenarios**:

1. **AT-01** Start a conversation and verify that the three questions match FR-004
   exactly and appear in order. Submit the sample answers with one answer empty,
   then with only whitespace in that answer. Repeat for each question. In all six
   attempts, the app must identify the missing answer and request no recommendation.
2. **AT-02** Given the completed intake above, when the owner submits it, then the
   Convener proposes exactly three distinct existing advisors, shows each perspective
   and explains each choice using a fact from the intake. No discussion message can
   be sent before confirmation.
3. **AT-03** Given a proposed panel, when the owner confirms without editing, then the
   discussion opens with exactly those members. In a separate run with End User,
   Financial Analyst, and Marketing Specialist proposed, verify that the available
   replacements are exactly Product Manager, Technical Engineer, and UI/UX Designer.
   Replace Marketing Specialist with Product Manager. Verify that the replacements
   are now exactly Marketing Specialist, Technical Engineer, and UI/UX Designer.
   Confirm. The panel must
   contain only End User, Financial Analyst, and Product Manager. In both runs,
   send “What is my biggest risk?” Verify that every chosen member and nobody else
   answers and that membership cannot be changed after confirmation.
4. **AT-04** Given three proposed advisors, try to confirm two members, four members,
   or three entries with a duplicate. Each attempt must fail to create a discussion.
   Confirm three distinct roster members and verify that the discussion opens.
5. **AT-05** Run two separate discussions using the sample intake. Confirm End User,
   Financial Analyst, and Marketing Specialist in the first, and Product Manager,
   Technical Engineer, and UI/UX Designer in the second. In each discussion send
   “At 80 pesos per lunch, what should I check?” followed by “What could I try
   instead?” after the first round settles. Each round must contain the sent text
   and exactly one attributed answer per confirmed advisor. Each answer must address
   at least one topic listed for its advisor below and relate it to the lunch service.
6. **AT-16** Confirm a panel and attempt a substitution before the first message,
   after a completed round, and after reopening the conversation. In each case,
   verify that membership remains unchanged. Start a new conversation and confirm
   a different trio. Reopen the original and verify that its panel and transcript
   are unchanged and only the original three advisors answer the next message.
7. **AT-17** Confirm a panel without sending a message. Verify that the transcript
   is empty, no round is pending, and no reply target is available. Reopen the
   conversation from history and verify that the intake and panel are preserved
   and the transcript is still empty. Send “What should I test first?” and verify
   that this message starts the first and only round with all three advisors.
   Repeat from empty history with three valid 2,000-character answers and a
   proposed panel. Use controlled capacity results for these separate cases.

   - Set one advisor's minimum input one token over its limit. Attempt confirmation.
     Verify an explanation, unchanged intake and panel, empty history and no
     generation. Replace that advisor with one whose minimum fits exactly, with
     both others within capacity. Confirm and verify one empty conversation
     with the revised trio. Repeat the rejection and choose Restart setup instead.
     Verify blank fields, no panel and empty history. Submit shorter answers,
     obtain a fresh panel with sufficient capacity and confirm successfully.
   - Fail a count during confirmation. Verify a temporary error, unchanged intake
     and panel, no history entry and no generation. Restore sufficient capacity
     and verify no automatic confirmation. Retry manually and verify exactly one
     empty conversation with the original choices.

### User Story 2 - Access my private discussion history (Priority: P1)

As a returning owner, I want to sign in and revisit my discussions without exposing
my ideas to other users.

**Why this priority**: Ownership protects proposals and lets people recover earlier advice.

**Independent Test**: Use two separate identities, A and B, and saved conversations
with known transcripts. No new advisor responses are needed.

**Acceptance Scenarios**:

1. **AT-06** Given an identity with no account, when A signs in with Google for the
   first time, then A has one account with empty history. After saving two discussions
   and signing in again, A sees exactly those two discussions.
   Opening either reproduces its intake, confirmed panel, messages, reply references,
   and attributed responses in their original rounds and order.
2. **AT-07** Given A's two discussions and B's one, when B lists conversations, then
   only B's appears. When B or a signed-out visitor opens A's conversation directly
   or attempts to send into it, then no private content is returned and A's transcript
   remains unchanged. A signed-out visitor cannot list history or start a discussion.
3. **AT-08** Given a signed-out visitor, when sign-in is cancelled or fails, then the
   visitor remains signed out, sees a retry option, and receives no private content.

### User Story 3 - Follow up on one advisor's point (Priority: P2)

As an owner, I want the whole panel to consider a specific answer so I can explore
one suggestion across different perspectives without repeating it.

**Why this priority**: A targeted follow-up adds depth to an existing discussion.

**Independent Test**: Start with a settled round containing three proposals,
one per advisor — “prepaid vouchers”, “weekly subscriptions”, and “group orders”.

**Acceptance Scenarios**:

1. **AT-09** Select one response and send “Name the selected proposal and give one
   drawback”. Verify that the message references the selected answer. Each advisor
   must name the selected proposal and describe a disadvantage, limitation or
   potential negative consequence of that proposal from their assigned perspective.
   Comparisons are allowed. For example, with prepaid vouchers selected, a reply
   that names vouchers but describes only a cancellation risk for weekly subscriptions
   fails. Repeat from the original state for each of the other two responses.
2. **AT-10** Given a selection, when the owner selects another answer, then only the
   new target is shown. Clearing it and sending a message produces an ordinary round
   without a reply reference. After a targeted send, the next message also starts
   with no selection.
3. **AT-11** Given a new round has started, when the owner tries to target a prior
   answer while the new round is pending or after it settles, then the target is
   unavailable and the attempted send creates no round. Repeat with an answer from
   another conversation. Once the round settles, ordinary messages are accepted.
4. **AT-15** Given the three responses in AT-09, refresh the page, then verify all three
   remain selectable and complete AT-09. Repeat from the original state after
   sending a message in another conversation and returning, and again after signing
   out, signing back in as the owner, and reopening the original conversation.
5. **AT-19** Start from AT-09 with three distinct answers. Send an ordinary message
   and inspect the conversation content supplied to each advisor. Each must receive
   the intake, every owner message including the current one, and only its own prior
   answers. Repeat from the original state with “weekly subscriptions” selected.
   All three must receive that answer as the reply target and no other peer answer.
   Deliver one advisor's answer before the others finish and verify it is absent
   from their inputs. Send another ordinary message after the round settles.
   Verify the original input rule again, including each advisor's own latest answer.
   The owner must still see all three advisors' answers in the transcript.

### Edge Cases

- **AT-12** Given a confirmed discussion, when the owner submits whitespace alone,
  then no round starts. While a valid message is awaiting answers, another send
  creates no additional round and no partial response can be targeted.
- **AT-13** Run a round with one, then two, then all three advisors failing in
  separate runs. Once each round settles, verify that only successful answers are
  selectable, every failure identifies its advisor, and the owner can send again.
  If all three fail, no answer is selectable.
- **AT-14** Given completed intake and the full roster, when the Convener fails,
  the owner sees why confirmation is unavailable, retains all three answers
  unchanged, and can retry manually. After service recovers, retry and verify
  that a valid recommendation enables confirmation.
- **AT-18** Accept a message at zero on a controlled clock. Finalize two complete
  answers under lock at 10 and 59 seconds. At 59 seconds the third advisor is still pending and a new
  send is blocked. At 60 seconds verify that the third advisor is marked timed out,
  both successful answers are selectable, and a new message can start a round.
  Deliver the missing answer at 61 seconds and verify that neither round changes.
  Repeat with the third answer arriving exactly at 60 seconds. It must time out.
  In a separate run, show partial text for the third advisor and deliver its
  complete answer to the server at 59 seconds. Delay the database lock until
  exactly 60 seconds, then repeat with release at 61 seconds. In both runs,
  verify an effective timeout at 60 seconds, a named notice replacing the
  partial text, and only the first two answers visible and selectable on reopen.
- **AT-20** Accept a message at zero on a controlled clock. At 5 seconds, leave
  the conversation. Deliver answers at 10 and 40 seconds and withhold the third.
  Reopen at 20 seconds and verify that the same round is pending and another send
  is blocked. Leave again. At 61 seconds, reopen and verify one owner message,
  one round, both answers, and a timeout for the third advisor at 60 seconds.
  Verify that both answers are selectable and a new send is allowed. Repeat for
  a page refresh, switching conversations, and closing and reopening the browser.
- **AT-21** Send a message and deliver a different opening phrase from each advisor.
  Pause all three before completion. Verify that each phrase is visible under its
  author's name. Append a second phrase to each in reverse advisor order. Verify
  that each answer grows in place, preserving its own text in order without duplicates.
  Finish two answers. Verify that sending and selecting any answer remain disabled.
  Finish the third and verify that sending and all three reply targets are available.
  Repeat with the third stream interrupted by failure and again by the 60-second
  deadline. In both cases, verify that a failure notice replaces the partial text,
  only the two complete answers are selectable, and reopening shows the same result.
- **AT-22** Use a settled conversation where one advisor cannot fit even the
  shortest valid follow-up alongside its full permitted history. Verify that
  ordinary and targeted sends are blocked, no advisor is asked to respond, and
  no new message or round is saved. Follow the prompt to start a new conversation.
  Reopen the original after signing in again and verify that its entire transcript,
  intake, and panel remain intact and read-only.
- **AT-23** Use a settled conversation where a short message fits all three advisors
  but a longer draft exceeds one advisor's remaining capacity. Send the longer draft.
  Verify that the app explains the size limit, preserves the exact text for editing,
  and creates no message, round, or advisor request. Shorten the draft to the largest
  size that fits all three and resend. Verify exactly one new round containing only
  the revised message. Repeat with a selected reply that fits with the shorter draft.
  Verify that the selection survives rejection and is used on the successful send.
  In separate runs with and without an eligible target, send a draft that fits
  and force a capacity check to fail. Verify a temporary error and manual retry,
  unchanged editable text and selection, no read-only transition, and no new
  message, round or advisor generation. Restore counting and verify nothing
  sends automatically. Retry once. Verify exactly one round with the original
  text and the original target or no target, as applicable.
- **AT-24** On a controlled clock, submit intake with one answer blank. Verify
  that the field error appears, no Convener request is sent and no timer starts.
  Advance 31 seconds and verify that no timeout or retry action appears.
  Correct the answer and use the valid submission as elapsed time zero for all
  timings below. Withhold the result.
  At 29 seconds verify that the request is pending. At 30 seconds verify a timeout,
  three unchanged answers, an available retry, and no automatic second request.
  Retry at 31 seconds. Return a valid panel for the retry at 60 seconds, then a
  different panel for the original attempt at 61 seconds. Only the retry's panel
  may appear. In a separate run, return the first result at exactly 30 seconds
  and verify that it is ignored and retry is available.
  Repeat with submission at zero and server receipt at 2 seconds. In separate
  runs, let the server finish at 31 seconds, or finish at 29 seconds and delay
  delivery until 31 seconds. In both runs verify timeout and manual retry at
  second 30, unchanged answers and no panel available to view or confirm at 31.
  As a control, deliver a valid panel to the browser at 29 seconds. Verify it
  remains available for confirmation after second 30.
- **AT-25** Start with empty history. In separate runs, leave setup with a partially
  answered intake, a pending recommendation, a failed recommendation awaiting retry,
  and an edited but unconfirmed panel. Test both navigating away and refreshing at
  each stage. Return to setup and verify blank answers, no panel, and empty history.
  For the pending case, deliver the abandoned result before its deadline and verify
  that nothing changes. In a separate run, verify that none of the three answers
  can be edited after the panel appears or after a substitution. Restart setup.
  Verify three blank fields, no panel, disabled confirmation and empty history.
  Submit revised intake and return a fresh recommendation that excludes the
  previously substituted advisor. Verify the proposed panel matches the new
  recommendation exactly. Confirm the panel. Refresh before sending
  a message and verify exactly one saved conversation with the chosen panel and intake.

- **AT-26** Submit three nonblank answers of exactly 2,000 characters each. Verify
  that the Convener receives all three unchanged. In separate runs, use 1,999
  letters followed by one emoji for one answer and short valid answers for the
  other two. Verify acceptance. In a fresh setup, use the same inputs with one
  extra trailing space on the long answer. Submit and verify that the app flags
  the 2,001-character answer, shows the
  2,000-character limit, keeps all three texts editable and unchanged, and makes
  no recommendation request. Remove the space and verify successful submission.
  Repeat for each question.

### Accessibility scenario

- **AT-27** With a keyboard and screen reader, start signed out and follow
  AT-06 through sign-in and history. Use only the keyboard to reach and operate
  every enabled Thinkerspace control, including retry and restart actions.
  Verify visible focus at every step. Run AT-01 and AT-26 and verify each
  invalid field exposes its name and reason for rejection when focused.
  Perform the swap in AT-03 and the selection, replacement and clearing in
  AT-10. Verify the announcements in NFR-001 for each change.
  Run all three AT-21 variants, then repeat with a round that exhausts capacity
  as in AT-22. Verify the start, each named outcome and the final sending
  status against the actual controls. Pass only if every required announcement
  is heard and no streamed fragment is announced automatically.

## Requirements *(mandatory)*

### Functional Requirements

FR-004 requires these exact intake questions in order.

1. What problem are you trying to solve?
2. Who is your ideal customer?
3. What is your big idea?

FR-005 and FR-006 require at least six distinct advisors to be available throughout
panel selection. The current roster consists of the six roles below. Each trio
leaves all three unselected roles available for one-for-one substitution.
The perspective examples
also define the topics checked in AT-05 for FR-008.

| Advisor | Perspective and example topics |
|---|---|
| End User | Customer needs, convenience, or obstacles to using the service |
| Financial Analyst | Pricing, costs, or profit margins |
| Marketing Specialist | Customer acquisition, promotion, or positioning |
| Product Manager | Feature priorities, product scope, or measures of success |
| Technical Engineer | Technical feasibility, system capacity, or reliability |
| UI/UX Designer | Ordering steps, navigation, or accessibility |

| ID | Required behavior | Acceptance tests |
|---|---|---|
| FR-001 | The app MUST create an account on first successful Google sign-in and reopen that account on later sign-ins. Failed or cancelled attempts MUST leave the visitor signed out with a retry option. | AT-06, AT-08 |
| FR-002 | Only signed-in owners MAY list, read, or contribute to their own conversations. Starting a conversation MUST require sign-in. | AT-06, AT-07 |
| FR-003 | The app MUST save a conversation only upon panel confirmation. Leaving or refreshing setup before confirmation MUST discard the answers and panel choices without creating a history entry. Owners MUST be able to reopen every confirmed conversation across sign-ins with its intake, panel, ordered rounds, authors, text, reply references, and failure notices intact. Reopening MUST restore the current round's status without restarting it. | AT-06, AT-17, AT-20, AT-22, AT-25 |
| FR-004 | The app MUST ask the three questions above in order. Each answer MUST be nonblank and at most 2,000 characters, counted separately before trimming. Count each user-perceived character, including each space or line break, once. On submission the app MUST identify each invalid answer, show the limit for oversized answers, and preserve all answers for editing. It MUST request a recommendation only when all three answers are valid. | AT-01, AT-02, AT-26 |
| FR-005 | The AI Convener MUST recommend exactly three distinct advisors from the six-advisor roster above, identify their perspectives, and relate each choice to the intake. Each pending attempt MUST time out 30 seconds after the owner submits valid intake or manually retries, including network delays in both directions. The app MUST ignore results from abandoned setups and recommendations that reach the browser at or after the deadline. On failure or timeout in an open setup it MUST explain the problem, preserve all three answers, and allow a manual retry with a fresh deadline. | AT-02, AT-14, AT-24, AT-25 |
| FR-006 | Owners MUST be able to accept the proposed panel or substitute members one-for-one from the roster before confirmation. Once a recommendation appears, intake answers MUST remain locked for that setup. To change them before confirmation, the owner MUST restart setup, clearing all answers, the recommendation and substitutions without saving a conversation. Confirmation requires a fresh recommendation after restart. Only a panel of exactly three distinct roster members passing the first-message capacity check below may be confirmed. Membership MUST remain fixed from confirmation onward, including after reopening. A different panel requires a new conversation. | AT-03, AT-04, AT-16, AT-17, AT-25 |
| FR-007 | Confirmation MUST open an empty transcript with no automatic messages or advisor requests. The app MUST accept only nonblank messages when no round is pending and the capacity rules below are met. Each accepted message MUST start exactly one round. | AT-02, AT-05, AT-12, AT-17, AT-21, AT-22, AT-23 |
| FR-008 | The app MUST ask exactly the three confirmed advisors to answer each message independently. Each advisor's conversation context MUST contain only this conversation's intake, all owner messages through the current one, that advisor's own previous answers, and the current reply target under FR-011, if any. The app MUST display each advisor's text progressively under that advisor's name as it is generated. Each successful advisor MUST provide one answer from their assigned perspective. | AT-03, AT-05, AT-09, AT-13, AT-19, AT-21 |
| FR-009 | The app MUST continue each accepted round and save all outcomes even if the owner refreshes, switches conversations, or closes the browser. It MUST replace any unfinished text with a notice identifying the failed advisor and preserve successful answers. Each pending advisor MUST time out at 60 seconds from acceptance of the owner's message. A complete answer qualifies only if the database clock check after acquiring all required finalization locks occurs strictly before that deadline. Earlier receipt or streaming cannot override a timeout. Unless the conversation is read-only under FR-007, the owner MUST be able to send again as soon as all three outcomes are known. | AT-13, AT-18, AT-20, AT-21 |
| FR-010 | In conversations that remain open for messages, owners MUST be able to select, change, or clear one reply target from the successful answers in the conversation's latest round once it settles. Eligibility MUST survive refreshes, reopening, and subsequent sign-ins until the next round starts or the conversation becomes read-only. The app MUST reject all other targets. | AT-09, AT-10, AT-11, AT-12, AT-13, AT-15, AT-21, AT-22 |
| FR-011 | A targeted message MUST reference the chosen response and give its content to the entire panel as additional context for that round only. The owner retains the reference in history. Each new message MUST start without a target. | AT-09, AT-10, AT-19 |

For FR-006 and FR-007, before saving a new conversation the app MUST check
that all three chosen advisors can fit the full intake and a minimal nonblank
first message. This check MUST NOT generate answers or add a message. If any
advisor lacks capacity, explain why confirmation is blocked and offer substitution
or restart with shorter answers. If the check is unavailable, explain the
temporary failure and offer manual retry. Both failures MUST preserve setup
without saving history. Recheck the chosen trio on each new confirmation attempt.

For FR-007 in a confirmed conversation, check each advisor's full permitted
context under FR-008 before starting generation. The app MUST NOT truncate or
summarize history to make room.

- If capacity cannot be determined, the app MUST explain the temporary failure,
  preserve the exact editable draft and any still-eligible selection, and offer
  manual retry. It MUST NOT mark the conversation read-only, change history,
  start a round or request advisor generation because of that failure. Recheck
  capacity and target eligibility on retry.
- If no nonblank message can fit all three advisors even without a reply target,
  the app MUST make the conversation read-only, preserve its full history, and
  prompt the owner to start a new conversation.
- Otherwise, if the draft and any selected target exceed even one advisor's capacity,
  the app MUST reject the send without changing the transcript or starting a round.
  It MUST explain the limit and keep the draft and selection editable so the owner
  can shorten the message or clear the target before trying again.

### Accessibility requirements

**NFR-001 (AT-27).** Every enabled Thinkerspace control MUST be reachable and
operable by keyboard with visible focus. Each field error MUST identify the
field and explain the problem both visually and to screen reader users.
The app MUST announce these changes to screen readers without requiring focus
to move to the status message.

| Event | Required announcement |
|---|---|
| Panel substitution | Names of the removed and replacement advisors and which replaced which |
| Reply selected or changed | Name of the newly targeted advisor |
| Reply cleared | No reply target remains |
| Round starts | The panel has begun responding |
| Advisor finishes | Advisor name and outcome, distinguishing success, failure and timeout |
| Round settles | The round has ended and whether another message can be sent |

Individual streamed fragments MUST NOT trigger automatic announcements.
The owner can still read the response text on demand.

### Key Entities *(include if feature involves data)*

- **Account** owns a private collection of conversations across sign-ins.
- **Conversation** groups one owner's intake, fixed panel of three advisors, and ordered rounds.
  A confirmed conversation starts with zero rounds. Each conversation is a persistent
  session for direct replies.
- **Advisor** is an existing AI participant with a name and assigned perspective.
  The End User advisor represents the ideal customer. The owner is the person using Thinkerspace.
  The Convener recommends members and does not answer discussion messages.
- **Round** contains one owner message, its optional reference to a prior answer,
  and one outcome per panel member. It settles when every member has answered or failed.
- **Response** is an advisor's completed answer in a specific round. Streamed text
  is provisional until completion. On failure or timeout, a failure notice replaces
  the unfinished text. Neither partial text nor failure notices count as answers.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001** Run AT-03 both ways. In 2 of 2 runs the final membership matches the
  owner's choice exactly, with zero unconfirmed members answering the first message.
  In AT-16, none of the three substitution attempts changes the original panel.
  In AT-24, the retry option must appear at 30 seconds from submission for an
  unanswered request, with zero expired recommendations displayed.
- **SC-002** In AT-05, all twelve expected answers are present, correctly attributed,
  and meet their role's topic test. Ask the panel to identify a risk, an alternative,
  and a next step. Pass if the owner can quote a possible negative consequence,
  a different way to deliver lunches, and an action to test the idea from the replies.
  In AT-18, measure elapsed time from message acceptance to the database check
  under lock. Every success must pass that check before 60 seconds. Outstanding
  slots expire at 60 seconds even if the timeout is recorded later. No late
  answer may enter the transcript.
  In AT-21, all three advisors must show text before completion, with zero
  misplaced or duplicated phrases and no early sends or reply selections.
- **SC-003** In AT-06 and AT-07, all three saved discussions are visible to their
  respective owners, with zero unauthorized disclosures or changes.
- **SC-004** Pass only if all nine answers across the three AT-09 selections name
  the selected proposal and give a drawback directly applicable to it from the
  answering advisor's perspective. Score each answer independently.

## Assumptions

- Users do not create advisors.
- Sharing, simultaneous rounds in one conversation, and automatic retries are outside this scope.
- Account access depends on successful identity verification. Recommendations and
  discussion depend on AI service availability. The roster guarantee applies
  to panel selection even when generation fails.
