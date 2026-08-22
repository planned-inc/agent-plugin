# Planned agent plugin

Bring [Planned](https://planned.com/) into your agent. Two skills and one MCP server, so you can work with your events without leaving the tool you are already in.

## What it does

The plugin connects your agent to Planned's client-facing MCP server and adds two skills:

| Skill | What it does |
| --- | --- |
| `planned-where-to-meet` | Recommends or compares meeting cities for a distributed team, and can hand the city you pick into event creation. |
| `planned-payment-facilitation` | Prepares and confirms a payment facilitation request from a contract, resolving the event first. |

Everything the plugin can do runs through the Planned MCP server, acting as the Planned user who authorized the connection. The package itself is manifests, Markdown, and an icon — it ships no executable code.

## Install

In Claude Code:

```
/plugin marketplace add planned-inc/agent-plugin
/plugin install planned@planned
```

Codex reads the [Agent Plugins](https://agent-plugins.org/) manifests at the repository root — `plugin.json` and `mcp.json`. Browse and install from a configured marketplace with `/plugins` inside Codex; see [Codex's plugin documentation](https://learn.chatgpt.com/docs/plugins) for adding this repository as a marketplace.

The first run opens a browser to sign in with Planned. Nothing works until that completes.

## Requirements

The plugin installs none of these.

- A Planned account that is an active client user, belonging to a single company. Which events you can reach follows your role.
- A browser, to complete the OAuth sign-in — including your company's SSO where it applies.
- An agent client that supports plugins and HTTP MCP servers.

No runtime, package manager, or CLI binary is needed. There is no build step and no dependencies.

## What it accesses

- **One network host**: `https://mcp.planned.com/mcp`, over HTTPS, whenever a Planned tool is called. Signing in additionally opens Planned's own web sign-in.
- **Nothing on your filesystem.** The plugin has no hooks, no scripts, and no executable files, so nothing runs on your machine as a result of installing or enabling it.
- **No credentials of its own.** Authentication is OAuth 2.1 with PKCE, negotiated between your client and Planned, requesting the `mcp.read` and `mcp.write` scopes. Planned shows you the scopes before you allow the connection. Tokens are held by your agent client, not by the plugin.
- **No telemetry.** The plugin collects nothing and reports nothing; it ships no code that could. Tool calls you make do reach Planned's servers, which handle them like any other authenticated Planned request.

Full details, including every tool the skills call, are in the [documentation](https://mcp-docs.planned.com/).

## Contact

- Support — <support@planned.com>
- Security — <security@planned.com>

## License

No license is declared for this plugin.
