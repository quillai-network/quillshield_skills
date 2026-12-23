# QuillShield

Security for Solidity smart contracts, in the AI app where you write them. Ask for a review of the change you are working on, order a full audit of the repository, and work through the findings with a test for every fix. Made by [QuillAudits](https://www.quillaudits.com/), the team behind [QuillShield](https://shield.quillaudits.com/?ref=claude-plugin), the AI security auditor for Solidity.

## What you can ask for

| Skill | What happens | Cost |
| --- | --- | --- |
| `review-change` | Your assistant reads what changed in your contracts, writes down the rules they have to keep, looks for ways to break them, and shows each bug with a Foundry or Hardhat test. The checklist comes from the 318 High and Critical findings in 290 public QuillAudits reports, sorted by cause in December 2026. | Free, no account |
| `full-audit` | QuillShield's agents audit the whole repository. You see a fixed price first, and nothing starts before you say yes. | From $49 (as of November 2026) |
| `fix-findings` | Your assistant takes the findings of an audit one at a time: make the attack happen, fix it, keep the test. It works with QuillShield audits and with any auditor's report. | Free |

Try one of these:

- "Review the changes on this branch for security bugs before I merge."
- "I just wrote Staking.sol. Can anyone take out more than they put in?"
- "What would a QuillShield audit of this repository cost?"
- "Is my QuillShield audit done? Show me the Critical and High findings."
- "Go through the findings of my last audit one by one and write a test for each fix."

## Install

In Claude Code:

```
/plugin install quillshield --marketplace quillai-network/quillshield_skills
```

In GitHub Copilot CLI:

```
copilot plugin marketplace add quillai-network/quillshield_skills
copilot plugin install quillshield@quillshield-security-skills
```

In Google Antigravity:

```
agy plugin install https://github.com/quillai-network/quillshield_skills/tree/main/plugins/quillshield
```

In Cursor (now Grok Build), in the chat:

```
/add-plugin https://github.com/quillai-network/quillshield_skills
```

In Codex, or in several apps at once:

```
npx plugins add quillai-network/quillshield_skills
```

This finds the AI apps on your machine and lists our plugins. To take only this one, press `n`, then space, then enter. The [tool](https://github.com/vercel-labs/plugins) is made by Vercel, and it tells Vercel what was installed. Put `DO_NOT_TRACK=1` in front to switch that off.

The folder also follows the open [Agent Plugins](https://agent-plugins.org/) format, which VS Code reads.

`review-change` works right away. For a full audit, sign in to QuillShield once:

- **Claude Code:** type `/mcp` and pick `quillshield`.
- **Claude app and Cowork:** open the plugin's Connectors tab.
- **Antigravity:** type `/plugin`, open `quillshield` under Installed and choose Sign in. After you approve in the browser, paste the code it shows you.
- **Codex:** run `codex mcp login quillshield`.
- **Any other app:** open its list of MCP servers and connect `quillshield`.

The account is free, and new accounts get $50 in credit, good for up to half of an order.

## What it runs, reads and sends

- **On your machine:** your assistant runs `git`, your project's own test tool (`forge` or Hardhat), and Slither if you have it. Your app asks you first, the way it always does. The attack tests go into your project, and your contracts change only after you say yes.
- **`review-change` sends nothing to QuillShield.** Your assistant reads your code the way it does in any other chat.
- **`full-audit` sends the repository address, the branch or commit, the files to audit and a coupon code if you have one** to `https://shield.quillaudits.com/mcp`. QuillShield then reads the repository from GitHub or GitLab to audit it.
- **`fix-findings` reads your findings** from the same address when you ask for a QuillShield audit. With a report file it sends nothing.
- **Sign-in** happens in your browser. The plugin holds no key and no password. To take the access back, delete its key in QuillShield under Settings, API keys.
- **Payment** comes only from the prepaid credit in your QuillShield account, after you say yes to the price in the chat. You add credit in the browser. The plugin never touches a crypto wallet and never signs a transaction.
- There are no hooks, no scripts, no background programs and no tracking in this plugin.

## Good to know

- It is for contracts that are yours, or that you were asked to review.
- A full audit takes Solidity projects with a `foundry.toml` from GitHub or GitLab.com. A Hardhat project needs [a file of five lines](https://shield.quillaudits.com/hackathons/#hardhat-or-remix) for that. `review-change` works with Foundry and with Hardhat.
- No review and no audit can promise that a contract has no bugs left.

## Links

[QuillShield](https://shield.quillaudits.com/?ref=claude-plugin) · [Prices](https://shield.quillaudits.com/pricing/) · [How the connection works](https://www.quillaudits.com/quillshield/developers/connect-an-ai-app) · [Privacy](https://shield.quillaudits.com/privacy) · [Terms](https://shield.quillaudits.com/terms) · Help: hello@quillaudits.com

MIT license.
