# Token sales, launches, airdrops and vesting: 51 real bugs

High and Critical findings from QuillAudits' public audit reports, found by QuillAudits' auditors and marked as fixed. Each line says what the code did and links to the report it comes from. All are High unless a line says Critical. The numbers in the headings are the causes in [checks.md](../checks.md).

## Answer these first

In brackets: how many of the 51 bugs the question is about.

1. Work out one purchase by hand for each payment token, with its decimals, the discount, the referral and an order that reaches into the next price tier. Does the contract charge the same? (12)
2. Walk one vesting schedule to its end: the first payment, a partial claim, the last month, the remainder of the division. Do the payments add up to what was bought? (10)
3. What happens to a schedule that is revoked, set twice, given to someone else, or starts on a strange date? (6)
4. Does the contract know which of its tokens are already promised to someone, and are they there? (5)
5. Where does the price come from, who can move it within one transaction, how old can it be, and can the buyer set a minimum? (4)
6. Which functions are for the team only, does each one check the caller, and is every check the right way round? (6)

## Rules for the fuzzer

A contract of this kind should keep these rules, unless its README says otherwise. [fuzzing.md](../fuzzing.md) shows how to turn them into a test. A broken rule is a suspicion, not yet a bug. In brackets: how many of the 51 bugs break the rule.

- One order costs the same as two halves, also across the end of a price tier and in every payment token, and no tier sells more than its size. (6)
- The price matches one that you worked out by hand, for one token, for a thousand and for the whole sale. (4)
- The tokens in the contract cover everything that is owed: to buyers, to referrers, to the team, and to other pools with the same token. (6)
- What someone has claimed plus what they can claim now never goes down: not through a claim, a second purchase, a move to another wallet, a cancellation or somebody else's call. (4)
- On any day the amount due matches the schedule that you worked out by hand, `claim` pays what the view shows, and before the first day both are zero. (7)
- At the end everyone has exactly what they bought, with one claim or many, and only a few wei are left. (5)
- After any mix of adding and removing, every stored list holds exactly the entries in your books, each one once. (3)
- A payment that moves nothing buys nothing. Try a token whose `transferFrom` returns false. (1)
- What is meant for the team fails for everybody else, and no stranger can stop the sale. (2)

## The bugs

### 1. Wrong amounts

