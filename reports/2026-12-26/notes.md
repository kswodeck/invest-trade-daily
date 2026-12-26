# Research log — 2026-12-26

## [06:01 ET] SETUP — Saturday 2026-12-26
- Weekend run. US equities and futures cash closed; Friday 2026-12-25 was Christmas holiday, so the
  last full equity session was Thursday 2026-12-24 (shortened, 13:00 ET close). CME equity index
  futures reopen Sunday 18:00 ET.
- Per config/strategy.md weekend behavior: shift toward crypto and event contracts for actionable
  ideas; equities are week-ahead preparation with entry at next open (Monday 2026-12-28).
- Prior context digested: 14 open positions, 6 awaiting entry, 62 closed / 7 hit target (11%), avg -5.1%.
  Repetition warnings on ITB (5x), HII (4x), VZ (4x), TLT (3x), /MBTZ6 (3x).
- Track-record read: n=62 closed is above the ~15 noise floor overall, so the aggregate is real and the
  bar should be HIGHER today, not padded. By sub-bucket, conviction-2 (n=10 closed) and long_term (n=5)
  are both under the floor and will not be over-fitted. The clearest signal that IS actionable: all five
  most recent stop-outs were long equity buys in a tape that has been punishing pullback entries.

## [06:03 ET] MACRO — rates, and a broken crypto tape
- FRED: US10Y 5.02% (2026-12-22), US2Y 4.85%, fed funds effective 4.14%, 10y-2y curve +0.19 (2026-12-24),
  unemployment 4.0% (Nov), CPI index 337.196 (Nov). Source: scripts/market_data.py macro / FRED.
- **Long end is the story.** 10y at 5.02% with fed funds at 4.14% is a ~88bp positive spread of 10y over
  the policy rate — the market is pricing term premium / fiscal supply, not growth. That is the direct
  reason TLT (open, -0.8%) has not worked: 20y+ duration needs the long end to fall and it is not falling.
- SOURCE FAILURE: spx, ndx, dow, russell2000, vix, es/nq futures, DXY, us10y quote, gold, WTI all
  returned ok:false — Yahoo is 429 rate-limiting and stooq 404s on ^-prefixed index symbols. Only
  bonds_20y (TLT 79.67, as of 2026-12-24 21:00 UTC, session closed) came back. Logged for
  data_quality_notes.
- Crypto (CoinGecko, live, 24/7 market — the only genuinely fresh prices today):
  - BTC $49,340 (-2.06% 24h), mkt cap $993B, 24h vol $22.5B
  - ETH $1,573.47 (-2.40%), SOL $60.16 (-3.52%), XRP $0.8053 (-2.44%), DOGE $0.04937 (-3.13%)
  - ADA $0.12754 (-4.05%), AVAX $5.73 (-5.11%), LINK $7.83 (-2.47%), LTC $42.10 (-0.78%)
- **Every major coin is red and the whole complex is far below where this report was last short it.**
  The `/MBTZ6` SHORT published 2026-11-09 at 74075 never filled; BTC is now 49,340, i.e. the move
  happened without us. Two consequences: (1) that entry level is stale by ~33% and must not be
  re-pitched at 74075, and (2) the Z6 contract is in/near its final trading window in December and is
  not a contract to open. Any BTC futures view today is a NEW contract month, and shorting here is
  selling after a 33% decline, which is the opposite of the setup we missed.

## [06:04 ET] SOURCE FAILURE — equity/index price history is down, five sources deep
- `history` returns ok:false for every equity and ETF symbol tried (SPY, BTC-USD, ETH-USD).
  Attempts logged: nasdaq ReadTimeout (api.nasdaq.com, 20s, both stocks and etf endpoints);
  yahoo HTTP 429 on query1 and query2; twelvedata/alphavantage no api key; stooq "no history".
- Root cause for stooq confirmed by direct probe: stooq.com now serves a JavaScript proof-of-work
  browser challenge instead of CSV (`<noscript>This site requires JavaScript to verify your browser`),
  so both `quote_stooq` and `_bars_stooq` are dead, not misconfigured. Yahoo is rate-limited.
- **Consequence for today: no equity ATR, no equity swing highs/lows, no equity last price.** Any new
  equity idea today would have levels I cannot source, which rule 2 forbids. Equities are therefore
  week-ahead/watchlist only unless a level can be sourced another way.

## [06:04 ET] LEVELS — crypto is the only asset class with live, fetchable OHLC today
CoinGecko `/coins/{id}/ohlc` works. 4h candles aggregated to UTC days, ATR14 computed from them:

| Coin | Last | Daily ATR14 | ATR % | 2.5-ATR crypto swing stop floor |
| --- | --- | --- | --- | --- |
| BTC | 49,340 | 2,246.64 | 4.57% | 5,617 (11.4%) |
| ETH | 1,573.47 | 83.36 | 5.32% | 208 (13.3%) |
| SOL | 60.16 | 2.94 | 4.90% | 7.35 (12.3%) |

90-day structure (4-day candles, CoinGecko):
- **BTC**: 90d high 87,086 (late Sept/early Oct) -> capitulation low **41,034** on the 2026-12-09
  candle -> now 49,340. That is **-43% peak-to-trough** and **+20% off the low**. The break was one
  candle: 2026-12-05 traded 61,407 high to 42,615 low, a ~31% range in four days.
- **ETH**: 2,768.44 high -> 1,253.92 low (2026-12-09 candle) -> 1,573.47. -55% peak-to-trough, +25% off low.
- **SOL**: 124.77 high -> 53.01 low (2026-12-17 candle) -> 60.16. -58% peak-to-trough, +13% off low.
- Daily detail, last week: BTC made a higher low 44,547 (12-22) then ran to 50,633 (12-25) and is
  holding 49,208. ETH 1,447.77 (12-22) -> 1,622.91 (12-25). SOL 56.51 (12-22) -> 62.61 (12-25).
  **All three put in a higher low on 12-22 and a higher high on 12-25.** ETH is the strongest of the
  three off the low (+25%), SOL the weakest (+13%) — SOL's low is also the most recent (12-17 vs 12-09),
  i.e. it was still making new lows a week after BTC and ETH had stopped.
