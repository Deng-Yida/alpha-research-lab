# Why the highest Sharpe ratio failed a portfolio check

[Alpha Research Lab](../README.md) · Study 04 · US equities

**Finding.** The strongest headline Sharpe ratio in this study belonged to a portfolio that struggled in the more liquid subset of stocks. Giving less influence to thinly traded names lowered the overall Sharpe ratio but improved performance in that subset. The revised candidate passed the platform’s pre-submission checks and was submitted for evaluation.

## Could options add information to a closing discount?

[Study 03](02-03-selloffs-and-closing-prices.md) examined whether stocks that close below the day’s volume-weighted average price subsequently rebound. A discount can reflect temporary selling, but it can also follow news that makes the stock less valuable.

I explored a second source of information. Implied volatility is the volatility implied by an option’s price under a pricing model. Comparing calls and puts on the same stock at a matched horizon can reveal differences in relative pricing. Demand for protection, stale quotes, financing costs and model assumptions can all affect that comparison. The gap alone cannot tell me which traders were buying or why.

I compared the options and price signals separately, then combined their cross-sectional rankings. We fixed the relative weights before evaluating the combination. This made it possible to ask whether the combined portfolio improved on either component without fitting weights to the backtest.

## Seven experiments and what changed

| Experiment | Question | What I learned |
|---|---|---|
| Options alone | Did the options measure carry information on its own? | The simulated portfolio earned positive returns in each development year. |
| Combined rankings | Did the second signal complement the closing discount? | Training performance improved, but one day breached the single-stock weight limit. |
| Neutral missing observations | Could the price signal remain usable when an option observation was missing? | The portfolio passed the weight check but fell short in the more liquid subset. |
| Tighter position setting | Could a portfolio setting alone fix the original concentration problem? | The same day still breached the weight limit. |
| Short allowance for a missing quote | Could a recent options observation bridge a brief gap? | Weight distribution passed. The liquid-stock result still fell short, and an older observation could be stale. |
| Volatility scaling | Would adjusting the price move for each stock’s usual variability help? | The overall Sharpe ratio improved, while performance in the liquid subset remained insufficient. |
| Liquidity adjustment | Would reducing exposure to less actively traded names help? | The portfolio passed the checks, including the liquid-stock and overlap tests. |

## Why the final comparison mattered

For the last experiment I returned to the short-gap version. I reduced the influence of less liquid stocks on both sides of the portfolio. Recent dollar trading volume was a rough proxy for how readily a stock could be traded. That adjustment can also favour larger companies.

The more liquid subset’s Sharpe ratio rose. Its required threshold also fell as the overall Sharpe ratio declined. Both changes contributed to the pass. I would have missed that distinction if I had recorded only the pass or fail label.

The concentration failure raised a separate question. The annual holdings counts had looked broad, but one day was enough to breach the limit. Missing observations were a possible explanation. I could not confirm the cause from aggregate results alone.

## What the submission establishes

The platform confirmed receipt after the candidate cleared its historical checks. I have no independent forward result to report here.

I chose the first combined candidate using the development sample, then made further revisions in response to full-sample checks. The reserved year was also familiar from earlier work. Performance was weaker in that year, and the revisions mean it cannot serve as an independent test. I treat this as exploratory research.

For the next study I would monitor daily coverage, maximum position weight and liquidity exposure during development. I would reserve fresh dates for evaluation and model trading costs and stock borrowing explicitly.

*Research process.* I developed the questions with an AI assistant that proposed variants, ran simulations under my direction and helped analyse and document the results. This report summarises an external simulation study.

[Previous studies](02-03-selloffs-and-closing-prices.md) · [Back to the journal](../README.md)
