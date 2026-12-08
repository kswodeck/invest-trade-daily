# Research log — 2026-12-08

## [06:03 ET] MACRO — rates, crypto, data availability
- US 10y 5.01% (2026-12-04), prev 5.08 — yields easing at the long end. source: https://fred.stlouisfed.org/series/DGS10
- US 2y 4.79% (2026-12-04), prev 4.86. 10y-2y curve +0.22 (2026-12-07). source: https://fred.stlouisfed.org/series/T10Y2Y
- Fed funds effective 3.89% (2026-12-04), unchanged. source: https://fred.stlouisfed.org/series/DFF
- Unemployment 4.0% (Nov 2026), prev 4.1% — labor market firming slightly. source: https://fred.stlouisfed.org/series/UNRATE
- CPI index 337.476 (Oct 2026) vs 336.298 prior month. source: https://fred.stlouisfed.org/series/CPIAUCSL
- TLT proxy (bonds_20y) 80.63 pre-market, +0.15%. source: finnhub via scripts/market_data.py
- Crypto deep bear: BTC $47,514 (+0.06% 24h), ETH $1,449.23 (-2.11%), SOL $59.99 (-3.29%). source: https://www.coingecko.com
- DATA GAP: Yahoo Finance returning HTTP 429 across the board — SPX/NDX/DJI/RUT/VIX/DXY/gold/WTI index quotes all failed. Finnhub covers single equities/ETFs but not CFD indices. Index context today is weaker than usual; no index level is quoted that was not fetched.

## [06:07 ET] PRICE BASIS — what "now" means this morning
- All equity prices below are the **2026-12-07 regular-session close** (finnhub, age ~842 min at 11:01 UTC, session reported `pre`). At 06:0x ET Tuesday that is the freshest honest equity price. It is a closed market, not stale data.
- Monday 2026-12-07 was a broad risk-off session in this book: LULU -5.53%, HUN -4.83%, HII -2.73%, CVS -2.65%, DKS -2.62%, ADBE -1.69%, IWM -1.58%, RTX -1.50%, LEN -1.38%. Up: ABT +2.56%, AAPL +1.04%, VZ +0.56%, KHC +0.55%.
- Open-position closes (2026-12-07): ADBE 214.91, LULU 96.89, LEN 78.57, CAG 14.51, AAPL 349.46, IWM 271.44, VZ 48.72, DKS 138.81, HUN 8.86, CVS 83.77, XLV 185.34, TLT 80.63, XLU 44.16, RTX 203.16, ABT 106.47, HII 306.53, OXY 54.56, KHC 25.68, PFE 28.92. source: scripts/market_data.py quote (finnhub)

## [06:08 ET] CALENDAR — dated catalysts inside 10 sessions (fetched)
source: scripts/market_data.py earnings --days 14 (finnhub earnings calendar)
- **2026-12-09 AMC: ADBE** (open position), **LULU** (open position), **AVGO**; also CHWY bmo, CPB bmo, RH, MTN amc
- 2026-12-10: COST amc, CIEN bmo, BIRK bmo, SFIX amc, UEC bmo, PTIV
- 2026-12-14 AMC: ORCL
- 2026-12-15: GIS, HEI amc, NDSN amc, TTC amc
- **2026-12-16 AMC: LEN** (open position); also NKE amc, JBL, ABM bmo, FCEL amc
- **2026-12-17: CAG** (open position); also ACN, MU amc, KMX, PAYX, CTAS, FDS
- 2026-12-18: CCL amc, DRI
- **Shape of today: four of the 19 open positions report inside ten sessions** (ADBE and LULU tomorrow after the close, LEN on the 16th, CAG on the 17th). This is a position-management morning before it is an idea-hunting one.

## [06:10 ET] MACRO — THE FED HIKES TOMORROW, 98% PRICED, AND THE DECEMBER TRADE IS DEAD
`KXFEDDECISION-26DEC`, FOMC decision **2026-12-09, market closes 18:59Z = 13:59 ET**.
Live board (field names are now `*_dollars`; see data-quality note below):

| Outcome | Last | Yes bid/ask | Open interest |
| --- | --- | --- | --- |
| Hike 25bp | **0.98** | 0.97 / 0.98 | 7,031,892 |
| Hike >25bp | 0.01 | 0.00 / 0.01 | 9,316,549 |
| Hold | 0.01 | 0.01 / 0.02 | 15,068,449 |
| Cut 25bp | 0.01 | 0.00 / 0.01 | 2,534,347 |
| Cut >25bp | 0.01 | 0.00 / 0.01 | 1,288,897 |

source: https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXFEDDECISION
- A 25bp hike tomorrow is as priced as anything gets. **Both awaiting-entry December Fed
  contracts are now worthless, not pending:** `-H0` YES published at 10c trades **1c**
  (bid 1 / ask 2), `-H26` YES published at 5c trades **1c** (bid 0 / ask 1). Yesterday's
  run already marked them dying at 2c; today they are at the floor with one session left.
  They must be closed in the report as dead, not carried as live orders.

## [06:11 ET] MACRO — JANUARY IS THE LIVE FED QUESTION, AND IT IS A COIN FLIP
`KXFEDDECISION-27JAN`, decision **2027-01-27**, closes 18:59Z:

| Outcome | Last | Yes bid/ask | Open interest |
| --- | --- | --- | --- |
| Hike 25bp | **0.56** | 0.55 / 0.56 | 206,221 |
| Hold | **0.43** | 0.41 / 0.42 | 157,224 |
| Hike >25bp | 0.03 | 0.02 / 0.03 | 80,039 |
| Cut 25bp | 0.02 | 0.01 / 0.02 | 128,553 |

source: https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXFEDDECISION
- Read: the market has tomorrow's hike settled and genuinely does not know whether it is
  followed. A back-to-back hike is 56c. **This is where a Fed disagreement is still
  payable, and the December board is where it is not.** I need a documented reason to
  take a side before trading it — see the falsification note later.

## [06:12 ET] MACRO — I AM CORRECTING YESTERDAY'S INFLATION FRAME, FROM FETCHED MARKETS
Yesterday's run wrote that the Fed is hiking on core running "+0.3% m/m for a third
straight month, ~4.3% annualised". The *monthly* figure is right; the level it implies is
not what the inflation board prices. **November CPI, all resolving 2026-12-10 13:25-13:29Z
(08:25-08:29 ET), the morning after the hike:**

| Board | Market-implied November outcome | Key strikes |
| --- | --- | --- |
| `KXCPI-26NOV` (headline m/m) | modal **-0.2%** | >-0.2% = 0.69, >-0.1% = 0.29, >0.0% = **0.02** |
| `KXCPIYOY-26NOV` (headline y/y) | **~3.6%** | >3.5% = 0.91, >3.6% = 0.60, >3.7% = 0.19 |
| `KXCPICOREYOY-26NOV` (**core** y/y) | **~2.85%** | >2.7% = 0.90, >2.8% = 0.67, >2.9% = 0.24, >3.0% = 0.01 |

