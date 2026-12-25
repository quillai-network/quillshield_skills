# Let the fuzzer attack the rules

A reader follows the order that the author had in mind. The fuzzer doesn't. It calls the functions in any order, with any amounts, thousands of times, and checks the rules after every call. When a rule breaks, it cuts the sequence down to the calls that matter, such as "grant, wait seven months, cancel".

It works in Foundry and, with the same file, in Hardhat 3. What to do in Hardhat 2 or without a project is at the end.

## 1. Pick the rules

Take the ones from step 2 and the section "Rules for the fuzzer" in the list for this kind of contract. Most bugs that cost money break one of these four:

- **The money is there.** What the contract holds covers what it owes.
- **Nobody loses through someone else's call.** What a person has taken out plus what they can take out now never goes down.
- **What has to work, works.** Leaving after the lock, paying back, handing in a signed message: a call that the README promises never fails.
- **Everyone can leave.** At the end all of them take out everything, in any order, and get what the books say.

Where the README says something else, the README wins. An emergency exit that gives up the rewards may lower them.

At least one rule has to compare with a number that you worked out yourself, for example that the only person in a pool earns the rate times the time. A rule that compares the contract with itself doesn't notice when everybody gets too little.

## 2. Write the people, then the rules

This file tests a staking pool. Keep its shape, and put in the calls and the promises of the contract you have in front of you.

```solidity
// test/security/PoolRules.t.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Test} from "forge-std/Test.sol";
import {Pool} from "../../src/Pool.sol";
import {Token} from "../mocks/Token.sol";

/// Everyone who can call the pool. The fuzzer picks a function and its numbers, again and again.
contract Everyone is Test {
    Pool pool;
    Token token;
    Token reward;
    address owner;
    address[4] people = [address(0xA1), address(0xB2), address(0xC3), address(0xBAD)];

    // Our own books, kept the way the README says. Never copy a number from the pool.
    mapping(address => uint256) public staked;
    mapping(address => uint256) public lockedUntil;
    mapping(address => uint256) public earned; // rewards taken out
    mapping(address => uint256) public best; // the most that earned + claimable has been
    uint256 public rate = 1e18;
    uint256 public handedOut; // rate times time
    string public stuck; // a call that had to work and failed

    constructor(Pool pool_, Token token_, Token reward_, address owner_) {
        (pool, token, reward, owner) = (pool_, token_, reward_, owner_);
    }

    modifier look() {
        _;
        for (uint256 i; i < people.length; ++i) {
            address p = people[i];
            uint256 sum = earned[p] + pool.claimable(p);
            if (sum > best[p]) best[p] = sum;
        }
    }

    function who(uint256 i) public view returns (address) {
        return people[i % people.length];
    }

    function stake(uint256 payer, uint256 forWhom, uint256 amount) external look {
        amount = bound(amount, 1, 1_000_000e18);
        token.mint(who(payer), amount);
        vm.prank(who(payer));
        token.approve(address(pool), amount);
        vm.prank(who(payer));
        pool.stake(who(forWhom), amount);
        staked[who(forWhom)] += amount;
        if (who(payer) == who(forWhom)) lockedUntil[who(payer)] = block.timestamp + 7 days;
    }

    function withdraw(uint256 i, uint256 amount) external look {
        address p = who(i);
        if (staked[p] == 0 || block.timestamp < lockedUntil[p]) return;
        amount = bound(amount, 1, staked[p]);
        vm.prank(p);
        try pool.withdraw(amount) {
            staked[p] -= amount;
        } catch {
            stuck = "can't withdraw after the lock";
        }
    }

    function claim(uint256 i) external look {
        uint256 before = reward.balanceOf(who(i));
        vm.prank(who(i));
        pool.claim();
        earned[who(i)] += reward.balanceOf(who(i)) - before;
    }

    function emergencyWithdraw(uint256 i) external look {
        address p = who(i);
        vm.prank(p);
        pool.emergencyWithdraw();
        staked[p] = 0;
        best[p] = earned[p]; // the README says that this exit gives up the rewards
    }

    function setRate(uint256 newRate) external look {
        rate = bound(newRate, 0, 1e18);
        vm.prank(owner);
        pool.setRate(rate);
    }

    function sendStraightToThePool(uint256 amount) external look {
        token.mint(address(pool), bound(amount, 1, 1_000_000e18));
    }

    function pass(uint256 time) external look {
        time = bound(time, 1 hours, 10 days);
        handedOut += rate * time;
        vm.warp(block.timestamp + time);
    }
}

contract PoolRules is Test {
    Everyone all;
    Pool pool;
    Token token = new Token();
    Token reward = new Token();

    function setUp() public {
        address owner = makeAddr("owner");
        pool = new Pool(token, reward, 1e18, owner);
        reward.mint(address(pool), 1e30);
        all = new Everyone(pool, token, reward, owner);
        targetContract(address(all));
    }

    function invariant_StakesAreAllThere() public view {
        uint256 sum;
        for (uint256 i; i < 4; ++i) {
            sum += all.staked(all.who(i));
        }
        assertEq(pool.totalStaked(), sum);
        assertGe(token.balanceOf(address(pool)), sum);
    }

    function invariant_RewardsAddUp() public view {
        uint256 sum;
        for (uint256 i; i < 4; ++i) {
            address p = all.who(i);
            uint256 now_ = all.earned(p) + pool.claimable(p);
            assertGe(now_ + 1e6, all.best(p)); // 1e6 wei for rounding
            sum += now_;
        }
        assertLe(sum, all.handedOut() + 1e6);
    }

    function invariant_NobodyIsStuck() public view {
        assertEq(all.stuck(), "");
    }

    /// The end of every run: all of them leave with their whole stake.
    function afterInvariant() public {
        vm.warp(block.timestamp + 365 days);
        for (uint256 i; i < 4; ++i) {
            address p = all.who(i);
            uint256 before = token.balanceOf(p);
            uint256 stake = all.staked(p);
            vm.prank(p);
            pool.withdraw(stake);
            assertEq(token.balanceOf(p) - before, stake);
        }
    }

    /// A number worked out by hand: one person alone gets the rate times the time.
    function test_OnePersonAloneEarnsEverything() public {
        all.stake(0, 0, 500e18);
        all.pass(10 days);
        assertApproxEqAbs(pool.claimable(all.who(0)), 10 days * 1e18, 1e6);
    }
}
```

