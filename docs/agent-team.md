# Agent team

I will build Mona's Project Pulse dashboard with a coordinated custom-agent team using GitHub Copilot CLI in this Codespace.

- **Orchestrator** (`Claude Opus 5.5 (copilot)`) - Coordinates the Planner, Coder, and Designer; turns the implementation plan into phases, delegates work with explicit file scopes, manages dependencies and parallel work, and verifies the integrated result. Its definition is at [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md).
- **Planner** (`Claude Opus 5.5 (copilot)`) - Researches the repository and requirements, identifies edge cases and dependencies, and produces an ordered implementation plan with file assignments and validation expectations. It does not implement code. Its definition is at [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md).
- **Designer** (`Gemini 3.7 Flash (copilot)`) - Designs the dashboard's UI/UX, accessibility, information hierarchy, responsive layout, interaction flow, and visual polish, including visible project cards, status badges, and priority treatment. Its definition is at [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md).
- **Coder** (`GPT-5.5 (copilot)`) - Implements the dashboard and support configuration with clear, testable code, and validates the completed application. Its definition is at [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md).
