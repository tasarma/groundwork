---
name: roadmap
description: Build or update the Now/Next/Later roadmap (docs/pm/roadmap.md) from the approved Core Idea, with a rationale for each horizon, using the project's prioritization framework. Second stage of the product-planning workflow, after /product-planning:pm.
disable-model-invocation: true
allowed-tools: Bash(python3 ${CLAUDE_PLUGIN_ROOT}/scripts/pp.py validate *)
---

# Roadmap: Now / Next / Later

Place every feature of the approved Core Idea on a Now/Next/Later roadmap, with the reason for each placement. The roadmap decides *when*. The Core Idea decides *what*.

## Inputs
- `docs/pm/workflow.yaml`: `product`, `users`, `constraints`, `prioritization`, `paths.core_idea`, `paths.roadmap`, `templates.roadmap`. If the file is missing or invalid, stop and point the user to `/product-planning:pm`.
- The Core Idea at `paths.core_idea`. If it's missing, or its `status` isn't `approved`, stop: the Core Idea gate comes first (`/product-planning:pm`). If its verdict is `paused` or `rejected`, stop and say why.
- The existing roadmap at `paths.roadmap`, if there is one.
- Template: `templates.roadmap` if set, otherwise `${CLAUDE_PLUGIN_ROOT}/templates/roadmap.md`.
- Writing style: before you write any prose, follow `${CLAUDE_PLUGIN_ROOT}/references/apply-writing-style.md`. Don't copy the rules here.

## Outputs
- `paths.roadmap` (default `docs/pm/roadmap.md`), created or updated with `status: draft` until the user approves it.

## Rules
- **Every active feature has one place.** Each `F#` with status `active` sits in exactly one of Now, Next, Later or Not doing. The Coverage table shows it. A `dropped` feature is not placed.
- **`must`/`should` is an input, not the answer.** A `must` usually goes in Now, but dependencies, risk and capacity can move it. Say why when they do.
- **Rationale per horizon.** Each horizon has a "Why these are …" line for the horizon as a whole, and a reason per row ("Why now", "Why not now", "Signal we're waiting for").
- **Now is small.** Now is the thinnest set that delivers the core value, or tests the riskiest assumption. Push back when Now holds most of the features.
- **Don't invent scoring inputs.** If the framework needs numbers (RICE reach/impact/confidence/effort, WSJF), ask the user for them, or rank by relative judgment and say so.
- **Ask before you write.** Show the roadmap in chat first. When a roadmap file exists, show what changes and ask before you overwrite.

## Steps
1. **Load** the config, the Core Idea and the existing roadmap.
2. **Prioritization.** If `prioritization` is not set, ask which framework to use (`RICE`, `MoSCoW`, `WSJF`, `value-effort`), with your recommendation and why. Write it to `docs/pm/workflow.yaml` and run `python3 ${CLAUDE_PLUGIN_ROOT}/scripts/pp.py validate docs/pm/workflow.yaml`.
3. **Group** the features into themes, if that helps. A theme is a user outcome, not a technical layer.
4. **Order.** Find the dependencies between features (technical, and the external dependencies from the Core Idea). A feature can't sit before one it depends on.
5. **Place** each active feature in Now, Next, Later or Not doing, using the framework, the dependencies, the risks and the constraints. Write the rationale.
6. **Check.** Every active feature is placed once. Now delivers the core value on its own. Nothing contradicts a non-goal. Every constraint is considered.
7. **Show** the roadmap in chat (the three horizon tables, Not doing and Coverage). For an update, show only what moves and why. Ask for changes, and for approval.
8. **Write** from the template. Set `status: approved` only when the user approved it in step 7. Otherwise keep `draft`.
9. **Hand off.** Summarize what is in Now. Next step: `/product-planning:backlog`, which turns Now and Next into epics.

## Updates
When features move between horizons, also update `horizon` in the epic files that trace to them, after the user's yes. Never delete an epic because its feature moved to Later or Not doing: tell the user which epics are affected and let them decide.
