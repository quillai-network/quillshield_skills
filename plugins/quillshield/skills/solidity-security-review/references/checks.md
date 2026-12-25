# The 12 causes, and how to check for each

The order and the numbers come from QuillAudits' public reports: 318 High and Critical findings in 290 audits of EVM smart contracts, each one sorted under the thing its fix had to change, counted on 22 December 2026. The study, with a real bug for every cause: https://shield.quillaudits.com/blog/most-common-smart-contract-vulnerabilities/

This file is about causes. The files in [real-bugs/](real-bugs/) hold 272 of these findings, sorted by the kind of contract they were in.

## Which ones can this change reach?

| The change touches | Read |
| --- | --- |
| A fee, a rate, a price, decimals, any multiplication or division | 1, 6 |
| Deposits, withdrawals, stakes, rewards, shares, mint, burn | 1, 2, 3, 12 |
| A new function, or a new way to do something the contract already does | 2, 3, 5 |
| A loop, a list that grows, a payment to many people | 4 |
| An owner function, a role, a setter, an emergency function | 3, 4, 5, 7 |
| An oracle, a pool, a swap, a vault's share price | 1, 6 |
| `ecrecover`, `permit`, a signed message, a relayer | 8 |
| A constructor, `initialize`, a proxy, storage of an upgradeable contract, a deploy script | 9 |
| A call to a token or any other contract, or an address that users pass in | 10, 12 |
| A bridge, or a message from another chain | 8, 11 |

## 1. Wrong amounts (56 of 318)

Look for:

- Units that meet without a conversion: 6, 8 and 18 decimals, percent and basis points, seconds and days, a yearly rate paid out per period. Write the unit next to every factor of the formula and see if they cancel out.
- A unit that this change replaces, such as percent by basis points. Search for every line that uses the value: other functions, views, the limit in the setter, the default, scripts and the website.
- A constant copied from another protocol. Uniswap v3 writes a 0.3% fee as 3000. In basis points, 3000 is 30%.
- A division before a multiplication, and small amounts that round down to zero. Multiply first, with OpenZeppelin's `Math.mulDiv` when the product can get too big.
- Rounding that favors the caller. It should favor the contract. In an ERC-4626 vault, `deposit` rounds the shares down, `redeem` rounds the assets down, `mint` rounds the assets up and `withdraw` rounds the shares up.
- Shares that are rounded one by one and then taken from one stored total. Together they can come to a unit more than the total, and the last person's payout fails.
- A narrowing cast such as `uint128(x)`, which cuts the number off without an error, and arithmetic inside `unchecked`.
- A fee that is taken twice, taken from the wrong side, or missing from the amount the user is shown.

Test: one full round trip with a 6-decimal token and one with an 18-decimal token, with 1 unit, a normal amount and a very large one. Compare with an amount worked out by hand, not with the contract's own formula. Then fuzz "nobody takes out more than they put in".

Usually no bug: one unit of rounding that stays in the contract and that no later subtraction trips over.

## 2. Records that fall out of date (54 of 318)

Look for:

- A stored total, counter, index or snapshot that sums up other values. List every function that changes those values. Each one has to update the sum too, also the emergency exit, the transfer, the burn, the liquidation and the admin's correction.
- A value that is overwritten while its total only grows: `total += amount; amountOf[user] = amount;` counts the old amount twice when it is set again.
- Rewards. The global index and the user's pending reward have to be updated before the user's balance changes, on every path that changes it, token transfers included.
- A balance that moves from one account to another. Everything tied to it has to move or be settled on both sides: earned rewards, lock times, votes, snapshots. Try it with the same account on both sides, and with 1 wei sent by a stranger.
- `balanceOf(address(this))` or `address(this).balance` used as bookkeeping. Every payout changes the share of the next person, anyone can send in extra, and fees that nobody has collected yet count as everybody's.
- A removed member who keeps a role, a share or a vote, and a removal that leaves the list and the mapping out of step.
- An old snapshot or checkpoint that a later change writes over, or a new rate that also applies to the time before it.
- A position in a list that a user passes in, while someone else can reorder the list.
- A struct copied to memory and written back after a call that changed the stored one.

Test: the fuzzer with the rule that the total equals the sum of its parts, the way [fuzzing.md](fuzzing.md) shows it. For a quick one, use two users, call each function once, and compare after every call.

Usually no bug: a counter that only a website reads (still worth a Low), or a vault that counts its own balance on purpose, as OpenZeppelin's `ERC4626` does. Tokens sent in then go to everyone who holds shares; check the first deposit under cause 6.

