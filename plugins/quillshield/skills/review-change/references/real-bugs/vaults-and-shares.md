# Vaults, funds and anything with shares: 29 real bugs

High and Critical findings from QuillAudits' public audit reports, found by QuillAudits' auditors and marked as fixed. Each line says what the code did and links to the report it comes from. All are High unless a line says Critical. The numbers in the headings are the causes in [checks.md](../checks.md).

## Answer these first

In brackets: how many of the 29 bugs the question is about.

1. What is one share worth right after a deposit, a direct transfer, a payout or a harvest? Can somebody step in just before and leave just after? (6)
2. Can everyone leave in every state: paused, after the emergency exit, with a queue, or when someone redeems for them with an allowance? (6)
3. Does `totalAssets` count only what belongs to the people who hold shares, without fees that nobody has collected yet? (3)
4. Does every amount and every limit fit an asset with 6 decimals as well as one with 18? (3)
5. Who may mint shares, trade the assets or take them out? (4)
6. Is a lockup or a limit tied to the shares or only to an address? What does a tiny transfer from a stranger do to it? (2)

## The bugs

### 1. Wrong amounts

- **Critical.** The lowest minimum deposit that could be set was the constant `1 ether`. For a token with 6 decimals that is a trillion tokens, so nobody could ever deposit. ([report](https://www.quillaudits.com/leaderboard/bloquo-vault))
- Uniswap writes a 0.3% fee as 3000. The same number went into a formula in basis points, where 3000 is 30%. ([report](https://www.quillaudits.com/leaderboard/nex-labs/nex-labs-cross-chain))
- Pool shares have 18 decimals and USDC has 6. Paying in 5 USDC gave 0.000000000005 shares. ([report](https://www.quillaudits.com/leaderboard/yolorekt))

### 2. Records that fall out of date

- **Critical.** A strategy's uncollected fees lay in the same balance as the deposits. The next deposit staked them and added them to `totalAssets`, so early withdrawers got too much and the last ones would find too little. ([report](https://www.quillaudits.com/leaderboard/raga-finance))
- Shares were priced with the stored reserve, which was updated only afterwards. Yield that had just come in went to the newest depositor, who could use a flash loan. ([report](https://www.quillaudits.com/leaderboard/alvara))
- Profit was booked in one step when the team called `divest`. Whoever deposited right before that call took a share of gains they had no part in. ([report](https://www.quillaudits.com/leaderboard/bloquo-vault))
- Newly minted vault tokens were added to the user's total and then added once more when the average rate was worked out. ([report](https://www.quillaudits.com/leaderboard/junky-ursas/junky-ursas-service))
- Shares were burned as soon as a redemption was requested, and the payout still needed a step by the team. If that step never came, the user had neither shares nor money. ([report](https://www.quillaudits.com/leaderboard/maicrotrader))
- The emergency exit moved a strategy's whole balance to the vault, and with it the fees that belonged to the treasury. ([report](https://www.quillaudits.com/leaderboard/raga-finance))

### 3. Missing or weak rules

- `deposit()` worked without any ETH and still emitted its event, which misleads everything that reads the logs. ([report](https://www.quillaudits.com/leaderboard/cifd))
- The lockup was tied to the address that made the deposit. Sending the shares to a fresh address and withdrawing from there skipped it. ([report](https://www.quillaudits.com/leaderboard/huddle01-lst))
- ETH deposits had to match `amount` exactly, so a deposit with a little extra to cover a fee failed. ([report](https://www.quillaudits.com/leaderboard/junky-ursas/junky-ursas-service))
- Anyone could make the first deposit, also one of zero. A flag then said that shares exist, and every later deposit divided by zero. ([report](https://www.quillaudits.com/leaderboard/yolorekt))

### 4. Denial of service

- **Critical.** Transfers filled the same list as deposits, and the list had a limit per user. A stranger could send tiny amounts until the victim couldn't deposit any more. ([report](https://www.quillaudits.com/leaderboard/huddle01-lst))
- **Critical.** Withdrawals waiting in the queue were subtracted from the money available for withdrawals, so nobody could claim. ([report](https://www.quillaudits.com/leaderboard/huddle01-lst))
- `redeem` divided by the caller's own balance to work out a fee. Someone who redeems for the owner with an allowance holds no shares, so it always reverted. ([report](https://www.quillaudits.com/leaderboard/cybro/cybro-v2))
- Automatic rebalancing redeemed from every pool and swapped the result. One pool that returned zero made the swap revert, and with it the whole rebalance. ([report](https://www.quillaudits.com/leaderboard/cybro/cybro-v3))
- `panic` required "not paused" and called a function that requires "paused", so it could never run. ([report](https://www.quillaudits.com/leaderboard/raga-finance))
- After the emergency exit the money lay in the vault, but `withdraw` only paid out what the strategy sends back, so users got nothing. ([report](https://www.quillaudits.com/leaderboard/raga-finance))

### 5. Access control

- `mint` and `burn` on the pair contract behind a basket token were open to everyone. Whatever was sent in and not used in the same transaction could be taken. ([report](https://www.quillaudits.com/leaderboard/alvara))
- Anyone could call a basket token's `rebalance` and trade its assets for worthless tokens. ([report](https://www.quillaudits.com/leaderboard/alvara))

### 6. Price manipulation

- **Critical.** The first depositor into a liquid staking token could push up the share price so far that the next deposits got zero shares. ([report](https://www.quillaudits.com/leaderboard/huddle01-lst))
- The first-deposit attack also works later: after a profit, an investor redeemed all but one share, which left one very expensive share, and the next deposits were rounded in their favor. ([report](https://www.quillaudits.com/leaderboard/bloquo-vault))
- Shares were priced with the pool's token balance, so tokens sent straight to the contract changed the price for the next depositor. ([report](https://www.quillaudits.com/leaderboard/landshare))
- Anyone could trigger the payout that raises the vault's value. Depositing, triggering and withdrawing in one transaction took the gain from everyone else. ([report](https://www.quillaudits.com/leaderboard/poly-fund))

### 7. Centralization risk

- `emergencyWithdraw(token, amount)` let the owner take all deposits at any time, with no condition and no delay. ([report](https://www.quillaudits.com/leaderboard/huddle01-lst))
- The minter role could mint pool shares without paying anything in, which broke the fixed rate between shares and tokens. ([report](https://www.quillaudits.com/leaderboard/yolorekt))

### 10. Trusting outside contracts

- USDC transfers went without SafeERC20 and without a look at the result. The token can be upgraded, so how it behaves can change. ([report](https://www.quillaudits.com/leaderboard/yolorekt))