sources: https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXCPI ,
https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXCPIYOY ,
https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXCPICOREYOY
- **Core y/y is priced at 2.8-2.9%, with "above 3.0%" at one cent on 25,594 of open
  interest.** Against a 3.89% effective funds rate that is a real policy rate above 100bp
  *before* tomorrow's hike. The "inflation is not beaten, the Fed is hiking on hot core"
  story does not survive contact with the board: core is near target and the Fed is
  tightening into it.
- That matters for position management far more than for new ideas: it means tomorrow's
  hike is **a policy-error risk, not an inflation-confirmation**, and the thing most likely
  to be repriced is not bonds but anything whose earnings depend on domestic demand —
  which is most of this book.
- Honest limit: this is the *market's* nowcast, not a published statistic. No official
  November CPI exists until 08:30 ET Thursday. I am quoting prices, not data.

## [06:12 ET] NEWS — Fed dissent board, as a read on the vote
`KXFEDDISSENT-26DEC` (closes 2026-12-09 18:55Z): Waller **0.32** (bid 0.26 / ask 0.32) is
the only non-trivial dissent price; Kashkari 0.10, Powell 0.08, Bowman 0.07, Cook 0.06,
Logan 0.06, Warsh 0.03. Open interest is tiny (Waller 2,784; most under 1,000) so this is
colour, not a tradeable market — it does not clear the liquidity bar and I am not pitching
it. Worth noting that the market thinks the one likely dissenter is the *hawk* who argued
for 50bp, i.e. the risk skew at the meeting is toward a hawkish surprise, not a dovish one.
source: https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXFEDDISSENT

## [06:13 ET] DATA QUALITY — two real gaps, recorded
1. **Yahoo Finance is HTTP 429 for this run.** Every index/VIX/DXY/gold/WTI quote in
   `market_data.py macro` failed. Finnhub does not serve CFD indices. There is no fetched
   S&P, Nasdaq, VIX or dollar level in this report, and I have quoted none.
2. **`market_data.py events` returns nulls for every price.** Kalshi's API now serves
   `last_price_dollars` / `yes_bid_dollars` / `open_interest_fp`; the parser reads the old
   `last_price` / `yes_bid` / `open_interest` names. Every event-contract price above was
   fetched directly from the REST endpoint instead. This is a code bug worth fixing, and
   until it is, `events` will silently report a liquid market as having no price.

## [06:16 ET] DATA GAP — the options-implied move is unavailable again
`market_data.py implied` returns HTTP 401 Unauthorized from `query1.finance.yahoo.com/v7/finance/options/*`
for LULU, ADBE and AVGO. Yesterday's run hit the same wall. So for the two earnings prints
this book is exposed to tomorrow, **there is no fetched options-implied move** and I will not
guess one. Stop and target sizing below is ATR-based only, and that is stated on each idea.
`market_data.py short` also timed out against api.nasdaq.com for both names — no short-interest
read today.

## [06:17 ET] POSITION UPDATE — LULU — opened 2026-11-25 at 106.05, close 96.89, -8.64%
- ATR14 **4.8979** (5.06%), sma20 105.33, 30-day range 96.445-114.73, $285.7M/day. source: https://api.nasdaq.com/api/quote/LULU/historical
- Earnings **2026-12-09 AMC**, est EPS 1.1296 / rev $2.361B. source: fetched finnhub calendar
- The arithmetic that decides it: the smallest honest stop (2.0 ATR for a swing stock) from the
  106.05 entry is **96.25**. The stock closed at **96.89 — 0.66% above it**, and 0.46% off the
  30-day low. The published 95.50 stop is **0.28 ATR** from the current price.
- Positioning: bullish share **4.7%** (1 strong buy / 1 buy / 32 hold / 6 sell / 3 strong sell,
  2026-12-01), revision direction deteriorating. Sole 6-month open-market insider buy: Charles
  Bergh, 4,275 sh at 117.05 on 2026-06-15 — 17% underwater. Beat by 12.5% in September.
  source: https://finnhub.io/api/v1/stock/recommendation
- decision: **EXIT IN FULL before 16:00 ET on 2026-12-09.** Not a trim. The position is already
  sitting on its own correctly-sized stop with a binary print one session away; there is no
  version of this trade that holds the print and also has a working risk control.
- action: captured via add_candidate.py (conviction 4, win prob 0.34 vs 32% break-even — the
  deliberately minimal edge claim is the point: there is essentially none left).
- Note on the repetition guard: LULU has now been pitched 5 days running. This entry ends it
  rather than extending it.

## [06:22 ET] PRIMARY DOCUMENT — ADBE has a brand-new CEO and tomorrow is his first print
Read Adobe's **8-K/A filed 2026-12-01** (Item 5.02), which the filings sweep surfaced. It is
not boilerplate and it changes how the open ADBE position should be held.
source: https://www.sec.gov/Archives/edgar/data/796343/000079634326000175/adbe-20260902.htm
- **Anil Chakravarthy is President and CEO effective 2026-12-01**; Shantanu Narayen retired as
  CEO and became Executive Chair. The original 8-K was filed 2026-09-08; this amendment adds
  the letter agreements, signed 2026-11-27.
- **The compensation committee's own price hurdles are the valuation anchor:** a one-time $20M
  special performance award pays out only against **stock-price hurdles of $385 to $730**,
  which the filing itself describes as a **10% to 25% compounded annual growth rate** across
  FY2027-FY2031, first measured in FY2029, vesting 50/25/25.
- Back out the base: 385 / 1.1^5 = **$239.1**, which lands on the fetched 50-day SMA of 239.12.
  The board effectively struck the new CEO's award off ~239 and the stock closed at **214.91**,
  10% below its own starting line.
- Also disclosed: a **$35M FY2027 annual equity award** in January 2027 (70% PSU / 30% RSU),
  a $25M Executive Chair RSU grant to Narayen on 2027-01-25, and a new 2026 Change of Control
  Plan replacing the 2023 plan that expires 2026-12-13.
- **Why this is a risk and not a bull point for tomorrow:** a chief executive eight days into
  the job, whose own five-year award is measured from a base ~11% above the current price, has
  every incentive to reset guidance now. A kitchen-sink FY2027 guide is the modal outcome.

## [06:23 ET] VALUATION — ADBE is at 9.1x its own trailing earnings
Trailing four **reported** quarters, from the fetched surprise record: 6.13 (Sep-26) + 5.96
(Jun-26) + 6.06 (Mar-26) + 5.50 (Dec-25) = **23.65**. At 214.91 that is **9.09x**. These are
consensus-basis (non-GAAP) figures, which is the basis the estimates are struck on — stated so
the multiple is not mistaken for GAAP. Bear case used: **166 = 7.0x the same 23.65**, a
no-growth software multiple and below the fetched 120-day low of 190.12.
source: https://finnhub.io/api/v1/stock/earnings
- Stated plainly because it decides the ratio: at the previously published **331.10** target this
  idea computes **2.18:1** against that bear case and **does not clear** the 2.5 long-term floor.
  It clears only on the board's **385** hurdle (3.21:1). I have used the sourced number and said
  which one is carrying the ratio rather than leaving the reader to find out.
- decision: **hold the first third at ~1.5% of capital, add nothing before the 12-09 print**,
  resume thirds under 200 and 190 afterwards. Invalidation is net new Digital Media ARR down y/y
  two quarters running, or subscription gross margin under 85% — not a price.
