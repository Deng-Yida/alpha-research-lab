# When a stronger close leaves fewer stocks to trade

[Alpha Research Lab](../README.md) · Studies 02 and 03 · US equities

**Finding.** After a sharp sell-off, requiring a recovery before the close left the simulated portfolio with very few long positions. Giving partial credit for a recovery brought back much of the diversification. The simpler strategy that ignored closing location still had the best risk-adjusted performance of the three.

## Study 02 · When does the rebound happen?

My starting point was a question about panic selling. If investors sell because they need cash, some of the price decline might reverse once the pressure eases. If new information has changed the value of the company, the lower price might persist.

I used unusually large declines relative to each stock’s recent volatility to identify sell-offs. I also examined whether trading activity during market stress helped distinguish the two stories. An aggregate of individual stocks’ implied volatilities served as a stress indicator. It can move differently from an index volatility measure. The simulations did not identify why anyone sold.

### A control for missing information

I expected profitable companies to recover more reliably. Requiring positive profitability hurt the aggregate result, but the rule also excluded companies whose accounting data was missing. That left two possible explanations.

I ran a control that required the same accounting measure to be available regardless of its sign. The portfolio changed much more when I also required profitability. This weakened the case for the positive-profitability screen in this particular strategy. It left open how similar stocks with different profitability levels behaved after individual sell-offs.

### The same loss can hide different trading days

Imagine two hypothetical stocks that both fell from $100 to $95.

| Stock | Daily low | Daily high | Close | What the close tells us |
|---|---:|---:|---:|---|
| A | $90 | $98 | $95 | It recovered much of the drop from the low. |
| B | $94 | $98 | $95 | It finished near the bottom of its range. |

I asked whether a stronger close would predict a larger rebound in the next trading sessions. Each version kept the other entry conditions fixed.

| Treatment of closing location | Observation |
|---|---|
| Ignore it | This gave the strongest risk-adjusted result of the three. |
| Require an upper-half close | The portfolio held very few long positions and experienced a severe drawdown. |
| Score the full range gradually | Many more stocks participated, but performance still lagged the simpler comparison. |

The result depended on the baseline. A gradual score looked successful compared with a strict cutoff. Compared with leaving closing location out, it added risk and reduced returns. I set it aside.

There was also a timing issue. Stock A’s recovery from $90 to $95 happened before I could observe the closing price. A strategy using that close could only benefit from what happened next.

## Study 03 · How long might price pressure last?

I started a separate study across a broader set of stocks. I compared the close with the volume-weighted average price, or VWAP. This is the average price of the day’s trades, with larger trades receiving more weight. A close below VWAP could indicate temporary selling pressure. Adverse news could also justify the discount.

I first averaged several days of relative scores. The simulator then smoothed them again when constructing positions. Removing one layer of smoothing improved risk-adjusted returns in the training sample, but it increased turnover. Slowing the portfolio adjustment reduced turnover and improved the return per dollar traded, while giving up some overall return.

## Research decision

Neither study led to a submission. Performance varied across years, and a small change in trading costs could matter when each dollar traded earns a narrow margin. I did not separately model spreads, market impact or borrowing costs.

These experiments used the same development years repeatedly. I kept the reserved year closed for these runs, although I had seen those dates during [Study 01](01-volume-and-reversals.md). The next question was whether options prices could provide information beyond the closing discount.

[Continue to Study 04](04-options-and-liquidity.md) · [Back to the journal](../README.md)
