# Using Neuromancer with Claude Code

Neuromancer's shared skills use the Agent Skills format supported by Claude Code. They do not need a separate Claude-specific implementation.

## Install for a project

1. Get a checkout of [Neuromancer](https://github.com/kiebor81/neuromancer).
2. Copy all `neuromancer-*` folders from its `skills/` directory into your project's `.claude/skills/` directory. Preserve each folder's `SKILL.md` and `references/` files.
3. Start Claude Code in the project and invoke a skill by its slash command.

The adoption skill should be at `.claude/skills/neuromancer-adopt/SKILL.md`. Install the full collection because the skills refer to one another. For personal installation in local Claude Code sessions, use `~/.claude/skills/` instead.

## Start with your project

> `/neuromancer-adopt` Look at how this project is organized and help me document its architecture, important rules, and existing checks. Build on the tools and conventions already here.

Adoption integrates appropriate guidance with the project's existing `CLAUDE.md` files and rules. Shared architecture decisions, feature records, approvals, and evidence stay in the project's chosen locations.

For end-to-end work:

> `/neuromancer-deliver` Build [feature], from requirements through implementation and verification. Continue within the agreed scope and existing authority. Surface decisions that need my input and keep independent work moving.

Claude Code can also select relevant skills from natural-language requests. Delivery uses the host's skill loading mechanism for each stage. Claude Code's permissions, skill visibility settings, and the project's required approvals still apply. A skill that is intentionally disabled remains disabled.

## Working alongside other agents

Use the same Neuromancer revision and shared project records across hosts. Link the authoritative contract and feature history from the relevant instructions, reusing the project's existing locations. Another agent can use those records to resume after checking their current applicability and its own permissions.

See the official [Claude Code skills guide](https://code.claude.com/docs/en/skills) and [project memory guidance](https://code.claude.com/docs/en/memory) for discovery, instruction scope, and deployment options.