- action: captured via add_candidate.py (conviction 5 on four distinct evidence kinds; the
  deteriorating-revision and insider-selling read is deliberately in `counter_argument`, not in
  `evidence`, because negative evidence must not inflate the conviction of a long).

## [06:27 ET] PRIMARY DOCUMENT — TOLL BROTHERS GUIDED FY27 UNITS DOWN. That was LEN's exit gate.
Yesterday's run named Monday night's TOL print as the condition that would decide the open LEN
position: "if TOL guides down on orders". **It did.** Read the 8-K exhibit 99.1 filed 2026-12-07.
source: https://www.sec.gov/Archives/edgar/data/794170/000079417026000118/tol-10312026x8kexh991.htm

| FY26 Q4 (qtr ended 2026-10-31) | Actual | Year ago | Change |
| --- | --- | --- | --- |
| EPS, diluted | $4.11 | $4.58 | -10.3% |
| Net signed contract value | **$2.11B** | $2.53B | **-16.6%** |
| Contracted homes | **2,217** | 2,598 | **-14.7%** |
| Backlog value | **$4.81B** | $5.49B | **-12.4%** |
| Homes in backlog | 4,097 | 4,647 | -11.8% |
| Home sales gross margin | 23.0% | 25.5% | -250bp |
| Adjusted gross margin | 25.3% | 27.1% | -180bp |

FY2027 guidance: **deliveries 8,500-9,500 units against 10,484 actually delivered in FY2026** —
a planned **9.4% to 18.9% volume decline**. Adjusted gross margin guided to 25.0% from 25.8%.
Q1 SG&A guided at **14.7%** of home sales revenue against 8.4% in Q4 — severe deleveraging.
CEO Karl Mistry, in the release: "we experienced a **meaningful slowdown in buyer demand as
mortgage rates rapidly increased** and economic uncertainty, stock market volatility,
geopolitical tensions, and weakening consumer sentiment further weighed on an already soft
housing market."
- Honest limit: TOL reported **after Monday's close**, so the 144.64 (-0.63%) TOL price I hold is
  pre-reaction. I have not seen how the group traded on this and I am not guessing. The release
  itself is the evidence; the tape's verdict arrives today.
- Monday closes for the group, pre-reaction: TOL 144.64 (-0.63%), DHI 149.00 (-0.41%),
  PHM 128.21 (+0.04%), KBH 46.08 (-1.03%). source: scripts/market_data.py quote
- decision: **EXIT LEN IN FULL at today's open.** Toll is the luxury builder with the strongest
  balance sheet in the group; Lennar sells to the rate-sensitive volume buyer and prints into the
  same demand on **2026-12-16 AMC**. Do not wait for the 71.78 stop.
- action: captured via add_candidate.py (conviction 4, win prob 0.33 vs 32% break-even).
- Note: this reverses yesterday's conviction-5 HOLD on LEN, and the reason is not a change of
  mind — it is the pre-stated condition resolving. That is the gate working.

## [06:33 ET] POSITION UPDATE — IWM — short opened 2026-11-18 at 270.50, close 271.44, -0.35%
- ATR14 **5.4876** (2.02%), sma20 **273.034**, sma50 **275.878**, 120d range 256.32-305.18, $6.84B/day.
  source: https://api.nasdaq.com/api/quote/IWM/historical
- Monday's close at 271.44 put it **below both moving averages**, having closed above both on
  12-03 (276.71) and 12-04 (275.80). That is the confirmation the 2026-12-05 "cover before the
  Fed" call did not have.
- Stop 284.50 = **2.55 ATR** from entry and above the fetched 20-day high of 283.79. R:R 2.27:1.
- Relative strength, and it cuts against the trade: **IWM has outperformed SPY by 1.79 points over
  one month** (+0.17% vs -1.62%); over three months it lags by 2.03 points (-7.88% vs -5.85%).
  source: scripts/market_data.py relstrength IWM --peer SPY
- decision: **HOLD through the 12-09 decision, stop unchanged at 284.50, add nothing**, reduced
  size. Reverses the 12-05 instruction to cover, on the moving-average break.
- action: captured (conviction 3 — two distinct evidence kinds only; the relative-strength read is
  negative evidence and is in `counter_argument`, not `evidence`).
- Instrument note: per `config/universe.md` a *new* bearish Russell view belongs in **/M2K**, and
  if this is covered and re-established it should be **/M2KH7** (March) — /M2KZ6 expires inside two
  weeks. Converting an existing position pays the spread twice for an unchanged view, so it stays.