- Honest read: this is a bounce inside a severe downtrend, not a confirmed bottom. The 90-day trend is
  down, price is far below any long moving average, and a +20% rally off a -43% break is normal inside
  a bear. That argues against a leveraged long here and against chasing a short after the break.

## [06:05 ET] TOOL BUG — `market_data.py events` returns None for every price
- `events "Fed"` returned 1 market (an unrelated 9-leg NCAA parlay that happens to contain "fed" inside
  a ticker string) and `events "CPI"/"bitcoin"/"inflation"/"recession"/"GDP"` returned **count 0**.
  Two separate defects, both verified against the raw API:
  1. `events()` fetches `/markets?status=open&limit=200` with no `series_ticker` and filters the first
     200 rows client-side. Kalshi returns those unsorted and sports-heavy, so the macro series are
     simply not in the page being filtered. Querying `?series_ticker=KXCPIYOY` directly returns 60 open
     markets, so the markets exist and the search is what is broken.
  2. Kalshi has renamed the price fields to a `*_dollars` form — `yes_bid_dollars`, `yes_ask_dollars`,
     `last_price_dollars`, `volume_fp`, `open_interest_fp`. `events()` still reads `yes_bid`,
     `yes_ask`, `last_price`, `volume`, `open_interest`, which no longer exist, so **every price field
     comes back null even when the market is quoting**. Values are dollars 0-1; cents = x100.
- Worked around for this run by querying `series_ticker` directly and reading the `*_dollars` fields.
  All event prices below are live, fetched this morning. Flagging for data_quality_notes — this is
  likely why event-contract ideas have been thin, and it is a code fix, not a research gap.

## [06:05 ET] EVENT CONTRACTS — live Kalshi quotes (cents = implied probability)
- `KXRECSSNBER-27` "US recession (NBER-dated) starts in 2027": **yes 25 / 26**, last 25,
  volume 1,388,344, OI 537,429. Deeply liquid by event-contract standards. Resolution 2028-01-31.
- `KXRECSSNBER-26` "starts in 2026": yes 0 / 1, last 1, volume 4,967,035, OI 896,573. 2026 is done.
- `KXU3-26DEC` (December U3, released 2027-01-08 08:30 ET). Ladder, yes bid/ask:
  Above 4.0% = 39/43 | Above 3.9% = 77/82 | Above 3.8% = 96/99 | Above 4.1% = 5/6 | Above 4.2% = 1/3
  Implied distribution: P(U3 >= 4.1%) ~41%, P(U3 = 4.0%) ~39%, P(U3 <= 3.9%) ~20%.
  November U3 printed 4.0% (FRED, 2026-11-01). The market's mode is "unchanged at 4.0", which is the
  sensible base case — no obvious mispricing, and the top of the ladder (4.4-5.0% all quoted 0/9) is a
  no-bid artefact rather than a tradeable probability. No edge claimed here.

## [06:06 ET] MACRO — THE DOMINANT FACT: the Fed is priced to HIKE, not cut
Kalshi `KXFEDDECISION`, live quotes, cents = implied probability:

| Meeting | Close (UTC) | Hike 25bp | Hold | Cut 25bp | Volume on the hike leg |
| --- | --- | --- | --- | --- | --- |
| 2027-01-27 | 18:59 | **88 / 89** | 11 / 12 | 0 / 1 | 2,361,686 (OI 1,185,069) |
| 2027-03-17 | 17:59 | **61 / 62** | 34 / 35 | 2 / 3 | 117,147 (OI 80,588) |
| 2027-04-28 | 17:59 | 23 / 24 | 62 / 63 | 7 / 8 | 146,885 (OI 122,550) |

- That is ~1.7 hikes priced across the next three meetings, on genuinely deep volume — the January leg
  alone has traded 2.36M contracts with 1.19M open interest, which is not a thin market being misread.
- Cross-checks agree: 10y 5.02%, 2y 4.85% vs a 4.14% effective funds rate. A 2y 71bp above funds is the
  same tightening path in a different instrument. CPI YoY is why — see below.
- **This reframes the whole report, and it explains the track record.** A -5.1% average across 62 closed
  trades, 7/62 to target, five consecutive long-equity stop-outs (DKS, LULU, AAPL, UUP, UNP) and a -43%
  crypto drawdown are not 62 independent bad calls. They are one bad call made 62 times: the book has
  been structurally long duration-sensitive risk into a tightening cycle. The correlation cap in
  config/strategy.md says no more than 3 ideas on one driver; the *existing book* already violates it.
- CPI ladder, `KXCPIYOY-26DEC` (December CPI, released 2027-01-13 08:30 ET):
  Above 3.0% = 99 | Above 3.1% = 95/96 | Above 3.2% = 81/82 | Above 3.3% = 35/36 | Above 3.4% = 6/7
  Implied: P(3.3%) ~45%, P(3.4%+) ~35%... recompute: P(=3.2%)~14%, P(=3.3%)~45%, P(>=3.4%)~6%.
  Mode 3.3% YoY. Inflation is running a point above target and the Fed is responding. Jan-2027 CPI
  (`KXCPIYOY-27JAN`, released 2027-02-11) is quoted thinner but centred lower, around 3.2-3.3%.
