# QuillShield MCP server

Full AI audits of Solidity smart contracts, from the AI app where you write them. Ask what an audit of your repository would cost, say yes to the price, and go through the findings in the same chat. Each finding comes with the exact lines, the impact, a recommended fix and a proof of concept exploit.

The server is hosted at `https://shield.quillaudits.com/mcp`. There is nothing to install and no API key to copy. You sign in to [QuillShield](https://shield.quillaudits.com/?ref=github-mcp) in your browser and approve the app. The account is free, and new accounts get $50 in credit, good for up to half of an order.

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_QuillShield-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=quillshield&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fshield.quillaudits.com%2Fmcp%22%7D)
[![Add to Claude](https://img.shields.io/badge/Claude-Add_QuillShield-D97757?style=flat-square&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=QuillShield&connectorUrl=https%3A%2F%2Fshield.quillaudits.com%2Fmcp)

## Set up

| App | What to do |
| --- | --- |
| **VS Code** | [Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=quillshield&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fshield.quillaudits.com%2Fmcp%22%7D), click **Install**, then **Allow**. Your browser opens for the sign-in. |
| **GitHub Copilot CLI** | `copilot mcp add --transport http quillshield https://shield.quillaudits.com/mcp`<br>The next time you start `copilot`, your browser opens for the sign-in. |
| **Claude** | [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=QuillShield&connectorUrl=https%3A%2F%2Fshield.quillaudits.com%2Fmcp), then click **Add**. |
| **Claude Code** | `claude mcp add --transport http quillshield https://shield.quillaudits.com/mcp`<br>Then type `/mcp` and pick **quillshield** to sign in. |
| **Codex** | `codex mcp add quillshield --url https://shield.quillaudits.com/mcp`<br>The sign-in starts right away. |
| **Antigravity** | `agy mcp add quillshield https://shield.quillaudits.com/mcp`<br>Then type `/mcp`, pick **quillshield** and choose **Authenticate**. After you approve in the browser, paste the code it shows you. |
| **Gemini CLI** | `gemini mcp add --transport http --scope user quillshield https://shield.quillaudits.com/mcp`<br>Then type `/mcp auth quillshield` to sign in. |
| **Cursor (now Grok Build)** | [Install in Cursor](https://cursor.com/en/install-mcp?name=quillshield&config=eyJ1cmwiOiJodHRwczovL3NoaWVsZC5xdWlsbGF1ZGl0cy5jb20vbWNwIn0%3D), or add the server to `~/.cursor/mcp.json` with the lines below. |

Any other app that takes a remote MCP server with streamable HTTP and OAuth works with the same address.

<details>
<summary>The same server as JSON</summary>

VS Code, in `.vscode/mcp.json`:

```json
{
  "servers": {
    "quillshield": {
      "type": "http",
      "url": "https://shield.quillaudits.com/mcp"
    }
  }
}
```

Cursor, in `~/.cursor/mcp.json` or in `.cursor/mcp.json` of your project. Antigravity reads the same lines from `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "quillshield": {
      "url": "https://shield.quillaudits.com/mcp"
    }
  }
}
```

</details>

## Ask in plain words

- "What would a QuillShield audit of `https://github.com/your-org/your-repo` cost? Don't pay yet."
- "Yes, start that audit and tell me when it is done."
- "Show me the Critical and High findings of my last audit, with the fix for each."
- "Is there a report I can send to my team?"

## What happens in an audit

1. **Price.** Your assistant sends the repository address and the branch or commit. You get a fixed price that stays valid for 7 days. A full audit starts at $49, and 1,000 lines of Solidity cost $379 (as of November 2026).
2. **Your yes.** Nothing starts and nothing is paid before you agree in the chat. The audit is paid from the prepaid credit in your QuillShield account. The server can't charge a card or add money: you top up in your browser.
3. **Audit.** QuillShield builds a security graph of the code and lists the invariants it must keep. A separate reviewer agent tries to disprove every finding before you see it.
4. **Findings.** Your assistant reads them to you by severity, and you can fix them right there. The report downloads as Markdown or PDF.

Here is [a full audit you can read without an account](https://shield.quillaudits.com/example-audit/?ref=github-mcp): five findings in a small vault, with the fixes.

## Tools

| For | Tools |
| --- | --- |
| Getting a price | `submit_audit`, `create_quote`, `get_quote`, `list_quotes`, `apply_coupon`, `remove_coupon` |
| Running an audit | `pay_quote`, `start_audit`, `watch_audit`, `cancel_audit` |
| Reading the results | `list_findings`, `get_report`, `get_audit`, `list_audits` |
| Your account | `list_projects`, `list_versions`, `get_wallet`, `list_orders`, `get_order` |

Tools that only read are marked as read-only. Tools that spend credit or stop an audit are marked as destructive, so your app can ask you before each call, and `pay_quote` also needs `confirm: true`.

## Your code and your access

- The server receives only the calls your app makes, such as a repository address. It doesn't see the rest of your conversation.
- Code imported from GitHub or GitLab is not stored after the audit. Findings are disclosed to you alone. No model, QuillShield's or a third party's, is trained on your code or your findings.
- Approving an app creates an API key named after it, for example "Visual Studio Code (MCP connector)". Revoke it any time in QuillShield under **Settings**, **API keys**.

## Good to know

- It audits Solidity projects with a `foundry.toml` from GitHub or GitLab.com. A Hardhat project needs [a file of five lines](https://shield.quillaudits.com/hackathons/#hardhat-or-remix) for that, and Hardhat keeps working next to it.
- For a private repository, first connect GitHub or GitLab in QuillShield under **Settings**, **Integrations**.
- To audit a folder or a `.zip` on your computer, [run the server locally](https://www.quillaudits.com/quillshield/developers/mcp-for-cursor-and-claude) with `npx -y @quillaudits/mcp`.
- No audit can promise that a contract has no bugs left.

## About

QuillShield is made by [QuillAudits](https://www.quillaudits.com/), an audit firm that has audited 1,500+ protocols since 2018. This folder holds the server's listing files: the server itself runs at QuillAudits, and its code isn't in this repository. The rest of the repository holds [free security skills for AI agents](https://github.com/quillai-network/quillshield_skills#readme).

[Docs](https://www.quillaudits.com/quillshield/developers/connect-an-ai-app) · [Prices](https://shield.quillaudits.com/pricing/) · [Privacy](https://shield.quillaudits.com/privacy) · [Terms](https://shield.quillaudits.com/terms) · Help: hello@quillaudits.com