## [06:35 ET] VALUATION — the packaged-food group, computed from fetched trailing EPS
All four on the identical basis (sum of the last four *reported* quarterly EPS from the fetched
surprise record, against Monday's close). source: https://finnhub.io/api/v1/stock/earnings

| Symbol | Close | Trailing EPS | Multiple | Bullish share / direction |
| --- | --- | --- | --- | --- |
| **CAG** | 14.51 | 1.72 | **8.44x** | 4.0%, flat |
| GIS | 33.20 | 3.44 | 9.65x | 7.4%, deteriorating |
| CPB | 23.77 | 2.17 | 10.95x | 0.0%, deteriorating |
| **KHC** | 25.68 | 2.34 | **10.97x** | 7.4%, improving |

Peer average excluding CAG: **10.52x**, which on CAG's 1.72 is **18.09**.

## [06:36 ET] POSITION UPDATE — CAG — opened 2026-11-14 at 14.40, close 14.51, +0.76%
- 8.44x trailing, a 20% discount to its own group. President and COO **John P. Brase bought
  35,000 shares on the open market at 14.5895 on 2026-07-17** ($510,632); zero insider sales in
  six months. Beat September by **43.9%**. Earnings **2026-12-17**. ATR14 0.6132, sitting on the
  50-day at 14.439. sources: https://finnhub.io/api/v1/stock/insider-transactions ,
  https://api.nasdaq.com/api/quote/CAG/historical
- **And here is the falsification that matters:** once the target is anchored to the fetched peer
  multiple (18.09) instead of the previously published, unsourced **19.48**, the idea computes
  **(18.09-14.40)/(14.40-12.04) = 1.56:1** against the **2.5:1 long-term floor**. It fails.
  The bear case 12.04 is 7.0x the same 1.72 and below the fetched 120-day low of 12.815.
- decision: **HOLD at ~1.5%, ADD NOTHING, and sell into 18.09.** This explicitly downgrades the
  2026-12-04 reclassification of CAG to a "core long-term accumulation" and the 2026-12-07
  conviction-5 HOLD. Invalidation: organic net sales down >3% y/y two quarters running, or a
  dividend cut to fund leverage.
- action: captured (conviction 4). **I expect validation to demote this for the ratio. That is the
  correct outcome** — the number is 1.56:1 and no honest rearrangement of it clears 2.5.
- KHC read-through, from the same table: KHC at 10.97x is the *most expensive* name in the group
  and the open position is +11.6%. It is the one whose bullish share is improving (+0.3), so this
  is not a sell signal, but the "cheap packaged food" argument no longer applies to it.

## [06:41 ET] CRYPTO — BITCOIN CRASHED 27% IN THREE DAYS LAST WEEK AND BOUNCED 11%
Live prices (24/7 market, so these are genuinely current, not a prior close):
**BTC $47,807** (+0.36% 24h), **ETH $1,457.73** (-1.50%), **SOL $60.20** (-2.86%),
**DOGE $0.0490** (-2.01%). source: https://www.coingecko.com/
Daily BTC closes, fetched: 12-03 **58,890** → 12-04 **52,886** (-10.2%) → 12-05 **45,365**
(-14.2%) → 12-06 **43,042** (-5.1%) → 12-07 **46,403** (+7.8%) → now **47,833** (+3.1%).
30-day high **75,267**, 30-day low **43,042**, 20-day mean **56,205**; 90-day high 87,330, so
spot is **-45.3% from the 90-day high**. source: https://api.coingecko.com/api/v3/coins/bitcoin/market_chart
- `market_data.py history BTC-USD` fails (nasdaq has no rows, yahoo 429/401), so the series above
  came from CoinGecko directly. No intraday OHLC, therefore no true-range ATR — the volatility
  figures below are close-to-close and labelled as such.

## [06:42 ET] REJECTED — BITCOIN, both long and short — the honest stop makes every target fail
This is a rejection on arithmetic, not on view, and it is worth writing down because the setup
looks attractive and is not tradeable under the rules.
- Daily close-to-close moves over the last four sessions were **-10.2%, -14.2%, -5.1%, +7.8%**.
  A true-range ATR is unavailable but cannot be smaller than that, so ATR is on the order of
  **8-9% of price**.
- `config/strategy.md` puts the crypto swing stop floor at **2.5 ATR** — which here is **20-22%
  below entry**. From a 45,000 entry that is a stop near **35,000**, and clearing the 2.0:1 swing
  floor off a 10,000-point risk needs a target above **65,000**, i.e. +45%, inside weeks.
  That is not a credible swing target.
- Taking the other route — a stop just under the 43,042 low, say 41,500, off a 45,000 entry — is a
  7.8% stop, roughly **0.9 ATR**, which is precisely the tight-stop failure the floor exists to
  refuse. All ten of this report's first-month stop-outs were tighter than 1.6 ATR.
- A `long_term` BTC accumulation would need a defended valuation anchor and there is no honest one
  available to me. I am not inventing a model to justify a number.
- So: **no bitcoin trade today, in either direction.** The floors did their job.

## [06:43 ET] STALE ORDERS — four of the seven awaiting-entry rows are DEAD and must be cancelled
Written out explicitly because the sheet still shows them as live resting orders, and a stale
resting order is worse than no order: three of these are *short or buy entries sitting far from
the market* that can only fill on a violent move against the thesis that created them.

| Row | Published | Entry | Market now | Verdict |
| --- | --- | --- | --- | --- |
| `/MBTZ6` SHORT | 2026-11-09 | 74,075 | BTC **47,807** | **DEAD — CANCEL.** Entry is 55% above spot; the move it predicted already happened without us. /MBTZ6 is also the December contract, at expiry. |
| `GLD` SELL | 2026-10-25 | 406.77 | **346.38** | **DEAD — CANCEL.** Entry is 17.4% above market. A gold short also belongs in /MGC, not GLD. |
| `KXFEDDECISION-26DEC-H0` YES | 2026-11-21 | 10c | **1c** (bid 1 / ask 2) | **DEAD — CANCEL.** Resolves tomorrow; the hold outcome is priced at 1%. |
| `KXFEDDECISION-26DEC-H26` YES | 2026-11-29 | 5c | **1c** (bid 0 / ask 1) | **DEAD — CANCEL.** Resolves tomorrow and the **bid is zero**, so it is not even exitable. |
| `ARKK` SELL_SHORT | 2026-12-03 | 78.50 | **70.20** (-2.49% Mon) | Stale. Entry needs a +11.8% bounce. Working directionally without us; leave resting or cancel, but do not chase. |
| `TBF` BUY | 2026-12-04 | 26.10 | **25.80** | Still unfilled, 1.16% away. Yesterday's run already said cancel it — the 10-year fell to 5.01% from 5.08%, so the higher-long-yields premise weakened further. **CANCEL.** |
| `UNP` BUY | 2026-12-06 | 288.60 | **299.25** | Legitimately pending — price rose 3.7% above the entry rather than falling to it. Leave resting. |
- **The pattern across them is the one the Performance tab already flagged:** six of seven are
  entries placed away from the market in the direction the thesis needed, and the two that were
  right about direction (/MBTZ6, ARKK) never filled *because* they were right. A short entry above
  the market only fills on a rally.

## [06:52 ET] SYSTEMATIC STOP AUDIT — measured from the CURRENT price, not from entry
Yesterday's run audited stop distance from *entry*. That catches a stop set too tight on day one.
It does not catch the other failure, which is a stop walked up behind a winner until it sits inside
a single day's range. Both are the same error — a stop inside the noise — and the second one is
how gains get donated back. ATR14 from fetched 120-day history in every case.

| Symbol | Entry | Stop | Close | Stop ATR *from entry* | Stop ATR *from close* | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| **HII** | 262.00 | 297.50 | 306.53 | 4.10 | **1.04** | **too tight — widen to 289.21** |
| **AAPL** | 358.50 | 342.00 | 349.46 | 2.23 | **1.01** | inside the range; see below |
| **DKS** | 144.50 | 129.00 | 138.81 | **1.83** | 1.15 | **fails at entry — exit** |
| HUN | 9.00 | 8.09 | 8.86 | 2.26 | 1.91 | ok, thin |
| CVS | 80.00 | 71.50 | 83.77 | 3.08 | 4.45 | ok |
| IWM | 270.50 | 284.50 | 271.44 | 2.55 | 2.38 | ok |
| LULU | 106.05 | 95.50 | 96.89 | 2.15 | **0.28** | **exit — see 06:17** |
| LEN | 79.50 | 71.78 | 78.57 | 2.51 | 2.21 | exit on TOL — see 06:27 |

## [06:53 ET] POSITION UPDATE — HII — opened 2026-10-12 at 262.00, close 306.53, +17.0%
- ATR14 **8.6591** (2.82%), sma20 301.51, **sma50 287.19 and rising**, 20d low 279.80,
  120d range 255.355-334.53 (-8.37% off high), $146.6M/day.
  source: https://api.nasdaq.com/api/quote/HII/historical
- The 297.50 stop set on 2026-12-06 is **1.04 ATR below Monday's close**. HII gave back 2.73% on
  Monday alone. A 2.0 ATR trail is **289.21**, which lands just above the rising 50-day.
- Relative strength, and it is the reason to keep the position rather than bank it: HII
  **+5.92% / +6.56% / +4.88%** (1m/3m/6m) against SPY **-1.62% / -5.85% / -2.45%**, and against the
  **ITA** defense ETF **+0.30 / +10.01 / +9.91 points**. Leading the market *and* its own sector on
  every window. source: scripts/market_data.py relstrength HII --peer ITA
- decision: **WIDEN the stop from 297.50 to 289.21**, hold, trim half at 324.81, add nothing, and
  re-measure the trail weekly at 2.0 ATR below the close rather than by hand. Still banks +10.4%.
- action: captured (conviction 3). This is deliberately the *opposite* of the KRE pattern in
  `CLAUDE.md` — there the stop was walked in to lift a ratio; here it is pushed back out because
  the ratio was never the point.

## [06:54 ET] POSITION UPDATE — DKS — opened 2026-11-13 at 144.50, close 138.81, -3.94%
- ATR14 **8.4921 (6.12% of price)** — the market is pricing distress, not a wobble. sma20 146.55,
  sma50 142.28, 20d low 131.655, 120d range 120.151-244.38, **-43.2% off the high**, $314M/day.
- **It cannot clear both floors.** A 2.0 ATR stop is 127.52, at which the 175.50 target computes
  **31.00/16.98 = 1.83:1** (floor 2.0). The 129.00 stop published yesterday is **1.83 ATR** (floor
  2.0). The only target that would work, 178.46, matches no level in the fetched history, and
  reverse-engineering a target to clear a floor is what `config/strategy.md` forbids outright.
- Counter, recorded because it argues against me: DKS has **outperformed XRT** by 3.33 points over
  1m and 3.84 over 3m (+4.87% vs +1.03%). It is holding up *within* a weak group.
  source: scripts/market_data.py relstrength DKS --peer XRT
- decision: **EXIT IN FULL at today's open.** Supersedes yesterday's 129.00 stop amendment. If the
  view is wanted, re-express it in **XRT** — an ETF carries a 1.8 ATR floor and cannot gap on one
  company's news. action: captured (conviction 3).

## [06:58 ET] THE BIG DISLOCATION — large-cap technology is being re-rated, and AAPL is not in it
All figures fetched this morning (Monday closes; multiple = close / sum of the last four *reported*
quarterly EPS from the finnhub surprise record).
sources: https://api.nasdaq.com/api/quote/<SYM>/historical , https://finnhub.io/api/v1/stock/earnings

| Symbol | Close | Mon % | Trailing EPS | Multiple | Off 120d high | ATR14 % | Bullish share / dir |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **ORCL** | 94.80 | -2.79 | 8.00 | **11.85x** | **-50.2%** | 7.79% | 85.1%, **improving +5.5** |
| **MU** | 678.12 | -6.73 | 75.51 | **8.98x** | -46.0% | **10.08%** | 91.2%, deteriorating |
| AVGO | 310.22 | -2.19 | — | — | -28.3% | 6.34% | — |
| ADBE | 214.91 | -1.69 | 23.65 | 9.09x | -27.0% | 4.20% | 33.3%, deteriorating |
| CIEN | 270.39 | -2.74 | — | — | — | — | — |
| **AAPL** | 349.46 | **+1.04** | — | — | **-3.2%** | 2.12% | — |

Enterprise-software comparables on the same trailing basis: MSFT 458.57 / 18.04 = **25.42x**,
SAP 205.39 / 6.82 = **30.12x**, IBM 268.08 / 12.31 = **21.78x**, CRM 180.21 / 17.73 = **10.16x**.
Index proxies, since Yahoo's index feed is down: **SPY 721.14 (-0.95%), QQQ 644.16 (-1.57%)**;
SPY is -5.85% over three months and **XLK -16.31%**.

## [06:59 ET] REJECTED — ORCL — no defensible valuation anchor, and the one hard signal is contrarian
Oracle has halved (190.19 → 94.80, 2.74% off its 120-day low) and trades at 11.85x trailing, with
earnings 2026-12-14 AMC. It is the most tempting thing on the screen. Two reasons it does not go in:
1. **The peer anchor will not hold the weight.** The fetched comparables run from CRM at 10.16x to
   SAP at 30.12x — a 3x spread. Any "fair multiple" I pick inside that range determines the answer,
   which means the anchor is my choice, not the data's. On the median (23.6x) the target is 188.80,
   essentially the old high; on the cheapest peer (10.16x) the *bear* case is 81.28. A ratio built
   on a number that free is not evidence.
2. **The only unambiguous signal points the wrong way.** Sell-side bullish share is **85.1% and
   rising (+5.5 points)** — 15 strong buy, 25 buy, 6 hold, 1 sell — on a stock that has lost half
   its value. That is the sell side being late, not a floor, and it is the opposite of the
   capitulated-expectations setup worth buying into.
   source: https://finnhub.io/api/v1/stock/recommendation
Not a short either: 2.74% off the low with a 7.79% ATR and its own print in four sessions.

## [07:00 ET] REJECTED — MU — 9x on peak-cycle earnings, and the ATR makes it unholdable
Micron at 8.98x trailing looks cheaper than ORCL until the EPS path is read: **4.78 → 12.20 →
25.11 → 33.42** across the last four reported quarters. That is a memory cycle at its peak, and a
9x multiple on peak earnings is the market pricing the roll-over, not a mispricing. Separately the
mechanics refuse it: **ATR14 is 68.37, or 10.08% of price**, so the 2.0 ATR stock floor puts a stop
136.74 below entry — a 20% stop — and clearing 2.0:1 from there needs a target roughly 40% away in
weeks. Earnings 2026-12-17 AMC. Same arithmetic that refused bitcoin at 06:42, same conclusion.
source: https://api.nasdaq.com/api/quote/MU/historical

## [07:01 ET] POSITION UPDATE — AAPL — opened 2026-11-29 at 358.50, close 349.46, -2.52%
- **This reverses two consecutive runs that said close or reduce hard, and the reason is a
  measurement neither of them had.** AAPL is +10.51% over three months while **XLK is -16.31%** —
  a 26.82-point gap — and +15.89% against -14.63% over six months, a 30.52-point gap. It leads SPY
  on every window. source: scripts/market_data.py relstrength AAPL --peer XLK
- Close 349.46 **above the 50-day at 344.8649**, below the 20-day at 351.524; 20d low 340.56;
  only **3.15% off its 120-day high** while the sector around it has lost a sixth of its value.
  ATR14 7.4117 (2.12%), $16.3B/day.
- The honest weakness, stated on the idea: the 342.00 stop is 2.23 ATR from entry (clears) but
  **1.01 ATR below the close and above the 20-day low of 340.56**, so a routine range test ends it
  — and it cannot be widened, because below 341.25 the 393.00 target stops clearing 2.0:1.
- Also stated: the **360.83 target those two runs set computes 0.14:1** against the same stop, so
  that version of the idea was itself unpublishable. The real choice was restore 393.00 or close.
- decision: **HOLD at 2%, stop unchanged 342.00, RESTORE the 393.00 target**, trim half at 360.83,
  add nothing. action: captured (conviction 3).

## [07:06 ET] NEW IDEA — ITB SHORT — the builders have not priced their own bellwether's guidance
The only genuinely new idea today, and it comes straight out of the TOL document read at 06:27.
- **ITB 94.09** (-1.28% Mon), ATR14 **2.475** (2.63%), **sma50 91.3204 — the ETF is still ABOVE
  it**, sma20 94.7095, 20d low **90.27**, 20d high 100.68, 120d range **82.0801-106.38**, only
  **-11.55% off the high**, $204.3M/day. XHB for comparison: 102.12, sma50 99.43, -13.39% off high.
  source: https://api.nasdaq.com/api/quote/ITB/historical
- **The gap that makes it a trade:** Toll guided FY2027 deliveries to 8,500-9,500 against 10,484
  actually delivered, with orders -16.6% and backlog -12.4%, and the ETF closed before that
  existed. The policy rate rises again tomorrow and **LEN reports into the same demand on 12-16**.
- Levels: entry **93.50** (zone 92.50-94.80, limit), stop **98.60** (2.06 ATR, clears the 1.8 ATR
  ETF floor), target **82.08** (the fetched 120-day low), trim half at the 20-day low 90.27.
  R:R **2.24:1**; win probability 0.40 against a 31% break-even.
- Deliberate design note on entry: the zone is **at and around the market, not above it**. A short
  entry placed above the tape only fills on a rally — which is exactly why `/MBTZ6` at 74,075 and
  `ARKK` at 78.50 never filled while being right. See the stale-order block at 06:43.
- **Correlation cap check, done explicitly:** LEN (exit), IWM (short, hold) and ITB (short) are all
  bets on the same rising-rate driver. That is **three**, which is the cap in `config/strategy.md`,
  not over it — and it is the reason no fourth rate-sensitive idea is in this report.
- action: captured (conviction 4 — primary_document, dated_catalyst, technical_level).

## [07:08 ET] REJECTED — housing-starts and building-permits event contracts — no exit
The TOL document is the best housing evidence I have, so I looked for an event contract to express
it cleanly. `KXHOUSINGSTART-26DEC17` and `KXBUILDPERMS-26DEC17` both resolve 2026-12-17 13:29Z
(08:29 ET) on the November release, and the boards exist:
housing starts >1.300M last 0.35 (bid 0.36 / ask 0.43), >1.250M last 0.58 (0.59/0.67);
permits >1.300M last 0.47 (bid 0.40 / ask 0.47), >1.350M last 0.20 (0.19/0.27).
source: https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXHOUSINGSTART
**They fail on liquidity, not on thesis.** Open interest runs 0 to 568 contracts and **24-hour
volume is literally 0 or 1** across every strike, with 7-9 cent bid/ask spreads. `config/universe.md`
puts the exit test above everything else — a position you cannot get out of is worth nothing — and
I have not verified Robinhood carries these niche economic series at all. The view goes into ITB,
which trades $204M a day, instead.

## [07:09 ET] REJECTED — the January Fed contract — a coin flip with nothing to say about it
`KXFEDDECISION-27JAN-H25` at **0.56** against `-H0` at **0.43** is the one genuinely live Fed market
and I have no documented disagreement with it. What I can source cuts both ways: core CPI y/y is
priced near **2.85%** and November headline m/m near **-0.2%**, which argues the Fed should stop;
but if it is hiking tomorrow with core already near target then it is hiking for a reason I cannot
observe, and unobservable reasons do not resolve in seven weeks either. Yesterday's run refused the
CPI trade on exactly this test — "feels underpriced is not a thesis" — and the December contracts
it *did* publish at 10c and 5c are at 1c today. The discipline holds. **No January Fed trade.**

## [07:10 ET] TRACK RECORD — what 49 closed trades actually say, and what they do not
- **stock: 2/35 hit target (6%), avg -7.2%.** Thirty-five closed trades is well past the ~15 the
  skill calls noise. This is the one category where the sample supports raising the bar, and it is
  why today's three exits are all single-stock longs and the only new idea is an ETF.
- **etf: 3/14 (21%), avg -1.9%.** Fourteen is under the threshold — suggestive, not conclusive.
- **long_term: 0/5, avg -16.3%.** Five closed. **Too small to act on**, and I have not acted on it:
  ADBE and CAG are both still long_term today. What I have done instead is demand a *sourced*
  valuation anchor and a bear-case price for each, which is the specific thing the losing long-term
  ideas lacked.
- conviction 4: 2/10 (20%), avg -1.4% — the best bucket. conviction 2: 0/7, avg -10.1%.
- No crypto, event or futures trade has closed yet (n=1, 6, 2). Nothing can be inferred from them.

## [07:14 ET] FULL AUDIT — every remaining open position, stop and reward-to-risk
ATR14 from fetched 120-day history for each. Floors per `config/strategy.md`: 2.0 ATR stock /
1.8 ATR ETF, comfortable 2.5 / 2.25; R:R floor 2.0 swing. "ATRe" = stop distance measured from
entry, "ATRc" = from Monday's close.

| Sym | Entry | Target | Stop | Close | ATRe | ATRc | R:R | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PFE | 27.60 | 31.44 | 26.40 | 28.92 | 2.04 | 4.28 | 3.20 | ok, stop thin at entry |
| **KHC** | 23.00 | 28.09 | 23.95 | 25.68 | **1.23** | 2.24 | 5.36 | see note below |
| OXY | 54.00 | 62.00 | 50.15 | 54.56 | 2.78 | 3.18 | 2.08 | ok |
| ABT | 103.00 | 117.34 | 96.80 | 106.47 | 2.07 | 3.22 | 2.31 | ok, stop thin at entry |
| RTX | 199.00 | 226.50 | 186.00 | 203.16 | 3.08 | 4.07 | 2.12 | ok |
| XLV | 184.00 | 201.00 | 176.00 | 185.34 | 2.26 | 2.64 | 2.12 | ok |
| **VZ** | 46.00 | 51.00 | 43.90 | 48.72 | **1.99** | 4.57 | 2.38 | **one cent under the floor — fix** |
| XLU | 43.30 | 46.60 | 41.80 | 44.16 | 2.52 | 3.96 | 2.20 | ok |
| HUN | 9.00 | 10.82 | 8.09 | 8.86 | 2.26 | 1.91 | 2.00 | ok, both at the floor exactly |
- **No action needed on PFE, OXY, ABT, RTX, XLV, XLU, CVS.** All clear both floors. PFE and ABT
  sit between the 2.0 floor and the 2.5 comfortable level, which is a warning, not a failure.
- **HUN** is at the floor on both tests simultaneously (2.26 ATR stop, exactly 2.00:1) and closed
  -4.83% on Monday below both its moving averages (sma20 9.2145, sma50 8.9646), with the stop now
  1.91 ATR from the close. $23.9M/day on a sub-$2B name. Hold, no add; it is one bad session from
  needing the same treatment DKS got.
- **KHC is a measurement artifact, not a problem, and it is worth writing down.** The stop was
  raised from 21.20 to 23.95 on 2026-12-06 to lock in a gain on a +11.6% position. Measured from
  the 23.00 entry that is 1.23 ATR and reads as a floor violation; measured from the 25.68 close,
  which is where the risk actually is, it is **2.24 ATR** and clears. `check_stop_distance`
  computes `abs(entry - stop) / atr`, so it will mis-flag any profit-locking trail on a winner —
  and conversely it passed HII's 297.50 stop at 4.10 ATR from entry while that stop sat 1.04 ATR
  from the market. **The check needs both measurements.** Flagging it here rather than editing
  `scripts/validate_report.py` mid-run; it needs a test in `tests/` per `CLAUDE.md`.
- **TLT**: close 80.63, sitting exactly on its 20-day SMA (80.635), sma50 80.0845, ATR 0.8051. The
  10-year fell to 5.01% from 5.08%, which argues the other way, but yesterday's published exit of
  the long stands for one more session — the whole point was not holding duration through a
  hawkish hike, and the hike is tomorrow. No new TLT recommendation; not re-litigating it.

## [07:19 ET] VENUE CHECK — short selling on Robinhood, verified rather than remembered
Checked because today adds a new short (ITB) and holds an existing one (IWM), and
`config/universe.md` requires verification rather than recall.
- **Robinhood's own support article confirms short selling is supported**: Market, Limit and Stop
  order types all work for shorts, and Robinhood "may charge you fees associated with borrowing
  stocks as a result of short selling." source: https://robinhood.com/us/en/support/articles/short-selling
- **One operational constraint that matters tomorrow:** the article states you **cannot open short
  positions during overnight hours in the 24 Hour Market**. The FOMC statement is 14:00 ET, inside
  regular hours, so the decision itself is tradeable — but an overnight reaction is not, and
  neither the IWM nor the ITB short can be established or added to outside the session.
- Most third-party guides still say Robinhood does not allow shorting at all. They are out of date;
  the first-party article is the authority and it agrees with `config/universe.md`. Recorded so the
  next run does not re-open the question from a secondary source.
- **ITB is listed on Robinhood** (https://robinhood.com/us/en/stocks/ITB). Caveat worth carrying:
  I could not confirm *borrow availability* for ITB specifically, and IG flags ITB as
  "Unborrowable" on its own book, while Benzinga shows 3,557,508 shares short as of 2026-05-29 —
  so the name is shorted in the market but borrow is plainly tighter than on IWM, one of the most
  liquid ETFs in existence. Practical consequence for the idea: **use limit orders and confirm
  borrow in-app before sizing**, and treat an unfillable short as a reason to skip rather than to
  substitute something else. sources: https://robinhood.com/us/en/stocks/ITB ,
  https://kr.benzinga.com/quote/ITB/short-interest

## [07:22 ET] FALSIFICATION — arguing against the report as a whole, not idea by idea
Each candidate carries its own `counter_argument`. These are the objections that only appear when
the ten are read together.

**1. "Three exits in one morning is panic, not discipline."** The test is whether they share a
reason. They do not: LULU is a stop sitting 0.28 ATR from the price with a print one session away;
LEN is a pre-committed gate that fired on a document published last night; DKS is an arithmetic
failure that no choice of stop can fix. Three independent causes that happened to land together.
What *is* a common cause — and I will own it — is that a hiking Fed tomorrow makes me want less
single-stock long exposure, and that bias would have pushed borderline calls toward the exit.
The defence is that none of the three is borderline.

**2. "You are short small caps and long two bond proxies. Which way does the book lean?"** This is
the sharpest objection and the answer is that it leans less than it looks. A hawkish hike hurts
IWM (good for us) and also hurts XLU and VZ (bad for us); a dovish, this-is-the-last-one statement
squeezes the IWM short and lifts XLU, VZ and ITB against us. So **the dovish-surprise case hurts
three of the ten and the hawkish case hurts two** — the book is net short a dovish surprise, and
the IWM and ITB shorts are the positions that carry that. That is a deliberate lean, not an
accident, and it is why both are sized at 1.5%.

**3. "You hold ADBE at 9.1x and reject ORCL at 11.9x. Same trade, opposite answers."** Two
differences, both measurable. ADBE's target is the compensation committee's own disclosed $385
payout hurdle in a filing I read; ORCL's would have to come from a peer set spanning 10.16x to
30.12x, where my choice of multiple decides the answer. And ADBE's ATR is 4.20% against ORCL's
7.79% and MU's 10.08% — at those volatilities the honest stop makes every reachable target fail,
which is the same arithmetic that refused bitcoin.

**4. "AAPL is held on relative strength but ORCL is rejected partly because analysts are bullish.
Pick one."** Different instruments: AAPL's case is price-based (+26.82 points against XLK over
three months, a realised outcome), ORCL's negative is analyst-based (85.1% bullish and rising into
a 50% drawdown, an unrealised opinion). Price is evidence; sell-side positioning on a halved stock
is a crowding read. Both can be true.

