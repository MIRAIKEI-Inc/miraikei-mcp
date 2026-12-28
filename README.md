<p align="center">
  <img src="assets/logo.png" width="128" height="128" alt="MIRAIKEI logo">
</p>

# MIRAIKEI MCP Server

[日本語](README.ja.md)

Connect AI apps and agents to **MIRAIKEI**, a business suite for companies and sole proprietors in Japan. Invoicing, accounting, expenses, HR, workflow approvals, CRM, payments and a team workspace work together in one organization.

The MIRAIKEI MCP server is a remote server hosted by MIRAIKEI Inc. This repository contains connection guides and marketplace manifests only. It does not contain the server's source code.

| | |
|---|---|
| Endpoint | `https://www.miraikei.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 (authorization code with PKCE) |
| Tools | 500+ (sole-proprietor organizations also get MIRAI Tax tools) |
| Website | https://www.miraikei.com/en/docs/mcp |

## Getting started

### 1. Turn on AI integration (an organization admin, once)

It is off by default.

1. In MIRAI Hub settings, open 「AI接続設定（MCP）」 (AI connections).
2. Go to 「組織の設定」 (Organization settings).
3. Turn on 「この組織で AI 連携を使う」 (Use AI integration in this organization) and save.

### 2. Install it in your AI app

Install the plugin in Claude Code or Codex. The skills are installed with it.

#### Claude Code

```bash
claude plugin marketplace add MIRAIKEI-Inc/miraikei-mcp
```

```bash
claude plugin install miraikei@miraikei-mcp
```

Open `/mcp` in Claude Code, select the MIRAIKEI server and start authentication.

#### Codex

```bash
codex plugin marketplace add MIRAIKEI-Inc/miraikei-mcp
```

```bash
codex plugin add miraikei@miraikei-mcp
```

Then start sign-in with the following command.

```bash
codex mcp login miraikei
```

#### Claude, Cursor, Visual Studio Code, Gemini CLI

See [Client support](#client-support).

### 3. Allow access on the MIRAIKEI page

When you start connecting, the MIRAIKEI sign-in page opens in your browser.

1. Sign in to MIRAIKEI.
2. Choose the organization the AI works with. If you belong to more than one, the AI works only with the one you choose here.
3. Choose the operations to allow and press 「許可してつなぐ」 (Allow and connect).

If you see that AI integration is off, ask your organization admin to do step 1.

### 4. Try a first prompt

| Topic | Prompt |
|---|---|
| Unpaid invoices | List the invoices that are past due and still unpaid, grouped by customer and sorted by the remaining amount. |
| Monthly totals | Show last month's trial balance and tell me the sales total and the five largest expense accounts. |
| Expense approvals | Summarize the expense reports waiting for approval by submitter, with counts and amounts. |
| Attendance | From this month's attendance summary, tell me who has the most overtime and who has open alerts. |
| Invoice drafts | Create a draft invoice for this month with the same lines as last month. Do not issue it. |

## Skills

The plugin installs these skills. The AI picks the skill that fits your request. In every skill, operations such as sending, approving or closing run only after the person confirms them on a MIRAIKEI page.

### Japanese rules

These skills list what to check and the source for each point, based on National Tax Agency documents. They work without a MIRAIKEI connection, using the documents you have. When connected, the AI can check the journal entries and documents saved in MIRAIKEI.

| Skill | Use it to |
|---|---|
| [`miraikei-consumption-tax-check`](skills/miraikei-consumption-tax-check/SKILL.md) | Check the consumption tax rate, tax category and deductible share of a transaction, and prepare for the 1% rate on food from April 2027 |
| [`miraikei-qualified-invoice-check`](skills/miraikei-qualified-invoice-check/SKILL.md) | Check whether an invoice or receipt has the items a qualified invoice needs, and draft a correction request |
| [`miraikei-electronic-records-check`](skills/miraikei-electronic-records-check/SKILL.md) | Check how electronic transaction data is kept under the Electronic Books Preservation Act and list what is missing |

They do not replace tax advice. If you are unsure, ask a tax accountant or the tax office.

### Monthly work

These skills need a MIRAIKEI connection.

| Skill | Use it to |
|---|---|
| `miraikei-month-end-close` | Check unapproved journal entries, unregistered statement lines and expenses waiting for accounting review before the month-end close |
| `miraikei-unpaid-invoices` | Check unpaid and overdue invoices and prepare payment reminders |
| `miraikei-expense-approvals` | Check expense reports waiting for approval or accounting review |
| `miraikei-attendance-close` | Check missing punches, open approvals and overtime limits before closing attendance |
| `miraikei-tax-return-documents` | Check missing entries and receipts before filing a tax return (sole-proprietor organizations) |

The skills are written in Japanese. See [`skills/`](skills/).

## What you can do

Ask in your own words. The AI chooses the tools. The tools cover these MIRAIKEI apps:

| App | What it covers | Scopes |
|---|---|---|
| MIRAI Invoice | Issuing, receiving and collecting invoices and other business documents | `invoice:*` |
| MIRAI Accounting | Journal entries, trial balances and financial statements | `accounting:*` |
| MIRAI Expense | Expense reports and reimbursement requests | `expenses:*` |
| MIRAI HR | Attendance, payroll and HR procedures | `hr:*` |
| MIRAI Flow | Requests, approvals and decisions | `flow:*` |
| MIRAI Connect | Business cards, customers and deals | `connect:*` |
| MIRAI Pay | Payment and deposit records, customers, checkout links, subscriptions and accounting sync | `pay:*` |
| MIRAI Workspace | Chat, tasks, documents, meetings and files | `workspace:*` |
| MIRAI Hub | Organization details, offices and departments, master data such as customers, bank accounts, project allocations and import status | `hub:*` |
| MIRAI Tax | Tax returns for sole proprietors | `tax:*` |
| MIRAI Tax Pro | Client management for tax accounting firms | `taxpro:*` |

- The tools an AI app sees change with the operations the person allowed when connecting and with the organization type (company or sole proprietor). MIRAI Tax tools appear only for sole-proprietor organizations. The plan and contracts, the person's permissions and what the organization allows change which of them can run. MIRAI Invoice and MIRAI Accounting are available on every plan.
- The tools every connection gets (`miraikei_context`, help, guides and so on) always appear. To use an operation that was not allowed when connecting, reconnect from the AI app and allow it. Reconnecting does not help when the organization does not allow the operation or the person lacks the permission. `miraikei_context` shows the reason for each operation.
- Tool titles and descriptions are returned in Japanese.

## Endpoints by app

Connect only the apps you use, and the list of tools the AI reads gets smaller. When you know which apps you will use, enter the URLs in the table below in your AI app. To use every app, connect `https://www.miraikei.com/mcp` as before.

