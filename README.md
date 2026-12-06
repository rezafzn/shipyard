# shipyard

<div align="center">
  <img width="300px" src="docs/img/shipyard.png"/>
</div>


Shipyard is a toolkit to ship more R&D, product work without dropping quality, specilized for startups. Shipyard includes skills for external activity including workflow from gaining attention, lead, to sales conversion.  

Coding agents follows gated agent builds for industrial-grade code, plus `winning-product` to score USP, interdisciplinary joins, continuity and scaling before you invest in the next cycle. The same analysis that hardens a contest pitch also decides which lab prototypes deserve a production path.

Prompts, a workflow and agent skills for building software with coding agents. A project starts as a design in Figma and moves through concept design, a CI/CD pipeline and deployment. Agents write the code inside rules that machines enforce, and any agent can pick up the work where another left off.

It works in Cursor, in Claude Code as a plugin with slash commands, and in any other coding agent that reads `SKILL.md` skills.


## Repository Structure

<div align="center">
  <img width="300px" src="docs/img/repo-structure.png"/>
</div>

## Install this skill

Tell your agent one line:

```text
Install this skill: https://github.com/Astro-Reza/shipyard
```

The agent should run the `install` skill: read [skills/install/SKILL.md](skills/install/SKILL.md) from your checkout, or `https://raw.githubusercontent.com/Astro-Reza/shipyard/main/skills/install/SKILL.md` if nothing is installed yet. Install copies each leaf skill by **skill name** (`initial`, `pr-review`, `winning-product`, …), verifies each `SKILL.md`, and points you to `/help`.

| You use | After install, run |
| --- | --- |
| Cursor | `/help` in Agent chat (enable **Sync Skills for Cloud Agents** if you use Cloud Agents) |
| Claude Code | `/plugin marketplace add Astro-Reza/shipyard` then `/plugin install shipyard@shipyard`, then `/shipyard:help` |

Optional arguments for the agent: `global` (all projects), `project` (this repo only), or `full` (clone prompts beside skills). You can name one skill, for example `winning-product`, to install a subset.

### Manual install (Cursor)

```bash
git clone --depth 1 https://github.com/Astro-Reza/shipyard.git /tmp/shipyard
mkdir -p ~/.cursor/skills
S=/tmp/shipyard/skills
cp -R "$S/help" "$S/install" "$S/onboard" ~/.cursor/skills/
cp -R "$S/starting-off/"* "$S/pr-reviews/"* "$S/product-designs/"* ~/.cursor/skills/
```

Then type `/help` in Agent chat.