**5. "ITB is a new position on a day you cut three. Are you reducing risk or churning?"** Reducing:
three longs out, one 1.5% short in, and the short is on the opposite side of the exposure the LEN
exit removes. The honest cost is that it puts the rate-sensitive cluster at exactly three ideas —
the `config/strategy.md` correlation cap — which is why no fourth rate idea was taken and why the
January Fed contract was refused on its own merits rather than squeezed in.

**6. "Two of your ten will fail validation on purpose. Why publish them?"** CAG computes 1.56:1
against a 2.5 long-term floor and ADBE only clears 3.21:1 because its target is the board's $385
rather than the previously published 331.10. Both are written with the failing number stated in
the thesis. Publishing them is the point: the alternative is to quietly drop two open positions
from the report and leave the reader holding them with no instruction.

## [07:26 ET] MACRO — the one volatility figure I could get, labelled for what it is
No VIX level was obtainable this morning: Yahoo is 429 and Cboe's delayed-quote endpoint answers a
307 redirect. What I do have is **VIXY (ProShares VIX Short-Term Futures ETF) at 20.64, +5.31% on
Monday** — source: scripts/market_data.py quote. **That is not the VIX.** It is a VIX-futures ETF
subject to roll decay and its price level means nothing about where spot volatility sits; only the
+5.31% move is informative, and it says volatility exposure was bid hard into the Fed. No VIX
number appears anywhere in this research because none was fetched.
Index proxies actually fetched: **SPY 721.14 (-0.95%), QQQ 644.16 (-1.57%)**, with SPY -5.85% and
XLK -16.31% over three months. **GLD 346.38 (-0.15%), XLE 62.49 (-0.67%), TLT 80.63 (+0.15%),
KRE 65.72 (-1.57%), ARKK 70.20 (-2.49%).**

