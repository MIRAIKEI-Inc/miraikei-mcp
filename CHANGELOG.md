# Changelog

## 1.2.0 (2026-12-29)

- Add three skills (Japanese) for Japanese rules: consumption tax rates, tax categories and deductions (including the 1% rate on food from April 2027), qualified invoices, and electronic record keeping. They also work without a MIRAIKEI connection and list the National Tax Agency source for each point.
- README: MIRAIKEI is now in the Claude Connectors Directory. The steps start with adding it from the directory.
- README and llms-install.md: use the current name of the setting that skips confirmation, 「確認なし」 (No confirmation).

## 1.1.4 (2026-12-21)

- Listings: the descriptions in the Claude, Cursor and Gemini manifests and in `server.json` are now in Japanese and start with free accounting software for businesses in Japan. `server.json` keeps a short English line.
- Cursor: add search keywords (会計・請求書・経費精算・給与・勤怠) and use the 512×512 logo on a white background (`assets/logo-white-512-v1.png`).
- `server.json`: the icon is now the 512×512 PNG at `https://assets.miraikei.com/logo-white-512-v1.png`.

## 1.1.3 (2026-12-20)

- README: add the endpoints by app (`https://www.miraikei.com/mcp/<app>`, 11 apps) with what each covers and its scopes. Connecting only the apps you use makes the list of tools the AI reads smaller. Connections, permissions and access tokens are per endpoint, and the current `https://www.miraikei.com/mcp` connection keeps working. The plugins and skills still connect to `https://www.miraikei.com/mcp`.

## 1.1.2 (2026-12-19)

- README and llms-install.md: the tools an AI app sees now also depend on the operations allowed on the connection. The tools every connection gets always appear. Operations not allowed when connecting need reconnecting and allowing them; reconnecting does not help when the organization or the person's permissions do not allow them.
- README: feedback and problem reports to the MIRAIKEI team no longer come with every connection. They need 「MIRAIKEI への不具合の報告」 (scope `mcp:report`) allowed when connecting.
- README: `401` responses also carry `scope` in `WWW-Authenticate`, and `reason` and `message` / `message_en` in the body when the connection has to be made again.
- Skills: when a tool they use is missing, check the reason in `miraikei_context` and ask the user to reconnect only when the operation needs consent (`consent_required` or `insufficient_scope`). Attendance close stops when `hr_context` warns `hr_setup_required:`.

## 1.1.1 (2026-12-18)

- README: add the Codex sign-in command (`codex mcp login miraikei`) after installing the plugin.

## 1.1.0 (2026-12-18)

- Add five skills (Japanese): month-end close, unpaid invoices, expense approvals, attendance close and tax return documents.
- Add plugin manifests for Claude Code (`.claude-plugin/`, `.mcp.json`), Codex and other Agent Plugins clients (`plugin.json`, `mcp.json`, `.agents/plugins/marketplace.json`). The Cursor plugin now includes the skills; its MCP configuration moved to `.cursor-plugin/mcp.json`.
- README: start with a short getting-started path (turn on AI integration, install, allow access, first prompt).

## 1.0.1 (2026-12-18)

- Point the website links in the README files and manifests to the MCP documentation page (https://www.miraikei.com/en/docs/mcp, Japanese: https://www.miraikei.com/docs/mcp).

## 1.0.0 (2026-12-18)

- First release: connection guides (English and Japanese) and manifests for the Cursor Marketplace, Gemini CLI extensions and the official MCP Registry.