- `KXRECSSNBER-27` (NBER-dated recession *starts* in 2027) = 25 / 26, vol 1,388,344, OI 537,429.
  `KXRECSSNBER-26` = 0 / 1. So the market says: no 2026 recession, a 1-in-4 chance one begins in 2027,
  while the Fed hikes into a +0.19 curve. Those two facts are consistent and both are honestly priced —
  25% against a ~15-17% unconditional base rate for "a recession begins in any given year" is already
  the premium you would charge for a hiking cycle. **No edge either way; watchlist, not a trade.**

## [06:07 ET] POSITION UPDATE — TLT — opened 2026-11-04, entry 80.30, last 79.67, -0.8%
- decision: **close the long on Monday's open**. Do not wait for the 78.60 stop.
- why: the position needs the long end to fall. Kalshi puts 88% on a January hike and 61% on March,
  and the 10y is already 88bp above the effective funds rate. The mechanism that pays this trade has
  been removed. 51 days held, no progress.
- action: captured via add_candidate.py as `direction: sell` (exit/avoid), conviction 4, size 0.
- the case to hold, and why it loses: a flat curve plus a hiking Fed is a recession recipe and TLT is
  the best asset in that outcome — but Kalshi puts that at 25% for 2027 and TLT would make new lows
  first. That is an argument for re-owning TLT at a higher yield, not for holding this entry.

## [06:08 ET] AWAITING-ENTRY CLEANUP — both Fed contracts are dead, and the Z6 future is expiring
- Kalshi `event_ticker=KXFEDDECISION-26DEC` is **finalized**: `H25` (Hike 25bps) resolved **yes**, last
  0.98. `H0` (Fed maintains rate), `H26` (Hike >25bps), `C25` and `C26` all resolved **no**, last 0.01.
  Source: https://api.elections.kalshi.com/trade-api/v2/markets?event_ticker=KXFEDDECISION-26DEC
- So **the Fed hiked 25bp on 2026-12-09.** Both of this report's awaiting-entry event contracts were on
  the wrong side of it: `KXFEDDECISION-26DEC-H0` YES @ 10 (published 11-21) and
  `KXFEDDECISION-26DEC-H26` YES @ 5 (published 11-29) each resolved NO. Neither ever filled, so neither
  cost anything — but they must be retired from the awaiting-entry list, not carried forward.
- The timing matters for everything else: the 12-09 hike is the same week as the crypto capitulation.
  BTC's 4-day candle of 12-05 traded 61,407 -> 42,615 and the low of 41,034 printed on the 12-09 candle.
  **The crypto drawdown is a rate shock, not an idiosyncratic crypto event.** Same driver as the equity
  stop-outs and the TLT dead position.
- `/MBTZ6` SHORT @ 74,075 (published 11-09, never filled): retire it. The December 2026 micro-bitcoin
  contract is at/near expiry and must not be opened, and the 74,075 level is 50% above spot. If a
  bearish BTC view is wanted it is a new contract month, at a new level, and after a -43% break it is
  a materially worse entry than the one that was missed.

## [06:09 ET] CORRECTION — timestamps above were estimated, and wrong
- I stamped the blocks above from a sense of elapsed time rather than from `date`, and drifted badly:
  the block labelled 06:39 was actually written at 06:08. The skill says to check the clock with `date`
  rather than trusting elapsed-time intuition, and this is why. Timestamps above are now corrected
  against the two real clock reads I have (06:01:10 start, 06:08 check) and are ordered but approximate
  to the minute; every stamp from here down is a literal `date` read.
- The useful consequence: **~52 minutes of budget remain, not ~20.** Research continues rather than
  going straight to consolidation. Nothing about the findings changes — only the clock.

## [06:12 ET] VENUE CHECK — Robinhood Prediction Markets, verified against Robinhood's own page
Fetched https://robinhood.com/us/en/prediction-markets/economics/ rather than relying on memory. Prices
on Robinhood match the Kalshi quotes above to within a cent, which cross-validates both:

| Market | Robinhood | Kalshi (bid/ask) |
| --- | --- | --- |
| Fed Jan 2027 (Jan 27) Hike 25bps | 87% | 88 / 89 |
| Fed Mar 2027 (Mar 17) Hike 25bps | 62% | 61 / 62 |
| Dec 2026 CPI YoY Above 3.2% | 81% | 81 / 82 |
| Recession in 2027 | 25% | 25 / 26 |
| Recession this year (2026) | 1% | 0 / 1 |

**Listed on Robinhood** (so in scope): Fed decisions Jan/Mar/Jun/Jul 2027, "Next Fed rate hike", fed
funds rate after each meeting, number of FOMC dissents, CPI YoY and MoM by month, Dec jobs number, Dec
unemployment rate, weekly jobless claims, GDP quarterly and annual, recession 2026/2027, Core PCE,
**30-year mortgage rate**, existing and new home sales, gas/natural gas/oil, ECB/BoE/RBA/BoC/Banxico/BoK.

**NOT listed on Robinhood** (so out of scope, and this is why the check mattered): Kalshi's
`KXRATEHIKE` "number of rate hikes in 2027" ladder. It looked like the most interesting macro market on
Kalshi — Exactly 0 = 6/8, Exactly 1 = 28/36, Exactly 2 = 27/32, Exactly 3 = 18/21, Exactly 4 = 3/6,
5+ = 2/4, implying ~1.9 hikes for the whole of 2027 against 1.73 already priced into Jan+Mar+Apr alone,
i.e. the market thinks the Fed front-loads and then stops for eight months. That is a genuinely
arguable mispricing and **it is untradeable in a Robinhood account, so it does not go in the report.**
Noted here so a later run does not rediscover it and waste the same twenty minutes.
  (Secondary reason to pass even if it were listed: 28/36 is an 8-cent spread on 10.5K contracts of
  lifetime volume. You pay 36 to buy a 32-cent probability — the spread eats the entire claimed edge.)

