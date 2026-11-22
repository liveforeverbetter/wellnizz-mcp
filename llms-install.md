# Install Wellnizz (for AI agents)

This repository is setup documentation only. Wellnizz is a **remote** MCP server. Do not clone this repository or try to build or start a local process. There is no install command, no runtime dependency, and no API key to put in the config.

## What to add

Connect a remote Streamable HTTP server named `wellnizz` at:

```
https://app.wellnizz.com/mcp
```

## Cline

Preferred path: in the Cline panel open **MCP Servers > Remote Servers**, enter name `wellnizz`, URL `https://app.wellnizz.com/mcp`, transport **Streamable HTTP**, then **Add Server**.

Or merge this into `cline_mcp_settings.json` (CLI path: `~/.cline/data/settings/cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "wellnizz": {
      "type": "streamableHttp",
      "url": "https://app.wellnizz.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `"type": "streamableHttp"` explicitly. If `type` is omitted, Cline defaults to legacy SSE and the connection will fail.

CLI alternative:

```bash
cline mcp add wellnizz https://app.wellnizz.com/mcp --transport http --yes
```

## Sign-in

Wellnizz authenticates with OAuth 2.1, PKCE (S256), and dynamic client registration. You do not need a client secret, API key, or pasted access token.

When the client first connects, it opens the Wellnizz sign-in and consent screen **in the browser**. The user signs in with an email one-time code and approves access. The client stores the tokens.

Do not paste a one-time password, authorization code, API key, or OAuth state into the chat.

After sign-in, ask: "What's connected to my Wellnizz account?" That should call `get_onboarding_status`.

## Requirements

- The MCP endpoint must be reachable over public HTTPS. Localhost URLs will not work.
- A Wellnizz account, created during sign-in if the user does not already have one.
- The service is free. No subscription or payment method is required.

## Docs

- Product: https://wellnizz.com
- Agent setup: https://docs.wellnizz.com/agents-and-mcp
- Privacy: https://wellnizz.com/privacy/
- Official MCP Registry: [`com.wellnizz/health`](https://github.com/modelcontextprotocol/registry) v0.6.0
- Human-readable snippets for other clients: [README.md](./README.md)
