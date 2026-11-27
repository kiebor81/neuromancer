# Neuromancer

Neuromancer is a library of Codex skills for architecture governance and spec-driven delivery. It helps teams document architecture, specify observable behavior, and verify changes, with dedicated skills for code maintainability, security, and runtime AI. The skills guide the work, the target repository's controls enforce approved rules, and the bundled templates are optional.

## Get started

- **Install the full package from GitHub.** In Codex, invoke `$skill-installer` with the GitHub URL for the Neuromancer repository. It installs to your Codex user skills directory, which defaults to `~/.codex/skills`. Include a branch or tag if needed.

  > `$skill-installer` Install the full Neuromancer package from `https://github.com/kiebor81/neuromancer`. Find every `neuromancer-*` directory under `skills/` that contains a `SKILL.md` and pass the individual directories to `--path` in one installer run.

- **Install in one repository from a local checkout.** Copy each `neuromancer-*` directory from [`skills/`](skills/) into `.agents/skills/` in the target repository. Keep each `SKILL.md` with its `references/` directory. For example, the adoption skill should be at `.agents/skills/neuromancer-adopt/SKILL.md`.

After installing, open the target repository in Codex and invoke `$neuromancer-adopt`. Use `$` to find an installed skill or `/skills` to browse the list. [Codex skills guide](https://learn.chatgpt.com/docs/build-skills)

> `$neuromancer-adopt` Establish architecture governance for this repository using its existing tooling and approval gates.

Adoption reuses or drafts an architecture contract. It records boundaries, ownership, and approved invariants, marks unresolved choices as proposed, and identifies where validation and approval evidence lives.

### Example prompts

| Intent | Prompt |
| --- | --- |
| Draft a feature | `$neuromancer-deliver` Draft the spec and implementation plan for [feature]. Stop after planning. |
| Execute approved work | `$neuromancer-deliver` Implement the approved slices for [feature] and verify the applicable gates. |
| Resume delivery | `$neuromancer-deliver` Resume [feature]. Recheck approvals, dependencies, and saved evidence, then continue from the earliest affected or incomplete stage. |
| Audit controls | `$neuromancer-audit` Report control drift and gaps in evidence for [scope]. |
| Assess maintainability | `$neuromancer-code-hygiene` Return ranked maintainability findings for [scope]. |
| Review a candidate | `$neuromancer-review` Assess [change or release candidate] against its approved scope and applicable gates. |
| Check progress | `$neuromancer-status` Report verified progress, ready work, and blockers for [feature or release]. |

## Skills

| Skill | What it does |
| --- | --- |
| [`neuromancer-adopt`](skills/neuromancer-adopt/SKILL.md) | Examines a new or existing repository, documents its boundaries and invariants in an architecture contract, and records any existing violations. Integrates governance with existing tooling and agent instructions. |
| [`neuromancer-audit`](skills/neuromancer-audit/SKILL.md) | Runs a read-only assessment of effective controls, exceptions, and evidence across a governed scope, including between releases. |
| [`neuromancer-recognize-patterns`](skills/neuromancer-recognize-patterns/SKILL.md) | Identifies patterns and paradigms from code and runtime evidence, documents where they apply, and checks for drift against approved decisions. |
| [`neuromancer-evaluate-patterns`](skills/neuromancer-evaluate-patterns/SKILL.md) | Guides greenfield and redesign discussions, compares alternatives against project constraints, and records the rationale and proposed rules. |
| [`neuromancer-deliver`](skills/neuromancer-deliver/SKILL.md) | Prepares, executes, or resumes a feature through the stages it needs. Sequences dependent features and observes the project's approval gates. |
| [`neuromancer-discover`](skills/neuromancer-discover/SKILL.md) | Clarifies feature scope, checks which specs already cover it, and routes each slice to requirements, design, or implementation. |
| [`neuromancer-code-hygiene`](skills/neuromancer-code-hygiene/SKILL.md) | Assesses maintainability in a read-only pass and proposes verifiable refactors when asked to plan them. |
| [`neuromancer-specify`](skills/neuromancer-specify/SKILL.md) | Uses Easy Approach to Requirements Syntax (EARS) to define observable behavior, with stable references and a way to verify each criterion. |
| [`neuromancer-design`](skills/neuromancer-design/SKILL.md) | Designs changes to module boundaries, dependencies, state ownership, and extension paths. Links material decisions to requirements and invariant checks. |
| [`neuromancer-threat-model`](skills/neuromancer-threat-model/SKILL.md) | Traces security-sensitive changes to affected trust boundaries, proposed controls, owners, and verification. |
| [`neuromancer-define-agency`](skills/neuromancer-define-agency/SKILL.md) | Records delegated authority, approval limits, and human accountability for a product agent. |
| [`neuromancer-design-ai-controls`](skills/neuromancer-design-ai-controls/SKILL.md) | Designs AI data, tool, and policy controls with enforcement points, owners, and verification evidence. |
| [`neuromancer-assure-ai`](skills/neuromancer-assure-ai/SKILL.md) | Links model quality, failure handling, and agent authority tests to versioned evaluation and release evidence. |
| [`neuromancer-document`](skills/neuromancer-document/SKILL.md) | Builds, updates, and audits architecture views and design collateral. Uses ArchiMate semantics and prefers PlantUML, with Mermaid as a fallback. |
| [`neuromancer-plan`](skills/neuromancer-plan/SKILL.md) | Sequences tasks by prerequisite and ownership, maps them to requirements and invariants, and defines the evidence needed for completion. |
| [`neuromancer-implement`](skills/neuromancer-implement/SKILL.md) | Builds or refactors features within approved boundaries, using supported APIs and extension paths. Runs relevant behavioral and architecture checks. |
| [`neuromancer-debug`](skills/neuromancer-debug/SKILL.md) | Reproduces a failed check or runtime error, locates the responsible boundary, and identifies a supported fix. |
| [`neuromancer-review`](skills/neuromancer-review/SKILL.md) | Compares a change or release candidate against its approved contract and applicable specifications, runs relevant checks, and reports violations, exception status, and gaps in evidence. |
| [`neuromancer-status`](skills/neuromancer-status/SKILL.md) | Reads existing records to report verified milestones, ready work, blockers, and revalidation needs for a feature, roadmap, project, or release. |
| [`neuromancer-enforce`](skills/neuromancer-enforce/SKILL.md) | Turns approved invariants into native constraints or fitness checks, proves they accept compliant changes and reject violations, and integrates them into mandatory validation. |
| [`neuromancer-evolve`](skills/neuromancer-evolve/SKILL.md) | Investigates recurring violations and improves the structure, APIs, scaffolding, or checks that can prevent them. Verifies that the supported path still works. |
| [`neuromancer-exception`](skills/neuromancer-exception/SKILL.md) | Records a proposed deviation with its exact scope, risks, owner, and expiry or review date. Requires independent approval before applying it. |

## Feature workflow

`neuromancer-deliver` selects the stages the change needs. Route new or changed observable behavior through `neuromancer-specify`, open architecture decisions through `neuromancer-design`, and work that needs sequencing through `neuromancer-plan`. An understood, bounded change that preserves agreed behavior, architecture, and trust boundaries can go straight to `neuromancer-implement`. Route material refactors or changes with unclear safe scope through `neuromancer-code-hygiene`, and material security-sensitive changes through `neuromancer-threat-model`.

Drafts can use proposed designs while execution awaits any required approval. When `neuromancer-review` applies, save its disposition and evidence for the reviewed revision so `neuromancer-status` and resumed delivery can use it.

For authorized parallel work, verify the combined candidate before closing shared work. For a release or promotion, track the candidate, target, authority, and recovery evidence. [Parallel work](skills/neuromancer-deliver/references/parallel-work.md) · [Release readiness](skills/neuromancer-plan/references/release-readiness.md)

### Common feature routes

```mermaid
flowchart TD
    Deliver --> Discover
    Discover -->|New or changed behavior| Specify
    Discover -->|Open architecture decision| Design
    Specify -->|Open architecture decision| Design
    Specify -->|Sequencing needed| Plan
    Design -->|Sequencing needed| Plan
    Specify -->|Small change with clear criteria and approved boundaries| Implement
    Design -->|Bounded and approved| Implement
    Plan -->|Ready to execute| Implement
    Implement -->|When required| Review
    Discover -->|Understood, bounded, and preserves behavior and boundaries| Implement
```

## Code hygiene and refactors

Use `neuromancer-code-hygiene` to assess difficult code, establish a brownfield maintainability baseline, or investigate recurring change friction. It traces evidence to ranked findings and proposes verifiable refactor slices when planning is requested. For broad or repeat assessments, use the optional scorecard with comparable scope, coverage, and weights. Use `neuromancer-specify` for proposed behavior changes, `neuromancer-design` for proposed boundary or ownership changes, and `neuromancer-threat-model` for material trust-boundary changes.

```mermaid
flowchart TD
    Entry["Discover, Adopt, Audit, or Evolve"] --> Hygiene["Code Hygiene"]
    Hygiene -->|Report only| Findings["Return ranked findings"]
    Hygiene -->|Refactor plan within approved boundaries| Plan
    Hygiene -->|Plan needs new criteria or decisions| Decisions["Draft applicable requirements, design, and controls"] --> Plan
    Plan -->|Ready to execute| Implement
    Implement -->|When required| Review
```

## Architecture governance

In a brownfield scope, `neuromancer-recognize-patterns` traces current architecture and records observed evidence alongside approved intent. For a greenfield scope or open architecture decision, `neuromancer-evaluate-patterns` supports discussion and `neuromancer-design` records the decision and its rationale. The contract can carry a proposed baseline while approvals are pending. It records supported extension paths and links approved invariants to the decisions they govern. `neuromancer-enforce` checks those invariants with the repository's tooling.

```mermaid
flowchart TD
    Adopt -->|Existing implementation| Recognize["Recognize patterns"]
    Adopt -->|Open architecture choice| Evaluate["Evaluate patterns"]
    Recognize -->|Observed evidence| Contract["Architecture contract"]
    Evaluate -->|Proposed choice| Design
    Design -->|Proposed or approved decision| Contract
    Contract -->|Approved boundaries| Implement
    Implement -->|When required| Review
    Contract -->|Approved invariants| Enforce
    Enforce -->|Check results| Review
```

Recurring violations feed into `neuromancer-evolve`. Use `neuromancer-exception` to document and seek approval for a proposed deviation.

## Security and audit

`neuromancer-discover` routes material security-sensitive changes through `neuromancer-threat-model`. `neuromancer-design` records the trust boundaries and proposed controls, and `neuromancer-enforce` verifies approved rules. `neuromancer-audit` compares effective controls with approved intent in a read-only assessment that can run between releases.

## AI and agentic features

For product AI or an integrated agent at runtime, `neuromancer-discover` identifies which workflows, decisions, data, and tools the feature affects. `neuromancer-define-agency` records delegated authority where it applies. `neuromancer-design-ai-controls` adds the relevant runtime boundaries and policy rules. `neuromancer-assure-ai` ties evaluation evidence to the tested configuration. `neuromancer-review` uses those records to verify the requested release scope when formal review applies.

`neuromancer-plan` uses the operations guidance for pilots, production, and authority expansion. Teams using TOGAF can map evidence to their existing ADM records. [AI operations guidance](skills/neuromancer-plan/references/ai-operations.md) · [TOGAF ADM crosswalk](skills/neuromancer-deliver/references/togaf-ai-crosswalk.md)

## Architecture documentation

`neuromancer-adopt` inventories the architecture views and establishes the baseline. `neuromancer-design` and `neuromancer-plan` identify which documentation a material change affects. `neuromancer-implement` updates the source views alongside the change, and `neuromancer-review` checks rendering, ArchiMate semantics, and agreement with the approved design and implementation. Missing or stale required documentation blocks closure unless a current exception explicitly waives the requirement.

Use `neuromancer-document` for on-demand audits and updates. It prefers editable PlantUML (`.puml`) views where supported and falls back to typed Mermaid labels. Each view links to the applicable decisions and repository evidence. [Example views in both formats](skills/neuromancer-document/references/archimate-views.md)

## How enforcement is verified

Native and formal-review closure use the same evidence rules for applicable gates. A negative fixture must exercise the intended rule and show its rejection through the native validation entry point. [Verification and closure](skills/neuromancer-review/references/verification.md)

```mermaid
flowchart TD
    Rule["Approved invariant"] --> Mechanism{"Can it be enforced automatically?"}
    Mechanism -->|Yes| Fixture["Show the compliant case passes and the intended rule rejects the violation"]
    Fixture --> Validation["Integrate with mandatory validation"]
    Validation --> Failure["Verify the rejection propagates through native validation"]
    Mechanism -->|No| Manual["Document the gap for manual review"]
```

## License

This project is licensed under the [MIT License](LICENSE).