**Two new facts from Robinhood's page not visible in the series I had queried:**
- Fed **June 2027 "maintains rate" 61%**, **July 2027 "maintains rate" 84%** — the same front-loaded
  path, confirmed on the venue that matters.
- **"Next Fed rate hike — before 2028: 93%"**, which is just the January trade restated.

## [06:15 ET] REJECTED — KXCPIYOY-26DEC — the market is right and I was wrong. Full arithmetic, because
the near-miss is worth recording.
- The apparent setup: November CPI YoY printed **3.7%** (verified, not assumed: Kalshi
  `KXCPIYOY-26NOV` is finalized with `T3.6` resolved **yes** and `T3.7` resolved **no**, so the
  one-decimal BLS value is 3.7%). The December ladder prices a *fall* to 3.3-3.4%:
  Above 3.0% = 99 | 3.1% = 95/96 | 3.2% = 81/82 | 3.3% = 35/36 | 3.4% = 6/7
  → P(=3.2%) 14%, P(=3.3%) 46%, P(=3.4%) 29%, P(>=3.5%) **6%**.
- Translated into the index (CPIAUCNS; Dec-2025 base 324.054, Nov-2026 336.040 — my own 336.040/324.122
  = 3.677% reproduces the verified 3.7% print, so the series and base are confirmed correct):
  YoY 3.3% needs Dec NSA MoM of -0.38 to -0.29% | 3.4% needs -0.29 to -0.19% | 3.5% needs -0.19 to
  -0.09% | 3.6% needs -0.09 to 0.00% | 3.7% needs 0.00 to +0.10%.
- Seasonal base rate, Nov->Dec NSA MoM, 2010-2025 (16 obs): mean -0.106%, median -0.075%, last-10 mean
  -0.043%, range -0.567% (2014) to +0.307% (2021). **Only 6 of 16 years were at or below -0.19%.** On the
  unconditional seasonal alone, P(YoY >= 3.5%) looks like ~60%, against 6 cents. A 54-point gap.
- A 54-point disagreement with a market that has traded 168,774 contracts on that single strike is
  almost always my error, so I looked for the mechanism instead of taking the trade. **Found it:
  gasoline.** FRED `GASREGW`, US regular retail, weekly: 4.478 (09-21) -> 4.153 (11-02) -> 3.505 (11-30)
  -> 3.464 (12-07) -> 3.393 (12-14) -> **3.324 (12-21)**. Monthly averages: Oct 4.310, Nov 3.820,
  Dec-to-date 3.394. That is **-11.4% MoM in November and about -12% MoM in December.**
- Gasoline is ~3-3.5% of the CPI basket, so -12% contributes roughly **-0.36 to -0.42%** to headline NSA
  on its own. That fully accounts for the -0.19 to -0.29% the market needs, and it independently
  explains November's unusually soft -0.44% NSA print (336.040 from 337.511). The seasonal base rate is
  the wrong reference class: this December is not a normal December, it is a December with a 26%
  three-month collapse in pump prices running through it.
- **Verdict: no edge, no trade, not even a watchlist entry.** The 6 cents is correctly priced.
- Cross-check that the ladder is coherent rather than stale: `KXCPIYOY-27JAN` centres on 3.1-3.3%
  (Above 3.1% = 69 on Robinhood), implying the index recovers to ~335.7 in January off a ~335.0
  December — a normal +0.2% Dec->Jan. The whole curve is internally consistent.
- **The finding that survives is bigger than the trade I did not take:** headline inflation is being
  dragged down by energy while the Fed is priced 88% to hike anyway. A central bank hiking into falling
  headline CPI is telling you the decision is being made on core and on inflation expectations, not on
  the headline — which means the energy relief does **not** buy a pause, and the hiking path priced
  above is more robust than a "but inflation is falling" objection would suggest. It also prices the
  oil complex, which is where this thread goes next (see OXY below).

## [06:16 ET] NEWS — an active Gulf tanker-attack supply disruption, and it is still escalating
- Price path, independently verified on FRED daily series rather than taken from the stories:
  WTI (`DCOILWTICO`): 110.01 peak 2026-10-19 -> 84.02 (11-25) -> **77.73 four-month low 2026-12-15** ->
  83.67 (12-17) -> 84.47 (12-21) -> **86.64 (12-22)**. Brent (`DCOILBRENTEU`): 83.33 (12-15) -> 85.39
  (12-16) -> **92.59 (12-17)** -> 92.01 (12-21) -> **93.05 (12-22)**. Brent is +11.7% in five sessions.
- The cause, from reporting: multiple attacks on oil tankers in the Gulf — drone strikes near **Iraq's
  Basra port** and **mine explosions in the Strait of Hormuz** — with Iran reported to have stepped up
  tanker attacks again on 12-21. Brent had set a four-month low on 12-15 on expectations of a 2027
  global surplus; the attacks reversed that in two sessions.
  Sources: https://www.nationthailand.com/news/world/40074805 (week to Dec 18, +6.2%),
  https://www.nationthailand.com/news/40074723 (Dec 16, +3.62%),
  https://nationthailand.com/news/world/40074861 (Dec 21, Iran steps up attacks),
  https://oilprice.com/Energy/Crude-Oil/Brent-Surges-to-94-in-Pre-Christmas-Rally.html
- Brent-WTI spread is **6.41** (93.05 vs 86.64), wide against a typical ~4, which is what a waterborne
  supply disruption looks like — the disruption is to seaborne barrels, not to Cushing.
- **This resolves the apparent contradiction in the CPI work above.** 2026 was an energy-led inflation
  shock (WTI 110 in October), retail gasoline lags crude by 4-6 weeks, so pump prices are only now
  unwinding the autumn spike (-26% since September) and dragging headline CPI down — while crude itself
  has already turned back up. The Fed hiking into falling headline CPI is consistent: the headline
  relief is backward-looking and the forward energy risk just re-opened.
