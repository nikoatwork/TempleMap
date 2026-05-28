# Onboard workspace

Purpose: guide a human through turning a freshly cloned Templemap workspace into a useful project memory.

## How to invoke

Ask an agent to read this file and say:

> Guide me through `[[routines/onboard-workspace]]`.

## Agent role

- Ask one question at a time.
- Keep choices concrete and easy to answer.
- Prefer updating existing canonical files over creating loose notes.
- Summarize proposed changes before editing.
- Stop when the repo has enough structure for the first real work session.

## Inputs to collect

- Project name and short description
- Intended users / collaborators
- Primary goals
- Important constraints
- Existing source material to add or link
- Initial work items
- Any terminology that should become shared definitions

## Rough flow

1. Confirm this is a new workspace cloned from the template.
2. Read `[[system/how-to-work]]` and `[[system/how-to-find-files]]`.
3. Help the user fill in the minimum project identity.
4. Capture key terms in `definitions/` if needed.
5. Capture initial inputs in `sources/` if needed.
6. Create or update first tasks under `work/todo/` or `work/doing/`.
7. Note any durable setup decisions in `history/decisions.md`.
8. Record onboarding changes in `history/log.md`.
9. End with the next recommended command/request for the agent.

## Done when

- The user knows where project truth should live.
- The repo has at least one clear next work item.
- The agent has summarized what changed and what to do next.

## Maintainer notes

Add project-specific onboarding prompts here, but keep the routine generic enough to survive reuse across workspaces.
