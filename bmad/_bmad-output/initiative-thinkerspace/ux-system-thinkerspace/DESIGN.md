---
name: Thinkerspace
description: Shared visual roles for a quiet, welcoming advisor discussion.
status: draft
updated: '2026-12-15'
colors:
  canvas: '#F7F7F5'
  surface: '#FFFFFF'
  surface-muted: '#EFEFEC'
  text: '#232323'
  text-secondary: '#525252'
  border: '#757575'
  action: '#303030'
  action-hover: '#454545'
  on-action: '#FFFFFF'
  focus: '#303030'
typography:
  title:
    fontFamily: 'system-ui, sans-serif'
    fontSize: '1.75rem'
    fontWeight: '600'
    lineHeight: '1.2'
  heading:
    fontFamily: 'system-ui, sans-serif'
    fontSize: '1.125rem'
    fontWeight: '600'
    lineHeight: '1.35'
  body:
    fontFamily: 'system-ui, sans-serif'
    fontSize: '1rem'
    fontWeight: '400'
    lineHeight: '1.55'
  meta:
    fontFamily: 'system-ui, sans-serif'
    fontSize: '0.875rem'
    fontWeight: '400'
    lineHeight: '1.45'
rounded:
  sm: '4px'
  md: '8px'
spacing:
  '1': '4px'
  '2': '8px'
  '3': '12px'
  '4': '16px'
  '5': '24px'
  '6': '32px'
  control-min: '44px'
  reading-width: '70ch'
components:
  primary-action:
    backgroundColor: '{colors.action}'
    hoverBackgroundColor: '{colors.action-hover}'
    textColor: '{colors.on-action}'
    cornerRadius: '{rounded.sm}'
    minHeight: '{spacing.control-min}'
  input:
    backgroundColor: '{colors.surface}'
    textColor: '{colors.text}'
    borderColor: '{colors.border}'
    cornerRadius: '{rounded.sm}'
  advisor-reply:
    backgroundColor: '{colors.surface}'
    textColor: '{colors.text}'
    cornerRadius: '{rounded.md}'
    padding: '{spacing.4}'
  status-note:
    backgroundColor: '{colors.surface-muted}'
    textColor: '{colors.text}'
    padding: '{spacing.3}'
  reply-target:
    backgroundColor: '{colors.surface-muted}'
    textColor: '{colors.text}'
    borderColor: '{colors.border}'
    padding: '{spacing.3}'
---

## Brand & Style

Thinkerspace should feel quiet and welcoming, like a facilitated discussion. Give the question, the person's message, and each named advisor's point room to breathe. Use spacing and stable placement to help readers compare perspectives.

## Colors

[ASSUMPTION: Use neutral wireframe colors until the first styled review.] Use `{colors.canvas}` behind the workspace, `{colors.surface}` for replies and fields, and `{colors.surface-muted}` for contextual notes. Reserve the filled action treatment for the next primary action. Convey selection, progress, and errors with visible text.

## Typography

[ASSUMPTION: Use the system font and this scale for the wireframe.] Use `{typography.title.fontSize}` for page titles, `{typography.heading.fontSize}` for section headings, and `{typography.body.fontSize}` for intake, messages, and replies. Use `{typography.meta.fontSize}` for dates and other supporting information.

## Layout & Spacing

The [adopted layout](EXPERIENCE.md#information-architecture) uses a single reading column, with navigation beside it on wide screens and above it on narrow screens. The wireframe uses `{spacing.reading-width}` for the column width. Group each user message and its replies by turn. Keep the confirmed panel near the conversation heading.

## Elevation & Depth

Use flat surfaces. Use `{colors.border}` where a visible boundary identifies an interactive control.

## Shapes

Use `{rounded.sm}` for actions and fields and `{rounded.md}` for reply cards.

## Components

| Component | Visual treatment |
| --- | --- |
| Navigation | Visible text links. Underline the active destination and keep **New conversation** easy to find. |
| Primary action | Apply `{components.primary-action.backgroundColor}` and `{components.primary-action.textColor}`. Use a label that states the action. |
| Input and composer | Apply `{components.input.borderColor}` with a persistent label above the field. Place recovery text adjacent to the input or action. |
| Advisor picker | Use named checkbox rows and a visible selection count. Keep all advisor names readable at narrow widths. |
| Advisor reply | Apply `{components.advisor-reply.padding}`. Put the advisor role above each reply and the follow-up action after its text. |
| Reply target | Apply `{components.reply-target.backgroundColor}`. Show the selected advisor and a short excerpt above the composer, with a text action to clear it. |
| Status note | Apply `{components.status-note.backgroundColor}`. Lead with the outcome, then the next action when one is available. |
| History row | Use the conversation title as the link and place the date below or beside it. Allow both lines to wrap. |

Use a 2px `{colors.focus}` outline with a 2px offset on keyboard focus. Keep text labels visible and use `{spacing.control-min}` as the minimum height for standalone buttons and picker rows.