- Honest caveat on the oil bull case: ABN AMRO and others still frame 2027 as a **supply glut**, and the
  12-15 four-month low was that view being expressed. This is a geopolitical risk premium on top of a
  surplus, which is the kind of premium that gaps out on a de-escalation headline.

## [06:19 ET] REJECTED — TBF (and the whole "new short-duration position" lane) — R:R 0.74, fails the 2.0 swing floor
- `TBF` (ProShares Short 20+ Year Treasury) is the awaiting-entry idea from 2026-12-04 at 26.10, last
  **25.72** (2026-12-24 close, finnhub). It is the natural new expression of today's macro read and the
  entry sits *above* the market, which is the breakout style the Performance tab says actually fills.
  It still does not clear the bar, and the arithmetic is worth keeping:
- No TBF price history is available (five-source outage), so volatility was derived from the driver
  instead. FRED `DGS10`, 98 daily observations since 2026-08-03: mean absolute daily change **4.14bp**
  (3.9bp over the last 20 sessions), max 17bp. 10y range since August **4.63 to 5.31**, now **5.02**.
  TLT duration ~17, so 4.14bp is ~0.70%/day in TLT and therefore in TBF (-1x daily): ATR proxy ~$0.18
  on 25.72, or ~$0.25 allowing that close-to-close understates true range by roughly 1.4x.
- Mapping levels through the yield: entry 26.10 is TBF +1.5% from 25.72, i.e. the 10y at ~5.11. A stop
  behind the 2026-12-15 yield low of 4.84 is -27bp from there = TBF -4.6% = **24.90**. A target at a
  retest of the 5.31 August-October yield high is +20bp = TBF +3.4% = **26.99**.
  **R:R = 0.89 / 1.20 = 0.74.** To reach 2.0 with that stop the target must be 28.50, which is the 10y
  at ~5.65 — 34bp above anything printed in five months.
- The only way to make TBF publish is to tighten the stop inside the yield's own weekly range, which is
  precisely the KRE failure the stop floor exists to refuse. **Dropped, not re-levelled.**
- **The general lesson, and it is the reason there is no new rates trade today:** the 10y at 5.02 sits
  mid-range in a 4.63-5.31 band, 29bp below the high and 39bp above the low. The hiking path is already
  in the price — 88 cents of it — so there is no asymmetric entry on the long end in either direction.
  The correct action on this view is therefore to **remove the position that is wrong** (the TLT long)
  rather than to add a new one that is merely right-but-fully-priced. Those are not the same trade and
  only one of them clears the floor.

## [06:22 ET] REJECTED — crypto, both directions, on arithmetic rather than opinion
The weekend guidance says to lean on crypto because it is the only open market, so I priced both sides
properly before passing. BTC 49,340, daily ATR14 2,246.64 (4.57%), crypto swing stop floor 2.5 ATR = 5,617.
- **Long.** The structure is genuinely constructive: higher low 44,547 (12-22) after the 41,034
  capitulation (12-09), higher high 50,633 (12-25). A 2.5-ATR stop lands at **43,723**, which sits just
  under the 44,547 higher low — the volatility floor and the structural level agree, which is the
  confluence you want. For 2.0 R:R the target must be 60,574; the honest structural target is the
  **61,407** breakdown high of the 12-05 candle, giving **R:R 2.15** (12,067 / 5,617). It clears.
  **It fails the expectancy test instead.** The break-even hit rate at 2.15 is 1/(1+2.15) = **31.7%**.
  That is the claim: BTC rallies 24% back to the pre-crash level before falling 11%, while the shock
  that caused the crash — the 12-09 hike — is intact and another is 88% priced for January. I do not
  believe better than 31.7%, so the expectancy is negative at my own number and the idea is dead. Note
  the mechanism: it is not the ratio that refuses this, it is `win_probability`.
- **Short.** Entry at the 50,990 swing high (12-13 candle) with a 5,617 stop at 56,607 and a target back
  at the 44,547 higher low gives 6,443 / 5,607 = **1.15**. To reach 2.0 the target must be 39,756, i.e.
  **below the 41,034 capitulation low** — a new-lows claim. Pushing the entry up to the 57,000-58,000
  breakdown shelf gets R:R to ~2.4 but the entry is then 15% above spot and only fills on a rally that
  has already damaged the thesis.
- So: the long needs a 24% retrace to pay and the short needs new lows to pay, and spot sits in the
  middle of a 41,034-61,407 void with nothing nearby. **No crypto trade today.** This is the honest
  answer to "the weekend should lean on crypto", not an omission.

## [06:23 ET] REJECTED — KXRECSSNBER-27 at 25c — I had a thesis, read the rules, and it was wrong
- The hypothesis: NBER dates recession peaks 4-12 months in arrears, so a market closing 2028-01-31 on
  a recession that *starts* in 2027 would be structurally biased to NO, making NO at 74/75 cheap.
- **Read the resolution rules and the hypothesis is void.** Despite the `RECSSNBER` ticker there is no
  NBER involvement: "If there are two consecutive quarters of negative GDP growth in Q4 2026 through
  Q4 2027, according to the Bureau of Economic Analysis, then the market resolves to Yes", on the
  **Advance Estimate** quarter-over-quarter annualised figure, with Q4 2026 + Q1 2027 explicitly
  qualifying. Purely mechanical, no dating lag, no edge.
  Source: https://api.elections.kalshi.com/trade-api/v2/markets/KXRECSSNBER-27
