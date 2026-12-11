# Stage 3: config questions and mapping

`/product-planning:pm` writes `docs/pm/workflow.yaml` in Stage 3, after the Core Idea is approved.
Schema: `${CLAUDE_PLUGIN_ROOT}/schemas/workflow.schema.json`. Annotated example: `${CLAUDE_PLUGIN_ROOT}/workflow.example.yaml`.

**R** means required: never invent a value. If the conversation already answered it, use that answer and don't ask again. *default* means you can propose the default and use it if the user accepts it or doesn't care. Say which defaults you used.

## From the conversation (don't ask again)
| Field | Source |
|---|---|
| `schema_version` | always `2` |
| `product.name` | R. The name in the Core Idea. Ask only if it never came up |
| `product.goal` | R. The Core Idea's product goal, one line |
| `users[]` | The target users / personas (name, description, goals) |
| `constraints[]` | Constraints from discovery. `type` is one of compliance, regulatory, technical, business, other |

## Asked later, by the stage that needs it
| Field | Asked by |
|---|---|
| `prioritization` | `/product-planning:roadmap`: `RICE`, `MoSCoW`, `WSJF`, `value-effort` |
| `estimation.unit`, `estimation.scale` | `/product-planning:backlog`, *default* `story_points` with `[1,2,3,5,8,13]`; `[XS,S,M,L,XL]` for t-shirt |
| `definition_of_ready[]`, `definition_of_done[]` | `/product-planning:backlog`. Offer the lists from `workflow.example.yaml` |

Leave these out of the file until then. Don't write `paths.*`, `ids.*` or `templates.*` unless the user asks for other locations, prefixes or templates: the defaults are `docs/pm/...`, `EPIC`, `US`.

## Destination (R)
| Choice | `tracker.type` |
|---|---|
| 1. Local only | `none` |
| 2. Local + GitHub | `github` |
| 3. Local + Jira | `jira` |

If **github**:
| Question | Field | Notes |
|---|---|---|
| Repository (`owner/name`)? | `tracker.github.repo` | R. Propose the repo's `origin` remote if there is one |
| Labels for epics, stories, and extra labels for every issue? | `tracker.github.labels` | *default*: `epic`, `user-story`, no extras |
| Milestone number? | `tracker.github.milestone` | Optional |
| GitHub Project name? | `tracker.github.project` | Optional. Sync lists the issue links so you can add them to the Project by hand |

If **jira**:
| Question | Field | Notes |
|---|---|---|
| Site hostname, e.g. `yourteam.atlassian.net`? | `tracker.jira.site` | R. Hostname only: no `https://`, no credentials |
| Project key? | `tracker.jira.project_key` | R, uppercase |
| Issue type names for epic and story? | `tracker.jira.issue_types` | *default*: `Epic`, `Story` |
| Where should acceptance criteria go? | `tracker.jira.fields.acceptance_criteria` | *default* `description`, or `customfield_NNNNN` |
| Story points field id? | `tracker.jira.fields.story_points` | Optional `customfield_NNNNN`. Often `customfield_10016` on Jira Cloud, but **ask** |
| How are stories linked to epics? | `tracker.jira.epic_link` | *default* `parent`. Older company-managed projects use the Epic Link field `customfield_NNNNN` |

## Writing style
| Question | Field | Notes |
|---|---|---|
| Which writing style for the docs? | `writing_style` | *default* `ste`: `ste` (STE-style, based on ASD-STE100), `plain-english` (lighter), `none` |
| Create a glossary file for project terms? | `glossary` | *default* yes, at `docs/pm/glossary.md`. If no, leave the field out |

## MCP setup
Print the command that matches `tracker.type`:

- **github** (remote GitHub MCP server, authenticated with a personal access token that has Issues read/write access on the repo):
  ```
  claude mcp add-json --scope user github '{"type":"http","url":"https://api.githubcopilot.com/mcp","headers":{"Authorization":"Bearer <YOUR_GITHUB_PAT>"}}'
  ```
- **jira** (Atlassian Rovo MCP server, authenticated with OAuth):
  ```
  claude mcp add --transport http --scope user atlassian https://mcp.atlassian.com/v2/mcp
  ```
  Then run `/mcp` in a session, choose `atlassian`, and authenticate in the browser.

Then restart Claude Code, or run `/mcp`, and confirm the server shows as connected.
