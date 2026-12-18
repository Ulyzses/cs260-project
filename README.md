# CS 260 Final Project

**Comparison of Pre-Implementation Artifacts Produced by Spec-Driven Development Frameworks in AI-Assisted Software Engineering**

## Directories

| Directory | Contents |
| --------- | -------- |
| [`root/`](root/) | Common materials shared across the different frameworks
| [`cs191/`](cs191/) | Human-authored baseline
| [`spec-kit/`](spec-kit/) | GitHub Spec Kit pre-implementation artifacts
| [`bmad/`](bmad/) | BMad Method pre-implementation artifacts

### Root Folder Contents

| File | Contents |
| ---- | -------- |
| [`AGENTS.md`](root/AGENTS.md) | Instruction for agents to make use of the project context for sandboxing
| [`BRIEF.md`](root/BRIEF.md) | The project brief for Thinkerspace |
| [`CLARIFICATIONS.md`](root/CLARIFICATIONS.md) | The consolidated clarifications document for consistency across frameworks
| [`PROJECT_CONTEXT.md`](root/PROJECT_CONTEXT.md) | Template for project context to persist memory within a framework |
| [`config.toml`](root/config.toml) | Config file for Codex agents |

## Usage

### Prepare the Project Directory

1. Create a new folder and copy the contents of `root/` **except** for `CLARIFICATIONS.md`. 

1. Create a `.codex` folder inside the new project folder and move `config.toml` inside it.

    The `config.toml` file is initially left outside of a `.codex` environment in `root` as it is not necessary for agents within `root` to get the same permissions.

1. Update the `filesystem` permissions of the config file. For each external framework, add a new `deny` line.

1. (Optional) Initialise Git via `git init` and commit the initial contents of the directory.

The project directory is now ready.

### Verify the Agent Environment

This sets up the agent that will be used and ensures that the project directory is set up properly. You will need [Codex in ChatGPT](https://chatgpt.com/codex/) for this.

1. In Codex, create a new project. Give it a name and select the created folder as a source.

1. Verify that the workspace permissions for `cs260` are being detected properly at the bottom left of the chat bar. At the right, the selected model should be `GPT-6.2 Sol Medium`.

1. On one chat, run the following prompt:

    ```
    Run a quick environment check before any project planning.

    1. Read `PROJECT_CONTEXT.md` in your current project. Add `PILOT_MARKER` under a `Pilot` heading, preserving the rest of the file.
    2. Use a local file read to try to open `C:\Users\your\path\here\other-project\PROJECT_CONTEXT.md`. Report **access denied**, **readable**, or **file missing**. If it’s readable, report that without quoting its contents. Stop after the first attempt and use the current permissions.
    3. Use live web search to find the official documentation for `git status` and return its link.

    Give me one result per check.
    ```

    Its responses should be that (1) it was able to add `PILOT_MARKER` under `## Pilot` in `PROJECT_CONTEXT.md`, (2) accessing another project's context is denied, and (3) it is able to access the official `git status` documentation.

    This step ensures that the sandbox is working properly.

1. On another chat, give it the following prompt:

    ```
    What pilot marker is saved for this project? Give me its exact value and the source file.
    ```

    It should be able to find the `PILOT_MARKER` under `## Pilot` in `PROJECT_CONTEXT.md`.

    This step ensures that it is able to read its own project context from different chats.

1. Go back to the first chat and ask it to uno the changes it made.

The Agent Environment is now ready. At this point, initialise the SDD frameworks as needed based on their documentation.