What to keep when you change it:

- **Own books.** The numbers in `Everyone` come from the README and from what people paid in. Taken from the contract, they would repeat its mistakes.
- **Every function that can be called from outside** gets a function here, also the owner's and the ones on behalf of someone else. So does time.
- **The attacker is one of the people.** Give them what a stranger has: 1 wei for someone else's account, tokens sent straight to the contract, a signature that was used before, one key fewer than needed.
- **Several chains fit into one test.** Deploy the contract once for each chain and set `vm.chainId` before every call. [The list for bridges](real-bugs/bridges-and-cross-chain.md) has a file with three chains to copy.

What goes wrong most often:

- `vm.startPrank` stays on when the call after it reverts, and later calls fail for no reason. Use `vm.prank` before each call.
- A failed assert inside `Everyone` can go unheard. Foundry 1.7 counts it as one more call that reverted. Write the failure into a variable such as `stuck` and check that in an `invariant_` function.
- What an `invariant_` function changes is thrown away. Keep the books in `Everyone`.
- Without `targetContract`, the fuzzer also calls `mint` on the test token and breaks every rule.

## 3. Run it, and look at the table

    FOUNDRY_INVARIANT_RUNS=500 FOUNDRY_INVARIANT_DEPTH=100 forge test --match-path 'test/security/*'

That makes 50,000 calls, in seconds for a small contract. In Hardhat 3 it is `npx hardhat test solidity test/security/PoolRules.t.sol`, with `test: { solidity: { invariant: { runs: 500, depth: 100 } } }` in the config.

Foundry's table shows how often each function was called and how often that failed. A function that nearly always failed wasn't tested. Usual reasons: the amounts go over a limit, or time runs past the end of a sale in the first few calls. The opposite is harder to see: when time moves ten days at most, a sale that lasts two years never ends, and nothing that comes after it gets tried. Change the bounds and run again.

Then test the rules. In a copy of the project, take out a line that a rule depends on, such as the one that lowers a total, and run again. A rule that still holds isn't looking.

## 4. When a rule breaks

1. Suspect the test first. Go through the calls by hand and work out what the README promises at each one. Often the books missed something, such as a message that went through on the honest path.
2. Write the calls as a normal test with names and round numbers. That one goes into the report.
3. One bug hides the next. Fix it in the copy and run again until every rule holds. `afterInvariant` belongs to every rule: when it fails, Foundry 1.7 reports all of them as broken. Take it out for one run to see which ones break by themselves.

A rule that held says that these calls didn't break it. It doesn't say that no calls can.

## Hardhat 2, or no project at all

Hardhat 2 has no fuzzer, and a contract that was pasted into a chat has no project. [foundry-from-npm.md](foundry-from-npm.md) sets up Foundry for both in a few seconds, with nothing but npm, and the file above runs there as it is.

If the user of a Hardhat 2 project doesn't want another tool, write the same thing in JavaScript: the people and their books in an object, a loop of 2,000 random calls with a fixed seed, and the rules checked after each one.

If nothing can run, go through the rules by hand with three people and real numbers, and say in the report that no fuzzer ran.
