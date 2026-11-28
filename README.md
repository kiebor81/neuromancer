# Neuromancer

As a project grows, it gets harder to remember why things were built a certain way, where a new feature belongs, and what needs checking before a change is ready.

Neuromancer is a collection of agent skills that helps you work through those questions. Give your coding agent an outcome, and `neuromancer-deliver` coordinates the work from understanding the change through implementation and verification. 

You can also start with a specific question: which parts of this code are hardest to change, what does this feature affect, or where did the last session leave off?

For a solo developer, that means keeping decisions and progress somewhere you and your agent can return to. For a team, those same records give contributors a shared understanding of the architecture, responsibilities, and a history of decisions.

Neuromancer works with Codex, Claude Code, and other coding agents that support the [Agent Skills format](https://agentskills.io/specification). The same skills work with your project's existing tools and approval process. The skills guide the agent, while checks in your repository enforce the rules you adopt. Bundled templates help when you need a starting point.

## Get started

### Install the skills

Get a checkout of [this repository](https://github.com/kiebor81/neuromancer), then copy each `neuromancer-*` directory from [`skills/`](skills/) into your agent's project skills directory. Keep each `SKILL.md` with its `references/` directory, and install the full collection so the skills can find one another.

| Agent | Project skills directory | Explicit use | Setup guide |
| --- | --- | --- | --- |
| Codex | `.agents/skills/` | `$neuromancer-deliver` | [Codex](docs/agents/codex.md) |
| Claude Code | `.claude/skills/` | `/neuromancer-deliver` | [Claude Code](docs/agents/claude-code.md) |
| GitHub Copilot | `.github/skills/` | Ask to use `neuromancer-deliver` | [Copilot](docs/agents/copilot.md) |

For example, in Claude Code the adoption skill should be at `.claude/skills/neuromancer-adopt/SKILL.md`. The setup guides also cover personal installation and each agent's conventions.

### Give your agent some project context

Your agent needs a working picture of what you're building: how the main components fit together, where data and responsibilities belong, and which constraints and design decisions guide the work. In an existing project, much of that picture comes from the code. In a new project, it starts with your goals, constraints, and the decisions yet to be made.

Adoption establishes that shared context, building on code, documentation, tests, and tooling where they exist. It records what's already there and which decisions are proposed or agreed, so future tasks can build on the same understanding. That context carries forward when you return in a new session or hand work to another agent.

#### Adoption

For an existing project, open it in your coding agent and ask:

> Use `neuromancer-adopt` to look at how this project is organized and help me document its architecture, important rules, and existing checks. Build on the tools and conventions already here.

This creates or updates an **architecture contract**: a record of how the project fits together, who owns what, and which rules changes must respect. It also identifies existing problems, open decisions, and the checks and approvals your project needs. Your project's rules determine which decisions need approval; recording a stage's results doesn't itself create a human checkpoint.

#### Starting a new project

Adoption also works in an empty repo. It helps establish the initial architecture contract from your goals and constraints. Where architecture choices are open, it can bring in `neuromancer-evaluate-patterns` to compare approaches and `neuromancer-design` to record the proposed design. If you only want to work out those foundations, start with `neuromancer-adopt` and describe the project you have in mind.

When you're ready to take an idea through to a first working feature, start with `neuromancer-deliver`. It brings in adoption when project context needs establishing, then coordinates the requirements, design, planning, implementation, and checks the work needs. You can give it that outcome in one request:

> Use `neuromancer-deliver` to start [project] and build [first feature]. Establish the project foundations, work through the requirements and design, and continue through implementation and verification within the agreed scope and authority.

Open architecture choices remain proposals until the applicable approval is recorded. Delivery continues with work whose decisions and prerequisites are settled.

Each agent has its own way to discover and invoke skills. You can name a skill in your request, as in the examples here, or use the explicit invocation shown in its setup guide.

## What would you like to work on?

Start with the question you have. These prompts are examples you can adapt to your project.

| You want to… | Try asking your agent… |
| --- | --- |
| Deliver a feature | Use `neuromancer-deliver` to build [feature], from requirements through implementation and verification. Continue through the stages within the agreed scope and existing authority. Surface decisions that need my input and keep independent work moving. |
| Think through a feature | Use `neuromancer-deliver` to help me turn [idea] into a spec and implementation plan. Stop before implementation. |
| Build a planned feature | Use `neuromancer-deliver` to implement the approved plan for [feature] and run the checks it needs. |
| Pick up where you left off | Use `neuromancer-deliver` to resume [feature] from the saved records. Check what's still valid and continue the work that's ready. |
| Understand difficult code | Use `neuromancer-code-hygiene` to assess [area] and explain which maintainability problems matter most, with examples from the code. |
| Make the test suite easier to maintain | Use `neuromancer-test-hygiene` to assess [suite or area]. Explain which tests to keep, simplify, combine, replace, or retire, and what protection each proposal preserves. Report findings without changing files. |
| Establish a test policy | Use `neuromancer-test-hygiene` to help us define proportionate testing and maintenance rules. Build on our existing guidance and explain when to add, reuse, consolidate, or retire tests. |
| Review a change | Use `neuromancer-review` to review [change] against the agreed requirements and architecture. Explain any problems and what still needs checking. |
| Check the project's rules | Use `neuromancer-audit` to check whether [area] follows our agreed rules and whether the checks still cover them. Report your findings without changing files. |
| Find out where things stand | Use `neuromancer-status` to report what's complete, what's ready to work on, and what's blocked for [feature or release]. |

## How the skills work together

`neuromancer-deliver` is the orchestration skill. For an end-to-end request, it tells the agent to continue through the applicable stages within the authorized scope. You can describe the outcome once and let the agent select and use the individual skills as the work progresses.

If the idea is still taking shape, discovery clarifies the scope. Requirements describe what the feature should do and how you'll know it works. Design handles open architecture decisions, and planning puts dependent work in order. These are stages the agent works through; your project's approval rules determine where a decision needs input.

### Choosing the route

The change determines which stages are useful. New behavior needs requirements; an understood fix that preserves behavior and boundaries can go straight to implementation. You can also call an individual skill when you only want that stage.

```mermaid
flowchart TD
    Deliver["Deliver: coordinate the work"] --> Discover["Discover: understand the change"]
    Discover -->|New or changed behavior| Specify["Specify: describe what it should do"]
    Discover -->|Open architecture decision| Design["Design: decide how it fits"]
    Discover -->|Understood fix within agreed boundaries| Implement["Implement and verify"]
    Specify -->|Open architecture decision| Design
    Specify -->|Needs sequencing| Plan["Plan: order the work"]
    Specify -->|Small change ready to build| Implement
    Design -->|Needs sequencing| Plan
    Design -->|Bounded change ready to build| Implement
    Plan -->|Prerequisites satisfied| Implement
    Implement -->|When required| Review["Review: assess the result"]
```

---

### Keeping the work moving

The delivery and implementation skills tell the agent to continue with ready work, use `neuromancer-debug` when a check fails, and keep independent work moving when one part is blocked. Within an authorized fix, debugging leads back to implementation and another check. Saved decisions and results give a later session the context to resume from the earliest stage affected.

```mermaid
flowchart TD
    Ready["Select the next ready task or stage"] --> Work["Run the relevant skill"]
    Work --> Check["Check the results and prerequisites"]
    Check -->|Correction within scope| Debug["Diagnose and fix"]
    Debug --> Check
    Check -->|Stage complete| Save["Save results and evidence"]
    Save -->|More work ready| Ready
    Save -->|Requested scope complete| Done["Report the outcome"]
    Work -->|Missing decision, authority, or external prerequisite| Blocked["Record the affected work as blocked"]
    Blocked -->|Independent work is ready| Ready
    Blocked -->|External input is needed| Input["Surface the blocker to its owner"]
    Input -->|Prerequisite resolved| Ready
```

Many checks are work the agent can perform itself: running tests, checking requirements coverage, updating documentation, and recording evidence. Human input matters where a choice remains unresolved, authority is missing, or the project requires a decision or review.

The agent's permissions, tools, and other applicable instructions still govern what it can do. Parallel work uses the host's delegation capabilities when available and authorized; work that can safely run sequentially can proceed in the same session.

The [feature workflow](skills/neuromancer-deliver/references/feature-workflow.md) explains stage handoffs, dependencies, and resumption in detail.

## Working on your own or with a team

On your own, the project records help you revisit a decision, check an assumption, or return to unfinished work. Adoption identifies who can approve decisions and which checks apply, using the project's existing rules. Or helps you create them when missing.

With a team, those records also help contributors see which parts they own, why a boundary exists, and what reviewers need to assess a change. Neuromancer keeps proposed decisions separate from approved ones and links approvals to the work they cover. Where independent approval is required, that requirement still applies; the agent cannot approve its own material exception.

For concurrent work, the combined changes need checking before shared work is marked complete. Release preparation also records the version being released, its destination, who can authorize it, and how to recover if something goes wrong. See the guidance on [parallel work](skills/neuromancer-deliver/references/parallel-work.md) and [release readiness](skills/neuromancer-plan/references/release-readiness.md).

## Understanding and improving an existing project

If you're working in an unfamiliar codebase, `neuromancer-recognize-patterns` helps explain the patterns already present and how they compare with documented decisions. If you're starting something new or reconsidering a design, `neuromancer-evaluate-patterns` helps compare approaches against your project's needs.

When code has become difficult to change or has notable smells, `neuromancer-code-hygiene` gives you a ranked assessment with evidence. It can help plan refactors when you ask, and an optional scorecard supports comparisons across repeated assessments.

Test suites need maintenance too. `neuromancer-test-hygiene` helps you find brittle, redundant, obsolete, or expensive tests and decide what to do with them. It can propose clearer assertions, simpler fixtures, consolidation, replacement, or retirement. Each proposed reduction explains what protection remains or why the behavior no longer needs supporting. An old regression test can still be worth keeping; a smaller suite is useful when it is easier to maintain and still catches the failures that matter.

The skill also helps establish a test policy in your existing project guidance: what evidence a change needs, when existing tests are enough, and how to handle retirement or quarantine. Adoption discovers that policy; planning, implementation, and review apply it to the affected work. There is no prescribed test count, coverage target, or test framework.

Assessments are read-only by default. If you ask for cleanup, delivery can carry the findings through implementation and verification within the existing scope and authority. Ordinary changes need attention to the tests they affect; they do not trigger a whole-suite audit or an extra approval checkpoint.

`neuromancer-enforce` helps turn agreed architecture rules into checks in your project's tooling. When the same problems keep coming back, `neuromancer-evolve` investigates what could change in the structure, APIs, or tests to prevent them. If a rule needs an exception, `neuromancer-exception` records the reason, risks, owner, and review date for independent approval.

### Understanding and enforcement

```mermaid
flowchart TD
    Adopt["Adopt: establish project context"] -->|Existing code| Recognize["Recognize patterns"]
    Adopt -->|Open architecture choice| Evaluate["Evaluate approaches"]
    Recognize -->|Observed structure| Contract["Architecture contract"]
    Evaluate --> Design["Design: record the decision"]
    Design -->|Proposed or approved decision| Contract
    Contract -->|Approved boundaries| Implement["Implement"]
    Contract -->|Approved rules| Enforce["Enforce with project checks"]
    Implement -->|When required| Review["Review"]
    Enforce -->|Check results| Review
```

---

### Refactoring and hygiene

```mermaid
flowchart TD
    Context["Discovery, adoption, audit, or recurring problems"] -->|Code concerns| Hygiene["Code hygiene: assess the code"]
    Context -->|Suite concerns| TestHygiene["Test hygiene: assess useful protection and cost"]
    Policy["Project test policy"] --> TestHygiene
    Hygiene -->|Assessment only| Findings["Ranked findings with evidence"]
    TestHygiene -->|Assessment only| Findings
    Hygiene -->|Refactor planning requested| Scope["Identify behavior, boundaries, and test protection to preserve"]
    TestHygiene -->|Cleanup requested| Scope
    Scope -->|New behavior or architecture decision needed| Decisions["Specify or design the change"]
    Scope -->|Needs sequencing within agreed boundaries| Plan["Plan verifiable increments"]
    Scope -->|Bounded change ready to implement| Implement
    Decisions --> Plan
    Plan -->|Ready work| Implement["Refactor or tidy tests and verify retained protection"]
    Implement -->|When required| Review["Review against the original findings"]
```

## Security and AI features

For changes involving identity, permissions, sensitive data, or external systems, `neuromancer-threat-model` helps you work through what could go wrong and how to address it. `neuromancer-audit` checks whether the controls you have match what you agreed.

If your product includes AI integration, remote reasoning, or an agent, three skills cover additional questions:

##### **What is it allowed to do?** 

`neuromancer-define-agency` records delegated authority, approval limits, and human accountability.

##### **How are those limits enforced?** 

`neuromancer-design-ai-controls` helps design boundaries around data, tools, and policy.

##### **How will you know it's ready?** 

`neuromancer-assure-ai` connects evaluation scenarios, quality thresholds, and failure handling to the version and configuration being tested.

These skills address AI in the product you're building. The [AI operations guidance](skills/neuromancer-plan/references/ai-operations.md) covers pilots, production, and expanding an agent's authority.

## Keeping architecture documentation useful

`neuromancer-document` helps create, update, and audit the views that explain your system. As the project changes, the design, implementation, and review skills help keep the affected views aligned with the code and agreed decisions.

Views use ArchiMate semantics and prefer editable PlantUML sources, with Mermaid as a fallback. You can browse [examples in both formats](skills/neuromancer-document/references/archimate-views.md).

When your project requires particular documentation, missing or stale views are considered unfinished work unless an exception explicitly waives that requirement.

## Verifying the rules work

A successful build is one part of checking a change. For an architecture rule, you also need to know that the check catches the problem it's meant to prevent.

Neuromancer's verification guidance calls for a compliant example that passes *and* a deliberately invalid example that fails for the intended reason. Rules that cannot be checked automatically are recorded for manual review.

The same requirements apply whether work closes through the project's normal validation or a formal review. See [verification and closure](skills/neuromancer-review/references/verification.md) for the full guidance.

```mermaid
flowchart TD
    Rule["Agreed architecture rule"] --> Automatic{"Can it be checked automatically?"}
    Automatic -->|Yes| Fixtures["Show a valid example passes and a violation fails"]
    Fixtures --> Validation["Run through normal project validation"]
    Validation --> Rejection["Verify the intended failure blocks the invalid change"]
    Automatic -->|No| Manual["Record the required manual review"]
```

## Skill reference

### Getting oriented and making decisions

| Skill | What it helps you do |
| --- | --- |
| [`neuromancer-adopt`](skills/neuromancer-adopt/SKILL.md) | Establish the project's architecture records, responsibilities, and rules using its existing tools. |
| [`neuromancer-discover`](skills/neuromancer-discover/SKILL.md) | Clarify a feature's scope, find related specs, and work out what needs attention next. |
| [`neuromancer-recognize-patterns`](skills/neuromancer-recognize-patterns/SKILL.md) | Understand the patterns in existing code and compare them with documented decisions. |
| [`neuromancer-evaluate-patterns`](skills/neuromancer-evaluate-patterns/SKILL.md) | Compare architecture approaches for a new project or a design you're reconsidering. |
| [`neuromancer-code-hygiene`](skills/neuromancer-code-hygiene/SKILL.md) | Identify the maintainability problems that matter most and, when asked, plan refactors you can verify. |
| [`neuromancer-test-hygiene`](skills/neuromancer-test-hygiene/SKILL.md) | Assess test usefulness and maintenance cost, propose consolidation or retirement, and establish proportionate test policy. |
| [`neuromancer-design`](skills/neuromancer-design/SKILL.md) | Decide how a change fits into the project's structure, dependencies, and ownership. |
| [`neuromancer-document`](skills/neuromancer-document/SKILL.md) | Create and maintain architecture views that agree with the design and implementation. |

### Planning, building, and reviewing

| Skill | What it helps you do |
| --- | --- |
| [`neuromancer-deliver`](skills/neuromancer-deliver/SKILL.md) | Prepare, carry out, or resume a feature through the stages it needs. |
| [`neuromancer-specify`](skills/neuromancer-specify/SKILL.md) | Write requirements with clear, testable behavior using Easy Approach to Requirements Syntax (EARS). |
| [`neuromancer-plan`](skills/neuromancer-plan/SKILL.md) | Order the work by dependencies, identify owners, and define how completion will be checked. |
| [`neuromancer-implement`](skills/neuromancer-implement/SKILL.md) | Build or refactor within the agreed architecture and run the relevant checks. |
| [`neuromancer-debug`](skills/neuromancer-debug/SKILL.md) | Reproduce a failure, find its cause, and identify a fix that respects the project's boundaries. |
| [`neuromancer-review`](skills/neuromancer-review/SKILL.md) | Assess a change against agreed requirements, architecture, and checks, with evidence for the outcome. |
| [`neuromancer-status`](skills/neuromancer-status/SKILL.md) | Find verified progress, ready work, and blockers in the project's existing records. |

### Protecting the project as it grows

| Skill | What it helps you do |
| --- | --- |
| [`neuromancer-threat-model`](skills/neuromancer-threat-model/SKILL.md) | Identify security threats and connect them to controls, owners, and verification. |
| [`neuromancer-define-agency`](skills/neuromancer-define-agency/SKILL.md) | Define what a product agent may do, when it needs approval, and who is accountable. |
| [`neuromancer-design-ai-controls`](skills/neuromancer-design-ai-controls/SKILL.md) | Design controls for AI data access, tools, and policy requirements. |
| [`neuromancer-assure-ai`](skills/neuromancer-assure-ai/SKILL.md) | Connect AI quality, failure handling, and authority tests to evaluation and release evidence. |
| [`neuromancer-audit`](skills/neuromancer-audit/SKILL.md) | Assess existing controls, exceptions, and supporting evidence without changing files. |
| [`neuromancer-enforce`](skills/neuromancer-enforce/SKILL.md) | Turn approved rules into checks that accept valid changes and reject violations. |
| [`neuromancer-evolve`](skills/neuromancer-evolve/SKILL.md) | Investigate recurring problems and improve the structure or checks that could prevent them. |
| [`neuromancer-exception`](skills/neuromancer-exception/SKILL.md) | Document a proposed exception, its risks and review date, and seek independent approval. |

## License

This project is licensed under the [MIT License](LICENSE).
