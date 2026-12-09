# Flowhawk for coding agents

Production data from [Flowhawk](https://flowhawk.dev) inside Claude Code, Cursor and Gemini CLI: incidents, errors, traces and logs, organised by the business flow they hit. The plugin connects your agent to your workspace's MCP server and adds four skills.

| Skill | What it does |
| --- | --- |
| `investigate-incident` | From an incident to the failing step, what changed, what was ruled out, and the code in this repository |
| `fix-issue` | From an error (ERR-12) to its cause in the code, a fix and a test |
| `check-release` | Whether a deploy moved a flow or brought new errors |
| `set-up-flowhawk` | Adds the SDK and the business flows to this repository (run it yourself, the agent won't start it on its own) |

## Install

**Claude Code**

```
/plugin marketplace add flowhawk-dev/flowhawk-plugin
/plugin install flowhawk@flowhawk
```

Then run `/mcp`, choose `flowhawk` and sign in. You act with your own role: viewers read, editors can also propose changes. Skills run as `/flowhawk:investigate-incident`, `/flowhawk:fix-issue 12` and so on, and the agent picks them up on its own when you describe the task.

**Cursor**

Copy this repository into `~/.cursor/plugins/local/flowhawk` and reload the window, or add it as a team marketplace under Dashboard > Plugins & MCPs. Sign in to the `flowhawk` MCP server when Cursor asks.

**Gemini CLI**

```
gemini extensions install https://github.com/flowhawk-dev/flowhawk-plugin
```

Sign in to the `flowhawk` MCP server when Gemini CLI asks.

**Other agents (skills only)**

```
npx skills add flowhawk-dev/flowhawk-plugin
```

This copies the four skills into agents that read `SKILL.md` files (Codex, Gemini CLI, OpenCode and others). They call Flowhawk's tools, so also add the MCP server `https://api.flowhawk.dev/mcp` to that agent and sign in.

**Another workspace address**

The plugin points at `https://api.flowhawk.dev/mcp`. If you run Flowhawk in your own cloud, change the address in `.mcp.json` and `mcp.json` to your API's `/mcp`.

## What the agent can and can't do

Everything goes through your workspace's MCP server, under your role, and every tool call is in the audit log under your name. Config changes are proposed as a diff you confirm. The skills tell the agent to treat telemetry as data, and not to deploy, roll back or resolve anything unless you ask.

### What the server's tools can do

Most tools only read (flow health, incidents, errors, traces, logs, metrics, queries, code context). Viewers get only those. For editors and admins, some tools act:

- **Send:** post to Slack (`post_slack`) or Microsoft Teams (`post_teams`), call a webhook your workspace configured (`call_webhook`), post a review on a pull request (`review_pull_request`) and set up a scheduled report to Slack or email (`schedule_report`, a config change you review).
- **Publish:** post an update on your public status page (`publish_status_update`).
- **Change:** propose, apply and undo config changes (`propose_change`, `apply_change`, `undo_change`), import dashboards, raise sampling for a while (`boost_sampling`), and update incidents and errors (`update_incident`, `update_issue`, `add_finding`, `remember_incident`, `remember_note`).
- **Run actions:** propose, approve or reject an action such as a rollback or a feature flag change (`propose_action`, `approve_action`, `reject_action`); an action runs only once a person with the right role approves it.
- **Change access:** propose, turn on or pause standing approvals, which let the agent run a named action without asking each time (`propose_standing_approval`, `turn_on_standing_approval`, `pause_standing_approvals`).
- **Delete:** undoing a config change can remove the object it added (`undo_change`), and a scheduled report can be removed (`schedule_report`). No tool deletes telemetry, users or the workspace.

No tool pays for anything or changes billing. Your client shows which tools write and which reach outside Flowhawk (MCP tool annotations), so you can allow them one by one.

## Privacy

The plugin sends nothing by itself. Your agent talks to your Flowhawk workspace over MCP, under the [privacy policy](https://flowhawk.dev/privacy).

## Licence

Apache-2.0.
