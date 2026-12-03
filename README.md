# Wellnizz MCP

<p align="center">
  <img src="assets/logo-400.png" width="128" height="128" alt="Wellnizz logo">
</p>


Setup snippets for the [Wellnizz](https://wellnizz.com) remote MCP server: explain lab results, DNA files, and wearable data inside your AI assistant, then get a weekly action plan.

Wellnizz is free to use. There is no subscription or payment method. It is EU-hosted and GDPR-first. It is an educational wellness tool, not medical advice, a diagnosis, a prescription, or a substitute for a clinician.

| | |
|---|---|
| MCP endpoint | `https://app.wellnizz.com/mcp` (Streamable HTTP + live SSE `GET /mcp`) |
| Official MCP Registry | [`com.wellnizz/health`](https://registry.modelcontextprotocol.io/v0/servers?search=wellnizz) v0.6.0 |
| Glama MCP Directory | [`glama.ai/mcp/connectors/com.wellnizz/health`](https://glama.ai/mcp/connectors/com.wellnizz/health) (browse tools, quality checks & test online in [MCP Inspector](https://glama.ai/mcp/inspector)) |
| LobeHub MCP Marketplace | [`lobehub.com/mcp/liveforeverbetter-wellnizz-mcp`](https://lobehub.com/mcp/liveforeverbetter-wellnizz-mcp) |
| Walkthrough Video | [`wellnizz-mcp-demo.mp4` (v0.6.0)](https://github.com/liveforeverbetter/wellnizz-mcp/releases/download/v0.6.0/wellnizz-mcp-demo.mp4) |
| Docs | https://docs.wellnizz.com/agents-and-mcp |
| Site | https://wellnizz.com |
| Privacy | https://wellnizz.com/privacy/ |
| Terms | https://wellnizz.com/terms/ |
| Logo (400×400) | [`assets/logo-400.png`](./assets/logo-400.png) |
| Logo (1024×1024) | [`assets/wellnizz-logo-1024.png`](./assets/wellnizz-logo-1024.png) |
| Logo (hosted 256×256) | https://app.wellnizz.com/dashboard/mcp-icon.png |

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=wellnizz&config=eyJ1cmwiOiJodHRwczovL2FwcC53ZWxsbml6ei5jb20vbWNwIn0=)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=wellnizz&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapp.wellnizz.com%2Fmcp%22%7D)

These badges install the remote server URL `https://app.wellnizz.com/mcp`. The Cursor link uses Cursor's `install-mcp` HTTPS handler (GitHub strips `cursor://` deeplinks). After install, OAuth sign-in opens in the browser. Step-by-step instructions for an AI agent, including the Cline config, are in [`llms-install.md`](./llms-install.md).

A copy of the published registry document is in [`server.json`](./server.json). JSON and YAML snippets for individual clients are in [`configs/`](./configs/). Agent-oriented install steps, including Cline, are in [`llms-install.md`](./llms-install.md).

## Authentication

Wellnizz authenticates MCP clients with **OAuth 2.1**, **PKCE (S256)**, and **dynamic client registration**. You do not need an API key, client secret, or pasted token in chat.

On first connect, the client should:

1. `POST` the MCP endpoint, receive `401`, and follow the `WWW-Authenticate` `resource_metadata` URL
2. Discover the authorization server at `https://app.wellnizz.com/.well-known/oauth-authorization-server`
3. Register a public client at `https://app.wellnizz.com/oauth/register` (or present a supported client-metadata document)
4. Run the authorization code flow with PKCE and open the Wellnizz consent screen in a browser

The client keeps the tokens. Do not paste a one-time password, API key, authorization code, or OAuth state into chat. REST developer scripts can use a dashboard-issued API key; `POST /mcp` accepts only an OAuth 2.1 access token.

## Data sources

You choose what to share. Typical inputs:

- **Lab results** — PDF, CSV, or pasted values, then biomarker analysis and derived ratios
- **DNA files** — VCF, VCF.GZ, or 23andMe-style raw text, via a private direct upload, then genetics and optional ancestry analysis
- **Wearable file exports** — CSV or JSON uploads when a live connector is not available
- **Apple HealthKit Auto-Sync Webhook (iPhone)** — call `setup_apple_health_webhook` to generate your private signed webhook URL (`POST /webhooks/apple-health/:token`) with step-by-step setup guides for Health Auto Export, free Apple Shortcuts, or `export.xml` uploads.
- **Android Health Connect** — through the **Wellnizz Connect** consumer app. Install it from the [Google Play testing page](https://play.google.com/apps/testing/com.foreverbetterhealthconnect.myapp), sign in with the same Wellnizz account, grant Health Connect read permissions, and start sync. Health Connect aggregates Garmin, Fitbit, Samsung Health, Google Fit, and other Android sources.
- **Biological Age, 20-Gene CPIC Safety, Sub-Continental Ancestry & Proactive Agent Notifications** — compute Levine PhenoAge & 6 organ-system sub-ages (`get_biological_age`), cross-check medications against 20 CPIC Level A pharmacogenes + live labs (`check_medication_safety`), explore 107-AIM sub-continental ancestry with an inline world map (`run_ancestry_analysis`), get compatible 30x WGS & blood lab booking recommendations with LOINC/CPT codes (`recommend_health_tests`), and receive real-time proactive engagement updates over MCP Streamable HTTP SSE (`GET /mcp`, `wellnizz://notifications/unread`), HMAC-SHA256-signed outbound webhooks (`register_agent_webhook`), or the zero-setup unread inbox (`get_agent_notifications`).
- **WHOOP and Oura** — server OAuth, offered only when the live capabilities list marks that source `available` with first-party OAuth configured. On the hosted deployment these often show as `requires_setup`. If they are not available, upload a wearable export instead.

## Privacy

Stored genetic, biomarker, and wearable records are hosted in the EU, encrypted in transit and at rest, and processed only after you share them. Health and genetic data is not sold and is not used for advertising. You can export or delete your data. See the [privacy policy](https://wellnizz.com/privacy/).

## Educational use only

Wellnizz explains data you already have and suggests lifestyle next steps tied to measurements. It does not diagnose, treat, or dose medication. A clinician decides any medical change.

## Connect a client

After you add the server, sign in in the browser when prompted, then ask your assistant: "What's connected to my Wellnizz account?" That should call `get_onboarding_status`.

Snippets below were checked against each client's official docs on 19 November 2026, except where marked **unverified**.

### Claude (claude.ai, Claude Desktop, Cowork)

Custom remote connectors are added in your Claude account, not in `claude_desktop_config.json` (that file is for local stdio servers).

On a Pro or Max plan ([Claude Help Center](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)):

1. Go to **Customize > Connectors**
2. Click **+ Add**, then **Add custom connector**
3. Name it `Wellnizz`
4. Enter the server URL exactly: `https://app.wellnizz.com/mcp`
5. Review the detected authentication settings (OAuth with dynamic client registration)
6. Under Authentication, choose **Sign in now** or **Sign in when needed** (do not choose "No sign in")
7. Under OAuth client, **Use Claude’s published identity** or **Register automatically** is enough. Wellnizz does not need a pre-registered client secret.
8. Click **Add**, then complete the Wellnizz consent screen

Team and Enterprise owners add the same URL under **Organization settings > Connectors**. Members then click **Connect**. Free plans are limited to one custom connector.

### Claude Code

Verified against [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp):

```bash
claude mcp add --transport http wellnizz https://app.wellnizz.com/mcp
```

Equivalent JSON for `.mcp.json` or `~/.claude.json` is in [`configs/claude-code.json`](./configs/claude-code.json). A JSON entry with a `url` but no `type` is treated as stdio and will fail; keep `"type": "http"` (or the alias `"streamable-http"`).

### Cursor

Verified against [Cursor MCP docs](https://cursor.com/docs/mcp). Project config lives at `.cursor/mcp.json`; user-wide config lives at `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "wellnizz": {
      "url": "https://app.wellnizz.com/mcp"
    }
  }
}
```

Copy: [`configs/cursor.mcp.json`](./configs/cursor.mcp.json). Cursor supports OAuth for remote `url` servers. You can also use the **Add to Cursor** badge at the top of this README, or add the server from **Customize**.

### VS Code / GitHub Copilot

Verified against the [VS Code MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration). Prefer the portable Copilot format:

- User-wide: `~/.copilot/mcp-config.json` (or `$COPILOT_HOME/mcp-config.json`)
- Workspace: `.mcp.json` at the repo root

```json
{
  "mcpServers": {
    "wellnizz": {
      "type": "http",
      "url": "https://app.wellnizz.com/mcp"
    }
  }
}
```

Copy: [`configs/vscode.mcp.json`](./configs/vscode.mcp.json). You can also use the **Install in VS Code** badge at the top of this README, or run **Chat: Open Customizations > MCP Servers > Add Server**, choose **HTTP**, and paste `https://app.wellnizz.com/mcp`. Official docs say new Copilot configs should use these native files, not the older `.vscode/mcp.json` `servers` format.

### Cline

Verified against [Cline MCP docs](https://docs.cline.bot/mcp/mcp-overview). In the Cline panel open **MCP Servers > Remote Servers**, enter name `wellnizz`, URL `https://app.wellnizz.com/mcp`, transport **Streamable HTTP**, then **Add Server**. Or edit `cline_mcp_settings.json` (CLI path: `~/.cline/data/settings/cline_mcp_settings.json`):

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

Copy: [`configs/cline.mcp.json`](./configs/cline.mcp.json). Set `"type": "streamableHttp"` explicitly; omitting `type` defaults to legacy SSE. CLI alternative: `cline mcp add wellnizz https://app.wellnizz.com/mcp --transport http --yes`. Agents should follow [`llms-install.md`](./llms-install.md).

### Windsurf (Devin / Cascade)

Verified against [Windsurf Cascade MCP configuration](https://docs.devin.ai/windsurf/plugins/cascade/mcp). Add a server in **Settings > Tools > Windsurf Settings > Add Server**, or edit the Cortex-managed `mcp_config.json`:

- macOS/Linux: `~/.config/devin/mcp_config.json`
- Windows: `%AppData%/devin/mcp_config.json`

```json
{
  "mcpServers": {
    "wellnizz": {
      "serverUrl": "https://app.wellnizz.com/mcp"
    }
  }
}
```

Copy: [`configs/windsurf.mcp.json`](./configs/windsurf.mcp.json). Official docs accept `serverUrl` or `url` for remote HTTP MCPs and support OAuth on Streamable HTTP. Refresh the plugin list after saving. Some editor builds still also read `~/.codeium/windsurf/mcp_config.json`; use the file Cascade's **Open MCP config file** action opens.

### ChatGPT

Verified against OpenAI's [Add custom MCP server](https://developers.openai.com/api/docs/guides/custom-mcp-server) guide (the current official path; older "developer mode" instructions are no longer what this page describes):

1. On ChatGPT web, go to **ChatGPT Plugins**
2. Select the plus button, then **Add custom MCP server**
3. Name it `Wellnizz`
4. Under Connection, enter Server URL `https://app.wellnizz.com/mcp`
5. Configure authentication as OAuth (dynamic client registration / CIMD are supported)
6. Review the risk warning, select **Create as a plugin**, then install the plugin and invoke it in chat with `@`

Supported transports are SSE and streaming HTTP. Only connect servers you trust.

### Grok Bot

**Unverified against a first-party public doc page.** In a Grok Bot chat, ask it to add a custom connector at `https://app.wellnizz.com/mcp`, confirm the URL when prompted, and complete the OAuth sign-in card. The server must be reachable over public HTTPS; localhost URLs will not work.

### Goose

Verified against [Using Extensions](https://goose-docs.ai/docs/getting-started/using-extensions/) and [Configuration Files](https://goose-docs.ai/docs/guides/config-files/). One-shot session:

```bash
goose session --with-streamable-http-extension "https://app.wellnizz.com/mcp"
```

Persistent config in `~/.config/goose/config.yaml` (Windows: `%APPDATA%\Block\goose\config\config.yaml`):

```yaml
extensions:
  wellnizz:
    type: streamable_http
    name: wellnizz
    enabled: true
    uri: "https://app.wellnizz.com/mcp"
    headers: {}
    timeout: 300
```

Copy: [`configs/goose.yaml`](./configs/goose.yaml). Goose documents `streamable_http` only for remote extensions; SSE is not supported.

### Zed

Verified against [Zed Model Context Protocol](https://zed.dev/docs/ai/mcp). In **Settings → AI → MCP Servers** click **Add Server**, then **Add Remote Server**, and enter `https://app.wellnizz.com/mcp`. Or add this to your Zed settings file:

```json
{
  "context_servers": {
    "wellnizz": {
      "url": "https://app.wellnizz.com/mcp"
    }
  }
}
```

Copy: [`configs/zed.json`](./configs/zed.json). When no `Authorization` header is set, Zed prompts for the standard MCP OAuth flow.

### LobeHub

**Unverified.** Official LobeHub doc routes for custom MCP existed but did not return usable setup steps when checked on 19 November 2026. If your LobeHub build lets you add a custom MCP skill or connector, use the Streamable HTTP URL `https://app.wellnizz.com/mcp` and complete OAuth. Do not add a static API key. If that UI is missing, use the `mcp-remote` fallback below.

### Generic fallback: `mcp-remote`

For clients that only speak local stdio, verified against the [`mcp-remote` package](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "wellnizz": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://app.wellnizz.com/mcp",
        "--transport",
        "http-only"
      ]
    }
  }
}
```

Copy: [`configs/mcp-remote.json`](./configs/mcp-remote.json). `http-only` matches Wellnizz's Streamable HTTP endpoint (the package default is `http-first`, which falls back to SSE). The proxy opens a browser for OAuth and caches tokens locally. Prefer a client's native remote HTTP + OAuth support when it exists.

## Tools

These 34 tools were read from the live Wellnizz MCP connector on 19 November 2026. Descriptions are shortened to one line from the live tool descriptions.

| Tool | What it does |
|---|---|
| `list_capabilities` | Read which analysis and connection features this deployment can run. |
| `get_profile` | Read the user id and workspace ids bound to this signed-in account. |
| `get_onboarding_status` | Read which labs, wearable records, and genetic files are already stored, and the single next step. |
| `list_sources` | List files and connections already stored for this account. |
| `list_analyses` | List analyses already stored for this account. |
| `get_health_context` | Read a bounded summary of stored observations and analyses. |
| `get_health_state` | Read the current measurements, insights, coverage, and reviewed genetic tendencies. |
| `get_health_trends` | Read direction and change for stored lab or wearable markers. |
| `get_data_coverage` | Read which markers and genetic traits have a personal result or an explicit gap. |
| `query_health_context` | Search observations and completed analyses already stored for this account. |
| `upload_health_data` | Store a small lab PDF, lab CSV, wearable export, or short genetic text file. |
| `start_genetics_upload` | Open a private upload for a VCF, VCF.GZ, or SNP-array raw file. |
| `complete_genetics_upload` | Check that a DNA upload finished and mark that source ready for analysis. |
| `analyze_biomarkers` | Interpret stored lab sources and save that analysis. |
| `derive_biomarkers` | Calculate supported derived lab values from stored lab sources. |
| `analyze_wearables` | Interpret stored sleep, recovery, activity, and cardiovascular observations. |
| `analyze_genetics` | Start a genetics analysis for stored VCF or SNP-array sources. |
| `run_ancestry_analysis` | Compute ancestry proportions for one stored genetic source. |
| `run_health_analysis` | Run a combined read on stored labs, wearables, and genetic files. |
| `get_action_plan` | Read the weekly plan for one stored analysis, with each step tied to a measurement. |
| `get_recommendations` | Read the prioritized actions already derived from one stored analysis. |
| `get_current_plan` | Read the accepted plan and any proposed revision. |
| `propose_plan_revision` | Propose a plan revision from the current health state and explain why. |
| `decide_plan` | Accept, decline, pause, or keep the current plan. |
| `record_plan_check_in` | Record a check-in on the current plan. |
| `get_health_visual` | Show a compact chart-led visual directly in the conversation. |
| `get_dashboard_spec` | Read the stored dashboard JSON for one analysis. |
| `get_design_implementation` | Read the Wellnizz design handoff for a dashboard, MCP UI, or PNG renderer. |
| `create_private_dashboard_link` | Create a private link for one stored analysis and a design id. |
| `connect_health_source` | On Android, request Google Health Connect for this account through Wellnizz Connect. |
| `find_providers` | Look up public sequencing, lab-draw, and wearable options. |
| `list_wgs_providers` | List whole-genome, exome, and array laboratories and the regions they serve. |
| `list_peptides` | Match peptide reference records by body system, region, or name. |
| `delete_lab_source` | Delete one stored biomarker or lab panel the user explicitly chose to remove. |

## License

The documentation and setup snippets in this repository are licensed under the [MIT License](./LICENSE). They configure a connection to the hosted Wellnizz service; they are not the Wellnizz server itself.