| Endpoint | App and what you can do | Scopes |
|---|---|---|
| `https://www.miraikei.com/mcp/invoice` | MIRAI Invoice: Issue, receive and collect invoices and other documents, and get the originals of saved documents | `invoice:read` `invoice:export` `invoice:draft` `invoice:request_approval` `invoice:issue` `invoice:send` `invoice:mark_paid` `accounting:read` `accounting:journal_write` `hub:read` `mcp:report` |
| `https://www.miraikei.com/mcp/accounting` | MIRAI Accounting: Journal entries, trial balances and financial statements, registering statement lines, and integration with external accounting software | `accounting:read` `accounting:journal_write` `accounting:journal_approve` `accounting:statement_read` `accounting:statement_register` `accounting:statement_link` `mcp:report` |
| `https://www.miraikei.com/mcp/expenses` | MIRAI Expense: Submitting and withdrawing expense and reimbursement reports, accounting review and reimbursement records (approval is on MIRAI Flow) | `accounting:journal_write` `expenses:read` `expenses:write` `mcp:report` |
| `https://www.miraikei.com/mcp/hr` | MIRAI HR: Attendance, payroll and HR procedures | `hr:read` `hr:payroll_read` `hr:write` `hr:payroll_write` `hr:admin` `mcp:report` |
| `https://www.miraikei.com/mcp/tax` | MIRAI Tax: Tax returns for sole proprietors | `tax:read` `tax:classify` `tax:write` `mcp:report` |
| `https://www.miraikei.com/mcp/hub` | MIRAI Hub: Organization details, offices and departments, customers and other master data, bank accounts, project allocation, and company information from MIRAI Company | `invoice:read` `accounting:read` `accounting:journal_write` `expenses:read` `hub:read` `hub:write` `mcp:report` |
| `https://www.miraikei.com/mcp/flow` | MIRAI Flow: Requests, approvals and decisions | `flow:read` `flow:write` `flow:approve` `mcp:report` |
| `https://www.miraikei.com/mcp/connect` | MIRAI Connect: Business cards, customers and deals | `workspace:read` `workspace:write` `connect:read` `connect:write` `mcp:report` |
| `https://www.miraikei.com/mcp/pay` | MIRAI Pay: Payments and payment records, customers, payment links, subscriptions and posting to accounting | `pay:read` `pay:write` `mcp:report` |
| `https://www.miraikei.com/mcp/workspace` | MIRAI Workspace: Chat, tasks, documents, calendars, meetings and files | `workspace:read` `workspace:write` `mcp:report` |
| `https://www.miraikei.com/mcp/taxpro` | MIRAI Tax Pro: Client management for tax accounting offices | `workspace:read` `taxpro:read` `taxpro:billing` `taxpro:write` `connect:read` `mcp:report` |

