# NFTs, marketplaces, games and betting: 53 real bugs

High and Critical findings from QuillAudits' public audit reports, found by QuillAudits' auditors and marked as fixed. Each line says what the code did and links to the report it comes from. All are High unless a line says Critical. The numbers in the headings are the causes in [checks.md](../checks.md).

## Answer these first

In brackets: how many of the 53 bugs the question is about.

1. Add up what comes in and what goes out for every way to pay. Is each fee taken once, does the buyer get something for it, and is the rest given back? (9)
2. When an NFT is sold, burned, upgraded or moved by an operator, which records stay behind, and under whose name? (7)
3. What can a player, or the creator of a game, a market or a booking, choose freely, and does that decide who wins or what it costs? (6)
4. Which functions are meant for a random number service, a keeper or the owner, and is the caller checked? (3)
5. Can a listed NFT still change: claim its rewards, be withdrawn, or be moved by someone else? (3)
6. What does a signature from the team's server cover: the chain, the players, one use? (3)
7. Can one player's contract that refuses ETH, or a player who leaves, stop the round for everybody? (2)

## Rules for the fuzzer

A contract of this kind should keep these rules, unless its README says otherwise. [fuzzing.md](../fuzzing.md) shows how to turn them into a test. A broken rule is a suspicion, not yet a bug. In brackets: how many of the 53 bugs break the rule.

- The money that came in is what was paid out, plus the named fees, plus what is still owed. Nobody can take the part that is owed. (5)
- Whoever pays gets what they paid for or the money back, also when they pay a second time. (4)
- Every list, count and stored id agrees with `ownerOf` after each mint, transfer, sale and burn, also when an operator makes the call. (5)
- Every round, booking or bet can be finished and paid out, also when a player leaves, a contract refuses ETH, the NFT has a new owner, or the token returns nothing, as USDT does. (5)
- Whatever a player or buyer passes in, nobody pays less than the price, the house never pays more than its limit, and a bet placed after the payout wins nothing. (5)
- A stranger's call, or a call for another collection, never moves, sells or burns someone's NFT. (3)
- A listed NFT goes to the buyer or back to the seller, to nobody else, and with everything it had when it was listed. (2)
- Nobody gets past a limit per person, also not by calling back in while an NFT arrives. (2)
- A signature from the team's server works once, for one game and its players, on one chain. (3)
- What is meant for the team, a keeper or the random number service fails for everybody else. (3)

## The bugs

### 1. Wrong amounts

