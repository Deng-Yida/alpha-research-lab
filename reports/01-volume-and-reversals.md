# Does quieter trading make price reversals more reliable?

[Alpha Research Lab](../README.md) · Study 01 · US equities

**Finding.** In a four-year comparison, a strategy that placed more weight on unusually quiet trading earned lower simulated returns every year than the same reversal strategy without that adjustment. Turnover barely changed. I dropped the volume adjustment from the candidate.

## Why a dip can mean two different things

A disappointing earnings announcement may lead investors to lower their estimate of a company's value. A fund that needs cash may also sell the same stock, even if its outlook has barely changed. Both events can push the price down. The second story gives a clearer reason to expect a rebound once selling pressure eases.

My initial hypothesis was that a large move on relatively little volume was more likely to reverse. A competing explanation is that urgent sellers can trade in large quantities. **Volume tells us how much changed hands. It does not tell us why.**

## Defining an unusual move

Consider two hypothetical stocks. The figures below illustrate the intuition only.

| Stock | Daily return | Usual daily volatility | Move in units of usual volatility |
|---|---:|---:|---:|
| A | −4% | 1% | −4.0 |
| B | −6% | 4% | −1.5 |

B lost more in percentage terms. A moved further relative to its own history. This distinction matters when comparing a typically stable stock with one that regularly makes large moves. The calculation describes the size of the surprise. It gives no probability of a rebound.

**Relative volume** asks how busy trading was for that particular stock compared with its own recent past. Both historical reference measures excluded the day being evaluated.

## Four simulations, two useful comparisons

I used the same US equity universe and portfolio constraints throughout. The simulated portfolio took long and short positions, adjusted exposures within subindustries and used delayed data. The four development years ran from 2019 through 2022.

| Run | Question | Observation |
|---|---|---|
| 1 · Volume alone | Does unusual activity by itself identify a direction? | Results varied sharply across years. This run never distinguished a rise from a fall. |
| 2 · Price reversal | Do unusually large moves tend to reverse? | The simulated strategy had positive returns in each development year, with frequent trading. |
| 3 · Reversal with volume | Does emphasising quieter moves help run 2? | Returns fell in all four years. Turnover was nearly unchanged. |
| 4 · Slower adjustment | Can run 2 trade less by giving past scores more influence? | Turnover fell substantially and risk-adjusted performance weakened slightly. |

### Did volume add anything?

Runs 2 and 3 isolate the volume adjustment. A comparison against run 1 would also change how price direction enters the strategy. That would make it hard to tell which change mattered.

The volume adjustment affected both rising and falling stocks and could change portfolio concentration. The result weakens the case for **this weighting rule**. It leaves open the narrower question of whether declines after an earnings announcement behave differently from declines on a quiet news day.

### Was lower turnover worth it?

**Turnover** measures how much of a portfolio changes hands. **Sharpe** measures average excess return relative to the variability of those returns. With frequent trading in run 2, I tried one longer smoothing setting in run 4. It reduced turnover while giving up some Sharpe. That trade-off made run 4 worth evaluating separately.

Lower turnover can reduce exposure to trading costs. The experiment did not independently model bid–ask spreads, market impact or stock borrowing costs, so the net benefit remains uncertain.

## What the reserved year can tell us

Only run 4 was evaluated on the reserved year, 2023, after its design was fixed. It performed better in that year than in the development sample. There was no further tuning. The full historical result includes that strong year, and 2020 was unusually strong within development as well.

Three limits matter when interpreting this result.

- The reserved year evaluated the selected candidate. It cannot establish whether the volume adjustment would also have underperformed in 2023.
- Four annual observations are too few to establish a stable effect. Success in a simulation does not establish live profitability.
- The platform's separate forward evaluation was still pending when the study was recorded. Future research should treat all dates examined here as already seen.

## A question for the next study

Among stocks in the same industry that fell by a similar amount relative to their usual volatility, do those with a publicly available earnings announcement behave differently over the next five sessions?

Before testing, specify the announcement cutoff, matching rule, trading costs and a result that would make the hypothesis unconvincing. A headline published after the decision time cannot be used to classify that day's trade. A missing headline may also reflect incomplete data.

[Read the papers behind the follow-up questions](../reading-guide.md) · [Back to the journal](../README.md)