- You connect the same way as `https://www.miraikei.com/mcp`. Only the URL you enter in the AI app changes.
- Every endpoint also has the common tools such as `miraikei_context`, help and guides. Operations of other apps are not available. To use other apps too, also connect their endpoints or `https://www.miraikei.com/mcp`.
- Connections and permissions are per endpoint. Sign in for each endpoint and allow the operations of its app. Your current connection to `https://www.miraikei.com/mcp` keeps working.
- On the MIRAI Tax endpoint you can choose only sole-proprietor organizations, and on the MIRAI Tax Pro endpoint only offices that can use MIRAI Tax Pro.
- The scopes can include scopes of other apps. For example, the MIRAI Invoice endpoint includes `accounting:journal_write` for the tool that creates journal entries from invoices.
- Set the `resource` parameter to the endpoint URL exactly as shown (no trailing `/`). The protected resource metadata is at `https://www.miraikei.com/.well-known/oauth-protected-resource/mcp/<app>`, and its `scopes_supported` matches the scopes in the table. An access token works only on the endpoint it was issued for.
- Connections to the endpoints by app have been checked with Codex CLI. Connections from other AI apps have not been checked yet.
- The plugins in this repository (`.mcp.json` and others) connect to `https://www.miraikei.com/mcp`, because the skills span several apps.

## How access works

