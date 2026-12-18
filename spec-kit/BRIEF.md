# Thinkerspace

## Brief Description

A small web app for refining an idea or a business proposal. Users discuss their idea with a panel of AI advisors who offer different perspectives. The discussion helps users identify risks, explore alternatives, and decide what to improve.

## Functionalities

1. Users can create an account and log in.
2. A logged in user can see their own conversations and history.
3. The user starts a conversation by answering an initial set of intake questions about their idea, upon which a Convener agent recommends a panel from a set of existing agents. The user can accept the suggestions or change panel members before confirming.
4. When the user sends a message in the conversation, each of the advisors in the panel responds from their own perspective.
5. In the same session, the user may select any of the latest advisor responses to reply to. The panel uses the selected response as additional context when responding.

## Technologies

- Web Framework: SvelteKit with TypeScript
- Authentication: Google OAuth (at least)
- AI Model Provider: OpenAI 