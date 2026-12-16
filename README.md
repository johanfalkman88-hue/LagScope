Building AI course project


# LagScope
Paper-trading bot that detects lags between Binance BTC price/order book and Polymarket's 5-min Up/Down odds. No real money. Building AI course project.


# Latency-Aware Signal Detection for Short-Term Prediction Markets

Building AI course project

## Summary

A paper-trading system that watches Binance's live BTC trades and order book, estimates a "fair" probability for Polymarket's 5-minute BTC Up/Down markets, and prints a signal only when the market price looks mispriced. No real money is used.

## Background

Polymarket runs short prediction markets such as *"Will BTC be higher in 5 minutes than at the start of the window?"*. Each outcome is a share priced between 0 and 1 USDC, so the price is the market's probability estimate. Binance is where BTC price discovery mostly happens, and Polymarket's prices can lag behind it by a short time.

The idea is to test whether that lag can be measured and used, without risking money:

* Polymarket odds may update with a delay after a sudden BTC move on Binance
* It is hard to know whether a signal has real edge or is just noise
* Most hobby trading bots are never tested honestly, because they go live before they are properly measured

**Motivation:** I'm interested in quantitative analysis and algorithmic trading on prediction platforms, and I wanted to build something that treats the problem as a *measurement* problem first and a trading problem second.

## How is it used?

The user runs the script on their own computer or on a cheap cloud server. It connects to the data feeds, and whenever all filters pass, it prints a paper trade to the terminal. When stopped with Ctrl+C it prints a session summary.

```
════════════════════════════════════════════════════════════
[14:23:07]  ⚡ FAST (150ms)  UP ↑
────────────────────────────────────────────────────────────
  BTC rörelse   : $+3.40  →  $83,241.00
  Poly-odds     : 54.3¢
  Fair value    : 63.1¢
  Edge          : +8.8¢
  Fönster       : 42% klart  (174s kvar)
────────────────────────────────────────────────────────────
  Simulerat     : $10 USDC
════════════════════════════════════════════════════════════
```

Two signal sources are included:

| Script | Signal source | Idea |
|---|---|---|
| `btc_poly_optimal.py` | Binance trade stream | Detects fast price spikes (e.g. $3 in 150 ms, $9 in 1 s) |
| `btc_orderbook_bot.py` | Binance order book (depth, 100 ms) | Detects bid/ask imbalance, large "walls" disappearing, and multi-level sweeps, which may come *before* the price moves |
| `btc_poly_paper.py` | Binance trade stream | Minimal baseline version |

**Intended users:** hobbyist programmers and students who want to study market microstructure and prediction markets safely, with no money at risk.

**Who is affected:** only the user. Nothing is traded and no orders are sent. If someone later extends it to live trading, other market participants are affected too (see Challenges).

## Data sources and AI methods

**Data sources (all public, no API key needed for paper trading):**

* [Binance WebSocket streams](https://developers.binance.com/docs/binance-spot-api-docs/web-socket-streams): `aggTrade` and `depth20@100ms` for BTC/USDT
* [Polymarket Gamma API](https://docs.polymarket.com/): finds the currently active 5-minute market. The slug is `btc-updown-5m-{unix_timestamp}`, and the code refreshes the token IDs automatically at every new window
* Polymarket CLOB WebSocket: live Up/Down prices

**Methods:**

1. **Rolling-window anomaly detection** on price changes (150 ms and 1 s windows)
2. **Order-book features:** volume imbalance within ±$200 of the mid price, large-order disappearance, level sweeps
3. **Probabilistic fair-value model.** Given the BTC move since the window opened and the time left, the probability of finishing "Up" is approximated with a logistic function of a normalised move:

```python
z  = move_so_far / (BTC_5MIN_VOL * sqrt(secs_left / 300))
fv = 1 / (1 + exp(-1.7 * z))        # approximates the normal CDF
edge = fv - polymarket_price
```

4. **Filters:** a signal is only shown if the odds are in a reasonable range (about 20–80¢), the edge exceeds a minimum (about 7–8¢), enough time is left in the window, and a cooldown has passed.

The system is currently **rule-based and statistical**, not machine learning. The parameters (thresholds, volatility estimate) were chosen by reasoning, not fitted to data.

## Challenges

What this project does **not** solve:

* **No proven edge.** The latency advantage is a hypothesis. Latency numbers in the design are estimates, not measurements. Competing bots may already close the gap faster than a hobby setup can react.
* **Paper trading is not real trading.** It ignores fees, spread, partial fills, order-queue position and slippage, all of which can wipe out a small edge.
* **Uncalibrated parameters.** The 5-minute volatility value and all thresholds are guesses and must be calibrated on recorded data.
* **No backtesting or outcome tracking yet.** The bot shows signals but does not yet check whether the market actually resolved in the signalled direction.
* **Noisy short-term data.** Order-book signals can be caused by spoofing or by orders that are placed and cancelled quickly.

Ethical and practical considerations:

* **Gambling risk.** Short-term prediction markets behave like gambling for many people. Most retail participants lose money, and this project is not financial advice.
* **Regulation and terms of service.** Prediction markets are regulated differently in different countries, and Polymarket restricts some jurisdictions. Anyone going beyond paper trading must check the platform's terms and their local laws and tax rules first.
* **Fairness.** A live version that exploits slower participants would be a zero-sum activity against other traders.

## What next?

* Record all Binance and Polymarket ticks to disk and **measure the real lag** between the two
* Add **outcome tracking** and compute hit rate, average edge and simulated profit and loss including fees
* **Fit the parameters** (volatility, thresholds) on historical data instead of guessing
* Replace the hand-made fair-value formula with a **machine-learning model** (e.g. logistic regression or gradient boosting on order-book features) and compare it against the baseline
* Combine the trade-based and order-book signals into one confirmation signal
* Only after weeks of positive, fee-adjusted paper results, consider a very small live test

## Acknowledgments

* Course: Building AI by Reaktor Innovations and the University of Helsinki
* Data: Binance public market data streams and the Polymarket Gamma and CLOB APIs, used according to their public documentation
* Code written with the assistance of Claude (Anthropic)
* Inspired by open-source discussions around Polymarket's `py-clob-client` and the BTC 5-minute market format
