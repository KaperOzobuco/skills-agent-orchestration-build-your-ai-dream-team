# Agent team

I’ll use this custom agent team to build Mona’s Project Pulse dashboard:

- **Orchestrator** — **Claude Opus 5.5 (copilot)**. Coordinates the work, delegates tasks to specialists with clear file scopes, manages dependencies and parallel work, and verifies the integrated result. Definition: `.github/agents/orchestrator.agent.md`.
- **Planner** — **Claude Opus 5.5 (copilot)**. Researches the repository and relevant documentation, then produces an implementation plan with steps, ownership, dependencies, risks, edge cases, and validation expectations. Definition: `.github/agents/planner.agent.md`.
- **Coder** — **GPT-5.5 (copilot)**. Implements assigned code and runnable-app support, following repository patterns and validating changes. Definition: `.github/agents/coder.agent.md`.
- **Designer** — **Gemini 3.7 Flash (copilot)**. Shapes the dashboard’s UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and visual design. Definition: `.github/agents/designer.agent.md`.

I’m using GitHub Copilot CLI in a Codespace to orchestrate this work.
