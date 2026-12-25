# Tokens: 25 real bugs

High and Critical findings from QuillAudits' public audit reports, found by QuillAudits' auditors and marked as fixed. Each line says what the code did and links to the report it comes from. All are High unless a line says Critical. The numbers in the headings are the causes in [checks.md](../checks.md).

## Answer these first

In brackets: how many of the 25 bugs the question is about.

1. Does every way to move or create tokens go through the same checks: `transferFrom` by a third person, batch transfers, `mint`, transfers by signature? (6)
2. Is every number meant in whole tokens or in the smallest unit, and does the cap count everything that was ever minted? (5)
3. Is the ERC-20 written by hand? Compare each function with OpenZeppelin's. (4)
4. If the token is upgradeable: is every parent initialized, and is there a way to upgrade it, with a rule for who may? (3)
5. Do signed actions carry a nonce and the chain id, and does the domain still match after a change of the name? (3)

## Rules for the fuzzer

A contract of this kind should keep these rules, unless its README says otherwise. [fuzzing.md](../fuzzing.md) shows how to turn them into a test. A broken rule is a suspicion, not yet a bug. In brackets: how many of the 25 bugs break the rule.

- The balances add up to `totalSupply`, and no mix of minting, burning and waiting gets past the cap in the README. (2)
- Blocked, locked or paused means that nothing moves on any path: `transfer`, `transferFrom` by a third person, batches, mint, burn, signed calls. (5)
- A stranger's call never changes someone's balance, lock or allowance. (2)
- After `approve(x)` the allowance is x, also when it was higher before, and everyone can send their whole balance. (2)
- Votes, dividends and snapshots follow every mint, burn and transfer. (1)
- A signed action works once, in one contract, on one chain. (2)
- One whole token can be minted, and then the balance is 10 to the power of `decimals`. (2)
- What works today still works after every call of the owner: a pause can be lifted, and a new `permit` is accepted after a change of the name. (2)

## The bugs

### 1. Wrong amounts

- The supply cap in the code was 75 million, the published plan said 400 million, and the cap was a constant. ([report](https://www.quillaudits.com/leaderboard/anryton))
- `mint` took a number of whole tokens and never multiplied it by the token's decimals. ([report](https://www.quillaudits.com/leaderboard/ccfound))
- The limits for one mint, 1,000 to 100,000, were meant in whole tokens and compared with the smallest unit. Nobody could mint even one token. ([report](https://www.quillaudits.com/leaderboard/drakkor))
- The amount that may be minted every four years was only right for a call that came on time. A late call allowed too little, and an early one after it too much. ([report](https://www.quillaudits.com/leaderboard/huralya))
- A token's `transferFrom` took the selling fee on top of the amount, so nobody could sell their whole balance. ([report](https://www.quillaudits.com/leaderboard/sproutly/sproutly-erc))

### 2. Records that fall out of date

- Adding a list of hooks to a token replaced the hooks it already had, where it should have added to them. ([report](https://www.quillaudits.com/leaderboard/burve-protocol))
- Two special mint and burn functions changed balances but skipped the checkpoints that votes, dividends and snapshots read. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- A hand-written `approve` only ever added to the allowance, so nobody could lower it. ([report](https://www.quillaudits.com/leaderboard/weeweepad))

### 3. Missing or weak rules

- A stablecoin's blacklist had three gaps: `mint` to a blocked address, transfers to a blocked address, and a blocked address that spends other people's tokens with an allowance (`msg.sender` in `transferFrom`). ([report](https://www.quillaudits.com/leaderboard/cngn))
- The cap was compared with `totalSupply`, which falls when people burn, so the owner could mint the burned amount again. ([report](https://www.quillaudits.com/leaderboard/huralya))
- The pause didn't cover the EIP-3009 functions such as `transferWithAuthorization`, so tokens still moved while the contract was paused. ([report](https://www.quillaudits.com/leaderboard/tmai-v2-token))
- Locked tokens could still leave through `safeBatchTransferFrom`, which was inherited and never got the checks that `safeTransferFrom` has. ([report](https://www.quillaudits.com/leaderboard/zoniqx))

### 5. Access control

- Anyone could lock any amount of anyone else's tokens. ([report](https://www.quillaudits.com/leaderboard/zoniqx))
- The allowance was checked for token id 0 in place of the real id, with amount and id mixed up. An operator could move more than the owner had allowed. ([report](https://www.quillaudits.com/leaderboard/zoniqx))

### 7. Centralization risk

- The owner could give up ownership while the token was paused. Nobody could unpause it after that. ([report](https://www.quillaudits.com/leaderboard/ccfound))

### 8. Signature checks

- Renaming the token left the EIP-712 domain separator with the old name, because the library works it out once in the constructor. Every `permit` signed with the new name fails. ([report](https://www.quillaudits.com/leaderboard/demex/demex-crabon-bridge))
- Signed actions such as burning and freezing could be repeated, because a used signature was never marked as used. ([report](https://www.quillaudits.com/leaderboard/rockwallet-audit))
- The signed data named addresses and an amount but no chain. The same signatures worked for the token on another chain. ([report](https://www.quillaudits.com/leaderboard/rockwallet-audit))

### 9. Setup and upgrades

- `init` of an upgradeable token never called the parent's `__Ownable_init`. The owner stayed the zero address, and nothing could set it later. ([report](https://www.quillaudits.com/leaderboard/al-mabrook-financials-inc))
- The deploy script put the contracts behind a UUPS proxy, but the contracts didn't inherit `UUPSUpgradeable`, so an upgrade could fail. ([report](https://www.quillaudits.com/leaderboard/fly-trade/fly-trade-token))
- A token used the upgradeable libraries and had neither an upgrade function nor a rule for who may upgrade it. ([report](https://www.quillaudits.com/leaderboard/trrue))

### Other

- Two tokens left out parts of the ERC-20 standard, which breaks other contracts that count on them. ([report](https://www.quillaudits.com/leaderboard/bitlearn), [report](https://www.quillaudits.com/leaderboard/kiros-coin))