- Second attempt at an edge, also abandoned: the single-quarter GDP ladder prices P(negative) at ~4-5%
  for Q4 2026 (`KXGDP-27JAN28-T0.0` 95/96, vol 2,738), ~7-17% for Q1 2027 (83/93, **vol 327, OI 45**)
  and ~4-12% for Q2 2027 (88/96, vol 1,058). Chaining those with a generous 45% conditional
  autocorrelation gives roughly 10-15% for a consecutive pair, against 25% on the recession market.
  **But the recession market has traded 1,388,344 contracts against 327 on the Q1 leg, and Q3/Q4 2027
  are not listed at all.** A 10-point disagreement sourced from markets three orders of magnitude
  thinner is not an edge, it is reading noise and calling the deep market wrong. 25c is also only ~2.5x
  the unconditional base rate for a 5-quarter window, which a hiking cycle into a +0.19 curve justifies.
- **Watchlist, not a trade.** It is the single most liquid macro contract available and worth tracking
  as a regime gauge; it is not mispriced.

## [06:23 ET] WATCHLIST (forward) — the gasoline base effect, not yet tradeable
- Retail gasoline lags crude by roughly 4-6 weeks. Crude bottomed 2026-12-15 at 77.73 WTI and is back to
  86.64; pump prices are still falling (3.464 -> 3.393 -> 3.324 over 12-07/12-14/12-21) because they are
  still working off the October 110.01 crude peak. **January pump prices should stop falling and turn.**
  That is a clean, mechanical, dated thesis.
- **It cannot be traded today**: the only open AAA national-average market is `KXAAAGASM-26DEC31`, which
  resolves in five days and centres on 3.32-3.34 (Above 3.32 = 63/65, Above 3.34 = 29/32) — a known
  quantity on a slow weekly average, no edge. **No January 2027 contract is listed yet.** Check
  `KXAAAGASM` and `KXGASMAX`/`KXGASMIN` on the next run; when a January or Q1 ladder appears, this is a
  ready-made idea with the mechanism already evidenced.

## [06:23 ET] POSITION REVIEW — the nine open positions with no change, and why each is a hold
All last prices are the 2026-12-24 close (finnhub, session closed). Every name rallied on 12-24's
shortened session, which is thin-tape holiday drift and is not information.

- `HII` +23.0% (322.18) — **update emitted**: stop 238.50 -> 300.00, target 324.81 unchanged, 0.8% away.
- `NRG` +13.1% (109.45, entry 96.77, target 127.53, stop 86.00) — **hold, no change.** This is the
  rate-sensitive long with an idiosyncratic driver and it is the one being kept while XLU is cut. Target
  is 16.5% away, stop 21% below; nothing new today touches the power-demand thesis.
- `IWM` SHORT +0.9% (268.07, entry 270.50, target 238.69, stop 284.50) — **hold, no change.** Short small
  caps into a Fed priced 88% to hike is the right side of today's macro; small caps carry the most
  floating-rate debt of any index. No new information, and the entry must not be re-levelled.
- `RTX` +6.2% (211.38) and `LMT` +0.7% (624.79, opened 12-24) — **hold both, no change, and note the
  restraint.** The Gulf tanker attacks and Iranian escalation are genuinely supportive of defence primes
  and I could have written that up as new conviction on both. I did not: HII, RTX and LMT are already
  three defence longs, which is exactly the config/strategy.md correlation cap of three ideas per driver.
  Adding a fourth defence idea, or re-pitching two of these on one week's headlines, is how the cap gets
  broken by accident. The news is logged; the book is already as long this theme as it is allowed to be.
- `KHC` +6.8% (24.57) and `CAG` -6.0% (13.53) — **hold both, no change.** Packaged food, no news, no
  earnings inside the fetched 14-session calendar. CAG is the worst-performing open position; it is held
  rather than cut because nothing has happened to it, which is a different fact from it working.
- `ABT` +4.9% (108.03) and `CVS` +0.5% (80.43) — **hold both, no change.** No news, no catalyst inside
  the horizon.
- `ADBE` -4.0% (209.30, entry 218.00, target 309.10, stop 187.70) — **hold, no change.** The one worth
  flagging for a later run: a long-duration software name is the wrong asset class for a hiking cycle,
  and the 309.10 target implies +42% from here. Not cut today because the stop at 187.70 is still 10%
  away and the thesis has not been tested, but it is the next candidate for the treatment XLU got.
- Concentration note for synthesis: after the TLT and XLU exits the book still holds KHC, CAG, ABT and
  CVS — four defensive-yield equities — against the same driver. That is one over the cap and should be
  addressed on a day with working price data, which today is not.

## [06:24 ET] AWAITING-ENTRY REVIEW — the four that are not Fed contracts
- `ARKK` SELL_SHORT @ 78.50 (published 2026-12-03), last **77.20**. **Let it expire unfilled.** The
  published idea carries `time_stop: 2026-12-31` and a red-team-narrowed entry window of 78.00-78.70 with
  an explicit "do not short below 78.00"; ARKK is now 1.0% below the floor of that window, so the only
  way to fill it is to break the instruction the red team wrote. Re-levelling is not available either:
  the 85.00 stop was justified against the 50-day at 80.87 and a 1.8-ATR ETF floor, and with the
  price-history outage I can recompute neither today. It expires in five days; let it.
- `TBF` BUY @ 26.10, last 25.72 — **dropped**, with the arithmetic above (R:R 0.74).
- `PFE` BUY @ 26.00 (published 2026-12-22, 2x), last **26.71** — **leave the level unchanged, do not
  chase.** The market is 2.7% above the entry, which means the pullback entry simply has not come; that
  is the order working as designed, not a reason to move it up. Nothing has changed on PFE.
- `/MBTZ6` SHORT @ 74,075 — **retired**, see the 06:08 block: expiring contract month, level 50% above
  spot, and the move it was aimed at has already happened.