- An if/else chain on the vesting month started with the smallest limit, `> 18`. Every month after 18 matched it, so the branches for later months never ran. ([report](https://www.quillaudits.com/leaderboard/anryton))
- A monthly release of `stake / 6` paid 6 x 16 = 96 of 100 tokens. The remainder of the division stayed in the contract. ([report](https://www.quillaudits.com/leaderboard/anryton))
- A vesting withdrawal paid out the same amount after month 7 as after month 42, the end of the schedule. ([report](https://www.quillaudits.com/leaderboard/anryton))
- An unlock over months 13 to 18 was right for months 13 to 17 and wrong for month 18. Test the last step of every schedule. ([report](https://www.quillaudits.com/leaderboard/anryton))
- The view that shows the matured amount and the function that pays it each did their own calculation, with very different results. ([report](https://www.quillaudits.com/leaderboard/anryton))
- Every referrer on levels two and three got the full percentage, where the level should have shared it. With ten people on each level, 100 tokens sold created 310 in rewards. ([report](https://www.quillaudits.com/leaderboard/dayvidende))
- A vesting schedule stored a larger last payment to cover the remainder of the division and never used it, so the remainder of every schedule stayed locked. ([report](https://www.quillaudits.com/leaderboard/dkloud))
- Payments in USDC and USDT, with 6 decimals, went through the same formula as WETH with 18, which is wrong by a factor of 1e12. ([report](https://www.quillaudits.com/leaderboard/drakkor))
- The discounted price was `price * discount / 100`. A 5% discount on 100 charged 5, where 95 was right. ([report](https://www.quillaudits.com/leaderboard/drakkor))
- `buy` charged the price of one token and minted as many as the buyer asked for. ([report](https://www.quillaudits.com/leaderboard/drakkor))
- The conversion of Uniswap v3's `sqrtPriceX96` into a rate got the scale wrong, and buyers had to pay many times the price. ([report](https://www.quillaudits.com/leaderboard/drakkor))
- USDC and USDT each had their own conversion formula, so the same purchase cost a different amount. ([report](https://www.quillaudits.com/leaderboard/drakkor))
- The rate was stored times 100 to allow for decimals, and the payout never divided by 100. Buyers got 100 times the tokens. ([report](https://www.quillaudits.com/leaderboard/foodriver))
- `withdraw` in a presale worked out what the user was owed and then transferred the contract's whole available balance. ([report](https://www.quillaudits.com/leaderboard/noma), [report](https://www.quillaudits.com/leaderboard/oikos))
- The allocation was divided before it was multiplied, and the part that got rounded off stayed in the vesting contract. ([report](https://www.quillaudits.com/leaderboard/ozolio))
- An order that spans two price tiers paid the old, lower price for everything, because the price was read once and not again for the new tier. ([report](https://www.quillaudits.com/leaderboard/quranium))

### 2. Records that fall out of date

- After a first partial withdrawal, the amount already paid was added up wrongly. The second withdrawal underflowed and the rest was stuck. ([report](https://www.quillaudits.com/leaderboard/anryton))
- Removing a chain from a multi-chain sale cleared its mapping entry but left it in the list. Added again, it was counted twice in the average. ([report](https://www.quillaudits.com/leaderboard/astra-dao-launchpad))
- The unlock of the founders' tokens didn't keep track of what had been unlocked before, so further calls could mint more than their share. ([report](https://www.quillaudits.com/leaderboard/cifd))
- The sale used `balanceOf(address(this))` as its stock, so it also sold the tokens it was holding for referrers. ([report](https://www.quillaudits.com/leaderboard/dayvidende))
- A second vesting schedule for the same person under the same index replaced the first one. ([report](https://www.quillaudits.com/leaderboard/nitrodome))
- When an order reached into the next price tier, the counter for that tier started at zero, and what the order had bought in it wasn't counted. ([report](https://www.quillaudits.com/leaderboard/quranium))
- One number added up a referrer's rewards in ETH, USDC and WBTC, which can't be paid out in any of them. ([report](https://www.quillaudits.com/leaderboard/quranium))
- One `revoked` flag covered every token in a vesting wallet. Sweeping an unwanted token out of it released all the others at once. ([report](https://www.quillaudits.com/leaderboard/tajir-chain))
- The comment said that `createAllocation` mints the tokens. It wrote a record and minted nothing. ([report](https://www.quillaudits.com/leaderboard/toyow/toyow-token-ttn-))
- Each claim lowered the allocation by everything released so far, where only this claim should have been taken off. ([report](https://www.quillaudits.com/leaderboard/toyow/toyow-token-ttn-))
- Shuffling a whitelist copied its last entry after deleting it. Some people lost their place, and the zero address got one. ([report](https://www.quillaudits.com/leaderboard/weeweepad))
- Removing an address moved the last entry into the gap and didn't update that entry's stored position, so later removals work on the wrong one. ([report](https://www.quillaudits.com/leaderboard/weeweepad))

### 3. Missing or weak rules

- The setters for the smallest and the largest investment each checked the new value against the wrong limit. ([report](https://www.quillaudits.com/leaderboard/defi-yeild-ido-token-vesting))
- Four admin functions required "locked" where their own comments said "only while not locked". ([report](https://www.quillaudits.com/leaderboard/drakkor))
- The checks used the stored `timeToWait` where the input `_timeToWait` was meant, so they looked at the old value. ([report](https://www.quillaudits.com/leaderboard/yolocab))

### 4. Denial of service

- When the owner revoked a vesting schedule, the buyer got what had vested so far. The rest, already paid for, stayed locked for good. ([report](https://www.quillaudits.com/leaderboard/astra-dao-launchpad))
- A launch went into recovery whenever its move to Uniswap v4 reverted, whatever the reason. A buyer who called from inside an unlocked PoolManager caused such a revert and froze a healthy launch. ([report](https://www.quillaudits.com/leaderboard/cracker/cracker-fun-launchpad))
- The referrer's cut was paid out before the buyer's tokens had come in, so the purchase failed whenever the contract was empty. ([report](https://www.quillaudits.com/leaderboard/quranium))
- The number of price tiers could be raised, but there was no way to give the new tiers a price or a size. ([report](https://www.quillaudits.com/leaderboard/quranium))

### 5. Access control

- Anyone could trigger another person's `claim`, at a moment that person didn't choose. ([report](https://www.quillaudits.com/leaderboard/dkloud))
- `pause`, `unpause` and the setters for the price, the discount and the whitelist had no check on the caller. ([report](https://www.quillaudits.com/leaderboard/drakkor))
- `kill` was open to everyone and couldn't be undone, and the state it required was already there right after the deployment. ([report](https://www.quillaudits.com/leaderboard/drakkor))

### 6. Price manipulation

- A sale converted payments with an oracle price and never looked at how old that price was. ([report](https://www.quillaudits.com/leaderboard/defi-yeild-ido-token-vesting))
- The sale price came straight from Uniswap v3's `slot0`, which a flash loan can move within one transaction. ([report](https://www.quillaudits.com/leaderboard/drakkor))
- The buyer passed in the address of the Uniswap factory that the price was read from. A fake factory can name any price. ([report](https://www.quillaudits.com/leaderboard/drakkor))
- The simple buy function passed zero as the minimum. When a price tier fills up before the purchase goes through, the buyer gets fewer tokens and no error. ([report](https://www.quillaudits.com/leaderboard/skytrade))

### 7. Centralization risk

- The start of a vesting schedule wasn't checked against today. With a date in the past, everything is unlocked at once. With milliseconds in place of seconds, nothing ever is. ([report](https://www.quillaudits.com/leaderboard/sl-labs))
- The owner could change who receives a vesting schedule at any time, and what the first person had earned but not claimed went to the new one. ([report](https://www.quillaudits.com/leaderboard/sl-labs))
- The release date of the team's tokens wasn't checked. With a date that is missing or too early, all of them could be claimed in the first quarter. ([report](https://www.quillaudits.com/leaderboard/web3aitool))

### 9. Setup and upgrades

- A vesting wallet had its own `initialize` with more inputs, and the inherited one stayed open beside it. Whoever called either of them first owned the wallet. ([report](https://www.quillaudits.com/leaderboard/tajir-chain))

### 10. Trusting outside contracts

- Airdrop pools for any token sat in one contract, and each pool was credited with `amount` even when the token charged a fee on transfers. Deposits and withdrawals in a second pool of the same token ate into the first pool. ([report](https://www.quillaudits.com/leaderboard/airlyft))
- A purchase called `transferFrom` without reading the result. With a token that returns false, buyers got new tokens without paying. ([report](https://www.quillaudits.com/leaderboard/foodriver))
