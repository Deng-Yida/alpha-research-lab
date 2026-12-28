# Four papers for thinking about price reversals

[Alpha Research Lab](README.md) · [Study 01](reports/01-volume-and-reversals.md)

Start with the first two pages of the first paper. For each reading, write down the proposed cause, the authors' evidence and one competing explanation. These papers suggest questions for future work. They were selected after the first study.

## 1. Does the reason for a decline matter?

**Wesley S. Chan, 2001 draft** · [Stock Price Reaction to News and No-News](https://users.nber.org/~confer/2001/bfs01/chan.pdf)

Read the abstract and opening of the introduction. Chan compares stocks with similar monthly returns but different news coverage. Prices sometimes continued to fall after bad news, while some extreme moves without identifiable news reversed. The patterns were more apparent among smaller stocks.

**Drift** means the price keeps moving in the original direction. **Reversal** means it moves back the other way. The paper studies monthly observations. Applying that intuition to a few trading days requires a fresh test.

**Try this.** How would you classify a stock that fell at 3 pm if the earnings release appeared at 5 pm? State the time at which your strategy had to decide.

## 2. Could a high-volume drop also reverse?

**John Y. Campbell, Sanford J. Grossman and Jiang Wang, 1993** · [Trading Volume and Serial Correlation in Stock Returns](https://www.mit.edu/~wangj/pap/CampbellGrossmanWang93.pdf)

Read pages 905–906. The authors find that the relationship between consecutive daily returns weakens as market volume rises. In their model, buyers may demand a lower price to absorb urgent selling. That can leave room for a rebound.

**Serial correlation** measures how returns at one point in time relate to returns at another. A weaker positive relationship can still be positive. This evidence about market volume also differs from comparing each stock's trading volume with its own history.

**Try this.** Give two reasons why a stock might trade five times its usual volume. What observation would help distinguish them before the next trade?

## 3. Why might one year dominate the backtest?

**Stefan Nagel, 2011 working paper** · [Evaporating Liquidity](https://www.nber.org/papers/w17653) · [PDF](https://www.nber.org/system/files/working_papers/w17653/w17653.pdf)

Read the abstract and introduction. Nagel investigates whether reversal strategies earn more when market participants are less willing to absorb trades. Reversal returns in the study were higher during periods of elevated VIX, an options-based measure of expected US equity market volatility.

**Liquidity** describes how readily investors can trade without moving the price much. When liquidity is scarce, the potential reward for taking the other side and the cost of trading can both rise.

**Try this.** Before looking at any results, define a stressed market using information available at the time. How would you check whether the strategy also works in quieter periods?

## 4. When should a researcher stop tuning?

**David H. Bailey, Jonathan M. Borwein, Marcos López de Prado and Qiji Jim Zhu, 2014** · [The Effects of Backtest Overfitting on Out-of-Sample Performance](https://www.davidhbailey.com/dhbpapers/backtest-pseudo.pdf)

Read the abstract on PDF page 2. Trying many variations gives luck more opportunities to produce a convincing winner. A research log that includes failed trials makes the size of that search visible.

**Try this.** Imagine two researchers report the same Sharpe ratio. One ran four trials. The other ran four hundred. What would you need to know before comparing their results?

## Turn one reading into a research question

| Before opening the simulator | Write one sentence |
|---|---|
| Mechanism | Who is trading and why might the price move? |
| Alternative | What other story could create the same observation? |
| Prediction | Which group should behave differently, over what horizon? |
| Data timing | What information was actually available by the decision time? |
| Comparison | What stays fixed while one feature changes? |
| Rejection | What result would make me drop the idea? |
