# Do improving earnings predict better stock returns?

[Alpha Research Lab](../README.md) · Study 06 · US equities · 2019–2022

**I retired this idea without submitting it.** My first earnings screen held so few stocks that I wondered whether I was really testing the question. Changing how I identified reports gave me a much broader portfolio. Risk-adjusted performance barely changed, trading increased and the largest drawdown grew.

## The question changed when I changed the clock

I started with companies growing sales exceptionally quickly. I compared their sales, profit and operating cash flow growth with industry peers. The portfolio lost money in three of four development years. Reversing the positions turned the loss into a gain. I had already seen the answer before choosing the direction, so I counted that run as a check on the mechanics.

I then narrowed the question to earnings per share (EPS). There were two ways to trade the idea, each with a different information set.

| Entry | What I could know | Question |
|---|---|---|
| Before the next scheduled release | The last two published quarters and the schedule available at the decision date | Does earlier improvement predict relative performance through the next report? |
| After a fresh release | The newly reported EPS and an earlier observation | Does the stock continue to outperform peers over the next five trading sessions? |

Neither test measured the difference between earnings and investors’ expectations. A company can improve on last quarter and still disappoint investors. My results cannot tell me whether that happened.

## Before the report · A local event study

Only knowing when earnings eventually arrived would have let hindsight choose my entry. I looked for dates investors could have known in advance. For example, Visa announced on July 6, 2021 that it planned to report on July 27. That gave me a defensible reason to model an entry at the July 26 close. [Visa’s advance notice](https://investor.visa.com/news/news-details/2021/Visa-Inc.-to-Announce-Fiscal-Third-Quarter-2021-Financial-Results-on-July-27-2021/default.aspx)

I could not verify a historical advance calendar in the simulator. I reconstructed 128 scheduled events locally using dated notices and contemporary previews. I took diluted EPS from the original company releases and measured returns using [adjusted closing prices](https://www.kaggle.com/datasets/andrewmvd/sp-500-stocks). For Home Depot and Lowe’s I used scheduled earnings calls as a proxy for release dates.

I gave full size to companies whose latest published EPS was positive and at least as high as the previous quarter’s. I allowed half size for a decline of up to 0.3% if EPS stayed positive.

In the simulation I bought the qualifying company and shorted an equal dollar amount of its peer at the close one session before the scheduled date. I closed both legs five trading sessions after it. The spread is the stock’s return minus its peer’s return. A win means the spread was positive.

| Sample under the original rule | Events | Trades | Wins | Mean spread before costs |
|---|---:|---:|---:|---:|
| Visa and Mastercard | 32 | 19 | 9 | +0.21 percentage points |
| Six additional companies | 96 | 49 | 26 | −1.22 percentage points |
| All eight companies | 128 | 68 | 35 | −0.82 percentage points |

The extra pairs were JPMorgan Chase and Bank of America, Intel and AMD, and Home Depot and Lowe’s. The initial small gain almost entirely came from one window. In the expanded sample, the semiconductor pair accounted for most of the losses. Its hedge carried its own earnings risk. Removing it after seeing the result would bias the comparison.

I then widened the permitted decline from 0.3% to 3%. Only five decisions changed. At $50 on each side, the three winners earned $2.81 together and the two losers cost $4.45. **A majority of the new trades won, yet the five together lost $1.64.**

The companies were a small sample of surviving firms. Some windows overlapped and opposite positions could cancel. The table summarises individual events before costs. It does not represent a portfolio return. Adding companies over the same years gave me a check across firms without a fresh test period.

## After the report · Finding the missing stocks

In the simulator I compared firms within industries. I first required positive EPS that was flat or improving, then added a smaller score for declines of up to 3%. I applied each decision with a one-session delay and kept the signal active for five trading sessions. Both portfolios had very few long positions. I investigated where the companies disappeared.

I turned off industry hedging in separate diagnostic runs. I used positive and negative scores to label stocks that passed or failed a specific check. The resulting position counts gave me an approximate measure of how many names reached each stage. They do not count distinct earnings releases.

| Check | What I learned |
|---|---|
| Detect fresh EPS headlines | The number of active stocks was close to what I expected for a five-session window. |
| Require the news and quarterly databases to agree on the same day | Roughly nine in ten candidates disappeared. Usually both databases had numbers, but the numbers differed. |
| Check the earlier report | Most remaining headlines had plausible quarterly spacing. Requiring the earlier values to match across sources removed many more. |
| Recheck discrepancies five sessions later | About one in five matched at that observation. Timing could explain some disagreement. I did not use later matches to change earlier decisions. |
| Use one source for both observations | Coverage increased substantially. The field did not establish whether every comparison involved consecutive quarters or the same accounting basis. |

This last comparison kept the scoring rule, holding period and industry hedge fixed. The broader portfolio earned less in three of four years. Its strongest year was also the last development year. Higher turnover and less profit per dollar traded left less room for costs.

## Why I stopped

I had a concrete explanation for the narrow portfolio and little evidence of a stable advantage after addressing it. I did not model execution or borrowing costs separately. Further tuning on the same dates would have made the strongest result harder to interpret. I left the reserved period unopened for this study.

The lesson I will carry forward is to check a sample of dated reports against the underlying filings before interpreting a backtest. In particular, I want to know which quarter each value belongs to, when it became available and whether both observations measure earnings the same way.

*Research process.* I developed the questions and made the decision to retire the study. An AI assistant helped gather public information, implement the local event study, run the external simulations, check the results and write this account.

[Previous study](05-peer-reversals.md) · [Back to the journal](../README.md)
