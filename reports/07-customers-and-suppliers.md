# Do suppliers react late to news about their customers?

[Alpha Research Lab](../README.md) · Study 07 · US equities

Suppose a major chipmaker falls sharply while a company that supplies its equipment barely moves. Has the market overlooked a drop in future orders? Or did the chipmaker fall for a reason that leaves its suppliers untouched?

I started with that question and ended up with two separate findings. **I could generate a seemingly strong customer signal even when every recorded customer return was zero.** A later strategy passed the platform’s historical checks and is active for evaluation. That strategy uses no customer data, so the original question remains open.

## A stock moving with a customer is only the starting point

I had an average stock return for each supplier’s reported customers. I could not see what fraction of revenue came from a particular customer. That matters because two companies with the same customer can have very different amounts at stake.

I compared suppliers within subindustries and delayed trades by one session. I first looked for suppliers that had historically moved with their customers but had only partly followed a recent move. The five-session catch-up strategy lost money during development. Shortening the horizon to one session increased trading sharply. Giving more weight to smaller suppliers also failed to help.

I then asked a more direct question. Did customer returns on one day predict supplier returns the next? The initial relationship was weak. Focusing on unusually large moves improved simulated returns, but the worst peak-to-trough loss grew. Allowing for broad market moves helped. The results looked stronger still when I compared the customer basket with the **supplier’s industry**. I did not have a benchmark built from the customers’ own industries.

## The most useful result came from a zero

Consider an illustrative day when a supplier’s industry rises 2%.

| Customer basket return | Return relative to the supplier’s industry | Possible interpretation |
|---|---:|---|
| +3% | +1 percentage point | Customers rose faster than the industry. |
| 0% on a single day | −2 percentage points | Customers may genuinely have been flat. |
| 0% throughout the available history | −2 percentage points | The industry alone can generate the apparent weakness. Check coverage. |

The last two rows give the same answer today. Their histories tell very different stories. If the customer series always reads zero, the relative measure simply moves in the opposite direction to the industry. A profitable backtest could then be picking up an industry reversal.

I used separate counting runs to estimate how often this happened. In the industry comparison, roughly half of the fresh scores involved a customer history that was zero on every observation used. These estimates came from reported position counts. They tell me little about the share of capital or profit involved. A separate warning about the units of the two return fields also remained unresolved.

## Did customer data earn a place in the model?

For the first comparison, I required reported customer links, complete observations and some movement in the customer history. I used the same eligible companies on both sides of that comparison. Later, I also tested whether customer information could improve a broader portfolio where stocks without customer data kept their original scores.

| Test | What I learned over the four development years |
|---|---|
| Compare customer information with an industry-only signal | The customer version did better overall, but earned more in only two years. |
| Combine the signals and give less weight to the more volatile one | The simple blend improved on both components. Adjusting the weights for volatility added little when both versions used the same data requirements. |
| Reduce turnover, the amount of the portfolio traded each day | Limiting daily score changes preserved more return than extending the averaging window. The gain in efficiency came with a lower Sharpe ratio, leaving the overall fitness score essentially unchanged from the original. |
| Add customer performance to a short-term supplier reversal | The portfolio traded more and earned less. |
| Let customers adjust only the size of a price and options trade | The adjustment reduced drawdown slightly and gave up a little return. I kept the simpler version for validation. |

Better coverage made the comparison easier to interpret. It may also have favoured firms with more continuous reporting. I would want dated customer links, revenue exposure and evidence about the cause of each shock before drawing a conclusion about a particular supplier.

## A separate result about diversification

The price and options portfolio looked promising in development. It then failed a **self-correlation** check. Its simulated gains and losses moved too closely with an earlier [reversal strategy](01-volume-and-reversals.md). A different set of inputs had produced a familiar trade.

I explored two other ways to interpret options prices. Recent earnings news produced too little return for the amount traded. Operating cash flow relative to market value gave a slower-moving valuation measure, but its portfolio lost money in the first two development years.

I then tested whether valuation could complement the short-term price and options information. The combined portfolio traded less, and its gains and losses tracked earlier submissions less closely. There was a cost. Compared with the price and options portfolio, risk-adjusted performance fell and the largest drawdown grew. The combined candidate passed the historical checks and was submitted for evaluation.

## What I would do next

The reserved year delivered about half the annualised return seen in development, with little change in turnover. Much of the development result came from the final two years. I had tested several related ideas over the same dates, and the reserved year had already appeared in earlier studies. A results list also exposed some combined figures before I opened the full validation view. I treat this as exploratory evidence.

I would leave the submitted rule unchanged and measure it on new dates. I would track profit per dollar traded alongside realistic execution and borrowing costs, which I did not model separately here. The original question about customer news deserves its own test with better relationship data.

*Research process.* I proposed the customer and supplier hypothesis and authorised the simulations and submission. An AI assistant helped design comparisons, run simulations, check the results and write this account.

[Previous study](06-earnings-and-coverage.md) · [Back to the journal](../README.md)
