# Using These Policies with Codex

The Git repository is the **authoritative source**, but Codex does not automatically discover arbitrary policy repositories. Configure how each environment accesses it. Choose the distribution method independently for each environment.

## Option 1 — Symlink (personal machine)

Clone the repository somewhere stable. Link its entry point into the effective Codex home, for example on Linux/WSL:

```bash
ln -s /absolute/path/to/universal-agent-policies/AGENTS.md ~/.codex/AGENTS.md
```

Before creating a link, check whether `~/.codex/AGENTS.md` already exists and preserve it. The link's target and its sibling `policies/` directory must both be visible from the environment executing the agent. If Codex runs inside a Dev Container, a host-only path will not necessarily be available inside it.

## Option 2 — Git submodule (version-pinned project)

In the project repository, after developer approval:

```bash
git submodule add <approved-policy-repository-url> .agent/policies
```

Then explicitly direct the agent from the project `AGENTS.md` to read `.agent/policies/AGENTS.md` and its linked policy files. A submodule pins a version and must be updated deliberately. Keep project-specific overrides in the project's own `AGENTS.md`.

## Option 3 — Reference a central checkout

In the project `AGENTS.md`, specify a path that exists **inside the agent's execution environment**:

```markdown
Read /absolute/path/to/universal-agent-policies/AGENTS.md
and its referenced policies before taking action.
If they are inaccessible, stop and tell the developer.
```

This avoids copies and submodules but relies on reliable local mounts/path configuration. A remote GitHub URL in prose is not guaranteed to be loaded or available to the agent.

## Option 4 — Copy (self-contained)

Copy the approved version of the policies into the project and refer to the copies from its `AGENTS.md`. This is portable but may drift from the central source; record the source revision when copying.

## Layered project overrides

For any option, keep the project's root `AGENTS.md` project-specific. It should state:

1. Where the universal policy is available.
2. Which additional project constraints apply.
3. Which exceptions the developer has *explicitly* authorized, including level, scope, and expiry.
4. What to do on conflicts: stop and ask; do not silently raise authority.

More-specific instructions can supersede universal defaults with developer approval, but project text does not automatically grant itself authority.

## Recommended first run

Start in the IDE's planning/read-only mode and ask the agent to locate and summarize the effective universal and project policies, including its A0 permissions. Do not request code edits until you have reviewed its interpretation. Pair written rules with the IDE's actual file/tool permission settings.
