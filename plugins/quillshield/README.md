# QuillShield

Security for Solidity smart contracts, in the AI app where you write them. Ask for a review of the change you are working on, order a full audit of the repository, and work through the findings with a test for every fix. Made by [QuillAudits](https://www.quillaudits.com/), the team behind [QuillShield](https://shield.quillaudits.com/?ref=claude-plugin), the AI security auditor for Solidity.

## What you can ask for

| Skill | What happens | Cost |
| --- | --- | --- |
| `solidity-security-review` | Your assistant reads what changed in your contracts and writes down the rules they have to keep. It compares the code with 272 real, fixed bugs from public audit reports, lets Foundry or Hardhat 3 attack the rules with thousands of random calls, and shows each bug with a test. | Free, no account |
| `quillshield-audit` | QuillShield's agents audit the whole repository. You see a fixed price first, and nothing starts before you say yes. | From $49 (as of November 2026) |
| `fix-audit-findings` | Your assistant takes the findings of an audit one at a time: make the attack happen, fix it, keep the test. It works with QuillShield audits and with any auditor's report. | Free |

Try one of these:

- "Review the changes on this branch for security bugs before I merge."
- "I just wrote Staking.sol. Can anyone take out more than they put in?"
- "What would a QuillShield audit of this repository cost?"
- "Is my QuillShield audit done? Show me the Critical and High findings."
- "Go through the findings of my last audit one by one and write a test for each fix."

No project yet? Paste the contract into the chat. When your app can load packages from npm, the review offers to [set up Foundry for it](skills/solidity-security-review/references/foundry-from-npm.md). That takes a few seconds, and then the contract gets the same tests as in a project.

Your app picks the skill by what you ask. To pick one yourself, type `/solidity` in Claude Code or `$solidity` in Codex and take it from the list. The other two start with `quillshield` and `fix`.

## The bugs behind the free review

In December 2026 we sorted the 318 High and Critical findings in 290 of QuillAudits' public audit reports. Three results come with this plugin, as plain text files:

- **[12 causes](skills/solidity-security-review/references/checks.md)**, most common first. For each one: what to look for, a test that shows it, and what usually makes it a false alarm.
- **[272 real bugs, all fixed](skills/solidity-security-review/references/real-bugs)**, from 118 reports. They are sorted by kind of contract, so a staking contract is compared with 24 bugs found in staking contracts. Each bug is one or two sentences with a link to its report, and each list starts with a few questions to ask about your own code.
- **66 rules for a fuzzer**, in the same lists. A staking contract, for example, should keep this one: what someone has claimed plus what they can claim now never goes down. By our own sorting, 209 of the 272 bugs break one of the 66. Two test files to copy show how to turn them into a Foundry or Hardhat 3 test: one for [a pool](skills/solidity-security-review/references/fuzzing.md), and one for [a bridge on three chains](skills/solidity-security-review/references/real-bugs/bridges-and-cross-chain.md).

| Kind of contract | Real bugs |
| --- | --- |
| [NFTs, marketplaces, games, betting](skills/solidity-security-review/references/real-bugs/nfts-marketplaces-and-games.md) | 53 |
| [Token sales, launches, airdrops, vesting](skills/solidity-security-review/references/real-bugs/token-sales-and-vesting.md) | 51 |
| [Lending, stablecoins, perps, swaps](skills/solidity-security-review/references/real-bugs/lending-stablecoins-and-swaps.md) | 33 |
| [Governance, wallets, factories, escrow](skills/solidity-security-review/references/real-bugs/governance-wallets-and-escrow.md) | 31 |
| [Vaults, funds, anything with shares](skills/solidity-security-review/references/real-bugs/vaults-and-shares.md) | 29 |
| [Bridges, messages between chains](skills/solidity-security-review/references/real-bugs/bridges-and-cross-chain.md) | 26 |
| [Tokens](skills/solidity-security-review/references/real-bugs/tokens.md) | 25 |
| [Staking, farming, rewards](skills/solidity-security-review/references/real-bugs/staking-and-rewards.md) | 24 |

You can read all of it without installing anything.

A broken rule comes back as the shortest list of calls that breaks it. This one is from a sample token sale in which we had hidden mistakes:

```
invariant_ClaimsNeverShrink
  grant(ann, 120,000)
  7 months later: 70,000 are due
  cancelGrant(ann)
  now: 40,833 are due
```

The README of that sale promises that people keep what was due when their grant is cancelled. The code worked out the seven months a second time.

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

Only the free review of a change, without the plugin, in any app that reads skills:

```
npx skills add quillai-network/quillshield_skills --skill solidity-security-review -y
```

This puts the skill into `.agents/skills` of your project and links it for Claude Code. The tool is made by Vercel too, and the same `DO_NOT_TRACK=1` works.

`solidity-security-review` works right away. For a full audit, sign in to QuillShield once:

- **Claude Code:** type `/mcp` and pick `quillshield`.
- **Claude app and Cowork:** open the plugin's Connectors tab.
- **Antigravity:** type `/plugin`, open `quillshield` under Installed and choose Sign in. After you approve in the browser, paste the code it shows you.
- **Codex:** run `codex mcp login quillshield`.
- **Any other app:** open its list of MCP servers and connect `quillshield`.

The account is free, and new accounts get $50 in credit, good for up to half of an order.

## What it runs, reads and sends

- **On your machine:** your assistant runs `git`, your project's own test tool (`forge` or Hardhat), and Slither if you have it. Your app asks you first, the way it always does. The attack tests go into your project. Fixes are tried in a copy of it first, and your contracts change only after you say yes. If there is no test tool, your assistant can load Foundry and the Solidity compiler from npm into a new folder. It asks you before it does that.
- **`solidity-security-review` sends nothing to QuillShield.** Your assistant reads your code the way it does in any other chat.
- **`quillshield-audit` sends the repository address, the branch or commit, the files to audit and a coupon code if you have one** to `https://shield.quillaudits.com/mcp`. QuillShield then reads the repository from GitHub or GitLab to audit it.
- **`fix-audit-findings` reads your findings** from the same address when you ask for a QuillShield audit. With a report file it sends nothing.
- **Sign-in** happens in your browser. The plugin holds no key and no password. To take the access back, delete its key in QuillShield under Settings, API keys.
- **Payment** comes only from the prepaid credit in your QuillShield account, after you say yes to the price in the chat. You add credit in the browser. The plugin never touches a crypto wallet and never signs a transaction.
- There are no hooks, no scripts, no background programs and no tracking in this plugin.

## Good to know

- It is for contracts that are yours, or that you were asked to review.
- A full audit takes Solidity projects from GitHub or GitLab.com. If a Hardhat project has no `foundry.toml`, QuillShield may ask for one before it shows a price: [a file of five lines](https://shield.quillaudits.com/hackathons/#hardhat-or-remix). `solidity-security-review` works with Foundry and with Hardhat.
- No review and no audit can promise that a contract has no bugs left.

## Links

[QuillShield](https://shield.quillaudits.com/?ref=claude-plugin) · [Prices](https://shield.quillaudits.com/pricing/) · [How the connection works](https://www.quillaudits.com/quillshield/developers/connect-an-ai-app) · [Privacy](https://shield.quillaudits.com/privacy) · [Terms](https://shield.quillaudits.com/terms) · Help: hello@quillaudits.com

MIT license.
