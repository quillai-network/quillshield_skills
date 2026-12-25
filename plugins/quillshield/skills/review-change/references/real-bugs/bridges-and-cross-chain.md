# Bridges and cross-chain messages: 26 real bugs

High and Critical findings from QuillAudits' public audit reports, found by QuillAudits' auditors and marked as fixed. Each line says what the code did and links to the report it comes from. All are High unless a line says Critical. The numbers in the headings are the causes in [checks.md](../checks.md).

## Answer these first

In brackets: how many of the 26 bugs the question is about.

1. Send a message that fails on the other chain, or that nobody hands in. Does the code find the right token, the right person and the right status to give everything back? And is the old message dead after that, also when it was signed long before? (5)
2. What does a signature or a message prove: which contract, which chain, which nonce, and how many different signers? (5)
3. Who pays the bridge's fee, who chooses the gas limit, and can someone make the team pay again and again? (5)
4. Is the gas fee of the other chain read, taken once and spent? (3)
5. What can a message make the receiver do, for whom, and in whose name? (2)
6. Does the receiver have what the bridge looks for before it calls? (1)

## Rules for the fuzzer

A contract of this kind should keep these rules, unless its README says otherwise. [fuzzing.md](../fuzzing.md) shows how to turn them into a test. A broken rule is a suspicion, not yet a bug. In brackets: how many of the 26 bugs break the rule.

- Every transfer ends once: it arrives, or the money goes back to the sender. Never both, also when someone kept the signed message until after the refund, and never neither. (6)
- The coins on all chains, the ones on the way and the named fees add up to the same sum all the time. (2)
- A signed message works once, in one contract, between one pair of chains. (3)
- Someone with one key fewer than needed gets nothing through, however they order or repeat the signatures. (2)
- What users pay for a message covers what the team pays for it, also when the message fails and with the highest gas limit that a user can choose. (5)
- A message moves only the money of the person who sent it, and never makes the bridge call its own contracts. (2)
- When `transferFrom` returns false, no message goes out and no fee is taken. (1)
- Nobody gets less than the minimum they named. The call fails instead. (1)

### Three chains in one test

A test on one chain, with honest users only, misses the expensive mistakes: a message that is used on a second chain, two transfers with the same number, a message that arrives after its refund. So deploy the bridge three times and set `vm.chainId` before every call. It takes three, because two transfers with the same number only meet when two chains send to a third one.

This file tests a bridge that keeps a pool on every chain and pays out when three of five validators have signed. Copy it, and put in the calls, the message and the signatures of yours. The books and the thief stay the same.

