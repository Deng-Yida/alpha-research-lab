# When should a stock catch up with its peers?

[Alpha Research Lab](../README.md) · Study 05 · US equities

Imagine Visa falls while Mastercard holds steady. A temporary wave of selling could open a gap that soon closes. A loss of market share could leave Visa worth less for a long time. What information would help me tell those stories apart?

I ran **16 simulations**. The biggest improvement early on came from asking how unusual each move was for that company. The final decision was harder. Adding earnings news made the portfolio behave less like a previous submission, but it also weakened performance in the reserved year.

## From two companies to a portfolio

I started with a pairs-trading idea. To test it across many companies, I ranked recent returns and built a long–short portfolio that balanced exposure within each subindustry. This changed the question. The simulations tested whether laggards subsequently outperformed other stocks. They left open whether a particular pair has a stable price relationship.

Imagine two stocks both fall 4% over the same interval. One usually moves by about 2%, measured by the historical standard deviation of returns over that interval. The other usually moves by about 8%. The first decline is twice its usual scale and the second is half its usual scale. A rank based on the size of the fall alone would treat them as tied.

## What the experiments taught me

The comparisons below use the same four development years. Each row counts the portfolios simulated, including alternatives that I discarded.

| Question | Runs | Observation |
|---|---:|---|
| Does it matter who gets ranked together? | 2 | Ranking within subindustries and ranking across the market produced similar Sharpe ratios. Both portfolios still balanced subindustry exposure. |
| Does an unusually large move matter more? | 1 | Scaling by each stock’s past variability improved risk-adjusted performance and reduced drawdown in every development year. |
| Should I give profitable firms more weight? | 1 | A gradual profitability adjustment helped performance, but the largest peak-to-trough loss grew. |
| Would the liquidity adjustment from [Study 04](04-options-and-liquidity.md) transfer? | 1 | Trading fell slightly. Returns and profit per dollar traded fell in every year. |
| Does cash support reported earnings? | 1 | I removed the liquidity adjustment and added a measure of cash generation. Drawdown fell with little change in return. I kept this version as a benchmark. |
| Does the distance behind peers matter? | 2 | Scoring the size of the gap weakened results. Matching stocks with similar declines produced very high turnover. Several design choices changed together, so I could not isolate the cause. |
| Does a stronger balance sheet help? | 1 | Favouring companies with more cash relative to debt reduced returns. Financial resilience and a quick price rebound are different outcomes. |
| Which end of the ranking carries more information? | 2 | The negative scores produced higher returns against their hedge, with deeper drawdowns. Both portfolios held longs and shorts, so this could not tell me how much the original short positions earned. |
| Can slower trading improve efficiency? | 2 | More smoothing raised profit per dollar traded but reduced annual return. The overall score barely changed. |
| How recent should the price move be? | 2 | The shorter window beat the longer one. Much of its advantage over the benchmark came from a single year. |
| Can earnings news distinguish similar declines? | 1 | News reduced overlap with an earlier strategy. It also lowered the combined historical score and weakened the reserved-year result. |

## Three decisions after looking at the reserved year

The platform’s fitness score combines risk-adjusted performance, return and turnover. Its self-correlation check compares how a candidate’s simulated gains and losses move with those of earlier submissions.

1. **Cash generation.** The benchmark cleared the fitness threshold in development. Once the reserved year was included, it fell short.
2. **Shorter price window.** This version cleared the combined fitness threshold. Its gains and losses still tracked an earlier reversal strategy too closely.
3. **Earnings news.** The final version passed all historical checks. I submitted it for evaluation. It had become more distinct, but I had also given up some performance. The experiment cannot establish whether news added predictive information or simply introduced noise.

## What I would change next time

I examined the same dates across many variants and used feedback from the reserved year to guide later work. Counting each simulation as another independent confirmation would overstate the evidence. I have no forward result to report.

Next time I would fix the comparison and decision rule before opening fresh data. I would check when accounting and news observations became available, verify the platform’s averaging convention on a small example and estimate trading and borrowing costs. One question remains worth testing on unseen dates. Among stocks with similarly unusual declines, does unfavourable earnings coverage actually predict a weaker recovery?

*Research process.* I developed the questions with an AI assistant that helped design and run the simulations under my direction, analyse the results and write this account. This study used an external simulator.

[Previous study](04-options-and-liquidity.md) · [Back to the journal](../README.md)
