# SharePDF MCP server

Share PDF, Word and PowerPoint files from your AI assistant as tracked links, create new PDFs and see who read them.

[SharePDF](https://sharepdf.app) turns documents into share links with email gates, passwords, expiry dates and page-by-page analytics. The SharePDF MCP server lets Claude, ChatGPT, Gemini CLI, Antigravity, GitHub Copilot in VS Code, Cursor and other MCP clients do this for you in plain words, and can write new documents such as invoices straight into a tracked link.

This is a hosted remote server. There is nothing to run, and this repository holds no server code. It is the public home of the listing, with setup steps for each assistant, and it doubles as the Gemini CLI extension and the Antigravity plugin.

- **Server URL:** `https://sharepdf.app/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 (dynamic client registration and PKCE), or a SharePDF API key sent as a bearer token
- **Plans:** every plan, Free included. On Free, the analytics and leads tools need an upgrade.
- **Registry name:** `app.sharepdf/sharepdf` in the [official MCP Registry](https://registry.modelcontextprotocol.io)

## What you can ask

- "Share https://example.com/proposal.pdf and ask for an email before people can read it."
- "Which of my documents were read this week, and by how many people?"
- "Who left their email on the pitch deck, and which pages did readers spend the most time on?"
- "Make the Q3 report link expire at the end of the month and turn off downloads."
- "Make an invoice for Acme Inc. for 12 hours of design at $90 an hour, due in 14 days, and send me the link."

## Tools

| Tool | What it does |
| --- | --- |
| `share_document` | Share a PDF, Word or PowerPoint file from a URL or your computer and get the link back. |
| `create_document` | Write an invoice, quote, proposal or report in the chat and get it back as a tracked PDF link, with your saved business details filled in. |
| `start_upload` | Upload a file from your computer before it is shared. |
| `list_documents` | List your documents with views, page counts and when each was last read. |
| `get_document` | Look up one document and its current settings. |
| `update_document` | Turn on email capture, set a password or expiry date, change the link words or hide the download button. |
| `get_analytics` | See views, unique readers, countries, devices and time spent on each page. |
| `list_leads` | List the emails readers left on your gated documents. |
| `get_account` | Check your plan and its limits. |

There is no tool that deletes documents or leads. Deleting is only possible in the SharePDF dashboard.

## Setup

Assistants that support OAuth (Claude, ChatGPT, Gemini CLI, Antigravity and OpenCode) sign in to SharePDF, with no key needed. For the others, create an API key in SharePDF under **Settings → API & connections** and use it where the examples say `YOUR_API_KEY`. Keep the key out of shared repositories.

### GitHub Copilot in VS Code

`.vscode/mcp.json`. VS Code asks for the key instead of saving it in the file:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "sharepdf-key",
      "description": "SharePDF API key",
      "password": true
    }
  ],
  "servers": {
    "sharepdf": {
      "type": "http",
      "url": "https://sharepdf.app/mcp",
      "headers": {
        "Authorization": "Bearer ${input:sharepdf-key}"
      }
    }
  }
}
```

### Claude (web and desktop)

1. Open [SharePDF in the Claude directory](https://claude.ai/directory/connectors/sharepdf) and click **Connect**.
2. Sign in to SharePDF and click **Allow**.

Or, in Connectors, choose **Add custom connector** and use `https://sharepdf.app/mcp`.

### ChatGPT

1. Add a custom MCP server (Plugins → + → Add custom MCP server, or Settings → Apps → Create).
2. Server URL: `https://sharepdf.app/mcp`. Authentication: OAuth.
3. Sign in to SharePDF and click **Allow**.

Custom MCP servers depend on your ChatGPT plan and workspace settings.

### Claude Code

```sh
claude mcp add --transport http sharepdf https://sharepdf.app/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "sharepdf": {
      "url": "https://sharepdf.app/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "sharepdf": {
      "serverUrl": "https://sharepdf.app/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Gemini CLI

Install the extension:

```sh
gemini extensions install https://github.com/vempushq/sharepdf-mcp
```

Then run `/mcp auth sharepdf` in Gemini CLI, sign in to SharePDF and click **Allow**. Signing in needs a browser on the same machine.

On a machine without a browser, use an API key in `~/.gemini/settings.json` instead:

```json
{
  "mcpServers": {
    "sharepdf": {
      "httpUrl": "https://sharepdf.app/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Antigravity

Install the plugin from the Antigravity CLI:

```sh
agy plugin install https://github.com/vempushq/sharepdf-mcp
```

Or add the server to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "sharepdf": {
      "serverUrl": "https://sharepdf.app/mcp"
    }
  }
}
```

Antigravity opens SharePDF in your browser the first time it connects. Sign in and click **Allow**.

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.sharepdf]
url = "https://sharepdf.app/mcp"
bearer_token_env_var = "SHAREPDF_API_KEY"
```

Then `export SHAREPDF_API_KEY=YOUR_API_KEY` in the shell you start Codex from.

### OpenCode

```sh
opencode mcp add sharepdf --url https://sharepdf.app/mcp
opencode mcp auth sharepdf
```

Sign in to SharePDF in your browser and click **Allow**. Add `--global` to the first command to use SharePDF in every project.

## Limits

Each tool call counts as one request against your plan's monthly API allowance. Connecting and listing tools is not counted.

## Disconnecting

Assistants you connected by signing in are listed in **Settings → API & connections** under Connected AI assistants. Click **Disconnect** and access stops at once. To stop an API key, revoke it on the same page.

## Links

- [MCP server page and setup](https://sharepdf.app/features/pdf-mcp-server)
- [API documentation](https://sharepdf.app/docs/api) and [OpenAPI spec](https://sharepdf.app/openapi.json)
- [Privacy policy](https://sharepdf.app/privacy) · [Terms](https://sharepdf.app/terms)
- Support: [hey@sharepdf.app](mailto:hey@sharepdf.app)

SharePDF is made by Vempus Technologies Private Limited.
