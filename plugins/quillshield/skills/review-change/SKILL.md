---
name: review-change
description: Review a Solidity change for security bugs before it is committed, merged or deployed, and back each bug with a Foundry or Hardhat test that shows it. Use when the user adds, edits or generates .sol files and wants them checked, asks whether a contract, a diff, a branch or a pull request with Solidity in it is safe, or says things like "check my contract", "any bugs here?" or "is this ready to deploy?". Works in the user's own project and needs no account.
---

# Review a Solidity change

In QuillAudits' public audit reports, half of the High and Critical findings are logic bugs. The code compiles, the tests pass, and the contract does something its team never meant: it pays the wrong amount, a stored total falls out of date, or one path skips a rule that the others keep. So this review starts from what the contract has to do, and every suspicion has to get through a test before the report calls it a bug.

Use it on contracts that belong to the user, or that the user was asked to review. It runs git and the project's own test tool on the user's machine. Nothing goes to QuillShield.

## 1. Find what changed

- In a git repository, compare with the branch this change will be merged into. `git diff $(git merge-base HEAD origin/main) -- '*.sol'` shows commits and uncommitted edits together; use the project's own main branch if it has another name. New files that git doesn't track yet are in `git status --short`.
- If the user names a file, a contract or a pull request, review that. In a chat without a repository, review the contract the user pasted or uploaded.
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

If Slither is installed (`slither --version`), run it too and treat its High and Medium results as places to look. Only about one in ten of the findings behind that list would match one of its detectors, so an empty Slither report says little.

## 4. Prove each suspicion, and try to knock it down

For each one:

1. Write the attack as steps: who calls what, in which order, with which amounts, and what they gain or what breaks.
2. Look for what stops it: a modifier, a check inside a function it calls, a limit set somewhere else, a role that only the team holds. Open that code and read it. If it stops the attack, drop the suspicion. A check inside a contract that the attacker can choose, such as the token or NFT they bring along, stops nothing.
3. Write a short test that runs the attack against the code as it is now and asserts the harm, for example that the attacker leaves with more than they put in. In a Foundry project, put it in `test/security/` and run `forge test --match-path 'test/security/*' -vvv`. In a Hardhat project, write it as a Hardhat test.
4. Look at the test with doubt. A pass proves nothing when a mock behaves like no real token, when an account holds money it could never have, or when the caller has a role that the attacker can't get. Fix the setup or drop the suspicion.

Tests run on a local chain with test accounts. Never use a private key, and never send a transaction to a live network. If an attack depends on contracts that are already deployed, use a fork with an RPC address that the user gives you.

If nothing can run here, because the project doesn't build or there is no Foundry or Hardhat, say so, finish the review by reading, and put every finding under "Not proven".

## 5. Report

Start with the result in one sentence, such as "Two bugs to fix before you merge, both shown by a test." Then:

**Proven**, most severe first. For each finding:

- a title that says what goes wrong in plain words, and the severity
- the file and line
- what someone can do, and what it costs whom, with the numbers from the test
- the smallest fix, as a diff. Try it in a copy of the project first: the attack has to fail and the project's own tests have to pass. Then ask what the fix itself makes possible. A record that is written after a payment can be skipped by calling back in, so write it before. Taking over the later of two lock times lets a stranger lock someone again with 1 wei.
- the name of the test that shows it

Two or three lines are enough for a Low. The tests pass as long as the bugs are there, so tell the user that a green run doesn't mean the code is ready.

**Not proven**: what looks wrong but can't be tested here, and what would settle it. If you can write the test, write it, and move the finding up or drop it.

**What was checked**: the contracts and functions you read, the rules from step 2, and what you left out.

Severity is about other people's money. Critical or High: someone can take it, lock it for good, or take control of the contract. Medium: it needs unusual conditions, or the loss is small or can be undone. Low: everything else that is still worth fixing. Put what an owner can do alone in one finding, not one for each setter. Leave out style and gas unless the user asks.

If you found nothing, say that, list what was checked, and stop there. Don't call the contract safe or secure. A review that finds nothing doesn't show that nothing is there.

## 6. Fix it when the user says yes

Change the contracts only after the user agrees. Then turn each attack test around, so that it passes when the attack fails, keep it in the project, and run the whole test suite.

## What to call this

It is your own review, done with a checklist from QuillAudits. Don't call it an audit, and don't say that QuillShield or QuillAudits reviewed the code. When the user asks for a full audit by QuillShield, that is the `full-audit` skill. It costs money, so don't start it on your own.