## [06:25 ET] REJECTED — KXBTCMINY-27JAN01-40000 ("BTC below $40,000 at any point in 2026") at 3/4c
- The most tempting contract I found: 3,658,483 contracts of volume, 608,056 OI, five days to resolution,
  and it looked cheap. BTC 49,340 needs -19% to touch 40,000 before 2027-01-01 05:00 UTC (T = 5.75 days).
- Realized daily log-return sigma from the 30 daily closes I built out of CoinGecko 4h candles: **4.68%**
  (89.4% annualised). Horizon sigma over 5.75 days = 11.2%, ln(40000/49340) = -0.2099 = **-1.87 sd**.
  Driftless one-touch via reflection, P = 2*N(-1.87) = **6.2%** against a 4-cent ask. On its face a
  50%-plus expected return on a lottery ticket, which is exactly the lane conviction 2 exists for.
- **It does not survive the sensitivity check, so it is not an edge.** Re-running the same calculation at
  0.8x and 1.25x the vol input: **1.9%** and **13.5%**. The market's 3-4c sits inside that band. And the
  input is biased high in a specific, knowable way: the 30-day realized window *contains the crash* — the
  2026-12-05 candle alone traded 61,407 to 42,615 — so it measures a capitulation week and is being
  applied to a holiday week. Forward vol over New Year is more likely to be the 0.8x case than the 1.0x
  case, which puts fair value at or below the ask.
- **A disagreement that exists only at my chosen vol input is not a disagreement with the market.** Pass.
  Recorded in full because the arithmetic is reusable and because 4 cents on 3.7M contracts is precisely
  the kind of contract that looks like free money and is not.

## [06:26 ET] SOURCE FAILURE CONFIRMED PERSISTENT — equity price history, retried 25 minutes later
- Re-ran `history XLE --days 120` at 06:25 after the first failure at 06:04. Identical result: nasdaq
  ReadTimeout on both the stocks and etf endpoints, yahoo 429 on query1 and query2, twelvedata and
  alphavantage no key, stooq no history (JS browser challenge). **This is a sustained outage, not a
  transient blip**, and no equity or ETF ATR, swing high/low, or moving average is available today.
- What this means for the three stop levels in today's candidates, stated plainly for the red team:
  **ITB 90.00 and HII 300.00 could not be checked against the 1.8-2.0 ATR floor**, because ATR cannot be
  computed. Both are trailing stops on positions already in profit (+9.6% and +23.0%), chosen as
  structural retreats rather than from measured volatility, and both are wider than the distance to their
  respective targets. `validate_report.py` should report `check_stop_distance` as unavailable rather than
  passed, and unavailable must not be read as passed.
- `TLT` and `XLU` carry `stop: null` by design — they are exits of open longs, not new positions, so
  there is no stop to verify. `OXY` keeps its original 49.00 stop from 2026-12-12, unchanged.
- Quotes are unaffected: finnhub returned every symbol asked for, at the 2026-12-24 close. Crypto OHLC
  via CoinGecko is fully available. FRED is fully available. Kalshi is fully available.

## [06:27 ET] SHAPE OF THIS REPORT, STATED PLAINLY
Five candidates, and **not one of them is a new entry.** Two exits (TLT, XLU), two stop amendments on
winners (ITB, HII), one hold with a strengthened thesis (OXY). That is the honest output of this
morning, and the reasons are specific rather than an apology:
1. **The macro view is right and fully priced.** The Fed hiked on 2026-12-09 and is 88% to hike again on
   2027-01-27. Every instrument that expresses it — TBF, the 10y itself, the Fed contracts — is either
   mid-range or trading at 88 cents. Removing the position that is wrong beat adding one that is merely
   right-but-priced, and TBF's 0.74 R:R is the proof rather than the assertion.
2. **Equity price history was down all morning**, so no new equity idea could be levelled honestly.
3. **Crypto, the asset class the weekend is supposed to lean on, priced out in both directions** — the
   long fails expectancy at 31.7% break-even, the short needs new lows, and spot sits mid-void.
4. **Four separate event-contract ideas were worked and all four failed**: CPI (the market was right and
   gasoline is why), recession 2027 (rules read, no NBER lag, and the cross-market edge was noise from
   327-contract markets), BTC one-touch (edge vanishes under a vol sensitivity check), gasoline base
   effect (no January contract listed yet). `KXRATEHIKE` was the best of them and is not on Robinhood.
5. The holiday calendar is empty: the fetched 14-session earnings calendar reaches 2027-01-08 and
   contains nothing of size — the first real prints are STZ, JEF, AYI, RPM, CMC and SNX on 01-05/01-06.
**Against a track record of 7/62 to target and -5.1% average, a morning that adds no new risk and takes
two correlated longs off the book is a feature.** The thing that produced -5.1% was not a shortage of
ideas; it was 62 versions of one idea — long duration-sensitive risk into a tightening cycle — and
three of today's five candidates reduce exactly that exposure.

## [06:28 ET] RESEARCH COMPLETE
- candidates: **5** — TLT (sell/exit, conv 4), OXY (buy/hold, conv 4), ITB (sell_short/stop raised,
  conv 4), XLU (sell/exit, conv 3), HII (buy/stop raised, conv 3). All five are position management;
  zero new entries, deliberately.
