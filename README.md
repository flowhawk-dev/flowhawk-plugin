# Flowhawk MCP server and plugin for coding agents

[Flowhawk](https://flowhawk.dev) is observability on OpenTelemetry, organised around your business flows (checkout, sign-up, payout). Its remote MCP server lets a coding agent check production while it works: flow health, incidents, errors, traces, logs, metrics, and whether a deploy broke anything. Changes are proposed for a person to confirm.

This repository holds the MCP server's client configuration and a plugin for Claude Code, Cursor and Gemini CLI. The server itself is hosted; you don't run anything locally.

## MCP server

| | |
| --- | --- |
| Address | `https://api.flowhawk.dev/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth in the browser, or an API key as `Authorization: Bearer <key>` |
| Registry name | `io.github.Wimonder/flowhawk` |

You need a Flowhawk workspace with telemetry in it ([sign up](https://app.flowhawk.dev)). The agent acts as you, with your role in that workspace: viewers read, editors can also propose changes.

### Configure

**VS Code and GitHub Copilot.** In `.vscode/mcp.json`:

```json
{
  "servers": {
    "flowhawk": { "type": "http", "url": "https://api.flowhawk.dev/mcp" }
  }
}
```

Start the server from the file and sign in when VS Code asks. Copilot's agent mode can then use its tools. Or use [Add to VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=flowhawk&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.flowhawk.dev%2Fmcp%22%7D).

**Claude Code.**

```
claude mcp add --transport http flowhawk https://api.flowhawk.dev/mcp
```

Then run `/mcp`, choose `flowhawk` and sign in. Or install the plugin below, which adds the server and four skills.

**Cursor.** In `.cursor/mcp.json` or `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "flowhawk": { "url": "https://api.flowhawk.dev/mcp" }
  }
}
```

**Other clients.** Any client that supports remote MCP servers over streamable HTTP with OAuth works with the address above. The consent page names the workspace the connection is for.

**CI and clients without a browser.** In Flowhawk, create a key for **Coding agent** under **Settings > API keys** and send it as `Authorization: Bearer <key>`. A key has a fixed role, viewer or editor.

**Loading fewer tools.** The full tool list is about 13,000 tokens. Add `?toolsets=` to the address to load part of it: `https://api.flowhawk.dev/mcp?toolsets=coding` gives the 22 tools for writing and shipping code. Other sets are `incidents`, `database`, `explore`, `config`, `share`, `chat` and `custom`, joined with commas.

**Self-hosted or your own cloud.** Use your API's `/mcp` address instead.

### Use

Ask in plain words while you code:

- "Did my last deploy break anything?"
- "Show this morning's errors in the step I just changed."
- "Investigate the open incident and find the code that caused it."
- "Which queries does the orders service run most, and from where?"
- "Review this pull request against production."

The main tools:

| Tool | What it does |
| --- | --- |
| `flow_health` | Requests, failures and p95 of each business flow and step |
| `check_release` | Whether a deploy moved a flow or brought new errors, in one call |
| `list_issues`, `get_issue` | Grouped errors with stack traces, releases and the code they point at |
| `get_incident`, `seen_before` | An incident with its findings, and matching runbooks and past incidents |
| `search_traces`, `get_trace`, `search_logs` | Traces and logs, filtered by flow, step, service or text |
| `query_metric`, `query_sql` | Metrics, and read-only SQL limited to your workspace |
| `list_changes` | Deploys, feature flag and config changes |
| `code_context`, `read_code` | The code behind a frame or span in your connected repositories |
| `propose_change`, `apply_change` | Config changes (alerts, flows, dashboards) as a diff you confirm |

Answers are sized to fit a conversation. A long answer ends with a cursor, and the agent calls the tool again for the next rows. Full docs: [flowhawk.dev/docs/coding-agents](https://flowhawk.dev/docs/coding-agents).

## Plugin

The plugin connects your agent to the MCP server above and adds four skills.

| Skill | What it does |
| --- | --- |
| `investigate-incident` | From an incident to the failing step, what changed, what was ruled out, and the code in this repository |
| `fix-issue` | From an error (ERR-12) to its cause in the code, a fix and a test |
| `check-release` | Whether a deploy moved a flow or brought new errors |
| `set-up-flowhawk` | Adds the SDK and the business flows to this repository (run it yourself, the agent won't start it on its own) |

### Install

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
