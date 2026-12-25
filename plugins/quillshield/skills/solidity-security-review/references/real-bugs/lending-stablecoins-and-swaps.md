# Lending, stablecoins, perps and swaps: 33 real bugs

High and Critical findings from QuillAudits' public audit reports, found by QuillAudits' auditors and marked as fixed. Each line says what the code did and links to the report it comes from. All are High unless a line says Critical. The numbers in the headings are the causes in [checks.md](../checks.md).

## Answer these first

In brackets: how many of the 33 bugs the question is about.

1. Follow one repayment, one liquidation and one withdrawal to the end. Who gets the tokens, how often, and where does the rest go? (6)
2. For every price: is it the price of the right token, how old can it be, and how many decimals does it have? (4)
3. Is the interest added before the debt is read, and which way is every amount rounded? (4)
4. What does the project that this code copies or calls do that is missing or looser here? Compare it with the original, line by line. (4)
5. Which values does the caller pass in, such as a deadline, a nonce or an amount to mint, and what are they compared with? (3)
6. Which lists can strangers make longer, and what stops working when one gets too long? (2)
7. What happens when a token's transfer returns false? (2)

## Rules for the fuzzer

A contract of this kind should keep these rules, unless its README says otherwise. [fuzzing.md](../fuzzing.md) shows how to turn them into a test. A broken rule is a suspicion, not yet a bug. In brackets: how many of the 33 bugs break the rule.

- In every call, what one side pays is what the other side gets plus the named fee, and nothing stays behind in a helper or a router. (4)
- Every coin that was minted has its collateral, also after a move from an old version. (2)
- An order, a request or a signature pays once. Another deadline or nonce doesn't bring it back. (3)
- The stored total is the sum of all debts, and every debt includes the interest up to this second. (2)
- Going in and out again never makes a profit, also for the first one in an empty market and after tokens were sent straight to it. (1)
- Everyone can repay and get the collateral back, and every expired or unsafe loan can be closed, also with hundreds of small positions and cancelled orders around. (3)
- The same trade with tokens of 6, 8 and 18 decimals comes out the same, down to the smallest amount. (3)
- With a token whose `transferFrom` returns false and moves nothing, nobody gets credit, goods or a discount. (2)
- With a price that is older than the limit, nobody can borrow, mint or liquidate. (2)

## The bugs

### 1. Wrong amounts

