# groundwork

Lay the groundwork before you build: a skeptical PM for Claude Code.

A Claude Code plugin that acts as a skeptical project manager. It takes a product idea through a planning workflow you can reuse in any project:

```
existing docs? → skeptical discovery → Core Idea (hard gate) → save / sync choice → Now/Next/Later roadmap → epics → user stories (Given/When/Then) → GitHub Issues / Jira
```

Start every session with **`/groundwork:pm`**. The discovery part is adapted from the [superpowers](https://github.com/obra/superpowers) `brainstorming` skill (MIT, Jesse Vincent): one question at a time, play back as you go, lay out the approaches, a builder check, and a hard gate before anything gets planned.

The skills are generic. Everything specific to a project (product, personas, constraints, prioritization framework, file paths, tracker) lives in that project's **`docs/pm/workflow.yaml`**, which `/pm` writes for you.

| Skill | What it does |
|---|---|
| `/groundwork:pm` | **Entry point.** Checks for existing docs (offers update / modify, continue / iterate, or start fresh), interviews you, pushes back, locks the Core Idea after your explicit approval, asks where to save and sync, writes `docs/pm/workflow.yaml` and `docs/pm/core-idea.md` |
| `/groundwork:roadmap` | Places every Core Idea feature in Now / Next / Later / Not doing, with a rationale for each horizon → `docs/pm/roadmap.md` |
| `/groundwork:backlog` | One file per epic for the Now and Next items, scored with your framework → `docs/pm/epics/`, plus the generated index `docs/pm/backlog.md` |
| `/groundwork:stories` | Vertical-slice stories (about one PR each) with Given/When/Then acceptance criteria and a coverage table → `docs/pm/stories/` |
| `/groundwork:sync` | One-way sync of **approved** epics and stories to GitHub Issues or Jira |
| `/groundwork:style-check` | Checks docs against the writing style and glossary, and fixes them after you say yes |

## The PM session (`/groundwork:pm`)
0. **Existing docs, always first.** If `docs/pm/` has docs, you get a summary of their state and three choices:
   1. **Update / modify**: a few targeted changes (one story's acceptance criteria, an estimate, a title, moving a feature between horizons). No interview. You see the change before it's written, ids and `tracker_id` stay as they are, and the backlog index is regenerated. A changed approved item goes back to `review` only after your yes. Shortcut: `/groundwork:pm update <what to change>`.
   2. **Continue / iterate**: bigger changes through the stages (refine the Core Idea, which goes back through the gate; reprioritize; add epics or stories; re-sync).
   3. **Start fresh**: you choose to **archive** (moved to `docs/pm/history/<date>/`, ids stay reserved) or **overwrite**.
1. **Skeptical discovery.** One question at a time. It challenges vague requirements, flags feasibility risks and external dependencies, pushes back on scope creep, and recommends rejecting or pausing an idea with no clear core value, offering a narrower MVP when it can. It pushes back once, with evidence. Then you decide, and the decision log records it.
2. **Core Idea lock (hard gate).** It lays out 2–3 MVP approaches, drafts the Core Idea (problem, target user, core value, feasibility verdict, MVP features `F1…`, non-goals), has a fresh subagent check it as a builder would, and waits for your **explicit approval**. Nothing is written before that.
3. **Where to save and sync.** 1 Local only (`docs/pm/`), 2 Local + GitHub, 3 Local + Jira. The choice is saved as `tracker.type`. Then it writes the config and the Core Idea and hands off to `/roadmap`.

## Requirements
- Claude Code with plugin support
- `python3` with **PyYAML** (`python3 -m pip install --user pyyaml`). If the `jsonschema` package is installed it's used for validation. Otherwise a built-in validator is used.
- For sync, one of these MCP servers (see [Tracker setup](#tracker-setup))

## Install

In Claude Code:
```
/plugin marketplace add tasarma/groundwork
/plugin install groundwork@groundwork-marketplace
```
Or from a shell: `claude plugin marketplace add tasarma/groundwork` followed by `claude plugin install groundwork@groundwork-marketplace`.

For local development, run `claude --plugin-dir /path/to/this/repo`, or `/plugin marketplace add /path/to/this/repo`.

## Update
```
/plugin marketplace update groundwork-marketplace
```
Then reinstall or update the plugin from `/plugin`. Installed copies are pinned to the `version` in `.claude-plugin/plugin.json`, so **bump `version` whenever you publish changes**.

## Start a new project
1. Open Claude Code in the project and run `/groundwork:pm`. After you approve the Core Idea and pick a destination, it writes and validates `docs/pm/workflow.yaml`. An annotated example of every field is in [`workflow.example.yaml`](workflow.example.yaml). The schema is [`schemas/workflow.schema.json`](schemas/workflow.schema.json).
2. For GitHub or Jira, set up the tracker's MCP server with the command `/pm` prints.
3. Work through the stages in order (see below). Each stage hands off to the next one.
4. Run `/groundwork:sync --dry-run` to preview, then `/groundwork:sync` to push.

You can validate the config at any time with:
`python3 <plugin>/scripts/pp.py validate docs/pm/workflow.yaml`

> **Breaking change in 0.5.0.** The config moved from `product/workflow.yaml` (`schema_version: 1`) to `docs/pm/workflow.yaml` (`schema_version: 2`), `/init` and `/brainstorm` were replaced by `/pm`, and the plugin was renamed from `product-planning` to `groundwork`: uninstall `product-planning@product-planning-marketplace` and install `groundwork@groundwork-marketplace`. The old `product/` layout isn't read.

## Files in `docs/pm/`
```
docs/pm/
  workflow.yaml        config (no secrets), written by /pm
  core-idea.md         approved Core Idea: problem, user, value, feasibility, MVP features F1…, non-goals
  roadmap.md           Now / Next / Later / Not doing, with a rationale for each horizon
  backlog.md           GENERATED index: epics in priority order, each with its stories (status, estimate, AC count, tracker link)
  epics/EPIC-NNN-*.md  one file per epic (source of truth)
  stories/US-NNN-*.md  one file per story, with Given/When/Then (source of truth)
  glossary.md          optional
  history/<date>/      earlier plans, from "start fresh → archive" (committed)
  archive/             synced stories, if you accept after sync (gitignored)
```
`backlog.md` is rebuilt by `python3 <plugin>/scripts/pp.py backlog-index .` after each change. Don't edit it by hand: the epic and story files are what sync reads, one story at a time.

## How the stages connect

```
workflow.yaml ──┬─────────────┬──────────────┬──────────────┬─────────────┐
                ▼             ▼              ▼              ▼             ▼
               pm    ──▶   roadmap ──▶     backlog   ──▶   stories  ──▶   sync
         core-idea.md    roadmap.md     epics/*.md     stories/*.md   tracker.*
         (F1, F2, …)     (Now/Next/     + backlog.md   + backlog.md   GitHub/Jira
                          Later)          (index)        (index)      one-way
```

- Each stage reads the previous stage's output from the configured `paths`, and stops and asks you when an input is missing.
- Epics and stories share one frontmatter contract, described in [`schemas/item-frontmatter.md`](schemas/item-frontmatter.md):
  ```yaml
  id: US-001
  title: Reset password by email
  epic: EPIC-001
  status: draft        # draft | review | approved
  priority: 42
  estimate: 3
  tracker_id: null     # written by sync
  tracker_url: null    # written by sync
  ```
- **Only `status: approved` items are synced.** Moving an item from draft to review to approved is your review gate.
- Templates are in [`templates/`](templates/). To use your own, set `templates.core_idea`, `templates.epic`, `templates.story` or `templates.roadmap` in `workflow.yaml`.
- **Traceability you can check by reading.** The Core Idea gives each feature a stable id (`F1`, `F2`, …). The roadmap places each id in Now, Next, Later or Not doing. Each epic has a `Traces to: F#` line, and each story has a `Traces to: EPIC-NNN → F#` line. Each epic's `## Stories` section is a coverage table: one row for each In-scope item, with its story ids. An empty cell is a gap.
- **Stories are vertical slices** of about one PR each. The splitting rules and the "too big" rule are in [`skills/stories/splitting.md`](skills/stories/splitting.md).

## Writing style
All prose that the doc skills write follows one writing style. Each project selects it in `docs/pm/workflow.yaml`:

```yaml
writing_style: ste              # ste | plain-english | none (default: ste)
glossary: docs/pm/glossary.md   # optional
```

| Style | What it means |
|---|---|
| `ste` (default) | STE-style, based on ASD-STE100. 20 words or fewer per sentence in procedures and 25 in descriptions, 6 sentences or fewer per paragraph, active voice, simple tenses, one word for one meaning. |
| `plain-english` | A lighter style: short sentences, active voice, common words. No strict limits. |
| `none` | No style rules. The glossary still applies. |

- **One place for the rules.** The rules are in [`references/writing-styles/`](references/writing-styles/). Each doc skill follows [`references/apply-writing-style.md`](references/apply-writing-style.md), which loads the active style file and the glossary. To change a rule, edit the style file. The word limits are in the style file's frontmatter, and `/style-check` reads them from there.
- **Scope.** The styles apply to prose only. They never change code, identifiers, config keys, log output, frontmatter, or quoted text.
- **Sync doesn't restyle.** `/sync` sends the text exactly as it is in the files.

### Glossary
`/pm` can create `docs/pm/glossary.md` from [`templates/glossary.md`](templates/glossary.md). Add one row per term:

```markdown
| Term | Definition | Do not use |
|---|---|---|
| workspace | A shared area that holds the notes of one team. | project space, area |
```

Skills write each term exactly as shown. `/style-check` reports every word from the "Do not use" column, in every style.

### Check and fix docs
```
/groundwork:style-check                      # core idea, roadmap, epics, stories
/groundwork:style-check docs/pm/stories/US-003-share-link.md
```
The report gives one table per file: long sentences (with line and word count), long paragraphs, passive voice, glossary conflicts, and inconsistent terms. Then it asks whether to fix them, and edits only after you reply **yes**. It confirms that code blocks, frontmatter and quoted text did not change, and shows a summary of the changes.

The measurable checks also run without Claude, for example in CI:
`python3 <plugin>/scripts/pp.py style-check [path...] [--json]` (exit code 1 when it finds issues).

### Automatic check before each write
The plugin ships a `PreToolUse` hook ([`hooks/hooks.json`](hooks/hooks.json)). It runs before Claude writes or edits a file. If the new text breaks the style, the hook stops the write and gives Claude the list of issues. Claude then rewrites the text and tries again, so the bad text never gets to the file.

- **Which files.** Only `.md` files in `paths.core_idea`, `paths.roadmap`, `paths.epics` and `paths.stories`. It skips the generated `backlog.md`, the glossary, `README.md` files, and projects that have no valid `product/workflow.yaml`.
- **What blocks a write.** Long sentences, long paragraphs, and words from the glossary's "Do not use" column. Passive voice and inconsistent terms are judgment checks, so they stay with `/style-check`.
- **Only new issues.** When Claude changes a file that already has issues, the hook blocks only the issues that the change adds. Small edits to older docs still work.
- **Fails open.** If the hook can't run, for example because PyYAML is missing, the write goes through.
- **Turn it off.** Set `writing_style: none` and remove the glossary, or turn off the plugin's hooks in `/hooks`.

### Chat replies (optional)
The plugin ships an output style for chat replies. Claude Code lists it as `groundwork:ste`. Turn it on with `/output-style groundwork:ste`, or select it in `/config` → Output style. Turn it off with `/output-style default`. Output styles can't read plugin files, so `output-styles/ste.md` has its own short copy of the STE rules. If you change `references/writing-styles/ste.md`, change that file too.

### Limitations
- **This is STE-style, not ASD-STE100 compliance.** The official ASD-STE100 specification has a controlled dictionary of approved words and meanings. This plugin doesn't include it, and doesn't check words against it.
- The checks are heuristics. A sentence boundary inside an unusual abbreviation can be wrong. The script lists passive voice only as candidates, and Claude confirms them. Inconsistent terms are a judgment check by Claude.
- Claude follows the style as an instruction. Run `/style-check` to verify the result.

## Sync behaviour
- Validates `workflow.yaml`. It stops if the file is invalid or if `tracker.type: none`.
- Checks that the MCP server is available. If it isn't, it prints the exact `claude mcp add` command and stops.
- Always shows a **dry-run table** of create, update, skip and error first, and only continues after you reply **yes**. `--dry-run` stops after the table.
- **Idempotent.** After creating an issue it writes `tracker_id` and `tracker_url` into the file. Next time the item is **updated**, not duplicated.
- **Epic links.** GitHub uses a sub-issue, with a fallback of an `epic:<ID>` label plus a "Parent epic: #N" line. Jira uses `parent` or the Epic Link field.
- **Acceptance criteria.** On GitHub they go into the issue body as a Given/When/Then checklist. On Jira they go into the description or the configured custom field.
- **Archive (optional).** After a successful real sync it offers to move the synced story files to `paths.archive` (default `docs/pm/archive/`) and add that folder to `.gitignore`. Archived files stay only on your machine. `plan` still reads the archive so an archived id is never re-created.
- Ends with a summary of what was created, updated, skipped and failed, with reasons.

> **One-way only: files → tracker.** Sync never pulls tracker changes back. Edits made in GitHub or Jira to the title, body or synced fields are **overwritten** on the next sync. Status, assignee and sprint are never touched. Keep the files as the source of truth.

## Tracker setup
No secrets go into `workflow.yaml`, and the validator rejects anything that looks like a token or credential. Authentication is handled by the MCP server:

- **GitHub** (remote GitHub MCP server, PAT with Issues read/write):
  ```
  claude mcp add-json --scope user github '{"type":"http","url":"https://api.githubcopilot.com/mcp","headers":{"Authorization":"Bearer <YOUR_GITHUB_PAT>"}}'
  ```
- **Jira** (Atlassian Rovo MCP server, OAuth):
  ```
  claude mcp add --transport http --scope user atlassian https://mcp.atlassian.com/v2/mcp
  ```
  Then run `/mcp` in a session to authenticate.

## Repo layout
```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   marketplace (this repo is both)
skills/<name>/SKILL.md            pm, roadmap, backlog, stories, sync, style-check
skills/pm/                        config-questions.md, builder-check-prompt.md (adapted from superpowers)
skills/sync/{github,jira}.md      tracker-specific reference, loaded on demand
hooks/hooks.json                  PreToolUse hook: style-check product docs before each write
scripts/pp.py                     offline helper: validate | plan | set-tracker | archive | backlog-index | history | style-check | hook-style-check
references/writing-styles/        ste.md, plain-english.md (the style rules)
references/apply-writing-style.md shared procedure that every doc skill follows
output-styles/ste.md              optional output style for chat replies
schemas/                          workflow.schema.json, item-frontmatter.md
templates/                        core-idea.md, roadmap.md, epic.md, user-story.md, glossary.md
workflow.example.yaml             annotated config example
```

## Credits
`skills/pm/SKILL.md` and `skills/pm/builder-check-prompt.md` are adapted from the `brainstorming` skill in [obra/superpowers](https://github.com/obra/superpowers), MIT License, Copyright (c) 2025 Jesse Vincent.