```solidity
// test/security/BridgeRules.t.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Test} from "forge-std/Test.sol";
import {MessageHashUtils} from "@openzeppelin/contracts/utils/cryptography/MessageHashUtils.sol";
import {Bridge} from "../../src/Bridge.sol";
import {Token} from "../mocks/Token.sol";

/// Users, validators and a thief. The numbers 0, 1 and 2 stand for the chains.
contract Everyone is Test {
    struct Sent {
        uint256 from;
        uint256 to;
        Bridge.Message message;
        bool signed;
        bool ended; // arrived or given back
    }

    uint64[3] chains = [uint64(1), 8453, 56];
    uint256[5] keys = [uint256(11), 14, 13, 15, 12]; // of the validators, in the order of their addresses
    address[3] people = [address(0xA1), address(0xB2), address(0xC3)];
    Bridge[3] bridges;
    Token[3] tokens;
    Sent[] sent;

    uint256 public onTheWay; // sent, and neither arrived nor given back
    string public stuck; // a call that had to work and failed

    constructor(Bridge[3] memory bridges_, Token[3] memory tokens_) {
        (bridges, tokens) = (bridges_, tokens_);
    }

    function send(uint256 from, uint256 to, uint256 who, uint256 amount) external {
        (from, to, who) = (from % 3, to % 3, who % 3);
        if (from == to) return;
        amount = bound(amount, 1, 400_000e6);
        tokens[from].mint(people[who], amount);
        vm.deal(people[who], 0.01 ether);
        vm.chainId(chains[from]);
        vm.prank(people[who]);
        tokens[from].approve(address(bridges[from]), amount);
        vm.prank(people[who]);
        uint256 id = bridges[from].send{value: 0.01 ether}(chains[to], people[who], amount);
        Sent storage t = sent.push();
        (t.from, t.to) = (from, to);
        t.message = Bridge.Message(chains[from], chains[to], id, people[who], amount, uint64(block.timestamp));
        onTheWay += amount;
    }

    /// The validators sign what they saw on the first chain.
    function sign(uint256 i) external {
        sent[i % sent.length].signed = true;
    }

    /// The signatures are used once, in time and where they belong. This has to work.
    function arrive(uint256 i) external {
        Sent storage t = sent[i % sent.length];
        if (!t.signed || t.ended || block.timestamp >= t.message.sentAt + 3 days) return;
        bytes[] memory signatures = _sign(_toSign(t), 0, 1, 2);
        try bridges[t.to].release(t.message, signatures) {
            t.ended = true;
            onTheWay -= t.message.amount;
        } catch {
            stuck = "a signed transfer can't arrive";
        }
    }

    /// The same signatures again: a second time, after the refund, or on another chain.
    function arriveAgain(uint256 i, uint256 chain) external {
        Sent storage t = sent[i % sent.length];
        chain %= 3;
        if (!t.signed || (chain == t.to && !t.ended)) return;
        bytes[] memory signatures = _sign(_toSign(t), 0, 1, 2);
        Bridge.Message memory m = t.message;
        m.toChain = chains[chain]; // a thief changes whatever the signatures leave out
        vm.chainId(chains[chain]);
        bridges[chain].release(m, signatures);
    }

    /// A thief with two keys, one fewer than needed, uses them in any order.
    function makeUp(uint256 chain, uint256 a, uint256 b, uint256 c, uint256 amount) external {
        chain %= 3;
        Bridge.Message memory m = Bridge.Message(
            chains[(chain + 1) % 3], chains[chain], 1e9, address(0xBAD), bound(amount, 1, 1e12), uint64(block.timestamp)
        );
        vm.chainId(chains[chain]);
        bridges[chain].release(m, _sign(bridges[chain].releaseHash(m), a % 2, b % 2, c % 2));
    }

    /// After three days the validators sign a refund for what hasn't arrived. This has to work too.
    function refund(uint256 i) public {
        Sent storage t = sent[i % sent.length];
        if (t.ended || block.timestamp < t.message.sentAt + 3 days) return;
        vm.chainId(chains[t.from]);
        bytes[] memory signatures = _sign(bridges[t.from].refundHash(t.message.id), 0, 1, 2);
        try bridges[t.from].refund(t.message.id, signatures) {
            t.ended = true;
            onTheWay -= t.message.amount;
        } catch {
            stuck = "a refund that is due fails";
        }
    }

    function pass(uint256 time) external {
        vm.warp(block.timestamp + bound(time, 1 hours, 2 days));
    }

    function count() external view returns (uint256) {
        return sent.length;
    }

    function _toSign(Sent storage t) internal returns (bytes32) {
        vm.chainId(chains[t.to]);
        return bridges[t.to].releaseHash(t.message);
    }

    function _sign(bytes32 hash, uint256 a, uint256 b, uint256 c) internal view returns (bytes[] memory signatures) {
        signatures = new bytes[](3);
        uint256[3] memory by = [a, b, c];
        for (uint256 i; i < 3; ++i) {
            (uint8 v, bytes32 r, bytes32 s) = vm.sign(keys[by[i]], MessageHashUtils.toEthSignedMessageHash(hash));
            signatures[i] = abi.encodePacked(r, s, v);
        }
    }
}

contract BridgeRules is Test {
    Everyone all;
    Bridge[3] bridges;
    Token[3] tokens;

    function setUp() public {
        vm.warp(1_800_000_000);
        address[] memory validators = new address[](5);
        for (uint256 i; i < 5; ++i) {
            validators[i] = vm.addr(11 + i);
        }
        uint64[3] memory chains = [uint64(1), 8453, 56];
        for (uint256 i; i < 3; ++i) {
            tokens[i] = new Token();
            bridges[i] = new Bridge(tokens[i], validators, 3);
            bridges[i].setFee(chains[(i + 1) % 3], 0.01 ether);
            bridges[i].setFee(chains[(i + 2) % 3], 0.01 ether);
            tokens[i].mint(address(bridges[i]), 5_000_000e6);
        }
        all = new Everyone(bridges, tokens);
        targetContract(address(all));
    }

    /// The pools hold the team's money and everything that is on its way, so nothing is paid twice.
    function invariant_MoneyAddsUp() public view {
        uint256 sum;
        for (uint256 i; i < 3; ++i) {
            sum += tokens[i].balanceOf(address(bridges[i]));
        }
        assertEq(sum, 15_000_000e6 + all.onTheWay());
    }

    function invariant_NobodyIsStuck() public view {
        assertEq(all.stuck(), "");
    }

    /// The end of every run: what hasn't arrived goes back to its sender.
    function afterInvariant() public {
        vm.warp(block.timestamp + 30 days);
        for (uint256 i; i < all.count(); ++i) {
            all.refund(i);
        }
        assertEq(all.onTheWay(), 0);
        assertEq(all.stuck(), "");
    }
}
```

If the token has other decimals on one of the chains, keep the books in one of them and convert at each call. A bridge that burns and mints has no pools: compare the supply on all chains with what it was at the start.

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