- Missing decimals made the collateral for small amounts of a stablecoin round to zero, and those purchases failed. ([report](https://www.quillaudits.com/leaderboard/erusd))
- A total started with the amount that the caller passed in, and the next step overwrote it with `=` where it should have added to it. ([report](https://www.quillaudits.com/leaderboard/iovlabs))
- When an NFT loan was accepted automatically, the borrowed tokens went to `msg.sender`, a contract, and not to the borrower. ([report](https://www.quillaudits.com/leaderboard/pawnspace))
- Shares were worked out with the token's own decimals. With fewer than 18, the division lost so much that dust stayed behind or the call failed. ([report](https://www.quillaudits.com/leaderboard/sirio-finance))
- The dollar amount of a liquidation was rounded on the way, so each liquidation left a little behind in the market. ([report](https://www.quillaudits.com/leaderboard/sirio-finance))
- A repayment took in the amount that the user named. The lending protocol used only what was owed, and the rest was never given back. ([report](https://www.quillaudits.com/leaderboard/torque))
- A helper paid the user, and the function around it paid the same amount again. ([report](https://www.quillaudits.com/leaderboard/zoth/zoth-v2))
- The amount to mint was worked out from the USDC that came in, and that USDC was then spent on the asset that should have been the collateral. ([report](https://www.quillaudits.com/leaderboard/zoth/zoth-v2))
- An early division cut a Chainlink price from 8 to 6 decimals, and later divisions made it worse. The minimum for the swap and the amount minted both came out too low. ([report](https://www.quillaudits.com/leaderboard/zoth/zoth-v2))

### 2. Records that fall out of date

- Withdrawing a sell order wasn't recorded anywhere, so the same order could be withdrawn until the escrow was empty. ([report](https://www.quillaudits.com/leaderboard/jelly-watt2trade))
- A liquidation read the debt without adding the interest since the last update. ([report](https://www.quillaudits.com/leaderboard/spheron/spheron-v2))

### 3. Missing or weak rules

- A fork of GMX V2 left out the upper limit on the execution fee, `validateAndCapExecutionFee`. What someone pays too much is refunded, which opened a way to take money out. ([report](https://www.quillaudits.com/leaderboard/quantara))
- The same fork checked two funding rate settings against one loose limit. The original has a separate one for each, hundreds of thousands of times stricter. ([report](https://www.quillaudits.com/leaderboard/quantara))
- Moving an old position to a new version of a stablecoin minted the amount that the caller wrote into the request. Nothing compared it with the old coins that were burned. ([report](https://www.quillaudits.com/leaderboard/zoth/zoth-v2))

### 4. Denial of service

- Withdrawing an order went through a list of cancellations that users can make as long as they like and that never shrinks, so it could run out of gas. ([report](https://www.quillaudits.com/leaderboard/jelly-watt2trade))
- The code used Uniswap v2 when the fee was zero, and every caller required a fee above zero. For a pair without a v3 pool, the swap failed. ([report](https://www.quillaudits.com/leaderboard/nex-labs/nex-labs-cross-chain))
- One number was read as a pool fee in one function and as "2 for v2, 3 for v3" in another, so the v2 branch never ran. ([report](https://www.quillaudits.com/leaderboard/nex-labs/nex-labs-defi-indices))
- The function that takes the collateral of expired loans sat behind a proxy that didn't expose it, so nobody could ever call it. ([report](https://www.quillaudits.com/leaderboard/noma))
- Borrowing and liquidating searched a list of all borrowers. Many tiny loans from many addresses could make that list too long to go through. ([report](https://www.quillaudits.com/leaderboard/sirio-finance))

### 6. Price manipulation

- A vault valued its perp positions with the price of the vault's own token where the market's index token belonged. ([report](https://www.quillaudits.com/leaderboard/bean-exchange))
- A lending market read Pyth with `getPriceUnsafe`, never looked at the publish time, and used fixed decimals where Pyth returns an exponent. ([report](https://www.quillaudits.com/leaderboard/blastway))
- In an empty lending market, tokens sent straight to the market contract raise its exchange rate, and the rounding on redeem then works for the attacker. The fix: mint a little when the market is created and leave it there. ([report](https://www.quillaudits.com/leaderboard/fringe-finance))
- The oracle's answer came with the time of its last update, and nothing compared it with a limit, so a price from months ago would have been accepted. ([report](https://www.quillaudits.com/leaderboard/sirio-finance))

### 8. Signature checks

- The deadline and the nonce were checked, but neither was part of the signed data. The caller could pass in a later date and the next nonce, and an old signature worked again. ([report](https://www.quillaudits.com/leaderboard/spheron/spheron-v2))

### 9. Setup and upgrades

- An `initialize` meant for the factory didn't check that the factory was calling. It sets the manager and other key addresses. ([report](https://www.quillaudits.com/leaderboard/erusd))
- The constructor of the implementation contract didn't call `_disableInitializers()`, so anyone could initialize it and take it over. ([report](https://www.quillaudits.com/leaderboard/iovlabs))

### 10. Trusting outside contracts

- `transferFrom` without SafeERC20 on a token that returns false: the buyer paid nothing, and the swap went ahead with fees the contract had collected from others. ([report](https://www.quillaudits.com/leaderboard/babydoge-deflationary-swap-and-multitoken-burn-portal))
- A discount for burning tokens never read what `transferFrom` returned. With a token that returns false, the discount came without a burn. ([report](https://www.quillaudits.com/leaderboard/babydoge-deflationary-swap-and-multitoken-burn-portal))
- A router kept trusted swap contracts in a cache that nobody could clear, and gave each of them an unlimited approval. ([report](https://www.quillaudits.com/leaderboard/nagafi))
- Interfaces written by hand declared functions that the real contracts don't have. Calls for positions went to GMX's order book while they live in its position router: everything compiled and every call failed. ([report](https://www.quillaudits.com/leaderboard/prepx))

### 12. Reentrancy

- A pool was compiled with an old Vyper version. Check the version of any Vyper code: in 0.2.15, 0.2.16 and 0.3.0 the reentrancy lock doesn't work across functions. ([report](https://www.quillaudits.com/leaderboard/eddy-finance))
