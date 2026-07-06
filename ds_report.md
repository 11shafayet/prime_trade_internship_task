# Report — Trader Performance vs Market Sentiment
**Hyperliquid trades vs the Bitcoin Fear & Greed Index · Shafayet · July 2026**

**Scope:** 211,224 trades · 32 accounts · $1.19B traded · +$10.3M realized profit · May 2023 – May 2025, matched to 2,644 daily Fear/Greed readings.
Full analysis with code: [`trader_sentiment_analysis.ipynb`](trader_sentiment_analysis.ipynb).

---

## The one-line answer

**What matters is not whether the market is fearful or greedy — it's how extreme the mood is. And traders cash in fear and euphoria in completely different ways.**

---

## Finding 1 — The money is at the extremes, not in the middle

Average PnL per account per day is **$6,963 in Extreme Fear** and **$4,991 in Extreme Greed**, against $3,500–4,500 in the middle regimes. The obvious Fear-vs-Greed comparison shows no real difference (p ≈ 0.20). The pattern that actually exists is **extremes vs middle**: +37% mean, +155% median, p ≈ 9×10⁻⁶ (Kruskal–Wallis across all five regimes: p < 0.001). And it's broad: 21 of 32 accounts average positive days in Extreme Fear.

![Performance by regime](outputs/fig05_performance.png)

Per dollar of risk, Extreme Fear stands alone: **$20.0 profit per $1,000 of perp closes vs $11.5–13.0 in every other regime**.

## Finding 2 — Traders bet biggest in panic, and it works

Daily volume is about **6× higher in Extreme Fear** ($8.3M/day) than in Greed ($1.4M/day), with the biggest median trades ($789 vs $500). The per-dollar numbers above show this isn't reckless — the edge really is largest exactly where they bet biggest.

![Activity by regime](outputs/fig02_activity.png)

## Finding 3 — Fear pays both sides

**Shorts closed in Fear average $190** per trade (86% win rate) — riding the drop. **Longs closed in Extreme Fear average $124** (87% win rate) — buying the panic, and it works. In Extreme Greed both sides shrink to $32–61 per close.

![Long vs short](outputs/fig06_long_short.png)

## Finding 4 — In euphoria, the money comes from selling, not trading

If perp trades earn so little in Extreme Greed, why are its days strong? Because the book stops trading and starts selling its inventory: spot sales booked **+$1.96M during Extreme Greed — 96% of it HYPE — which is 75% of everything earned in that regime**. The mirror image: spot sales during Extreme Fear locked in a $137K panic-selling loss. And it was a group move, not one whale — 16 of 20 selling accounts gained.

![Spot distribution](outputs/fig06b_spot_distribution.png)

## Finding 5 — Flip days are bad

On days the sentiment label changes (Fear↔Neutral↔Greed), profit per $1,000 traded roughly **halves: $12.8 → $7.0** (medians $5.0 → $2.0). The edge lives in settled regimes; transitions eat it.

## Finding 6 — The edge is personal

Only **8 of 32 accounts profit in all five regimes**. Some traders are fear specialists; others are the exact mirror image.

![Account heatmap](outputs/fig08_account_heatmap.png)

---

## Rules this data supports

| # | Rule | Evidence |
|---|------|----------|
| 1 | Size up when the index is **below 25 or above 75**; ignore the fear/greed direction | Extremes beat middle: +37% mean, +155% median, p ≈ 9×10⁻⁶ |
| 2 | Keep **cash ready for Extreme Fear** | $20.0 per $1k vs $11.5–13.0 elsewhere |
| 3 | In fear, run **both** shorts and staged contrarian longs | Shorts $190/close (86% win); longs $124/close (87% win) |
| 4 | In Extreme Greed, **sell inventory into strength** and shrink perp size | Spot sales = 75% of the regime's profit; perp closes earn $32–61 |
| 5 | **Halve size on flip days**; re-enter once the regime settles | Profit per $1k drops $12.8 → $7.0 |
| 6 | Apply all of this **per trader**, not book-wide | 8/32 all-regime profitable; near mirror-image profiles |

## Data quality and limits (details in notebook §2 and §11)

- The numeric `Timestamp` / `Trade ID` columns are broken (saved in scientific notation, off by up to ±58 days). The intact `Timestamp IST` column was used instead, shifted −5h30m to UTC to match the daily index — without this shift, 25% of trades land on the wrong sentiment day.
- PnL is booked at close but regimes are tagged at execution, so positions held across days blur attribution. ~90% of the volume sits in Dec 2024 – Apr 2025, so regimes partly stand in for that market period. No leverage data, so size stands in for risk.
- Next steps: rebuild positions FIFO (tag profit by entry regime), add controls for BTC beta, and backtest rules 1, 2 and 5.
