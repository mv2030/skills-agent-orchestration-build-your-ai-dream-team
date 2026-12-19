# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard team.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer, turns the implementation plan into phases, assigns non-overlapping file scopes, and verifies the integrated result.
- **Definition:** `.github/agents/orchestrator.agent.md`

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations.
- **Definition:** `.github/agents/planner.agent.md`

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Designs the dashboard's UI/UX, accessibility, visual hierarchy, responsive layout, project cards, status badges, and priority treatment.
- **Definition:** `.github/agents/designer.agent.md`

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the planned application logic and UI files, creates assigned runnable-app support such as `.vscode/launch.json`, and validates the result.
- **Definition:** `.github/agents/coder.agent.md`
