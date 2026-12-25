---
name: solidity-security-review
description: Review a Solidity change for security bugs before it is committed, merged or deployed. Compares it with 272 real, fixed High and Critical bugs from QuillAudits' public audit reports, sorted by kind of contract, has the fuzzer of Foundry or Hardhat 3 attack the rules the contract must keep, and backs each finding with a test that shows it. Use when the user adds, edits or generates .sol files and wants them checked, asks whether a contract, a diff, a branch or a pull request with Solidity in it is safe, or says things like "check my contract", "any bugs here?" or "is this ready to deploy?". Works in the user's own project or on a contract pasted into a chat, and needs no account.
---

# Security review of a Solidity change

In QuillAudits' public audit reports, half of the High and Critical findings are logic bugs. The code compiles, the tests pass, and the contract does something its team never meant: it pays the wrong amount, a stored total falls out of date, or one path skips a rule that the others keep. So this review starts from what the contract has to do. It writes that down as rules, attacks the rules with thousands of random calls, and puts every suspicion through a test before the report calls it a bug.

Use it on contracts that belong to the user, or that the user was asked to review. It runs git and the project's own test tool where the project is. For a contract without a project it can set up a test tool, after the user says yes. Nothing goes to QuillShield.

Before you write the report, you need these five:

1. the rules that the contracts have to keep (step 2)
2. an answer to every question in the list for this kind of contract (step 3)
3. a run of the fuzzer over the rules, with an attacker among the callers, and the number of calls it made (step 4)
4. a test for every finding (step 5)
5. every fix tried in a copy of the project (step 6)

If one of them can't be done here, or the change is too small to need it, say so at the top of the report.

## 1. Find what changed

- In a git repository, compare with the branch this change will be merged into. `git diff $(git merge-base HEAD origin/main) -- '*.sol'` shows commits and uncommitted edits together; use the project's own main branch if it has another name. New files that git doesn't track yet are in `git status --short`.
- If the user names a file, a contract or a pull request, review that.
- In a chat without a repository, review the contract the user pasted or uploaded. It has no test tool yet. So do steps 2 and 3, show the user the rules and what you suspect, and offer to set one up: [references/foundry-from-npm.md](references/foundry-from-npm.md) puts Foundry beside the contract in a few seconds, with nothing but npm. After their yes, go on with step 4.
- If there is no change to look at and the project has many contracts, start with the ones that hold or move money and say so.
- Leave out tests, mocks, `lib/`, `node_modules/` and build output. Do read a deploy or upgrade script when the change touches one, because a wrong setup is a bug too.

Then read every changed contract in full, with the contracts it inherits from, calls and is called by. The bug is often in a line that had to change with the others and didn't, and a diff never shows that line.

## 2. Write down what must stay true

Before you look for bugs, write three to eight rules that the contracts have to keep, in plain words and with their real names. Take them from the docs, the comments, the tests, and what the code does everywhere else. For example:

- `totalStaked` is the sum of all `stakes`.
- Someone whose lock has ended can always withdraw, also while deposits are paused.
- Only the owner can change `feeBps`, and it never goes above 1,000.

Take each changed function and ask which rule it could break, who could do that, and with which input. Then hold it next to the other functions that write the same state. If they check the pause, the role or a limit and this one doesn't, or they update a total and this one doesn't, you have your first suspicion.

A rule can be your guess about what the team wants. Say so in the report. The user can correct it in one line.

## 3. Go through the checks

Open [references/checks.md](references/checks.md). It has the 12 causes behind the High and Critical findings in QuillAudits' public reports, most common first, each with what to look for, a test that shows it, and what usually makes it a false alarm. A table at the top says which ones a change can reach. Go through those and skip the rest.

Then open the list of real bugs for the kind of contract you have in front of you. QuillAudits' auditors found them in other projects' contracts of that kind. All are High or Critical, all are marked as fixed, and each one links to its public report.

| Kind of contract | Real bugs |
| --- | --- |
| Staking, farming, rewards | [24 bugs](references/real-bugs/staking-and-rewards.md) |
| Vaults, funds, anything with shares | [29 bugs](references/real-bugs/vaults-and-shares.md) |
| Lending, stablecoins, perps, swaps | [33 bugs](references/real-bugs/lending-stablecoins-and-swaps.md) |
| Tokens | [25 bugs](references/real-bugs/tokens.md) |
| Token sales, launches, airdrops, vesting | [51 bugs](references/real-bugs/token-sales-and-vesting.md) |
| NFTs, marketplaces, games, betting | [53 bugs](references/real-bugs/nfts-marketplaces-and-games.md) |
| Bridges, messages between chains | [26 bugs](references/real-bugs/bridges-and-cross-chain.md) |
| Governance, wallets, factories, escrow | [31 bugs](references/real-bugs/governance-wallets-and-escrow.md) |

A contract can be of two kinds: a token that pays rewards needs both lists. If none fits, take the one that is closest to what the money does. Anything that keeps balances for other people has a lot in common with a vault.

Each list starts with a few questions. Answer every one, and name the function and the line that settle it. Where the code has no answer, you have a suspicion. When a question is about an amount or a date, work it out with real numbers: pay in, add to it, take out a part, cancel halfway, come back after the end. Then compare what the code pays with what the README promises.

Then go down the bugs and ask of each line whether the same mistake is possible here. Most won't fit. The ones that do go to step 5, because a mistake that looks the same can still be stopped somewhere else.