## 3. Missing or weak rules (47 of 318)

Look for:

- Every path that moves money or changes a balance: `transfer`, `transferFrom`, transfers by signature, batch versions, mint, burn, a router, a callback. Each needs the same pause, lockup, blacklist, cap and deadline as the others.
- Something that may happen once, such as a claim, a refund, a payout or a vote, with nothing that records it happened. "The second call fails because the token is already gone" is no record: the token can come back, or be a fake.
- The edges: zero, the zero address, the same account as sender and receiver, an id that doesn't exist, an empty array, two arrays of different length, the exact second of a deadline.
- What a setter accepts: a fee above 100%, a lock of a hundred years, a limit below what people already hold.

Test: call the function twice, then with each edge value, then while the contract is paused and after the deadline.

Usually no bug: a missing check where the next line fails on its own anyway, or an ERC-20 transfer of 0 that goes through, because the standard asks for that.

For the fix: in a token built on OpenZeppelin 5, one check in `_update` covers every transfer, mint and burn.

## 4. Denial of service (29 of 318)

Look for:

- Money with no way out. Go through every state the contract can be in (paused, cancelled, ended, nobody joined) and find the call that returns the money in that state. A division by a total that can be zero is a typical one.
- One payment that stops all the others: a loop that pays many people fails when one of them is a contract that refuses ETH, or an address that USDC has blocked. Let each person collect their own money.
- A loop over a list that strangers can make longer.
- Emergency steps in the wrong order, such as a function that needs "paused" called from one that needs "not paused".
- A strict comparison with a balance, which anyone can break by sending 1 wei.
- A subtraction that can go below zero for one user and then blocks everyone after them.

Test: call every exit in every state, with one participant that refuses ETH.

Usually no bug: a call that only fails for the caller, who can try again with another input.

## 5. Access control (26 of 318)

In 17 of the 26, the function had no check on the caller at all. Look for:

- Every `external` and `public` function that changes something: who may call it, and which line says so? Read the comment above it too. "The organizer scores the teams" with no check on the caller is a bug.
- A check on the wrong thing: `tx.origin`, or a `from` address that the caller picks while the contract holds that person's allowance.
- A callback, a hook or a bridge endpoint that is meant for one contract and never looks at `msg.sender`. In a flash loan callback, also look for who started the loan.
- A helper that was `internal` and became `public`, and a role that its own holders can hand out.

Test: call each restricted function from a stranger's address and expect it to fail.

Usually no bug: a function that is open on purpose, such as one that pays fixed addresses. Check that the caller can't choose where the money goes, or a moment that hurts someone.

For the fix: pull tokens from `msg.sender`. Any other address has to sign this exact action or approve the caller. Its approval for the contract isn't enough.

## 6. Price manipulation (19 of 318)

For every price, ask who can move it within one transaction and how old it can get. Look for:

- `slot0`, `getReserves` or a token balance used as a price. A flash loan moves all three.
- Chainlink answers used without checking that the answer is above zero, that `updatedAt` is recent enough for that feed, and how many decimals the feed has. On an L2, also whether the sequencer is up.
- The first deposit into a vault: someone mints a tiny share, sends assets straight to the vault, and the next deposit rounds down to zero shares. The same works later, once someone has redeemed all but one share. Virtual shares with a `_decimalsOffset()` above 0, or a first deposit that the team makes and locks, stop it. A deposit that would get no shares should fail.
- A swap without a minimum amount out, or with a minimum worked out from the same pool or bridge in the same transaction. `block.timestamp` as the deadline is no deadline. When the contract swaps its own money, nobody is there to set a minimum: limit who may start it, or take the minimum from an oracle.

Test: put a large swap or a direct token transfer right before the victim's call, and compare what the victim gets.

Usually no bug: a spot price that is only displayed and that no other contract reads.

## 7. Centralization risk (19 of 318)

Look for what one key can do alone: take deposits, mint without a limit, change where prices come from, upgrade the code, keep withdrawals paused for good. Then for what limits it: a multisig, a timelock, a cap, withdrawals that stay open during a pause. Also look at how ownership moves: a transfer in one step to a mistyped address, or `renounceOwnership` on a contract that needs its owner.

Test: act as the owner and try to take a user's deposit.

Report it once, as a decision for the team, and say what this change adds to the list.

## 8. Signature checks (16 of 318)

Look for:

