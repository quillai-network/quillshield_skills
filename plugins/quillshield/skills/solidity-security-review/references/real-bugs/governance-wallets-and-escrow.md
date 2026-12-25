# Governance, wallets, factories and escrow: 31 real bugs

High and Critical findings from QuillAudits' public audit reports, found by QuillAudits' auditors and marked as fixed. Each line says what the code did and links to the report it comes from. All are High unless a line says Critical. The numbers in the headings are the causes in [checks.md](../checks.md).

## Answer these first

In brackets: how many of the 31 bugs the question is about.

1. Can the same tokens vote twice: after a transfer, after a split or a merge, in the last second, or with a flash loan? (7)
2. Follow one proposal through success, failure and a cancellation. Can every step be reached, and is it written down for the right proposal? (7)
3. How few people are enough for the worst action, and can the one who asks for it also be the one who approves it? (4)
4. What can a stranger do between the deployment and the setup? (3)
5. If the only key is lost or the ownership is given up, what stays locked for good? (2)

## Rules for the fuzzer

A contract of this kind should keep these rules, unless its README says otherwise. [fuzzing.md](../fuzzing.md) shows how to turn them into a test. A broken rule is a suspicion, not yet a bug. In brackets: how many of the 31 bugs break the rule.

- Everyone's votes are the tokens they hold or got by delegation, after every mint, transfer, burn and unlock, and no token votes twice on one proposal. (5)
- Splitting and merging a lock takes no extra tokens and never moves its end past the later of the two. (2)
- An action runs at most once, only after enough people said yes to exactly this action, and never after it was cancelled. (6)
- What has enough votes or signatures can be carried out, and a failure is written down for the right proposal. (4)
- One signer or guardian alone never gets an action through, also not before the setup is finished. (3)
- The money can always be taken out by the one it belongs to, also after `renounceOwnership` and when the only key is lost. (2)
- An escrow pays once, to one of its two sides, and neither side can decide a dispute. (1)
- What is meant for the team fails for everybody else, from the first block after the deployment. (3)

## The bugs

### 1. Wrong amounts

- **Critical.** Splitting and merging a voting lock each added a week to it. Splitting off dust and merging it back every week kept the voting power from falling. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- **Critical.** `split` on a voting lock went through the code that opens a new lock, so it took the tokens from the owner a second time. ([report](https://www.quillaudits.com/leaderboard/continuumdao))

### 2. Records that fall out of date

- A guard against flash loans mutes a lock's votes in the block where it changes hands. The new lock made by `split` wasn't muted. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- A new proposal never stored its own id. When its call on the other chain failed, the failure was written under id zero and the real proposal looked healthy. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- Transfers and the owner's mint moved tokens but not the votes that belong to them. ([report](https://www.quillaudits.com/leaderboard/nextgeniusentrepreneurs-lovechain-))
- Votes didn't move with a transfer. Tokens passed on to the next wallet could be delegated again, and a holder could also lower someone else's votes. ([report](https://www.quillaudits.com/leaderboard/the-climate-ecosystem))

### 3. Missing or weak rules

- **Critical.** In the upgradeable copy of a governor, the failure flag was set when the call succeeded. A proposal marked as failed invites a retry, which carries it out twice. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- **Critical.** Cancelling a wallet recovery returned early in one contract, so the code in the other that stops the recovery never ran. The owner saw "cancelled" and the recovery could still go through. ([report](https://www.quillaudits.com/leaderboard/globalgold))
- **Critical.** Proposals to add an admin and proposals to block an address shared one signing function. Signing a block there made the address an admin. ([report](https://www.quillaudits.com/leaderboard/paycio))
- Votes against a proposal counted toward the quorum, while the contract's own `COUNTING_MODE` said they don't. Voting no could help a proposal pass. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- A factory stored the zero address when a module's deployer wasn't set, and no later call could replace it. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- In an escrow for paid work, the client could name themselves as the referee, open a dispute after the work was done and get everything back. ([report](https://www.quillaudits.com/leaderboard/vouch))

### 4. Denial of service

- **Critical.** Blocking an address took two admin signatures, and there was no function to add the second one. ([report](https://www.quillaudits.com/leaderboard/paycio))
- **Critical.** A proposal's id was a hash that included `block.timestamp`. The execution worked it out again with the current time, so the two never matched. ([report](https://www.quillaudits.com/leaderboard/paycio))
- A loop over delegated tokens used a `uint8` counter. With more than 255 of them, reading that account's votes reverts, and governance reads it for every vote. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- A vault could be created with no guardian at all, and recovery needs one. Without the owner's key, everything in it is lost. ([report](https://www.quillaudits.com/leaderboard/globalgold))

### 5. Access control

- **Critical.** `doGov`, which carries out a passed proposal, had no check on the caller. Nobody needed a vote. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- **Critical.** A new action was added to the code and left out of the lists that say who may call it, so it always failed. ([report](https://www.quillaudits.com/leaderboard/globalgold))
- The factory functions that create new token and escrow contracts had no check on the caller, so anyone could create official ones. ([report](https://www.quillaudits.com/leaderboard/al-mabrook-financials-inc))
- An owner can't add themselves as a guardian, but the bulk version of that function had no such check. With it, the owner could approve their own actions. ([report](https://www.quillaudits.com/leaderboard/globalgold))
- The number of approvals for a wallet recovery could be one. A single dishonest guardian could hand the whole vault to themselves. ([report](https://www.quillaudits.com/leaderboard/globalgold))
- The modifier checked the caller's role only if somebody held that role. Until the first operator was named, everyone could move funds. ([report](https://www.quillaudits.com/leaderboard/payram))

### 6. Price manipulation

- Voting was still open in the exact second in which stakes can be withdrawn again. The same tokens could stake, vote and leave many times, or come from a flash loan. ([report](https://www.quillaudits.com/leaderboard/polylastic))

### 7. Centralization risk

- `renounceOwnership` was left open on a vault that receives payments. After that call nobody can withdraw. ([report](https://www.quillaudits.com/leaderboard/dapplooker))

### 8. Signature checks

- `nonces[user] = nonces[user]++` leaves the nonce as it was, so a signed call could be repeated without end. ([report](https://www.quillaudits.com/leaderboard/ozolio))

### 9. Setup and upgrades

- **Critical.** A factory deployed a wallet with CREATE2 and set who collects its money in a second, open call. That setting wasn't part of the address, so an attacker could deploy the same wallet first and name themselves. ([report](https://www.quillaudits.com/leaderboard/payram))
- `initialize` on a payment vault was open after the deployment. The first caller becomes the owner and can withdraw everything. ([report](https://www.quillaudits.com/leaderboard/dapplooker))

### 10. Trusting outside contracts

- ENS names were hashed in one piece. ENS hashes each label on its own, from right to left, so the lookup used the wrong key. ([report](https://www.quillaudits.com/leaderboard/paycio))

### 12. Reentrancy

- A smart wallet's functions that forward any call to any address had no guard against reentrancy. ([report](https://www.quillaudits.com/leaderboard/aument))