## [07:28 ET] VALIDATION ARTIFACT — five warnings in this report will be spurious, by name
Flagging these so the red team does not spend its budget on them.
- `check_earnings_date` fires whenever the word "earnings" or "results" appears in
  `catalyst.event`, then looks up **the idea's own symbol** on the calendar. Four of today's ideas
  — **HII, DKS, AAPL, VZ** — say in that field that they have *no* dated catalyst because the
  symbol is **not** on the fetched 14-day calendar. Each will therefore be warned for "claims an
  earnings catalyst but SYM is not on the fetched calendar", which is precisely what the field
  says. **ITB** will get the same warning because its catalyst names *LEN's* print, not its own.
  All five are wording artifacts, not defects. The check should look for the idea's own symbol as
  the subject before firing.
- Separately, and this one is a genuine gap rather than cosmetic: `check_stop_distance` measures
  `abs(entry - stop) / atr` only. That is the right test for a stop set on day one and the wrong
  one for a trail behind a winner — it would read KHC's correctly-placed 23.95 trail (2.24 ATR from
  the market) as a 1.23 ATR floor violation, while it *passed* HII's 297.50 stop at 4.10 ATR from
  entry when that stop sat 1.04 ATR from the market and was the single worst-placed stop in the
  book. **It needs both measurements.** Needs a test in `tests/` per `CLAUDE.md`; not changing
  code mid-run.

