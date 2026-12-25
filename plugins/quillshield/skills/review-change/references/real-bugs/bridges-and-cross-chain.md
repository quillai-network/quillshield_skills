# Bridges and cross-chain messages: 26 real bugs

High and Critical findings from QuillAudits' public audit reports, found by QuillAudits' auditors and marked as fixed. Each line says what the code did and links to the report it comes from. All are High unless a line says Critical. The numbers in the headings are the causes in [checks.md](../checks.md).

## Answer these first

In brackets: how many of the 26 bugs the question is about.

1. Send a message that fails on the other chain. Does the code find the right token, the right person and the right status to give everything back? (5)
2. What does a signature or a message prove: which contract, which chain, which nonce, and how many different signers? (5)
3. Who pays the bridge's fee, who chooses the gas limit, and can someone make the team pay again and again? (5)
4. Is the gas fee of the other chain read, taken once and spent? (3)
5. What can a message make the receiver do, for whom, and in whose name? (2)
6. Does the receiver have what the bridge looks for before it calls? (1)

## Rules for the fuzzer

A contract of this kind should keep these rules, unless its README says otherwise. [fuzzing.md](../fuzzing.md) shows how to turn them into a test. A broken rule is a suspicion, not yet a bug. In brackets: how many of the 26 bugs break the rule.

- Every transfer ends once: it arrives, or the money goes back to the sender. Never both, never neither. (6)
- The coins on all chains, the ones on the way and the named fees add up to the same sum all the time. (2)
- A signed message works once, in one contract, between one pair of chains. (3)
- Someone with one key fewer than needed gets nothing through, however they order or repeat the signatures. (2)
- What users pay for a message covers what the team pays for it, also when the message fails and with the highest gas limit that a user can choose. (5)
- A message moves only the money of the person who sent it, and never makes the bridge call its own contracts. (2)
- When `transferFrom` returns false, no message goes out and no fee is taken. (1)
- Nobody gets less than the minimum they named. The call fails instead. (1)

## The bugs

### 1. Wrong amounts

- The refund address for a failed transfer was `msg.sender`. When someone else submitted the user's signed swap, the refund went to them. ([report](https://www.quillaudits.com/leaderboard/fly-trade/fly-trade-v2))
- The gas fee was taken off the swapped amount and never spent. It stayed in the contract, and the withdrawal took its own fee again. ([report](https://www.quillaudits.com/leaderboard/kyex))

### 2. Records that fall out of date

- Moving a whole token to another chain took it off the owner's list but left the balance and the supply unchanged. ([report](https://www.quillaudits.com/leaderboard/continuumdao))

### 3. Missing or weak rules

- A message could call any contract with any data in the bridge's own name. That included the contract that stores which messages are valid. ([report](https://www.quillaudits.com/leaderboard/taiko))

### 4. Denial of service

- The variable for the gas token was declared and never filled. Looking up a pair with the zero address reverts, so every swap out to another chain failed. ([report](https://www.quillaudits.com/leaderboard/beam/beam-v1))

### 5. Access control

- A cross-chain message could name any user in `onBehalfOf`. A stranger could take someone's stake out early, and that person paid the early exit fee. ([report](https://www.quillaudits.com/leaderboard/landshare))
- Anyone could send the "harvest" message: the team paid for the bridge, and the sender collected the reward for calling it. ([report](https://www.quillaudits.com/leaderboard/landshare))

### 6. Price manipulation

- The router asked the bridge how much would arrive and used that answer as the minimum. The limit that the user had set was never passed on. ([report](https://www.quillaudits.com/leaderboard/fly-trade/fly-trade-v2))

### 8. Signature checks

- A signed answer about another chain could be used again within its five-minute window, because nobody compared its nonce with anything. Old values could be written over newer ones. ([report](https://www.quillaudits.com/leaderboard/bakeland))
- The contract that reads signed answers from other chains never checked which chain an answer came from, so an answer meant for another pair of chains was accepted. ([report](https://www.quillaudits.com/leaderboard/bakeland))
- Relayers signed a plain hash of the message, without the contract's address or the chain it runs on. A signature for one deployment worked on another. ([report](https://www.quillaudits.com/leaderboard/onestable))
- A claim counted valid signatures without checking that they came from different signers. One signer's signature, repeated, was enough. ([report](https://www.quillaudits.com/leaderboard/w-chain-bridge))
- Two thirds of the signers was rounded down, so one signature fewer than intended was enough. ([report](https://www.quillaudits.com/leaderboard/w-chain-bridge))

### 10. Trusting outside contracts

- When no fee was set for a chain, the fee was silently skipped, and a `transferFrom` that returned false went unnoticed. Paid operations ran for free. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- A helper that decodes the answer of a low-level call returned zero, without an error, when the answer had a dynamic type. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- A bridge's vault ignored the result of `transferFrom`. When it returned false, the fee was still taken and a message about zero tokens went out. ([report](https://www.quillaudits.com/leaderboard/taiko))

### 11. Cross-chain messages

- **Critical.** The receiver had no ERC-165 `supportsInterface`. Chainlink CCIP skips such a contract and still marks the message as delivered, so units burned on the first chain were lost. ([report](https://www.quillaudits.com/leaderboard/betterx))
- A router never asked the bridge token for its withdrawal gas fee. The fee stayed zero, and the amount in, the minimum out and the approvals were wrong. ([report](https://www.quillaudits.com/leaderboard/beam/beam-v1))
- When the token wanted on the other chain was the wrapped coin of the chain in the middle, the swap paid it out right there, and nothing went across. ([report](https://www.quillaudits.com/leaderboard/kyex))
- The team paid the CCIP fees and users chose the gas limit. Unused gas isn't refunded, so very high limits drained the team's money. ([report](https://www.quillaudits.com/leaderboard/landshare))
- The team paid for every message, also for those that fail on the other chain. Withdrawals that can only fail drained its LINK. ([report](https://www.quillaudits.com/leaderboard/landshare))
- Messages went out with a gas limit far above what the receiver needs, and CCIP doesn't refund unused gas. ([report](https://www.quillaudits.com/leaderboard/nex-labs/nex-labs-cross-chain))
- Rejecting a message set its status to "rejected" and then called a function that requires "delivering". No rejection could ever go through. ([report](https://www.quillaudits.com/leaderboard/reactive-network))
- The bridge works by listening for events. It listened for "rejected" twice and never for "failed", so money from failed transfers wasn't given back. ([report](https://www.quillaudits.com/leaderboard/reactive-network))
- Taking back a failed transfer looked up the token under the wrong address. A bridged token, which is burned when it is sent, was treated like an original, and the vault had none to give back. ([report](https://www.quillaudits.com/leaderboard/taiko))
- Taking back a failed message decoded its data in the wrong order and read the user's address as the token. ([report](https://www.quillaudits.com/leaderboard/taiko))
