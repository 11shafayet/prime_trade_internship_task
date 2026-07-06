# Trader Performance vs Market Sentiment
### Hyperliquid trades vs the Bitcoin Fear & Greed Index

211,224 trades from 32 Hyperliquid accounts (May 2023 – May 2025, $1.19B traded, +$10.3M realized profit), matched to 2,644 daily Fear & Greed readings. The question: how does market mood change what traders do and what they earn — and what would a smarter strategy do about it?

📓 **Main file:** [`trader_sentiment_analysis.ipynb`](trader_sentiment_analysis.ipynb) — the full analysis with charts. Runs top to bottom in about a minute.
📄 **Short report:** [`ds_report.md`](ds_report.md)

---

## Key findings

1. **The money is made at sentiment extremes, not in the middle.** Average PnL per account per day: $6,963 in Extreme Fear, $4,991 in Extreme Greed, only $3,500–4,500 in between. A plain Fear-vs-Greed split shows nothing (p ≈ 0.20); extremes-vs-middle is the real pattern (+37% mean, +155% median, p ≈ 9×10⁻⁶).
2. **Extreme Fear pays the most per dollar risked:** $20.0 profit per $1,000 of perp closes, vs $11.5–13.0 in every other regime.
3. **Traders bet biggest when the market is scared:** ~6× more daily volume in Extreme Fear ($8.3M/day) than in Greed ($1.4M/day).
4. **In euphoria they sell, they don't trade:** perp closes earn only $32–61 in Extreme Greed, but $1.96M of spot selling (96% HYPE) was booked there — 75% of that regime's whole profit.
5. **Flip days are bad:** profit per $1,000 traded roughly halves ($12.8 → $7.0) on days the sentiment label changes.
6. **The edge is personal:** only 8 of 32 accounts profit in all five regimes. Sentiment rules belong at the trader level, not the whole book.

Six strategy rules built on this evidence are in §10 of the notebook.

## Things to know about the data

- The numeric `Timestamp` / `Trade ID` columns are broken (saved in scientific notation, off by up to ±58 days). The `Timestamp IST` string column is fine and used everywhere.
- Trade times are IST; the sentiment index uses UTC days. All trades are shifted −5h30m before joining — skip this and 25% of trades land on the wrong sentiment day.
- Half the rows (50.6%) book zero PnL by design (position opens, spot buys); performance numbers use closing trades only.
- There is no leverage or margin data, so position size stands in for risk.

## Files

```
├── trader_sentiment_analysis.ipynb   # the analysis (executed, with outputs)
├── ds_report.md                      # short report with figures
├── historical_data.csv               # input: Hyperliquid trades
├── fear_greed_index.csv              # input: Fear & Greed index
├── outputs/                          # 9 charts + 1 summary table
├── requirements.txt
└── Requirements.md                   # the assignment brief
```

## Run it

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace trader_sentiment_analysis.ipynb
```

Fixed random seed (42).

## Method in short

Trades are shifted to UTC and joined to the daily sentiment label. The analysis then works at three levels, each picked for a reason: per perp close (win rates and profit per dollar), per account-day (the unit for statistical tests — single trades inside one day are far too correlated to test on), and per day (for flip-day effects). Regime differences are tested with rank-based tests (Kruskal–Wallis, Mann-Whitney) plus bootstrap confidence intervals. Every headline number is also checked for breadth across accounts (21/32 positive in Extreme Fear; 16/20 spot sellers gained in Extreme Greed), so no single whale can drive a result. Spot sells are analysed separately from perp closes — which is exactly what exposed the "sell into euphoria" finding.