## [07:30 ET] NO ACTION REQUIRED — nine open positions, audited and deliberately not re-pitched
These are **not** omissions and they are **not** padding material. Each was audited at 07:14, clears
both the stop-distance and reward-to-risk floors, and has nothing new to say — so no recommendation
was captured for it. `config/strategy.md` is explicit that a qualifying idea must never be cut to
hit a number and filler must never be added to reach one; nine "hold, unchanged" rows would be the
second of those.
**PFE** (+4.8%), **KHC** (+11.7%), **OXY** (+1.0%), **ABT** (+3.4%), **RTX** (+2.1%),
**XLV** (+0.7%), **XLU** (+2.0%), **HUN** (-1.6%), **CVS** (+4.7%).
Two carry a watch note rather than an action: **HUN** sits at the floor on both tests at once and
closed below both moving averages; **OXY** closed 54.56 below its 20-day (55.39) and 50-day (58.31)
with energy weak (XLE -0.67% Monday), and is the next most likely to need the DKS treatment.

## [07:32 ET] RESEARCH COMPLETE
- **candidates: 10** (`reports/2026-12-08/candidates.jsonl`), all re-verified: every claimed
  reward-to-risk matches the recomputed figure, every conviction matches its count of distinct
  evidence kinds (2 kinds → 3, 3 → 4, 4 → 5), and every stated win probability beats its own
  `1/(1+R:R)` break-even.
