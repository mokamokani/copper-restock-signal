# Copper procurement signal — 2026-12-23

> Data as of **2026-12-22** (latest LME cash settlement). Staleness: 1 day(s).  
> Source: [Westmetall](https://www.westmetall.com/en/markdaten.php?action=table&field=LME_Cu_cash), publishing LME official settlement data.  
> Unit: USD per tonne for prices, tonnes for LME stock. Prices are end-of-day, not real-time.

## Snapshot

| Metric | Value |
| --- | --- |
| LME copper cash settlement | 11858.00 USD/t |
| LME copper 3-month | 11910.00 USD/t |
| Cash vs 3-month (basis) | -0.44% |
| LME stock | 349825 t |
| 1-session change | -0.86% |
| 5-session change | +3.02% |
| MA20 | 12009.60 USD/t |
| Deviation from MA20 | -1.26% |
| Price rank in last 60 sessions | 8% |
| LME stock, 5-session change | +3.42% |

## Signals

| Signal | Status | What it means |
| --- | --- | --- |
| A · Surge → consider locking in | **WATCH** | Price rising fast; buying later may cost more. A risk warning, not a 'cheap price' signal. |
| B · Dip → consider restocking | **WATCH** | Price back near recent lows relative to its MA and 60-session range. |

Rules (all thresholds in `config.json`, all example values):

- A triggers when the 1-session move ≥ 2.0% (with a non-negative 5-session confirmation) or the 5-session move ≥ 5.0%.
- B triggers when price is ≤ -3.0% vs MA20 **and** ranks in the bottom 25% of the last 60 sessions.
- Any trigger enters a 5-day cooldown so one price wave produces one alert, not five.

Today's evaluation:

- A: 5d +3.02%, basis -0.44% — momentum or backwardation building, not yet a trigger
- B: price softening towards the restock zone

## Backtest on the available history

Window: **2026-01-02 → 2026-12-22**, 248 trading sessions of real published prices.

Trigger counts below are **raw signals without cooldown**; the live report above applies cooldown.

| Item | Result |
| --- | --- |
| A (surge) trigger days | 20 |
| B (dip) trigger days | 34 |
| Baseline: first session of each month | 12 sessions |
| Baseline average price | 13357.46 USD/t |
| Average price on B trigger days | 12388.79 USD/t |
| Difference (signal − baseline) | -7.25% |

Both strategies are compared on the **same total tonnage split evenly across their buy days**,
so only the average purchase price differs. Illustrative volume: 5.0 t per order / 20.0 t per month
— **SYNTHETIC parameters, not real company data.**

Most recent B trigger dates: 2026-11-26, 2026-11-27, 2026-11-30, 2026-12-01, 2026-12-02, 2026-12-03, 2026-12-04, 2026-12-07, 2026-12-08, 2026-12-14, 2026-12-15, 2026-12-16.

## Caveats

- This is a price-timing simulation. It ignores premiums/discounts, freight, FX, tax,
  minimum order quantities, supplier terms, carrying cost and credit lines.
- A negative 'difference' means the signal days were cheaper on average **in this sample**.
  It is not evidence of realised savings and does not predict future prices.
- LME cash (USD/t, international benchmark) is not the same as domestic 1# electrolytic
  copper spot (CNY/t). Do not mix the two when setting real purchase thresholds.
- Thresholds are example values; confirm every one with the business before operational use.
- Research and portfolio demonstration only. Not purchasing, trading or investment advice.
