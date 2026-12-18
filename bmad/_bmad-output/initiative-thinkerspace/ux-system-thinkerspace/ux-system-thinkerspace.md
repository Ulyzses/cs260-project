---
title: Thinkerspace shared UX design
template: ux-system
version: 1.0.0
status: draft
created: '2026-12-15'
updated: '2026-12-15'
sources:
  - ../initiative-thinkerspace.md
  - ../prd-thinkerspace/prd-thinkerspace.md
  - ../tickets/epic-account-access/epic-account-access.md
  - ../tickets/epic-guided-panel-setup/epic-guided-panel-setup.md
  - ../tickets/epic-panel-discussion/epic-panel-discussion.md
  - ../tickets/epic-conversation-history/epic-conversation-history.md
companions: [DESIGN.md, EXPERIENCE.md]
---

# Thinkerspace shared UX design

Thinkerspace should feel quiet and welcoming, like a facilitated discussion. The [initiative adopted the low-fidelity layout, navigation, and interaction rules](../initiative-thinkerspace.md#shared-design-and-architecture-decisions). The [walkthrough](wireframes/thinkerspace.html) illustrates setup, discussion, and history. The visual tokens are provisional until the styled review.

## Table of Contents

- [Design brief and foundation](#design-brief-and-foundation)
- [Visual identity and tokens](#visual-identity-and-tokens)
- [Information architecture](#information-architecture)
- [Component and state patterns](#component-and-state-patterns)
- [Interaction and accessibility](#interaction-and-accessibility)
- [Key system flows](#key-system-flows)
- [Artifacts and handoffs](#artifacts-and-handoffs)
- [Open questions](#open-questions)

## Design brief and foundation

The [initiative](../initiative-thinkerspace.md) and [approved PRD](../prd-thinkerspace/prd-thinkerspace.md) set the scope for the responsive web app. [ASSUMPTION: Grow reusable components from the first screens using shared tokens. The project has yet to adopt a UI library.]

## Visual identity and tokens

[DESIGN.md](DESIGN.md) specifies the provisional wireframe tokens and how named advisor replies, user messages, and progress states share a reading hierarchy.

## Information architecture

[Surfaces and navigation](EXPERIENCE.md#information-architecture) connect Google sign-in, new conversation setup, the active discussion, and conversation history.

## Component and state patterns

[Shared behavior](EXPERIENCE.md#component-patterns) and [state patterns](EXPERIENCE.md#state-patterns) cover scoped actions, a visible follow-up target, missing replies, and recovery.

## Interaction and accessibility

[Interaction rules](EXPERIENCE.md#interaction-and-accessibility) specify keyboard access, readable progress feedback, and focus behavior across the four epics.

## Key system flows

[Cross-epic journeys](EXPERIENCE.md#key-flows) follow a first-time user through panel confirmation and a returning user through a focused follow-up.

## Artifacts and handoffs

Review the [walkthrough](wireframes/thinkerspace.html) in journey order. Owners of the four epics can use [DESIGN.md](DESIGN.md) for visual roles and [EXPERIENCE.md](EXPERIENCE.md) for shared behavior. The contracts govern where a wireframe differs.

## Open questions

| Question | Owner | Revisit |
| --- | --- | --- |
| What palette and type should carry the agreed tone into the styled app? | Project owner and UX design | At the first styled review |
| Should the project adopt a formal accessibility target or an existing UI library? | Project owner and implementation | Before finalizing the shared design |