- **Shape of today, stated plainly: this is a de-risking report before a Fed hike, not an idea
  report.** Nine of the ten are amendments to a 19-position book — three full exits (**LULU**
  before tomorrow's print, **LEN** on the TOL guide-down, **DKS** on floors it cannot satisfy), one
  stop *widened* (**HII** 297.50 → 289.21), two holds whose framing changed (**IWM** hold through
  the Fed reversing the 12-05 cover instruction; **AAPL** hold with the 393.00 target restored,
  reversing two runs that said close), one add-pause (**ADBE** into a new CEO's first print), one
  downgrade from core accumulation to hold-and-sell-into (**CAG**), and one five-cent stop
  correction (**VZ**). **Exactly one is new: the ITB short.**
- **Two ideas are published knowing they fail validation** — CAG at 1.56:1 against a 2.5 floor and
  DKS at 1.83:1 against 2.0 — because in both cases the failing number *is* the recommendation.
- Coverage gaps, in order of how much they cost:
  1. **No options-implied move** for either 12-09 print (Yahoo options 401). ADBE and LULU were
     sized on ATR alone.
  2. **No VIX, SPX, NDX, DJI, RUT, DXY, spot-gold or WTI level** (Yahoo 429 across the board;
     Cboe 307). Index context came from SPY/QQQ/XLE/GLD ETF quotes instead, and the only
     volatility read is VIXY's +5.31% move, which is not a VIX level.
  3. **No short interest or days-to-cover for anything** — api.nasdaq.com timed out on every
     `short` call, so no crowding read on LULU, ADBE or any short candidate.
  4. **`market_data.py events` returns null prices** — Kalshi now serves `*_dollars` /
     `*_fp` field names. Every event price here was fetched from the REST endpoint directly. This
     is a live code bug and it silently reports liquid markets as priceless.
  5. **No BTC OHLC**, so no true-range ATR for crypto — the bitcoin rejection rests on
     close-to-close moves, which understate range and therefore understate the case for rejecting.
  6. Not reached: CHWY/CPB (12-09), COST/CIEN/BIRK/SFIX (12-10), ORCL's own print (12-14),
     GIS/HEI/NDSN (12-15), NKE/JBL (12-16), ACN/KMX/PAYX/CTAS/FDS (12-17), CCL/DRI (12-18).
     ORCL and MU were researched and rejected with reasons; the rest were not opened.
- Sources that failed: `query1.finance.yahoo.com` (429 on quotes/history, 401 on options),
  `api.nasdaq.com` short-interest endpoint (read timeout), `cdn.cboe.com` delayed quotes (307),
  `market_data.py history BTC-USD` (no rows from nasdaq, yahoo blocked), `market_data.py events`
  (parses the wrong field names). SEC EDGAR required a declared User-Agent with contact details
  before serving filings — worked once declared.

## [07:38 ET] ADDENDUM after RESEARCH COMPLETE — two more dated catalysts opened, both rejected
Budget remained after the closing block, so rather than stop I opened the two highest-quality
names left on the calendar. Neither clears the bar; both rejections are on arithmetic or on an
absent anchor, not on taste.

### REJECTED — NKE (reports 2026-12-16 AMC) — 21.9x on collapsed earnings with every signal negative
Close **34.19**, ATR14 1.7579 (**5.14%**), sma20 36.2935, sma50 36.5868, 120-day range
31.97-45.85 so **-25.4% off the high and only +6.9% off the low**, $819.6M/day.
Trailing four reported quarters: 0.53 → 0.35 → 0.20 → 0.48 = **1.56**, so Nike trades at **21.9x**
depressed earnings — which is the opposite of the ADBE and CAG setups, where a low multiple meant
the thesis only needed the business not to shrink. Here the multiple is high *because* earnings
fell, so a long is a bet on recovery with nothing confirming it: bullish share **28.0%, down 11.1
points in a single month** — the sharpest deterioration I measured today — and **zero open-market
insider buys against 9 sales** in six months.
Not a short either: a 2.0 ATR stop is 10.3% wide, so clearing 2.0:1 from 34.19 needs a target near
**27.17**, which is 15% below the fetched 120-day low. Shorting a name 6.9% off its low into its
own print in six sessions is the worst available version of the trade.
sources: https://api.nasdaq.com/api/quote/NKE/historical , https://finnhub.io/api/v1/stock/recommendation ,
https://finnhub.io/api/v1/stock/insider-transactions

### REJECTED — COST (reports 2026-12-10 AMC) — 53x, and the short only works at the exact floor
Close **1096.73**, ATR14 18.9671 (1.73%), sma20 1092.656, **sma50 1024.5966**, 120-day range
883.10-1123.6699 so only **-2.4% off the high** while SPY is -5.85% over three months, $2.81B/day.
Trailing EPS 6.60 + 4.93 + 4.58 + 4.50 = **20.61**, i.e. **53.2x** — the most expensive defensive on
the screen, and there is no valuation anchor that produces upside from there, so no long.
The short is where it gets instructive. A 2.0 ATR stop puts it at **1134.66**, which is genuinely
above the fetched 120-day high of 1123.67 — a real level. But the target then has to be **1020.86**
to reach 2.0:1, and both tests land on **exactly** the floor: stop 2.00 ATR, ratio 2.00:1. That is
the signature `config/strategy.md` describes — numbers that clear only by sitting on the line — and
the honest reading is that the trade does not clear, it was *arranged* to. The nearest real level,
the 50-day at 1024.60, gives **1.90:1** and fails outright. And "53x is expensive" is a condition,
not a catalyst; shorting a serial beater into its own print on valuation alone is the trade this
report has lost money on repeatedly.
sources: https://api.nasdaq.com/api/quote/COST/historical , https://finnhub.io/api/v1/stock/earnings

**Final count stands at 10 candidates.** Nothing was added to reach a number and nothing qualifying
was cut; the two names opened after the closing block both failed and are recorded as failures.