- The AI can only use operations that are within the connecting person's MIRAIKEI permissions and that both the organization and the person have allowed.
- Scopes are the upper limit. When signing in, the person chooses the organization and the operations to allow.
- Some operations, such as issuing or sending invoices and approving journal entries, are prepared by the AI first. Normally, the person reviews the operation on a MIRAIKEI page and confirms it, and then the AI runs it. A reply in the AI conversation does not count as this confirmation. Other allowed operations, such as creating or editing invoice drafts, are saved as soon as the AI runs them.
- For operations the organization allows to be delegated, the person can choose 「確認なし」 (No confirmation) when connecting, and the AI then runs them without confirmation.
- Only when the organization has turned it on, a person can verify their identity with a passkey or an email code and then let the AI run selected operations without confirmation for a set time (1 to 24 hours, up to the organization's maximum). This is available only to administrators (or higher) of the app the operation belongs to (MIRAI Invoice, MIRAI Accounting, MIRAI HR or MIRAI Workspace), connecting from an app that MIRAIKEI has verified, and only for operations the organization has selected. It is off by default. The person is notified when it starts and ends, and can stop it at any time.
- Some operations are confirmed by the person every time, even when delegated. Examples include approving or rejecting requests in MIRAI Flow, changing HR access or accounts, closing a fiscal year and permanently deleting files from the trash.
- Feedback and problem reports to the MIRAIKEI team are sent only from connections where the person allowed 「MIRAIKEI への不具合の報告」 (Report problems to MIRAIKEI, scope `mcp:report`) when connecting. The organization must allow it too; it is off at first.
- You can review and disconnect connections at any time on the 「AI接続設定（MCP）」 (AI connections) page in MIRAIKEI.

## Client support

| Client | Status |
|---|---|
| Claude | Add it from the Claude Connectors Directory, or as a custom connector with the endpoint URL. |
| Claude Code, Codex | Install the plugin in [Getting started](#getting-started) to get the skills too. |
| Cursor, Visual Studio Code, Gemini CLI | Configuration examples are below. |
| ChatGPT, Gemini app, Microsoft 365 Copilot, Meta Muse, Perplexity | Planned. Not available yet. |
| Cline | Add the Streamable HTTP endpoint and sign in with OAuth. See the [Cline setup steps](llms-install.md#steps-for-cline). |
| Other MCP clients | Not available as is. See [Other clients](#other-clients). |

The configuration examples may not match every client version. Screen and field names can differ. When you add the URL and start connecting, the MIRAIKEI sign-in page opens.

On the MIRAIKEI page that opens, sign in and choose the organization. Then choose the operations to allow and press 「許可してつなぐ」 (Allow and connect).

### Claude

Add it from the directory:

1. In **Customize > Connectors**, press **+** and choose MIRAIKEI from the directory.
2. Press **Connect** and sign in to MIRAIKEI.
3. In a conversation, turn on MIRAIKEI under **+ > Connectors**.

Or add it with the URL:

1. In **Customize > Connectors**, press **+ Add** and choose **Add custom connector**.
2. Enter a name (for example, `MIRAIKEI`) and the URL `https://www.miraikei.com/mcp`, then press **Continue**.
3. Under **OAuth client**, choose **Register automatically** and press **Add**.
4. Press **Connect** and sign in to MIRAIKEI.
5. In a conversation, turn on MIRAIKEI under **+ > Connectors**.

On Team and Enterprise plans, an owner first adds the connector from **Organization settings > Connectors**.

### Claude Code

To get the skills too, install the plugin in [Getting started](#getting-started). To add only the MCP server, run:

```bash
claude mcp add --transport http --callback-port 48484 miraikei https://www.miraikei.com/mcp
```

Then open `/mcp` in Claude Code and start authentication for `miraikei`.

### Codex

Install the plugin in [Getting started](#getting-started). To add only the MCP server, run:

```bash
codex mcp add miraikei --url https://www.miraikei.com/mcp
```

```bash
codex mcp login miraikei
```

### Cursor

Add the following to `mcp.json`, then connect `miraikei` from the MCP list.

```json
{
  "mcpServers": {
    "miraikei": {
      "url": "https://www.miraikei.com/mcp"
    }
  }
}
```

### Visual Studio Code

Run **MCP: Add Server** from the Command Palette, choose **HTTP**, enter `https://www.miraikei.com/mcp` and use `miraikei` as the server ID. When asked to sign in, continue.

### Gemini CLI

Install this repository as an extension:

```bash
gemini extensions install https://github.com/MIRAIKEI-Inc/miraikei-mcp
```

Or add the following to `settings.json`:

```json
{
  "mcpServers": {
    "miraikei": {
      "httpUrl": "https://www.miraikei.com/mcp",
      "oauth": {
        "enabled": true,
        "redirectUri": "http://localhost:7777/oauth/callback"
      }
    }
  }
}
```

Then run `/mcp auth miraikei` in Gemini CLI.

### Other clients

MIRAIKEI accepts sign-in only from apps whose redirect URIs it has registered in advance. The client registration endpoint returns a `client_id` only when the redirect URIs match one of those apps. Apps other than Claude, Claude Code, Codex, Cursor, Visual Studio Code and Gemini CLI cannot connect as is. To connect from another app, contact us with the app name and its redirect URIs.

The values below are for reference.

| Item | Value |
|---|---|
| Endpoint | `https://www.miraikei.com/mcp` |
| Protected resource metadata | `https://www.miraikei.com/.well-known/oauth-protected-resource/mcp` |
| Authorization server metadata | `https://www.miraikei.com/.well-known/oauth-authorization-server` |
| Authorization endpoint | `https://www.miraikei.com/api/oidc/authorize` |
| Token endpoint | `https://www.miraikei.com/api/oidc/token` |
| Client registration | `https://www.miraikei.com/api/oidc/register` |
| Token revocation | `https://www.miraikei.com/api/oidc/revoke` |
| Grant types | `authorization_code`, `refresh_token` |
| PKCE | `S256` (required) |
| Token endpoint auth method | `none` (public client) |
| `resource` parameter | `https://www.miraikei.com/mcp` |

## Authentication details

- AI apps connect with the OAuth 2.1 authorization code flow. PKCE (`S256`) is required, and the `resource` parameter must be the endpoint URL.
- If the token is missing or expired, the server returns `401` with a `WWW-Authenticate` header. Its `resource_metadata` points to the protected resource metadata, where AI apps find the authorization server, and its `scope` lists the scopes to request when connecting. When the connection has to be made again, the response body also includes `reason` and `message` / `message_en` (how to reconnect).
- Access tokens last at most 5 minutes and are renewed with a refresh token. A connection lasts at most 7 days, or less if the organization's sign-in rules are shorter. After that, sign in again from the AI app.
- Scopes use the form `<app>:<permission>`, for example `invoice:read`. The full list is `scopes_supported` in the protected resource metadata.

## Pricing

- MIRAIKEI has a free plan. The Standard plan for companies is ¥3,980 per month, billed annually (excluding tax). Plans for sole proprietors are also on the pricing page.
- What you can use through MCP follows your organization's MIRAIKEI plan and contracts.
- Plans and pricing (Japanese): https://miraikei.jp/#pricing

## Support

- Email: info@miraikei.com
- If you allowed 「MIRAIKEI への不具合の報告」 (Report problems to MIRAIKEI) when connecting, you can also ask the AI to report a problem to the MIRAIKEI team.

## Privacy and terms

- [Privacy Policy](https://www.miraikei.com/privacy) (Japanese)
- [Terms of Service](https://www.miraikei.com/terms) (Japanese)

## Files in this repository

| File | Used by |
|---|---|
| `.claude-plugin/`, `.mcp.json` | Claude Code plugin |
| `.agents/plugins/marketplace.json`, `plugin.json`, `mcp.json` | Codex and other Agent Plugins clients |
| `.cursor-plugin/` | Cursor Marketplace |
| `skills/` | Skills |
| `gemini-extension.json` | Gemini CLI extensions |
| `server.json` | Official MCP Registry |
| `llms-install.md` | Cline and other AI agents that install MCP servers |
| `assets/` | Logos |

## About

MIRAIKEI is provided by MIRAIKEI Inc. (株式会社MIRAIKEI). https://miraikei.jp/

## License

The documentation and configuration files in this repository are available under the [MIT License](LICENSE). The license does not grant rights to the MIRAIKEI name or logo.