- What the signer signs: the chain id, the contract's address, a nonce, a deadline, and every value that matters, the receiver included. Whoever submits the signature can choose whatever is left out, also a deadline or a nonce that the code does check.
- `ecrecover` answering with the zero address for a bad signature. OpenZeppelin's `ECDSA` refuses that, and also the second valid form that every signature has.
- Several signers where one of them can be counted twice.
- A record of used signatures that stores the signature's bytes instead of the nonce or the message hash.
- `permit` that has to succeed for the rest to work. Anyone can send the same permit first, and the call then fails. A failed `permit` must not stop the call when the allowance is already there.

Test: use the signature twice, on another chain id (`vm.chainId`), on a second copy of the contract, after the deadline, and with one value changed.

Usually no bug: a repeat that changes nothing, such as switching on a flag that is already on.

For the fix: mark the nonce as used, not the signature. If contract wallets sign too, use OpenZeppelin's `SignatureChecker`.

## 9. Setup and upgrades (14 of 318)

Look for:

- Every setup function, inherited ones too (`forge inspect <Contract> methods` lists them): who can call it, how often, and does the deployment call it in the same transaction? An `initialize` with other inputs than the inherited one leaves the inherited one open beside it.
- An implementation contract without `_disableInitializers()` in its constructor, and an `_authorizeUpgrade` without a check on the caller.
- Values set in the constructor or next to the declaration of a storage variable. A proxy doesn't see them; only `constant` and `immutable` values work.
- Storage that moved. Compare `forge inspect <Contract> storage-layout` before and after the change. New variables go at the end of the most derived contract, or at the end of its own ERC-7201 struct, because a new one in a parent moves everything behind it. If the output leaves out the ERC-7201 storage, update Foundry first.
- Parent contracts whose `__X_init` is never called, and a deploy script with the addresses, decimals or fees of another chain.

Test: deploy the way the script does, then call every setup function from a stranger's address.

Usually no bug: an `initialize` without a check that a factory calls in the same transaction as the deployment.

## 10. Trusting outside contracts (13 of 318)

Look for:

- An address that a user passes in, such as the token of a pool or the NFT of a sale. It can be the attacker's own contract, which does nothing, lies about its balance or calls back in. If everybody's money sits in the same contract, a sale of a worthless NFT must not be able to touch the rest of it.
- Token calls without SafeERC20. Some tokens return false when a transfer fails, and USDT on Ethereum returns nothing at all and wants its allowance at zero before a new `approve`.
- Tokens that take a fee or change balances on their own. The contract receives less than `amount` and writes down `amount`.
- `call`, `delegatecall` or `staticcall` whose success value nobody reads. A call to an address without code succeeds.
- `delegatecall` to an address that someone can change.

Test: mock tokens, one that returns false, one that returns nothing, one that takes 1% of each transfer, and, where users pick the token, one whose transfers do nothing at all.

Usually no bug: the contract only ever uses one token that is known to behave. Check that the token can't be changed.

## 11. Cross-chain messages (10 of 318)

Look for:

- A receiver that doesn't check both the bridge contract that calls it and the sender on the other chain.
- A message that fails: who can try again, where is the money until then, and does giving it back find the right token and the right person? And a message that arrives twice.
- What the receiver must have to be called at all. Chainlink CCIP skips a contract without ERC-165 `supportsInterface` and still marks the message as delivered.
- Decimals and addresses that differ between the chains, and too little gas for the second one. If the team pays the fees, a gas limit that users can choose costs it money: CCIP doesn't refund unused gas.

Test: a message from the wrong sender, one that fails, and the same one twice. Several chains fit into one test: [the list for bridges](real-bugs/bridges-and-cross-chain.md) has a file with three to copy.

Usually no bug: a missing retry in the contract when the bridge itself keeps failed messages for one. Read the bridge's docs before you report it.

## 12. Reentrancy (4 of 318)

Look for:

- A call to the outside before the records are written: sending ETH, `safeTransferFrom` and `_safeMint` of NFTs (they call the receiver), tokens with hooks, any address that a user supplied.
- A guard on one function and none on another that uses the same balances.
- A view function, such as a share price, that gives a wrong number in the middle of a withdrawal while another protocol reads it.

Test: an attacking contract that calls back in from `receive` or `onERC721Received`. Compare what it got with what it was owed.

Usually no bug: a plain ERC-20 that the project picked itself, or records that are already written before the call.

For the fix: when money goes out, write the records first. When it comes in, take the tokens first and then record what arrived. `nonReentrant` belongs on every external function that changes the same records. Code they share goes into internal functions, because one `nonReentrant` function can't call another.