Skills read prompts from the repository. Nested skills look three folders above their `SKILL.md`, then fall back to raw GitHub. Without skills, paste from [Use the prompts by hand](#use-the-prompts-by-hand).

## Skills

| Skill | Claude Code command | Use it when | About |
| --- | --- | --- | --- |
| `initial` | `/shipyard:initial [figma-url] [lite\|full\|professional]` | You are starting a new project from a Figma design | Asks for the inputs you did not give (Figma link, PRD, stack, main directories, CI level, agents), then runs the initial build prompt |
| `existing` | `/shipyard:existing [lite\|full\|professional] [focus area]` | You have a repository that does not follow these rules yet | Runs the existing code prompt: a read-only audit against the target CI level, a ranked plan, then changes after you approve |
| `onboard` | `/shipyard:onboard [feature-folder or branch]` | An agent arrives in a codebase that follows these rules | Indexes the code with CodeGraph, maps every rule to what enforces it, runs every gate and reports what the agent owns. Changes nothing |
| `handover` | `/shipyard:handover [target-agent]` | You want a different agent to continue the work | Checks the repository works for any agent, adds the file the target agent reads, moves branch ownership and prints a brief to paste into the target agent |
| `pr-review` | `/shipyard:pr-review [pr-number \| setup]` | You want a pull request reviewed, or the review job added to CI | Runs the PR review step skill by hand, or sets up the review job in the pipeline |
| `winning-product` | `/shipyard:winning-product [document] [continuity\|scaling\|usp\|intersection\|full]` | You need to decide which R&D idea, prototype or product line is worth scaling next | Turns a PRD, paper, deck or live product into a scored report: winning points, one USP, hard vs cosmetic interdisciplinary joins, and continuity/scaling grades you can reuse across projects |
| `frontend-review` | `/shipyard:frontend-review [path] [layout\|type\|optical\|color\|motion\|full] [review\|apply]` | A page or component looks slightly off, or you want front-end polish that follows math instead of taste | Reviews UI against spacing, radius, type, OKLCH color, contrast, hit-target and motion contracts, then can apply approved fixes |
| `install` | `/shipyard:install [repo-url] [cursor\|claude\|all] [global\|project\|full]` | You pasted a shipyard link or said install this skill | Installs leaf skills into Cursor or documents Claude Code plugin install, verifies, then routes to `help` |
| `help` | `/shipyard:help` | You are not sure which skill to use | Lists the skills and recommends one for the current folder |

Agents other than Claude Code call skills their own way, by the name in the first column. In Claude Code the PR review step skill also loads as `/shipyard:2d-pr-review`.

### Score a product before you scale it

Use `winning-product` when you want an evidence-based product critique that raises throughput without lowering the bar: which claims hold, which discipline joins are real, and whether the work can continue or scale. That covers R&D portfolio picks, industrial prototypes, and contest submissions alike.

1. Install the toolkit (see [Install this skill](#install-this-skill)), or copy only `skills/product-designs/winning-product/` if you need that skill alone.
2. Point the skill at a PRD, paper, deck, repo or live URL.
3. Pass a focus if you only care about one cut: `usp`, `intersection`, `continuity`, `scaling`, or `full`.

```
# Cursor
/winning-product ./prd-or-report.pdf full

# Claude Code
/shipyard:winning-product ./prd-or-report.pdf full
```

The report names the winning points, states one falsifiable USP, writes the discipline join as `A × B → output`, and grades continuity and scaling so you can see what survives the next engineering cycle. Reference patterns in the skill come from Shell Eco-marathon telemetry work, Orbit-Link techno-economic simulation, and TAPAK Mars EVA planning. Your product does not need to match them.

### Review front-end math

Use `frontend-review` when a UI is valid but feels slightly off, or when you want spacing, type, color and motion locked to numeric contracts instead of adjectives.

```
# Cursor
/frontend-review src/components full review

# Claude Code
/shipyard:frontend-review src/components full review
```

It returns a pass/fail scoreboard for concentric radii, the 4px/8px grid, type scale, OKLCH neutrals, contrast, Fitts targets and easing. Pass `apply` only after you approve the fixes.

### Typical order

1. `initial` creates the project and its `AGENTS.md`, including the rules map.
2. Agents build features. `pr-review` judges each pull request.
3. When you switch agents, the current agent runs `handover` and the new agent runs `onboard`.

For a repository that already exists, start with `existing` instead of `initial`. The rest is the same. Run `winning-product` on the product documents when you need to choose what to build next, or before you commit a prototype to industrial-grade delivery.

## Requirements

| Needed for | What |
| --- | --- |
| Every skill that reads code | [CodeGraph](https://github.com/colbymchenry/codegraph) installed, so the agent can run `codegraph init` and `codegraph explore` |
| `initial` | Access to the Figma file through a Figma MCP server |
| `pr-review` | CI level Full or Professional, and the GitHub repository of the project being reviewed. The CI job also needs an `ANTHROPIC_API_KEY` repository secret, and without it the job reports "Not run" |

## Workflow

The full workflow, with the output of every step,

<div align="center">
  <img width="300px" src="docs/img/shipyardLoop.png"/>
</div>

| Phase | Goal | Main outputs |
| --- | --- | --- |
| 1. Basic concept design | Settle what the product does, how it looks and how it is built, before writing code | PRD, structured Figma file, DESIGN.md, SDD, TSD |
| 2. CI/CD pipeline | Build the contract between agents and the codebase before any feature | AGENTS.md with its rules map, static analysis, test and verification gates, branch policy, delivery pipeline |
| 3. Deployment | Ship safely and learn from production | Environments, staging, production promotion, observability, rollback, incident log |

## CI levels

Every project picks one CI level and records it at the top of its `AGENTS.md`. The full gate list for each level is in the [workflow](REZA-Agentic_Software_Development_Steps.md#phase-2-cicd-pipeline).

| Level | Gates | Use it for |
| --- | --- | --- |
| Lite | Rules map and CodeGraph index, protected default branch, strict types, lint with the import ban, unit and integration tests, secrets outside the repository, corrections become gates | Prototypes and small projects |
| Full | Lite, plus the remaining lint rules, property-based invariant tests, the PR description and branch-name checks, the AI verification layer, preview and staging deployments with smoke tests, and a documented rollback path | Most products |
| Professional | Full, plus visual regression against Figma, the ownership commit hook, a release readiness check, gradual releases with feature flags, observability with owned alerts, rehearsed rollback and an incident log | Products in production with several agents working in parallel |

A rule whose gate the level leaves out stays in the rules map as `prose only`. Raising the level is a gate change with its own pull request. Lowering it happens only when you ask for it.

## Core principles

The prompts and the workflow share these rules. Each project writes them into its own `AGENTS.md`.

- **Lowest layer first.** Solve each problem at the most deterministic layer that can handle it: codebase structure, then static analysis, then AI verification, then prose, then human review.
- **Corrections become gates.** Every correction becomes a lint rule, a type constraint or a structural change. A prose rule is added only when no mechanical option exists.
- **No quick fixes.** Fix the root cause. Never hide a race behind timers, sleeps, retries or polling.
- **CodeGraph first.** An agent that starts in a codebase or arrives in one indexes it with CodeGraph, and queries CodeGraph before searching or reading files.
- **Empirical answers.** Every claim about the code rests on evidence gathered in the session: a command and its output, a test result, a file path with a line number, or a reproduction. A claim without evidence is labelled "not verified".
- **One owner per branch.** One agent, one branch, one feature folder.
- **Pull requests only for completed changes.** A whole feature, one refactor or one gate change.
- **Progress is reported as gates passed and invariants verified.** Never as lines of code, diff size or file counts.
- **Agent-neutral.** `AGENTS.md` is the single source of truth. Agent-specific files such as `CLAUDE.md` only point to it.
- **Rules map.** `AGENTS.md` has a table with one row per rule, naming what enforces it and the command that checks it, so a new agent learns every rule from one place.

In the author's setup, Claude implements and the author reviews with Antigravity. The prompts ask for your own agents.

## Use the prompts by hand

### New project

1. Paste [for-initial-build.md](prompts/for-initial-build.md) into your agent.
2. Fill in the inputs: the Figma URL, the PRD if you have one, the stack, the two main directories, the CI level and the agents in use. You can leave the stack, the directories and the CI level for the agent to propose.
3. Answer the open questions the agent asks after it reads the design.
4. Approve the foundation proposal before anything is built.

### Existing repository

1. Paste [for-existing-code.md](prompts/for-existing-code.md) into an agent working in that repository.
2. Fill in the target CI level, or leave it for the agent to propose.
3. Review the audit table and the ranked change list.
4. Approve the plan before any change is made.

## Repository layout

| Path | Contents |
| --- | --- |
| [REZA-Agentic_Software_Development_Steps.md](REZA-Agentic_Software_Development_Steps.md) | The end-to-end workflow |
| [prompts/for-initial-build.md](prompts/for-initial-build.md) | Prompt for a new project from Figma |
| [prompts/for-existing-code.md](prompts/for-existing-code.md) | Prompt for auditing and improving an existing repository |
| `skills/pr-reviews/` | `pr-review`, [2d-pr-review](skills/pr-reviews/2d-pr-review/SKILL.md) (templates for CI AI review) |
| `skills/starting-off/` | `initial`, `existing`, `handover` |
| `skills/product-designs/` | `winning-product`, `frontend-review` |
| `skills/help/`, `skills/install/`, `skills/onboard/` | Meta skills: pick a command, install the toolkit, onboard in a gated repo |
| `.claude-plugin/` | Claude Code plugin manifest and marketplace file |
| [AGENTS.md](AGENTS.md) | Rules for agents that edit this repository |

This repository holds only Markdown and templates. The gates it describes apply to the projects that use it, not to this repository.

## Adding a skill

Put each skill in a leaf folder named after the skill. Group leaf folders under a category when it helps scanning:

| Category | Example leaf |
| --- | --- |
| `skills/pr-reviews/` | `2d-pr-review` |
| `skills/starting-off/` | `initial` |
| `skills/product-designs/` | `frontend-review` |
| `skills/` (no category) | `help`, `install`, `onboard` |

Step skills stay named `<step>-<skill-name>` inside the category that fits.

Start `SKILL.md` with frontmatter. `name` must match the folder name:

```markdown
---
name: <folder-name>
description: <what the skill does and when to use it>
---
```

Keep skills tool-neutral so any coding agent can use them. An entry skill points to a prompt or a step skill and holds no copy of it. Add every new skill to the tables in this file and in [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)