- rejected with arithmetic recorded: TBF (R:R 0.74), BTC long (expectancy below the 31.7% break-even),
  BTC short (needs new lows), KXCPIYOY-26DEC (correctly priced; gasoline -12% MoM is the mechanism),
  KXRECSSNBER-27 (rules read, no structural edge; cross-market signal was noise), KXBTCMINY-40000
  (edge inside the vol error bar), KXRATEHIKE-2027 (arguable edge, not Robinhood-tradeable), ARKK
  (below the red team's entry floor, expires 12-31 — let it), PFE (level unchanged, do not chase),
  /MBTZ6 (expiring contract, stale level).
- coverage gaps:
  - **No equity/ETF ATR, swing levels or moving averages all morning** — five-source history outage,
    confirmed persistent across a 21-minute retry. This is the binding constraint on the whole run.
  - **No index or VIX quote** (spx, ndx, dow, russell2000, vix, es/nq futures, DXY, gold, WTI quote all
    ok:false), so there is no read on equity-market regime beyond individual closes.
  - Small and micro caps: not hunted at all. They require price history for liquidity and volatility
    screening and none was available. This is the lane most damaged by the outage.
  - Robinhood's *crypto* prediction-market listings were not verified against the venue (only the
    economics page was). Immaterial today because every crypto event idea was rejected on arithmetic
    before availability mattered, but a future crypto event contract needs that check first.
  - Core CPI / core PCE not examined directly; the inflation read here is headline plus the energy
    decomposition.
- sources that failed: `history` (all symbols — nasdaq ReadTimeout, yahoo 429, stooq JS challenge,
  twelvedata/alphavantage no key); `macro` market block (12 of 13 quotes); `market_data.py events`
  (two code defects, see the 06:05 block — no `series_ticker` filter and the Kalshi `*_dollars` field
  rename, so it reports null prices on live markets; worked around by querying Kalshi directly).
- sources that worked: finnhub quotes, finnhub earnings calendar, finnhub insiders, CoinGecko spot and
  OHLC, FRED (DGS10, DFF, T10Y2Y, CPIAUCNS, MORTGAGE30US, GASREGW, DCOILWTICO, DCOILBRENTEU), Kalshi
  trade-api v2 direct, robinhood.com prediction-markets pages.

## [06:28 ET] ADDENDUM — follow-through on the energy view, and a phantom edge caught by verifying
Two things done with the remaining budget. Neither produced a trade; one is a warning.

**1. There is no event-contract expression of the oil thesis.** Kalshi lists the series (`WTI`, `WTIW`,
`WTIH`, `WTIMAX`, `WTIMIN`, `KXIEAOIL` "Will the IEA approve a strategic oil reserves release?") but
**every one of them returns zero open markets right now**. The only open crude contract is
`KXWTIVSBRENT-26DEC31`, Brent 95/96 vs WTI 4/6 on a market that resolves in five days — already decided,
and merely restating the widened Brent-WTI spread I had measured. Robinhood's economics page likewise
lists oil *production* and rig counts but no crude *price* market. So the Gulf disruption can only be
traded through equity, which is what OXY already is. No new idea.

**2. A 20-point "edge" that did not exist.** The Robinhood crypto page fetch reported ETH's yearly-low
market, "How low will Ethereum get in 2026 — below $1,250", at **22%**. ETH's 2026 low in my CoinGecko
data is 1,253.92, four dollars above the strike, so 22 cents on a contract needing only -20.5% more
looked like a clean sell. **Checked it against Kalshi before acting and the real quote is 2 / 3 cents**
(last 4, volume 1,150,003, OI 115,320) — `KXETHMINY-27JAN01-1250`. The 22% was a misread by the page
summariser, not a market price.
  - My own model agrees with the real price, not the phantom one: ETH 1,573.47, daily log sigma ~5.4%,
    horizon sigma over 5.75 days 12.9%, ln(1250/1573.47) = -0.2301 = -1.78 sd, one-touch 2*N(-1.78) =
    **7.5%** — and biased high for the same reason as the BTC calculation, because the realized window
    contains the 12-05 crash. 2-3 cents is fair.
  - **The operating rule this produces, for every future run: use the Robinhood page to establish what
    is *listed*, and Kalshi's API to establish the *price*.** The venue check and the quote are two
    different questions and only one of them survives being read off a summarised web page. Every price
    in today's notes came from the Kalshi API or FRED; the Robinhood figures quoted in the 06:12 venue
    block were used only to confirm the markets exist and agree to within a cent, and that
    cross-check held for all five economics markets — it was the crypto page that drifted.

## [06:29 ET] RESEARCH COMPLETE (final — supersedes the 06:28 block, which stands except for the
Robinhood-crypto coverage gap, now closed)
- candidates: **5**, unchanged — TLT, OXY, ITB, XLU, HII. No new entries.
- Robinhood crypto prediction markets: **verified listed** — BTC/ETH/SOL/XRP/DOGE/HYPE/BNB yearly high
  and low, monthly high and low, year-end range, daily, intraday and 15-minute. That coverage gap from
  the 06:28 block is closed; the conclusion does not change, because every crypto event idea was
  rejected on arithmetic and the two one-touch contracts examined (BTC below 40,000 at 3/4c, ETH below
  1,250 at 2/3c) are both fairly priced against my own vol model.
- Remaining gaps as stated at 06:28: no equity/ETF price history all morning (confirmed persistent on a
  21-minute retry), no index or VIX quote, no small/micro-cap hunt, core CPI and core PCE not examined.

## [06:29 ET] CONVICTION AUDIT — evidence-kind counts vs claimed scores
Checked each candidate's distinct `evidence` kinds against the conviction table before finishing:
- `TLT` 3 kinds -> supports 4, claimed **4**. Match.
- `OXY` 3 kinds -> supports 4, claimed **4**. Match.
- `XLU` 2 kinds -> supports 3, claimed **3**. Match.
- `HII` 2 kinds -> supports 3, claimed **3**. Match.
- `ITB` **4 kinds -> supports 5, claimed 4 — deliberately one below.** Not an error and not to be
  "corrected" upward without thought: the four confirmations are real, but ITB has been published five
  times by this report and prior_context names that as the anchoring pattern. A 5 on the fifth
  publication of the same short is the kind of self-reinforcement the evidence count was introduced to
  prevent. Flagged here so the red team can raise it to 5 on the evidence if it disagrees with that
  reasoning, rather than treating the gap as a miscount.
