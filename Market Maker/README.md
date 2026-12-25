# Market-making simulator

**Question:** can a market maker that can’t see the true value learn it from customer orders?

## How it works
- The true value moves up or down by 1 each turn, for 1,000 turns.
- The shopkeeper quotes a buy and sell price around its guess.
- Customers have a noisy opinion (true value ± 5) and trade if the price looks good to them.
- After a customer wants to buy, the guess rises by `learn`, after a sell, it falls.
- Inventory is limited to ±10, and quotes skew against the stock held, this is to manage risk.

## Result
Average final profit over 500 runs (spread 2, skew 0.3, seed 1):

| learn | average profit |
|---|---|
| 0 | 45 |
| 0.5 | 390 |
| 1 | 449 |
| 3 | 65 |

Never updating leaves quotes incorrect for the market, updating too much overreacts to single customers.

## Limits
- A made up market: results apply only to these settings.
- No competitors, one item per trade, no fees.
- No informed traders in this version (next step).
- The guess update is a simple rule inspired by the Glosten-Milgrom idea, not the full model.

