# Staking, farming and rewards: 24 real bugs

High and Critical findings from QuillAudits' public audit reports, found by QuillAudits' auditors and marked as fixed. Each line says what the code did and links to the report it comes from. All are High unless a line says Critical. The numbers in the headings are the causes in [checks.md](../checks.md).

## Answer these first

In brackets: how many of the 24 bugs the question is about.

1. On every path that changes a stake (a first and a second deposit, a partial and a full withdrawal, the emergency exit, a referral), is the reward up to now worked out with the old balance, and is `rewardDebt` or the snapshot written right after, with the new one? (7)
2. When a rate, the reward token or the number of pools changes, what happens to the time before the change? (3)
3. What can a stranger do to someone else's stake: add to it, reorder the list it is in, start a payout, change an address? (4)
4. Can everyone get out, also after a limit was lowered, after a deadline, or when the next person in line is a contract that refuses ETH? (5)
5. Is a yearly rate paid per year, and is every reward token paid from its own variable? (3)

## Rules for the fuzzer

A contract of this kind should keep these rules, unless its README says otherwise. [fuzzing.md](../fuzzing.md) shows how to turn them into a test. A broken rule is a suspicion, not yet a bug. In brackets: how many of the 24 bugs break the rule.

- The sum of all stakes in your books is the stored total, also after an emergency exit. (1)
- What someone has claimed plus what they can claim now never goes down: not through time, a new rate, a new reward token, a withdrawal or somebody else's call. (4)
- All rewards together, claimed and claimable, are never more than the rate times the time, and the only person in the pool gets exactly that. With two reward tokens this holds for each of them. (8)
- When the lock is over, everyone can leave with the whole stake and the rewards, in any order. Try it after a partial withdrawal, after a limit was lowered, and with someone in the queue whose contract refuses ETH. (5)
- Somebody else's call never changes when a person may leave or what leaving costs them. (2)
- What is meant for the team fails for everybody else. (2)

## The bugs

### 1. Wrong amounts

- Each new pool added its points to the global `rewardsPerSecond`, so the total paid out grew with every pool. ([report](https://www.quillaudits.com/leaderboard/grq/grq-v1))
- A rate of 8% a year was paid in full for every lock of 60 days. ([report](https://www.quillaudits.com/leaderboard/pixl))
- A farm with two reward tokens mixed up its two variables. One amount overwrote the other, and the wrong one was sent. ([report](https://www.quillaudits.com/leaderboard/voltage-finance-v3))

### 2. Records that fall out of date

- **Critical.** Adding to a stake raised its weight for past periods that hadn't been paid out yet, so the new tokens earned old rewards. ([report](https://www.quillaudits.com/leaderboard/yieldra))
- A referrer got reward shares without a reward snapshot. With the snapshot at zero, they could claim the rewards of the whole past at once. ([report](https://www.quillaudits.com/leaderboard/carpediem-pension))
- Changing the reward token took out the old token's whole balance. Rewards earned before the change were still worked out with the old rates and now owed in the new token. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- `rewardDebt` was worked out before the withdrawn amount was taken off. After a partial withdrawal, the next claim underflowed. ([report](https://www.quillaudits.com/leaderboard/grq/grq-v2))
- `emergencyWithdraw` didn't lower the pool's total stake, so everyone else's rewards were worked out with a total that was too high. ([report](https://www.quillaudits.com/leaderboard/grq/grq-v2))
- On a second deposit, `rewardDebt` was worked out with the old amount, so the new stake earned rewards from before it came in. ([report](https://www.quillaudits.com/leaderboard/grq/grq-v2))
- A new reward rate also applied to the past. After 7 days at 2 per second and 7 days at 1, a claim paid 14 days at 1. ([report](https://www.quillaudits.com/leaderboard/hand-of-god/hand-of-god-v1))
- `unstake(index)` took a position in a list, and a cleanup function that anyone may call moved the entries. A user's call could hit a different stake and cost them the early exit penalty. ([report](https://www.quillaudits.com/leaderboard/heyelsa-ai/heyelsa-staking))
- Withdrawing set the balance to zero, and claiming needed a balance. Whoever withdrew first lost the rewards they had earned. ([report](https://www.quillaudits.com/leaderboard/vaulty-goal-vault-and-time-vault))
- A deposit added up the pending reward, and an automatic payout in the same call added it up once more, because `rewardDebt` was written only at the end. ([report](https://www.quillaudits.com/leaderboard/womofi))

### 3. Missing or weak rules

- Interest could only be withdrawn in the first seven days. After that the function returned zero, and the interest was stuck. ([report](https://www.quillaudits.com/leaderboard/techbank))
- Nothing made sure that the penalty for leaving early had been set. Without it, leaving early costs nothing. ([report](https://www.quillaudits.com/leaderboard/zoth/zoth-v1))

### 4. Denial of service

- `unStake` burned from a different token than the one people had staked, so nobody could unstake. ([report](https://www.quillaudits.com/leaderboard/gamr))
- Every call also paid the next person in a queue. A contract that refuses ETH at the front of the queue froze the whole vault. ([report](https://www.quillaudits.com/leaderboard/memeswap/memeswap-v1))
- The check that says a queue can move and the subtraction that moves it didn't match. A user could bring about a state in which it underflows for good. ([report](https://www.quillaudits.com/leaderboard/memeswap/memeswap-v1))
- A limit on outgoing transfers could be set lower than what someone had already staked. That person could never unstake. ([report](https://www.quillaudits.com/leaderboard/see-x))

### 5. Access control

- `distributeRewards` was meant for the team only and had no check on the caller. ([report](https://www.quillaudits.com/leaderboard/bigwater))
- The setter for the staking contract's address had no check on the caller. Anyone could point it elsewhere and cut off the rewards. ([report](https://www.quillaudits.com/leaderboard/trg))
- Anyone could stake 1 wei for someone else, and each stake started that person's waiting time again. ([report](https://www.quillaudits.com/leaderboard/weeweepad))

### 6. Price manipulation

- Claiming a reward swapped part of it into another token, and the user had no way to set a minimum. ([report](https://www.quillaudits.com/leaderboard/intotheverse))
