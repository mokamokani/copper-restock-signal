# Copper procurement signal — 2026-12-04

> Data as of **2026-12-03** (latest LME cash settlement). Staleness: 1 day(s).  
> Source: [Westmetall](https://www.westmetall.com/en/markdaten.php?action=table&field=LME_Cu_cash), publishing LME official settlement data.  
> Unit: USD per tonne for prices, tonnes for LME stock. Prices are end-of-day, not real-time.

## Snapshot

| Metric | Value |
| --- | --- |
| LME copper cash settlement | 12276.50 USD/t |
| LME copper 3-month | 12322.00 USD/t |
| Cash vs 3-month (basis) | -0.37% |
| LME stock | 347525 t |
| 1-session change | -0.16% |
| 5-session change | +2.60% |
| MA20 | 12827.35 USD/t |
| Deviation from MA20 | -4.29% |
| Price rank in last 60 sessions | 12% |
| LME stock, 5-session change | +2.84% |

## Signals

| Signal | Status | What it means |
| --- | --- | --- |
| A · Surge → consider locking in | **WATCH** | Price rising fast; buying later may cost more. A risk warning, not a 'cheap price' signal. |
| B · Dip → consider restocking | **COOLDOWN** | Price back near recent lows relative to its MA and 60-session range. |

Rules (all thresholds in `config.json`, all example values):

- A triggers when the 1-session move ≥ 2.0% (with a non-negative 5-session confirmation) or the 5-session move ≥ 5.0%.
- B triggers when price is ≤ -3.0% vs MA20 **and** ranks in the bottom 25% of the last 60 sessions.
- Any trigger enters a 5-day cooldown so one price wave produces one alert, not five.

Today's evaluation:

- A: 5d +2.60%, basis -0.37% — momentum or backwardation building, not yet a trigger
- B: -4.29% vs MA20 and rank 12% of last 60 sessions

## Backtest on the available history

Window: **2026-01-02 → 2026-12-03**, 235 trading sessions of real published prices.

Trigger counts below are **raw signals without cooldown**; the live report above applies cooldown.

| Item | Result |
| --- | --- |
| A (surge) trigger days | 20 |
| B (dip) trigger days | 28 |
| Baseline: first session of each month | 12 sessions |
| Baseline average price | 13357.46 USD/t |
| Average price on B trigger days | 12503.50 USD/t |
| Difference (signal − baseline) | -6.39% |

Both strategies are compared on the **same total tonnage split evenly across their buy days**,
so only the average purchase price differs. Illustrative volume: 5.0 t per order / 20.0 t per month
— **SYNTHETIC parameters, not real company data.**

Most recent B trigger dates: 2026-11-18, 2026-11-19, 2026-11-20, 2026-11-23, 2026-11-24, 2026-11-25, 2026-11-26, 2026-11-27, 2026-11-30, 2026-12-01, 2026-12-02, 2026-12-03.

## Caveats

- This is a price-timing simulation. It ignores premiums/discounts, freight, FX, tax,
  minimum order quantities, supplier terms, carrying cost and credit lines.
- A negative 'difference' means the signal days were cheaper on average **in this sample**.
  It is not evidence of realised savings and does not predict future prices.
- LME cash (USD/t, international benchmark) is not the same as domestic 1# electrolytic
  copper spot (CNY/t). Do not mix the two when setting real purchase thresholds.
- Thresholds are example values; confirm every one with the business before operational use.
- Research and portfolio demonstration only. Not purchasing, trading or investment advice.
