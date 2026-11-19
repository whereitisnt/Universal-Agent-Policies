# Universal Agent Policies

Tool-independent default rules for AI-agent authority, execution, and review.

- **Normative specification:** [policies/autonomy.md](policies/autonomy.md)
- **Agent entry point:** [AGENTS.md](AGENTS.md)
- **Default autonomy:** A0

Project and task policies may layer additional constraints or explicitly authorized overrides on these defaults. They define their own testing, architecture, documentation, and workflow requirements. The universal repository does not define those project-specific procedures.

This repository is a policy source, not an automatically loaded configuration or a technical access-control mechanism. Each agent environment must explicitly load the applicable policy.