- Checkout burned the booking NFT from its first owner. The NFT could be sold, and then the burn failed and nobody could check out. ([report](https://www.quillaudits.com/leaderboard/buk-protocol))
- A partner's fee was a percentage of a percentage with a division by 10,000 in the middle. Multiply first, then divide once. ([report](https://www.quillaudits.com/leaderboard/greedyart))
- A game took its fee from the prize pool when the winner was drawn and once more when the round was closed. ([report](https://www.quillaudits.com/leaderboard/junky-ursas/junky-ursas-pvp))
- The way into a game that swaps ETH first accepted 95% of the entry fee, while the prize pool counted the full fee. ([report](https://www.quillaudits.com/leaderboard/junky-ursas/junky-ursas-pvp))
- The fee on a seller's gain was worked out from the price with a surcharge on top. The surcharge isn't a gain, so the fee was too high on every sale. ([report](https://www.quillaudits.com/leaderboard/lien-fi))
- An auction kept whatever a bidder sent and never gave back the part above what the bid needed. ([report](https://www.quillaudits.com/leaderboard/nfjlabs))
- Creating a market cost a fee, and whatever was sent on top of it was kept. ([report](https://www.quillaudits.com/leaderboard/vpop))

### 2. Records that fall out of date

- **Critical.** A second donation replaced the record of the first with `=`. NFTs still owed for the first one were lost. ([report](https://www.quillaudits.com/leaderboard/gigablocks))
- When an approved operator moved a token to another chain, the contract took it off the operator's list (`msg.sender`) and left it on the owner's. The token then existed on both chains. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- Burning an NFT didn't lower the count for its rarity. The cap was reached while fewer of them were left. ([report](https://www.quillaudits.com/leaderboard/hand-of-god/hand-of-god-v2))
- Minting up to ten NFTs in one call registered the certificate for the last id only. ([report](https://www.quillaudits.com/leaderboard/intotheverse))
- One avatar per person was the rule, and the mapping that remembers who has one was never written. ([report](https://www.quillaudits.com/leaderboard/intotheverse))
- A refund left the player in the list, and the length of the list decided if the game is full. Joining and taking a refund again and again kept everyone else out. ([report](https://www.quillaudits.com/leaderboard/junky-ursas/junky-ursas-pvp))
- Removing a subcollection burned every token between its first and last id, and some of those ids belong to other subcollections. ([report](https://www.quillaudits.com/leaderboard/quantelica))
- After the contract that pays the rewards was replaced, upgrading an NFT moved its share inside the new contract, where it had none. The rewards in the old one were lost. ([report](https://www.quillaudits.com/leaderboard/yolorekt))
- When an operator burned a token for its owner, the contract reset the operator's records (`msg.sender`) and not the owner's. ([report](https://www.quillaudits.com/leaderboard/yolorekt))
- The contract kept one token id for each user. Minting or receiving another NFT overwrote it, and the first one was forgotten. ([report](https://www.quillaudits.com/leaderboard/yolorekt))

### 3. Missing or weak rules

- **Critical.** One contract raised the price of an NFT with each sale, and a second contract sold the same NFT at a fixed price. Buyers used the cheaper one. ([report](https://www.quillaudits.com/leaderboard/gigablocks))
- **Critical.** The creator of a prediction market chose how long bets can be revealed. With five seconds, only the creator revealed in time and won the whole pool. ([report](https://www.quillaudits.com/leaderboard/vpop))
- **Critical.** A minimum bet of zero was taken as the sign of a members-only market, which splits the winnings evenly. Any creator could switch that on. ([report](https://www.quillaudits.com/leaderboard/vpop))
- A booking function took the price as an input and accepted zero, so rooms could be booked, and their NFTs minted and sold, for nothing. ([report](https://www.quillaudits.com/leaderboard/buk-protocol))
- The upgrade check `rarity <= 1` left out holders of the second highest level, who could never reach the top one. ([report](https://www.quillaudits.com/leaderboard/hand-of-god/hand-of-god-v2))
- A listed NFT could still claim its rewards and certificates. The seller could empty it right before the buyer's transaction. ([report](https://www.quillaudits.com/leaderboard/intotheverse))
- A game's marketplace accepted any NFT contract, so worthless copies, and NFTs that should stay with their owner, could be sold there. ([report](https://www.quillaudits.com/leaderboard/intotheverse))
- An NFT's level went up with every stake, however small and however soon after the last one, so it had no limit. ([report](https://www.quillaudits.com/leaderboard/intotheverse))
- Refunds were meant for the time after a deadline. The check used `>` where `<` was right, so they worked only before it. ([report](https://www.quillaudits.com/leaderboard/junky-ursas/junky-ursas-single-game))
- The player passed in the address of the token to bet with, and nothing compared it with a list. ([report](https://www.quillaudits.com/leaderboard/junky-ursas/junky-ursas-single-game))
- The minimum bet was compared with the total of all rounds, so the bet for each round could be far below it. ([report](https://www.quillaudits.com/leaderboard/junky-ursas/junky-ursas-single-game))
- A player could set one parameter of a coin flip game outside its range, which switched off the limit on the bet and won every round. ([report](https://www.quillaudits.com/leaderboard/junky-ursas/junky-ursas-single-game))
- `batchTransfer` and a special mint skipped the blacklist. ([report](https://www.quillaudits.com/leaderboard/quantelica))
- After the deadline, a claim still took its fee of 1 USDC and gave no NFT for it. ([report](https://www.quillaudits.com/leaderboard/yolorekt))
- The rewards of a round were split once, when the money was released, but bets stayed open. Later bets took rewards that belonged to others. ([report](https://www.quillaudits.com/leaderboard/yolorekt))

### 4. Denial of service

- Prizes and refunds were sent out in a loop. One player's contract that refuses ETH stopped the end of the game, the refunds and the next round. ([report](https://www.quillaudits.com/leaderboard/junky-ursas/junky-ursas-pvp))
- The marketplace called a function that only the pool's owner may call, so the call always failed. ([report](https://www.quillaudits.com/leaderboard/yearn-agonistic))
- The setter for the pool checked the stored address, which starts out as zero, where it should have checked the new one. It always failed. ([report](https://www.quillaudits.com/leaderboard/yearn-agonistic))
- For one kind of NFT, `buy` took the ETH and skipped the code that hands over the NFT. The money stayed in the marketplace, and only its admin could take it out. ([report](https://www.quillaudits.com/leaderboard/yearn-agonistic))

### 5. Access control

- **Critical.** `isApprovedOrOwner` said yes to every address on a list of registered tokens, for every token id. One bad entry on that list could move everybody's assets. ([report](https://www.quillaudits.com/leaderboard/continuumdao))
- Sellers approve the launchpad to move their shares, and the launchpad had an open function that moves them. Anyone could take listed shares without paying. ([report](https://www.quillaudits.com/leaderboard/pixl))
- The function that receives the random number, `fulfillRandomWords`, was open to everyone, so anyone could choose the result. ([report](https://www.quillaudits.com/leaderboard/quantelica))
- The function that sets the price, the mint limit and the wallet that receives the money had no check on the caller. ([report](https://www.quillaudits.com/leaderboard/studiokulture-astrochimpz-))
- `performUpkeep` was open to everyone at any time. Each call paid out rewards and knocked out a player, so anyone could end the game early. ([report](https://www.quillaudits.com/leaderboard/trg))

### 7. Centralization risk

- Whoever cancelled an auction got the NFT back, and the platform's owner could cancel too, also after the end. ([report](https://www.quillaudits.com/leaderboard/nfjlabs))
- `withdrawAdmin` let the admin take all ETH out of a pool, the part that belongs to others included. ([report](https://www.quillaudits.com/leaderboard/yearn-agonistic))
- An admin function could burn NFTs that belong to other people. ([report](https://www.quillaudits.com/leaderboard/yearn-agonistic))

### 8. Signature checks

- A game's signatures for opening boxes, merging and minting left out the chain id, so they worked on every chain the game runs on. ([report](https://www.quillaudits.com/leaderboard/spor))
- A signed cancellation named only a game's id, and two pairs of players can have the same id. It could cancel a game of someone else. ([report](https://www.quillaudits.com/leaderboard/sweet))
- A purchase needed a signature from the team's server, and the same signature worked again and again. ([report](https://www.quillaudits.com/leaderboard/weeweepad))

### 9. Setup and upgrades

- The constructor had an assignment the wrong way round, `_companyAddress = companyAddress`. The wallet stayed the zero address, and all income went there. ([report](https://www.quillaudits.com/leaderboard/weeweepad))

### 10. Trusting outside contracts

- `require(token.transfer(...))` fails with USDT, which returns nothing. With USDT as the payout currency, nobody could cash out. ([report](https://www.quillaudits.com/leaderboard/livaatverse))

### 12. Reentrancy

- A presale sent the NFT first, which calls the buyer's contract, and counted the purchase afterwards. A buyer could call back in and go past the limit. ([report](https://www.quillaudits.com/leaderboard/decrypt))

### Other

- A private key was in a test file of the public repository. ([report](https://www.quillaudits.com/leaderboard/yearn-agonistic))