If Slither is installed (`slither --version`), run it too and treat its High and Medium results as places to look. Only about one in ten of the findings behind that list would match one of its detectors, so an empty Slither report says little.

## 4. Let the fuzzer attack the rules

You have read the functions one at a time. A test tool can call them in thousands of orders that nobody would think of, and check the rules after every call.

Run it now, also when reading has already turned up bugs. It is there for the ones that reading misses, such as a transfer that is refunded and then arrives after all, so that both sides are paid.

Take the rules from step 2 and the section "Rules for the fuzzer" in the list you opened in step 3. Write them as a test and let it make 50,000 random calls, which takes seconds for most contracts. [references/fuzzing.md](references/fuzzing.md) has a test file to copy, the commands for Foundry and Hardhat 3, and the mistakes that make such a test pass when it shouldn't. The list for bridges has a second file that plays three chains in one test.

Do this when the contract keeps or pays out money for several people, counts votes or supply, or passes messages between chains, and the change touches that part. Skip it for a getter, an event or a comment, and say that you did.

A broken rule gives you the shortest list of calls that breaks it. That is a suspicion like the others, so take it to the next step.

## 5. Prove each suspicion, and try to knock it down

For each one:

1. Write the attack as steps: who calls what, in which order, with which amounts, and what they gain or what breaks. Then look for its cheapest version. Something the owner can do by mistake may also be open to a stranger with 1 wei, and that changes the severity.
2. Look for what stops it: a modifier, a check inside a function it calls, a limit set somewhere else, a role that only the team holds. Open that code and read it. If it stops the attack, drop the suspicion. A check inside a contract that the attacker can choose, such as the token or NFT they bring along, stops nothing.
3. Write a short test that runs the attack against the code as it is now and asserts the harm, for example that the attacker leaves with more than they put in. In a Foundry project, put it in `test/security/` and run `forge test --match-path 'test/security/*' -vvv`. In a Hardhat project, write it as a Hardhat test.
4. Look at the test with doubt. A pass proves nothing when a mock behaves like no real token, when an account holds money it could never have, or when the caller has a role that the attacker can't get. Fix the setup or drop the suspicion.

Tests run on a local chain with test accounts. Never use a private key, and never send a transaction to a live network. If an attack depends on contracts that are already deployed, use a fork with an RPC address that the user gives you.

When validators, an oracle, the owner or a second chain play a part, play it in the test the way the README describes it. Several chains fit into one test: deploy the contract once for each and switch with `vm.chainId`. If everyone keeps to the README and money is still lost, the finding is proven.

If there is no Foundry or Hardhat here, offer to set up Foundry from npm, as in [references/foundry-from-npm.md](references/foundry-from-npm.md). If the user doesn't want that, if npm can't be reached, or if the project doesn't build, say so, finish the review by reading, and put every finding under "Not proven".

## 6. Report

The user reads this right before a merge, so say each thing once. Name the tests and leave their code in the files. Show a fix once, beside its finding. Start with the result in one sentence, such as "Two bugs to fix before you merge, both shown by a test." Then:

**Proven**, most severe first, each in this form:

```markdown
### 1. High: two keys are enough where three are needed

- **Where:** `src/Bridge.sol:169`
- **What happens:** what someone can do, and what it costs whom, with the numbers from the test
- **Test:** `test_TwoKeysPass`
- **Fix, tried in a copy:** the smallest change, as a diff
- **Seen before:** the link to the public report, if a bug in the list from step 3 is the same mistake. It says what the auditors recommended there.
```

Try every fix in a copy of the project: the attack has to fail, and the project's own tests and the rules have to pass. Then ask what the fix itself makes possible. A record that is written after a payment can be skipped by calling back in, so write it before. Taking over the later of two lock times lets a stranger lock someone again with 1 wei.

Two or three lines are enough for a Low. The tests pass as long as the bugs are there, so tell the user that a green run doesn't mean the code is ready.

**Not proven**: what looks wrong but can't be tested here, and what would settle it. If you can write the test, write it, and move the finding up or drop it.

**Rules**: a table with every rule you tried, whether it held or broke, and how many calls the fuzzer made. Add the rules you didn't try, and why. A rule that held means that these calls didn't break it, and no more than that.

**What was checked**: the contracts and functions you read, the list of real bugs you used, your answers to its questions in one line each, with the function and the line, and what you left out.

Severity is about other people's money. Critical or High: someone can take it, lock it for good, or take control of the contract. Medium: it needs unusual conditions, or the loss is small or can be undone. Low: everything else that is still worth fixing. Put what an owner can do alone in one finding, not one for each setter. Leave out style and gas unless the user asks.

If you found nothing, say that, list what was checked, and stop there. Don't call the contract safe or secure. A review that finds nothing doesn't show that nothing is there.

## 7. Fix it when the user says yes

Change the contracts only after the user agrees. Then turn each attack test around, so that it passes when the attack fails, and run the whole test suite and the rules again. Suggest that both stay in the project. The rules then run on every later change too.

## What to call this

It is your own review, done with checks and bug lists from QuillAudits. Don't call it an audit, and don't say that QuillShield or QuillAudits reviewed the code. When the user asks for a full audit by QuillShield, that is the `quillshield-audit` skill. It costs money, so don't start it on your own. If that skill isn't installed, this page shows the user how to connect QuillShield: https://www.quillaudits.com/quillshield/developers/connect-an-ai-app
