---
name: quillshield-audit
description: Run a QuillShield full audit of a Solidity repository through the QuillShield connector, from the price to the findings. Use when the user asks for a QuillShield audit, wants to know what it would cost to audit their contracts with QuillShield, or asks about a QuillShield audit that is running or finished. An audit costs money, so the fixed price comes first and nothing starts before a clear yes. For a free look at a change in the user's own project, use solidity-security-review.
---

# QuillShield full audit

QuillShield is an AI security auditor for Solidity, made by QuillAudits. Its agents audit the whole project on QuillShield's servers and report findings with the file, the lines and the impact, and with a proof of concept test where they can build one. The tools named here come from the QuillShield server that this plugin connects to.

## 1. Check the connection

If you have no QuillShield tools such as `get_wallet`, the user isn't signed in yet. Tell them how, and wait until they are back:

- In Claude Code, type `/mcp`, pick `quillshield` and sign in through the browser.
- In the Claude app and in Cowork, open the plugin's Connectors tab and connect QuillShield.
- In VS Code, Cursor or another app, open its list of MCP servers and start or connect `quillshield`. The browser opens for the sign-in.
- If `quillshield` isn't in that list, this skill was installed without the plugin, and the server has to be added once. In Claude Code the user runs `claude mcp add --transport http quillshield https://shield.quillaudits.com/mcp` in a terminal, comes back to this chat with `claude --continue` and types `/mcp`. The steps for every other app: https://www.quillaudits.com/quillshield/developers/connect-an-ai-app

A new account is free and can be made in the same step. Never ask for a password, an API key or a token in the chat.

The checks in section 2 don't need the connection. Do them before you send the user to the sign-in, so that nobody signs in for a project that can't be audited.

## 2. Check the project

The audit clones the repository from GitHub or GitLab.com, so it sees what is pushed there and nothing else. When the project is open in front of you, check:

- **Language.** It has `.sol` files. For contracts in Vyper, Rust, Move or Cairo, say that these tools audit Solidity only, and stop.
- **Hardhat without Foundry.** If the server answers `foundry_required` when you ask for the price, it wants a `foundry.toml` in the repository first. Nothing was charged. A file of five lines is enough, and Hardhat keeps working next to it: https://shield.quillaudits.com/hackathons/#hardhat-or-remix. Offer to add it. It has to be pushed as well.
- **What is pushed.** Look at `git status` and at commits that the remote doesn't have yet. Tell the user which branch and commit the audit will see. Push only when they ask you to.
- **Address.** Take it from `git remote get-url origin` and use the https form.
- **Private repository.** The user first connects GitHub or GitLab in QuillShield, under Settings, Integrations, with the account that approved this connection.

Code that isn't on GitHub or GitLab.com can be uploaded as a .zip in the dashboard: https://shield.quillaudits.com/projects/new

## 3. Get the price

1. Call `get_wallet` and tell the user the balance in US dollars. This wallet is prepaid QuillShield credit, not a crypto wallet. New accounts start with $50 in credit, good for up to half of an order.
2. Choose the scope. Without a list, the audit covers every `.sol` file outside libraries, tests, mocks and scripts, which suits most projects. When the user wants something else, for example only the vault contracts, send those file paths as `scope`.
3. Call `submit_audit` with `git_url` and `git_ref` (a branch, a tag or a commit). That makes a quote and spends nothing. If the tool has a `pay` field, leave it out: paying comes after the yes.
4. Show the quote with the numbers from the answer. Fields that end in `_cents` are cents. `base_price_cents` is the price, and `final_price_cents` is what is left after coupons and the user's credit. Give both. When nothing is left, say what covers the price, because credit that gets used up is still the user's money. For example:

   > Full audit of OWNER/REPO at commit SHORT_SHA: $PRICE for N lines of Solidity in N files. $CREDIT comes from your credit, so $REST is left to pay. The quote is valid until DATE.

   Offer the list of files when there are more than a few. Never work out or guess a price yourself.
5. If the user has a coupon, call `apply_coupon` and show the new price.

Before you ask for a second quote of the same code, look at `list_quotes`. The first one may still be open.

## 4. Wait for a yes to this price

"Audit my repo" at the start of the chat is not a yes to a price the user hadn't seen. Show the price, ask, and wait.

After the yes, call `pay_quote` with `confirm: true`. It takes the amount from the QuillShield credit and starts the audit. If the tool has an `amount_usd` field, put in the whole price they said yes to, the part from their credit included, for example `"49.00"`. If the answer is `wallet_topup_required`, show what is missing (`shortfall_usd`) and this link, where the user adds credit in the browser: https://shield.quillaudits.com/topup. When they are back, call `get_wallet`, and once the balance covers the quote, `pay_quote` again. Never take card details in the chat, and never start another kind of payment.

## 5. While it runs

An audit can take hours. Call `watch_audit` once or twice to see that it started. Then give the user its page, `https://shield.quillaudits.com/audits/<job_id>`, and tell them that they can close this chat and ask you later. Don't keep polling. When they ask, `list_audits` finds the audit again and `get_audit` gives its status.

`cancel_audit` stops a running audit and can't be undone. Call it only when the user asks you to stop that audit, and pass on what the answer says about the refund.

## 6. Show the findings

Once the audit is completed:

- `list_findings` gives them most severe first. A long list comes in pages, so call it again with the `offset` that the answer gives. `severity` narrows the list, for example to `["critical", "high"]`.
- Say how many there are of each severity. Then go through them from the top: what goes wrong, the file and line, and what it costs whom.
- `poc_status` says whether a proof of concept test passed. The test files are on the audit's page, as "PoC bundle".
- `get_report` gives the full report as Markdown, JSON or PDF, in pages too.
- When the code is open in front of you, read each finding against it. If you think one is wrong, say so and show why.

To fix them one by one, each with a test, use the `fix-audit-findings` skill.

## 7. After the fixes

- A new audit of the changed code gets its own quote and its own yes. Pass the `project_id` from `list_projects`, so that it becomes a new version of the same project.
- A full audit of a GitHub or GitLab.com repository includes five pull request checks against the security graph from that audit. After those, a check costs $5 for up to 50 added lines of Solidity, plus $0.10 for each added line after that. Setup: https://shield.quillaudits.com/guides/check-every-pull-request-on-github/

## How to talk about it

- QuillShield runs a full audit and then checks every pull request against it. A manual audit by QuillAudits is a separate service. Don't present one as a step before the other, a check on it, or a replacement for it.
- If the user asks how good the findings are, the figure to give is this one, from November 2026: "During the private beta, 90% of the QuillShield findings that QuillAudits auditors reviewed on client Solidity code were valid."
- A proof of concept test passed or failed. Don't call it verified or validated, and don't call a contract safe because an audit is done.
