# Using Neuromancer with Codex

Neuromancer's shared skills use the Agent Skills format. Codex supplies skill discovery, file and command tools, and execution permissions.

## Install for a project

1. Get a checkout of [Neuromancer](https://github.com/kiebor81/neuromancer).
2. Copy all `neuromancer-*` folders from its `skills/` directory into your project's `.agents/skills/` directory. Preserve each folder's `SKILL.md` and `references/` files.
3. Open the project in Codex. Type `$` to select a skill or use `/skills` to browse the collection.

The adoption skill should be at `.agents/skills/neuromancer-adopt/SKILL.md`. Install the full collection because the skills refer to one another.

For personal installation, Codex also discovers skills in `~/.agents/skills/`. If you use the built-in installer, ask it to install every `neuromancer-*` folder under `skills/` from the repository, and check the destination it reports:

> `$skill-installer` Install the full Neuromancer package from `https://github.com/kiebor81/neuromancer`. Find every `neuromancer-*` directory under `skills/` that contains a `SKILL.md` and pass the individual directories to `--path` in one installer run.

## Start with your project

> `$neuromancer-adopt` Look at how this project is organized and help me document its architecture, important rules, and existing checks. Build on the tools and conventions already here.

Adoption integrates appropriate guidance with the project's existing `AGENTS.md` files. Shared architecture decisions, feature records, approvals, and evidence stay in the project's chosen locations.

For end-to-end work:

> `$neuromancer-deliver` Build [feature], from requirements through implementation and verification. Continue within the agreed scope and existing authority. Surface decisions that need my input and keep independent work moving.

Codex can also select skills from a matching natural-language request. Delivery loads the required stages and carries their results forward. Tool permissions and required approvals remain in force.

## Working alongside other agents

Use the same Neuromancer revision and shared project records across hosts. Check which skills Codex discovers before adding another installation with the same names. On resumption, the agent rechecks the current scope and evidence in those records.

See the official [Codex skills guide](https://learn.chatgpt.com/docs/build-skills) and [AGENTS.md guidance](https://developers.openai.com/codex/guides/agents-md/).
