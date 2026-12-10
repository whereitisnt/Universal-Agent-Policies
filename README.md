# Universal Agent Policies

Tool-independent default rules for AI-agent authority, execution, and review.

- **Normative specification:** [policies/autonomy.md](policies/autonomy.md)
- **Agent entry point:** [AGENTS.md](AGENTS.md)
- **Default autonomy:** A0

Project and task policies may add constraints or explicitly authorized overrides to these defaults. They define project-specific testing, architecture, documentation, and workflow requirements.

This repository is a policy source, not an automatically loaded configuration or a technical access-control mechanism. Each agent environment must explicitly load the applicable policy.
