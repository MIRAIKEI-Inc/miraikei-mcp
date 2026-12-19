# Installing the MIRAIKEI MCP server

These notes are for AI agents, such as Cline, that set up MCP servers for a user.

> Status: Cline support is planned. Until MIRAIKEI registers Cline's OAuth redirect URI, signing in from Cline fails with `invalid_redirect_uri`. If that happens, stop and tell the user that MIRAIKEI does not support Cline yet. Do not try other workarounds.

## What this server is

- A remote MCP server hosted by MIRAIKEI Inc. There is nothing to install, build or run locally.
- Endpoint: `https://www.miraikei.com/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.1 with PKCE. The user signs in on a MIRAIKEI page in the browser.
- No API key, token or environment variable is needed. Never ask the user for a password, API key or token, and never put one in the configuration.

## Before you start

The user needs a MIRAIKEI account. An admin of the user's MIRAIKEI organization must first turn on 「この組織で AI 連携を使う」 (Use AI integration in this organization) under MIRAI Hub settings > 「AI接続設定（MCP）」 (AI connections) > 「組織の設定」 (Organization settings). It is off by default. If the user is not sure, ask them to check with their admin.

## Steps for Cline

1. Open Cline's MCP settings file (`cline_mcp_settings.json`).
2. Add this entry under `mcpServers`. Keep any servers that are already there.

```json
{
  "mcpServers": {
    "miraikei": {
      "type": "streamableHttp",
      "url": "https://www.miraikei.com/mcp",
      "disabled": false
    }
  }
}
```

3. Save the file. When Cline starts OAuth for `miraikei`, a MIRAIKEI page opens in the browser.
4. Ask the user to sign in on that page and choose the organization. Then they choose the operations to allow and press 「許可してつなぐ」 (Allow and connect).
5. When the connection is ready, the MIRAIKEI tools appear in the server's tool list.

## After setup

- The tools an AI app sees change with the operations the user allowed when connecting and with the organization type (company or sole proprietor). MIRAI Tax tools appear only for sole-proprietor organizations. The plan and contracts, the user's permissions and what the organization allows change which of them can run. Tool titles and descriptions are in Japanese.
- The tools every connection gets (`miraikei_context`, help, guides and so on) always appear. If a tool you need is missing, check that operation's `reason` in `effectiveCapabilities` from `miraikei_context`. Only when it is `consent_required` or `insufficient_scope`, ask the user to reconnect MIRAIKEI and allow that operation. For other reasons, such as the organization not allowing it or missing permissions, tell the user the reason instead of asking them to reconnect.
- Some operations, such as issuing or sending invoices, normally need the user to review and confirm them on a MIRAIKEI page before they run. Tell the user when this happens. A reply in the chat does not count as this confirmation. Other allowed operations, such as creating invoice drafts, are saved as soon as you run them.
- Confirmation is skipped only when the user has chosen 「条件内で委任」 (Delegate within limits) for an operation the organization allows, or has started time-limited delegation after verifying their identity. Some operations, such as approving or rejecting requests in MIRAI Flow and changing HR access or accounts, are confirmed every time, even when delegated.
- If the user wants to disconnect, they can do it on the 「AI接続設定（MCP）」 (AI connections) page in MIRAIKEI.

## Help

- Guide: https://github.com/MIRAIKEI-Inc/miraikei-mcp
- Support: info@miraikei.com
