# Using Neuromancer with GitHub Copilot

Neuromancer's shared skills use the Agent Skills format supported by Copilot. Skill discovery and available tools depend on the Copilot application or agent mode you use.

## Install for a project

1. Get a checkout of [Neuromancer](https://github.com/kiebor81/neuromancer).
2. Copy all `neuromancer-*` folders from its `skills/` directory into your project's `.github/skills/` directory. Preserve each folder's `SKILL.md` and `references/` files.
3. Open the project in a Copilot surface that supports agent skills and ask it to use `neuromancer-adopt`.

The adoption skill should be at `.github/skills/neuromancer-adopt/SKILL.md`. Install the full collection because the skills refer to one another.

Copilot also documents project discovery from `.agents/skills/` and `.claude/skills/`, with availability depending on the surface. Reuse an existing supported installation where appropriate instead of adding duplicate skill names to several search locations. Personal skills can use `~/.copilot/skills/` or `~/.agents/skills/` where supported; a local personal installation does not automatically make those files available to a cloud session.

## Start with your project

> Use `neuromancer-adopt` to look at how this project is organized and help me document its architecture, important rules, and existing checks. Build on the tools and conventions already here.

Adoption integrates appropriate guidance with the repository instructions supported by your Copilot surface, such as `.github/copilot-instructions.md`. Shared architecture decisions, feature records, approvals, and evidence stay in the project's chosen locations.

For end-to-end work:

> Use `neuromancer-deliver` to build [feature], from requirements through implementation and verification. Continue within the agreed scope and existing authority. Surface decisions that need my input and keep independent work moving.

Delivery loads the required skill instructions through the available host mechanism. If a capability is missing, it records the affected work and continues what is ready within scope. Work that can safely run sequentially does not require delegation; independent review requirements still apply.

See the official [Copilot skills documentation](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) and [repository instruction guidance](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) for the locations and features supported by your surface.
