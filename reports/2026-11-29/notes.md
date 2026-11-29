# Research log — 2026-11-29

## [06:03 ET] SETUP — Sunday 2026-11-29
- US equities and futures cash closed (Sun). Per config/strategy.md weekend rule:
  shift toward crypto + event contracts for actionable ideas; equities = week-ahead
  prep, entries for the next open (Mon 2026-11-30), marked `swing`.
- 17 open positions, 4 awaiting entry. Track record: 5/48 target (10%), avg -5.9%.
  Repetition warnings: TLT 6x, IWM 5x, CVS 3x in last 10 days.
- Discipline for today: manage the 17 open positions first, then hunt NEW ideas in
  crypto/event space. Do NOT re-pitch TLT/IWM/CVS absent something concrete new.
- Sample caveat: 48 closed is above the 15-trade noise floor overall, but the
  per-conviction and per-class splits (conviction 2 n=7, etf n=14) are not.

## [06:06 ET] MACRO — rates, policy, crypto
- FRED (source: https://fred.stlouisfed.org/): US10Y 4.85% (2026-11-25, prev 4.91),
  US2Y 4.61% (prev 4.63), fed funds effective 3.88% (2026-11-26, unchanged),
  10y-2y curve +0.25 (2026-11-27), unemployment 4.1% (Oct, improved from 4.2),
  CPIAUCSL 337.476 (Oct, prev 336.298 -> +0.35% m/m, ~4.2% annualized).
- Regime read: long end at 4.85% with a positively-sloped but flat curve and
  sticky ~0.35% m/m core-ish CPI. Funds 3.88% vs 2y 4.61% = market pricing NO
  further cuts and possibly a hike premium. That is a headwind for TLT (open
  position, -1.18% Friday to 81.27) and for long-duration equity.
- TLT (finnhub) 81.27 as of 2026-11-27 21:00 UTC, prev close 82.24, -1.18%.
  Session: closed. age 2281 min. Friday was a bond selloff.
- CRYPTO (coingecko, live 24/7): BTC $58,497 (-1.22% 24h, vol $13.5B),
  ETH $1,614.04 (-1.86%), SOL $69.43 (-1.83%). This is a deep bear tape —
  BTC is ~21% below the 74,075 level where /MBTZ6 short was pitched 2026-11-09
  (never filled; the move went the pitched direction without us).
- DATA GAPS: Yahoo returned HTTP 429 for every index/ETF/commodity symbol
  (^GSPC ^NDX ^DJI ^RUT ^VIX ES NQ DXY gold WTI all FAILED); stooq 404s on
  caret symbols; no alphavantage key. Finnhub serves single equities/ETFs only.
  So I have NO live SPX/VIX/DXY/gold/oil level today. Will not state one.

## [06:06 ET] MACRO — THE BIG ONE: the market prices a Fed HIKE on Dec 9
Kalshi (Robinhood Prediction Markets' backing venue), fetched live 2026-11-29 ~11:05 UTC
via https://api.elections.kalshi.com/trade-api/v2/events/KXFEDDECISION-26DEC :

| Dec 9 2026 FOMC outcome | yes_bid | yes_ask | last | volume |
| --- | --- | --- | --- | --- |
| Cut >25bps (C26) | 0 | 1 | 1 | 1.04M |
| Cut 25bps (C25) | 0 | 1 | 1 | 1.76M |
| Maintain (H0) | 4 | 5 | 5 | 11.76M |
| **Hike 25bps (H25)** | **93** | **94** | **94** | 5.53M |
| Hike >25bps (H26) | 2 | 3 | 2 | 9.17M |

And https://.../events/KXFED-26DEC (funds upper bound after Dec 9):
above 4.00% = 95c, above 4.25% = 3c  ->  market is certain of a 4.25% upper bound,
i.e. exactly one 25bp hike off the current 4.00% upper bound (DFF 3.88%).

January 2027 (KXFEDDECISION-27JAN): Hike 25bps 54/55c, Maintain 42/43c,
Cut 25bps 1/2c. So the market prices ~55% odds of a SECOND consecutive hike.

**Regime conclusion.** This is a tightening cycle resuming, not a cutting cycle.
It is internally consistent with everything else fetched today: 2y 4.61% ABOVE
effective funds 3.88% (the market pricing hikes, not cuts), 10y 4.85% with a
flat +25bp curve, CPIAUCSL +0.35% m/m in October (~4.2% annualised), and
unemployment FALLING to 4.1% from 4.2% — a Fed with an inflation problem and no
labour-market excuse to tolerate it.

Direct implications for the open book, each of which is a position-management
decision below, not a new idea:
- TLT long (6x pitched, entry 80.3, now 81.27) is long duration into a hiking
  Fed with the 10y at 4.85%. Friday was -1.18%. This is the position most
  directly contradicted by today's single best piece of evidence.
- XLU long: utilities are the most rate-sensitive equity sector.
- IWM short (entry 270.5, now 273.79): a hiking Fed is a tailwind for this
  short. Small caps carry floating-rate debt. Thesis strengthened, not weakened.
- Crypto's 33-44% drawdown is coherent with tightening, not a random selloff.

## [06:06 ET] DATA GAP — scripts/market_data.py events is returning no prices
`events()` reads m["yes_bid"] / ["yes_ask"] / ["last_price"] / ["volume"], but the
Kalshi v2 API now returns `yes_bid_dollars`, `yes_ask_dollars`,
`last_price_dollars`, `volume_fp` (strings, dollars 0.00-1.00). Every field the
CLI reads is absent, so every market comes back with yb/ya/last/vol = null and
the CLI looks like it found nothing tradeable. It also fetches only the first 200
open markets unfiltered and greps client-side, which is why
`events "CPI"`/`"Bitcoin"`/`"S&P"` all returned count 0 while those series exist.
Worked around today by calling the API directly with series_ticker/event lookups
and reading the *_dollars fields. **This is a real code bug worth fixing outside
the research window** — it has been silently hiding the entire event-contract
lane, which config/universe.md says is "wanted, not tolerated".

## [06:08 ET] DATA GAP RESOLVED — history works via Yahoo with a project-named UA
`market_data.py history` fails for EVERY symbol today (yahoo 429, nasdaq empty,
stooq now behind a JS proof-of-work challenge, no twelvedata/alphavantage key).
The 429 is UA-dependent: the same query1.finance.yahoo.com chart endpoint returns
HTTP 200 when called with a UA naming this project. Worked around with a local
helper (/tmp/rtools/yh.py) that buckets the chart payload into daily OHLCV and
computes ATR14/SMA20/50/200 and 10/20/60-day ranges. Crypto OHLCV comes from
CoinGecko market_chart hourly, bucketed to daily (/tmp/rtools/cg_levels.py).
All levels below are from those fetches; bars end 2026-11-27 (Friday's close,
a shortened post-Thanksgiving session). Stooq's challenge page was NOT bypassed.

## [06:08 ET] TAPE — this is an AI-capex unwind inside a tightening shock
All from Yahoo daily bars, last bar 2026-11-27, % from the 6-month high:

Breaking down: SMH -34.5% (440.06, ATR 7.2%/day), MU -48.5% (646.95),
NVDA -38.2% (150.49, ATR 10.2%/day), AVGO -36.9% (312.34), AMD -35.5% (424.54),
ORCL -57.2% (107.13), INTC -59.7% (57.40), GOOGL -29.8% (274.96),
TSM -27.5% (353.34), CRM -26.1% (198.21), QQQ -14.7% (650.99).
Index level: SPY 728.32 (-6.8%, below SMA20 738.28 / SMA50 757.20 / SMA200 755.36),
DIA 507.60 (-7.2%), IWM 273.79 (-10.3%).
Also broken: GLD 334.40 (-22.1%, below all three SMAs), GDX 79.18 (-25.1%).

Holding up: XLP 92.68 (-0.9% from high, above SMA20 91.10 / SMA50 87.04 /
SMA200 85.52), UUP 29.72 (-0.4%, above all SMAs), XLV 184.20 (-4.2%),
XRT 90.69 (-4.5%), XLF 57.16 (-4.8%), VNQ 96.24 (-5.5%).
TLT 81.27 is ABOVE SMA20 81.04 and SMA50 80.12 — the long end is bid even as the
market prices hikes, which is the curve-inversion/growth-fear read and is the
single best piece of evidence FOR keeping the TLT long.

**AAPL is the outlier of the entire tape: 358.54, -0.6% from its 6-month high
of 360.83, above SMA20 349.15, SMA50 343.48 and SMA200 324.61, ATR only 2.17%/day
while NVDA's is 10.2% and AMD's 11.9%.** It is the one mega-cap with no
hyperscaler AI-capex line to de-rate. Flagged for full work-up.

Regime synthesis: money is leaving long-duration growth (semis, software, gold,
crypto) for staples, the dollar, healthcare and the long end of the curve, while
the Fed is 93% priced to hike on Dec 9. Every one of those moves is the same
trade. That matters for the correlation cap.

## [06:08 ET] CORRELATION AUDIT of the open book — the binding constraint today
Grouping the 17 open positions by what actually drives them:
- Defensive/staples/healthcare rotation (8): KHC, CAG, VZ, XLU, XLV, ABT, PFE, CVS
- Rates/duration (2): TLT, XLU (XLU counts twice; it is both)
- Defense + rails (3): HII, RTX, UNP
- Energy/chemicals (2): OXY, HUN
- Consumer discretionary (2): DKS, LULU
- Index short (1): IWM
The book is already ~8 deep in the defensive-rotation trade, which is far past
the 3-per-driver cap in config/strategy.md. **So the correct action today is NOT
to add another staple or another utility, however good the tape looks for them.**
New risk has to come from a driver the book does not already own.

## [06:08 ET] CATALYST CALENDAR — next 10 sessions (finnhub earnings, fetched)
- Mon 2026-11-30: RBRK amc
- Tue 2026-12-01: MRVL amc, CRWD, CRDO amc, MDB amc, NTAP amc, OKTA amc, CPRT bmo, PVH
- Wed 2026-12-02: CRM amc, SNOW amc, ZS, AEO amc, FIVE amc, SIG bmo, COO amc
- Thu 2026-12-03: KR bmo, DG bmo, ULTA amc, M, HRL bmo, DOCU amc, VEEV amc, HOV bmo, SAIC bmo
- Mon 2026-12-07: TOL amc, ASO, GME, OLLI, DBI, CAL
- Tue 2026-12-08: AVAV, AZO, CASY, SNPS amc, CNM, UNFI
- **Wed 2026-12-09: FOMC decision (hike 93% priced) AND AVGO amc, ADBE amc,
  LULU amc, CHWY, CPB, RH, THO** — a single day carrying the macro event and the
  semiconductor bellwether and an open position's print.
- Thu 2026-12-10: COST, CIEN bmo, JBL, BIRK bmo
- Fri 2026-12-11: JOUT, PFX
Only one open position has earnings inside the window: **LULU, Dec 9 amc**
(eps est 1.126, rev est $2.361B). Confirmed on the fetched finnhub calendar.

## [06:12 ET] CANDIDATE CAPTURED — AAPL buy, swing, conviction 4
Entry 358.50 (zone 355-362, at market into a new high), target 393.00 / 410.00,
stop 342.50 (just under SMA50 343.48). Risk 16.00 = 2.06 ATR vs the 2.0 stock
floor. R:R 2.16. win_probability 0.42 against a 0.316 baseline (+10pp claimed).
Reasoning, in order:
- RS is the evidence, measured not asserted: AAPL +10.3% over 60 sessions while
  SPY -4.8%, QQQ -8.2%, XLK -12.8%, SMH -20.1%. +30.4pp vs SMH over 60 days.
- 2-year bars confirm 360.83 is the all-time high, matching press reports of the
  2026-11-13 intraday record - two independent confirmations of the same level.
  AAPL crossed a $5T market cap and closed above $350 for the first time on
  2026-11-09.
  source: https://247wallst.com/investing/2026/11/10/apple-is-above-5-trillion-after-its-first-ever-close-above-350/
- Target anchored to the base width, not to the R:R floor: 20-day low 325.33 to
  ATH 360.83 = 35.50, breakout measured move 396.33. Target set at 393.00, i.e.
  INSIDE the measured move. The stop was set first, at the 50-day average.
- Mechanism (the part that is not just a chart): Apple has no hyperscaler AI-capex
  line to de-rate and is a BUYER of the memory whose pricing broke everyone else.
  CEO John Ternus called memory pricing "unprecedented" on the FQ4 call (revenue
  +12% to a September-quarter record $114.5B).
- Honest weaknesses recorded: 37x P/E, trades above most published targets,
  analyst revision direction DETERIORATING (bullish share 61.2% Nov vs 68.5% Aug;
  strong_buy 13->11, buy 24->19), insiders 0 open-market buys and 28 sells worth
  $145.2M in 6 months (finnhub). SEC filings in the last 10 days are all Form 4 /
  Form 144 - sales. Conviction is 4 on three distinct evidence kinds, NOT five;
  there is no primary document read and no insider-buy confirmation.
- The catalyst is honestly a market-wide one (Dec 9 FOMC + AVGO/ADBE after the
  close), not an Apple-specific print - AAPL's own earnings are late January,
  outside the window. Said so in the candidate rather than dressing it up.

## [06:12 ET] REJECTED — short the semis (SMH/NVDA/MU) — too late and untradeable at this ATR
SMH is already -34.5% and NVDA -38.2% from their six-month highs, with daily ATRs
of 7.2% and 10.2%. A 2.5x-ATR-floored stop on NVDA is ~$38 wide against a $150
price, so a 2.0 R:R target sits near $75 - below the 2-year low. The structure
does not exist. The move has been made; initiating here is selling the hole.

## [06:12 ET] REJECTED — add another staple/utility/healthcare long (XLP, XLV, CPB)
XLP is the cleanest chart in the market (92.68, -0.9% from its high, above all
three SMAs) and I am NOT recommending it, because the open book already holds
eight positions driven by the same defensive rotation (KHC, CAG, VZ, XLU, XLV,
ABT, PFE, CVS) against a 3-per-driver cap in config/strategy.md. The tape being
right about a trade the book already owns eight times is not a reason to own it
nine times.

## [06:14 ET] REJECTED — short homebuilders into the hiking Fed. The tape says no.
This was my prior going in and the data killed it. Fetched 2026-11-27 closes:
LEN 86.09 (above SMA20 85.89 and SMA50 82.16), DHI 156.80 (above SMA20 149.37,
SMA50 143.35, SMA200 146.76), TOL 154.56 (above all three), PHM 134.49 (-4.0%
from its six-month high, above all three). Builders are LEADING, not breaking,
even with a 25bp hike 93% priced. The resolution is that the hikes are at the
short end while the 10y actually FELL to 4.85% from 4.91% and mortgage rates
track the 10y, and Q3 GDP was revised to +4.3% - the fastest since late 2023.
A hiking Fed is not automatically a short-housing trade. No position taken, and
the LEN long awaiting entry is NOT withdrawn for this reason.
  source: https://www.latintimes.com/october-inflation-fed-rate-hike-december-601371

## [06:14 ET] POSITION UPDATE — the whole open book, levels re-fetched
All prices are 2026-11-27 closes (finnhub quote and Yahoo daily bars agree on
every symbol, which is a useful cross-check). ATRs are ATR14 from fetched bars.

| Sym | Now | Entry | %  | Stop | Stop dist in ATR | SMA20 | SMA50 | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HII | 304.48 | 262.00 | +16.2% | 238.50 | 6.4 | 300.68 | 282.66 | RAISE STOP 282 |
| KHC | 26.49 | 23.00 | +15.2% | 21.20 | 7.4 | 25.06 | 24.04 | RAISE STOP 24.00 |
| DKS | 164.41 | 144.50 | +13.8% | 129.00 | 4.6 | 145.31 | 140.34 | RAISE STOP 145 |
| LULU | 108.01 | 106.05 | +1.9% | 95.50 | 2.8 | 107.59 | 102.18 | HOLD - earnings Dec 9 |
| TLT | 81.27 | 80.30 | +1.2% | 78.80 | 3.0 | 81.04 | 80.12 | HOLD |
| IWM | 273.79 | 270.50 | -1.2% | 284.50 | 1.7 | 273.88 | 276.93 | HOLD - thesis stronger |
| CVS | 82.61 | 80.00 | +3.3% | 71.50 | 3.9 | 84.94 | 87.47 | HOLD, flagged weakest |

The three winners all carry stops 4.6 to 7.4 ATR away, i.e. no stop at all in
practice. Given the published record is 5/48 to target at an average -5.9%, the
single most valuable thing this report can do today is stop giving back its few
winners. Each raised stop below is placed at a real level (a moving average or a
swing low), not at a round number and not at a distance chosen to flatter a ratio:
- HII 282.00 is just under SMA50 282.66; 2.18 ATR below spot. Locks +7.6%.
- KHC 24.00 is just under SMA50 24.04; 3.50 ATR below spot. Locks +4.3%.
- DKS 145.00 is just under SMA20 145.31; 2.52 ATR below spot. Locks +0.3%.
Targets are NOT moved in any of the three. Entries are NOT moved - all three are
filled positions and CLAUDE.md is explicit that a filled position's entry is a
price it was bought at.

Target anchors re-checked against fetched structure rather than taken on trust:
- KHC target 28.09 IS the six-month high (hi_all 28.09). Real resistance. Keep.
- DKS target 175.50 sits just above the 200-day average at 174.24, with DKS
  -32.7% from its 244.38 all-time high. Real resistance. Keep.
- HII target 339.76 is above the six-month high of 334.53 - a 1.6% extension
  beyond anything in the window. Weakest of the three anchors; noted, not moved.
- LULU target 127.15 sits essentially on the 2-year 200-day average of 126.60.
  Better anchored than it looked. LULU is -74.5% from its 423.32 all-time high.

## [06:19 ET] AWAITING-ENTRY HOUSEKEEPING — three of four orders are dead and should be cancelled
These are published levels the market never reached. They are not positions, so
cancelling one costs nothing and leaving it costs a reader a stale order.

1. **`GLD` SELL @ 406.77 (published 2026-10-25) — CANCEL.** GLD closed 334.40 on
   2026-11-27. The order sits 21.6% ABOVE the market. Gold is -34.4% from its
   2-year high of 509.70, below SMA20 352.33, SMA50 369.76 and the 2-year SMA200
   403.17, with a 6-month low of 313.96 printed inside the last 10 sessions. The
   short was directionally right and the entry was never reachable; the move has
   happened without us and re-leveling a gold short 6% above a 313.96 low that is
   10 days old is initiating a fresh short into support, not amending an order.
2. **`/MBTZ6` SHORT @ 74,075 (published 2026-11-09) — CANCEL, do not re-level.**
   BTC is $58,497 (CoinGecko, live), 21% below the order. Same story as GLD: right
   direction, unreachable level. It should NOT be re-leveled, because BTC is now
   sitting ON multi-month support - the 2026-06 low was 59,495 and the 2026-07 low
   58,566 on 365 days of daily data - and the contract expires around 2026-12-24.
   Shorting a 33%-drawdown asset into its own one-year floor with 25 days of
   contract life is the opposite of what the original idea was.
3. **`KXFEDDECISION-26DEC-H0` YES @ 10c (published 2026-11-21) — ABANDON.** This is
   a bet that the Fed does NOT move on Dec 9. It now trades 4 bid / 5 ask, and
   every independent source fetched today says the same thing: Kalshi puts a 25bp
   hike at 93/94 on 5.53M volume, CME FedWatch is cited at 97-98%, the Oct 27-28
   minutes record that almost all participants judged further increases likely
   appropriate, Dallas Fed's Logan has called for at least two more quarter-point
   hikes, and Waller floated 50bp. Buying "maintain" at 10c against the committee's
   own published minutes is not a contrarian edge, it is not having read them.
   sources: https://api.elections.kalshi.com/trade-api/v2/events/KXFEDDECISION-26DEC
            https://abcnews.com/US/wireStory/fed-minutes-higher-interest-rates-needed-december-inflation-138258781
4. **`LEN` BUY @ 79.50 (published 2026-11-13) — KEEP, level unchanged.** LEN closed
   86.09, so the limit is 7.7% below the market and unfilled. The level is still a
   real one: the 20-day low is 79.69 and the order sits just under it. Builders are
   the strongest rate-sensitive group on the board (above all three averages), so
   the order is not withdrawn - but it is a pullback entry that now only fills if
   the group cracks, which is exactly the selection problem config/strategy.md
   flags. No change today; it earns a re-look if LEN closes under SMA50 82.16.

## [06:19 ET] REJECTED — every crypto price-path trade available today. Worth the detail.
I have good crypto data (CoinGecko hourly bucketed to daily, 91 days + 365-day
monthly) and the honest answer is that nothing clears the bars.
- BTC $58,497 live / 58,717 on the daily bucket. ATR14 2,257.69 (3.85%/day).
  SMA20 63,475, SMA50 73,292. 90-day range 55,711-87,158. Lower highs 63,697
  (Nov 23) then 61,701 (Nov 27). Below both averages: downtrend intact.
- **Long at support, rejected.** BTC is ON its one-year floor: 2026-06 low 59,495,
  2026-07 low 58,566. A futures/crypto swing stop must clear 2.5 ATR = 5,644, so
  entry 58,500 / stop 52,600 and the 2.0 floor needs 72,141 - the 61.8% retrace of
  the November 80,443-to-58,710 leg, +23%, inside 25 days of /MBTZ6 contract life.
  It clears on paper at 2.31:1 and I am still rejecting it, because the setup is
  "price reached an old low" with a tightening Fed and no confirmation, and that is
  precisely the shape of trade this report already has a 10% hit rate on.
- **Short continuation, rejected on target anchoring.** For BTC, 1 year of data has
  NOTHING below 58,566, so a 2.0-floor target near 48,800 is an invented number -
  and inventing the target to clear the floor is the exact failure CLAUDE.md
  documents. ETH is the better-looking short (it BROKE the 2026 floor: 2026-06 low
  1,566, 2026-07 low 1,570, now 1,614 after a 1,559 print, ATR 4.35%), and it fails
  for the same reason - a 2.5-ATR stop of 180 forces a 1,360 target with no level
  under it inside a year.
- SOL $69.43, ATR 4.45%, SMA20 73.13, SMA50 88.89, 90-day low 65.35, -44% from the
  124.42 high. Same structure, same problem, thinner.
**The general finding, which is a finding and not an excuse:** at 4-5% daily ATR the
asset-class-scaled 2.5-ATR stop floor forces targets 16-23% away, and in a market
that has just made a one-year low there is no structure out there to anchor them
to. Crypto is correctly un-tradeable by this report's own rules today. Said in
data_quality_notes rather than papered over with a manufactured level.

## [06:22 ET] EVENT CONTRACTS — the lane is finally open, and only the tails qualify
Robinhood's own Fed page (fetched) lists, verbatim:
- Dec 2026 (Dec 9): "Hike rates by 25bps - 91c", "Maintain rates - 7c",
  "Hike rates by more than 25bps - 5c"
- Jan 2027 (Jan 27): Hike 25bps 53c, Maintain 43c, Cut 25bps 4c
- Mar 2027 (Mar 17): Hike 25bps 50c, Maintain 44c, Cut 25bps 8c
- Jun 2027 (Jun 9): Maintain 61c, Hike 25bps 23c, Cut 25bps 12c
- Jul 2027 (Jul 28): Maintain 88c, Cut 25bps 8c, Hike 25bps 5c
  source: https://robinhood.com/us/en/prediction-markets/economics/fed-decision/
Robinhood's screen price is the one that matters (its H26 shows 5c where Kalshi's
book is 2/3), and Robinhood Derivatives clears these through KalshiEX.

**Structural point worth keeping.** An event contract's reward-to-risk is
mechanically (100-price)/price, so the 2.0 swing floor is only clearable at a
price of 33c or below. That is not a bug: at any price the break-even hit rate
1/(1+R:R) equals the price itself, so the claimed edge IS your probability minus
the market's, with nothing else in it. It does mean the near-coin-flip markets
are all un-publishable here - Jan "Hike" at 53c is 0.89:1, Jan "Maintain" at 43c
is 1.33:1, Mar "Hike" at 50c is 1.00:1 - however strong a view you have.
- CAPTURED: Dec 2026 "Hike >25bps" YES at 5c, 19:1, conviction 3, size 0.5%.
  Waller in London on 2026-11-10: "If the October core CPI data comes in near
  0.3% or above, we should consider raising the policy rate by 50 basis points at
  the December meeting", adding that hiking only 25bp "would put our credibility
  at risk". October core CPI printed 0.3% (headline +0.4%); FRED CPIAUCSL
  independently gives 337.476 vs 336.298, +0.35% m/m. Odds traded near 15% right
  after the print and have decayed to 5c with the triggering datum unchanged, and
  the November CPI does not land until after the meeting so nothing can un-meet it.
  Stated at 10% vs 5% - a 5-point claim, deliberately small.
  sources: https://mlq.ai/news/feds-waller-backs-a-december-rate-hike-and-says-a-half-point-move-should-be-considered-if-core-inflation-runs-hot/
           https://econotimes.com/October-Core-CPI-Stays-at-0-3-as-Markets-Reprice-December-Fed-Move-1774681
- REJECTED: Jan/Mar/Jun/Jul 2027 Fed contracts, all of them, on the ratio above.
- Also noted: the Fed chair is Kevin Warsh and his committee has used 25bp steps
  throughout; a 50bp move would be the first larger step since 2022. That is in
  the candidate's key_risk, not buried here.

## [06:22 ET] REJECTED — UUP long (dollar), on the correlation cap, not on merit
UUP is 29.72, 0.4% from its six-month high and above SMA20 29.35 / SMA50 29.07 /
SMA200 28.53 - a clean chart and the textbook expression of a Fed hiking while
others do not. It is rejected because the report would then hold FOUR ideas whose
outcome is the same rate path: the IWM short, the TLT long, the Dec 50bp contract
and this. config/strategy.md caps that at three. The dollar is also a 0.45%-ATR
instrument, so a 1.8-ATR ETF stop is 0.24 wide and the 2.0 floor forces a 30.26
target - above anything in six months - which is a second, independent reason.

## [06:25 ET] AI-CAPEX CREDIT STRESS — the reason AAPL is the long and GOOGL is not
Chased GOOGL as the obvious de-rated-quality long and the fetched facts killed it:
- Q3 capex $51.4B and free cash flow of NEGATIVE $9.1B, funded by borrowing, with
  management guiding capex significantly higher in 2027 (detail due February).
  source: https://www.fool.com/investing/2026/11/25/why-alphabet-stock-is-down-today/
- On 2026-11-26 Alphabet's 5-year CDS spreads hit RECORD HIGHS, alongside Oracle
  and CoreWeave.
  source: https://journalarta.com/en/2026/11/26/alphabet-stock-slides-to-270-as-credit-concerns-deepen/
- GOOGL 274.96 on 2026-11-27 (my fetched close matches the reported one exactly),
  -29.8% from its six-month high and about -33% from the 402.62 May 13 peak, below
  SMA50 316.79 and SMA200 337.98.
**REJECTED — GOOGL long.** This is not a quality business de-rated on a fixable
problem, it is negative free cash flow funding a capex cycle with debt while the
credit market reprices it. ORCL (-57.2%) and CRDO (-62.6%) are the same trade
further along. A long-term thesis cannot rest on multiple compression when the
invalidation - "the capex cycle rolls over" - is the thing actively happening.
The same facts REINFORCE the AAPL long, which has no capex line and no debt-funded
buildout. It does not raise AAPL's conviction, because a CDS read is the same
`positioning` kind already counted there and two entries of one kind are one
confirmation.

## [06:26 ET] REJECTED — OLLI long (Ollie's Bargain Outlet), on target anchoring
The best-looking small/mid name on the board and still a no. 92.38, market cap
$5.49B, ADV $123M, NASDAQ-listed, above SMA50 89.64 and the 2-year SMA200 85.32,
Q3 EPS beat by 22.5% (1.42 vs 1.1591), earnings Dec 7 - a real dated catalyst, and
a coherent trade-down thesis for a tightening, inflationary consumer. It fails on
arithmetic: ATR14 4.284, so a 2.0-ATR stop is 9.00 wide (83.50, under the 20-day
low of 86.66), and the 2.0 floor then demands a 110.50 target against a six-month
high of 99.66. There is no structure at 110. Also against it: bullish share 81.8%
is a CROWDED LONG, the opposite of the KHC/LULU setups, and there are zero insider
transactions in either direction.

## [06:26 ET] REJECTED — PHM long (PulteGroup), on target anchoring. The best idea I did not take.
PHM is the leader of the leading group and the numbers are unusually clean:
+8.1% over 20 sessions and +8.7% over 60 against SPY -5.3% / -4.8%, i.e. +13.5pp
on both, AND +4.9pp / +5.4pp against XHB, its own sector. 134.49, -6.9% from the
two-year high, above SMA20 129.30, SMA50 121.60 and SMA200 124.00. ADV $243M.
The macro argument is better than TLT's version of the same view: the Fed is
hiking the short end while the 10y actually FELL to 4.85% from 4.91%, and mortgage
rates track the 10y - so further hikes that invert the curve should pull mortgage
rates down. That is the bull-flattener trade with relative strength actually
confirming it, which TLT's does not.
It is rejected anyway, and on structure rather than on the correlation cap. Monthly
bars over two years show a resistance BAND that has been tested four times -
144.50 (2026-02), 142.11 (2025-09), 140.09 (2026-06), 139.87 (2026-11) - and
nothing above it in two years. A 2.0-ATR stop is 10.50 wide (124.00, at the
200-day), so the 2.0 floor demands 155.50, which is 7.6% above the highest print
in two years. Against the honest target - the band at 144.50 - the ratio is 0.95:1.
Writing 155.50 anyway is exactly the invented target CLAUDE.md records as a past
failure, so the idea does not publish.

## [06:26 ET] THE DAY'S STRUCTURAL FINDING — why only two new ideas, not ten
Almost everything rising is pinned under multi-year resistance with no room
(PHM 139.87-144.50 band, OLLI's 99.66, XLP 0.9% from its high, UUP 0.4% from
its high), and almost everything with room has broken down with no support
beneath it (BTC's one-year floor at 58,566 with nothing below, ETH through
1,566, GLD -34.4%, SMH -34.5%, NVDA -38.2%, MU -48.5%, ORCL -57.2%). An
ATR-floored stop plus a 2.0 reward-to-risk floor needs real structure roughly
4 ATR away in the direction of the trade, and in a regime transition that is
precisely what is missing in both directions. **AAPL is the exception because it
is at an all-time high with no overhead at all**, which is the one case where a
measured move off the base width is a legitimate anchor rather than an invention.
This is the honest reason the new-idea count is two: the tape is not thin, it is
structurally unanchored, and three separate ideas were rejected today for the
same arithmetic rather than for lack of a story.

## [06:28 ET] FALSIFICATION — LULU. Two corrections made, candidate re-captured.
Checked the Dec 9 earnings date and the consensus figures against the web and
found two problems, both now fixed in the captured candidate:
1. **The consensus I started from is above the company's own guidance.** Finnhub's
   calendar gives EPS 1.126 and revenue $2.361B. LULU's own Q3 guidance, issued
   with the Q2 report on 2026-09-03, is revenue $2.29-2.32B (-10% to -11% y/y) and
   diluted EPS $0.93-0.98. A consensus 15% above the company's EPS ceiling should
   not exist; either the estimate is stale or it is on a different fiscal label.
   I could not resolve which, so the thesis was rewritten to rest ONLY on the
   company's guided numbers and the discrepancy is stated in key_risk. Nothing in
   the idea now depends on a consensus beat.
   source: https://www.rttnews.com/3688476/lululemon-athletica-q2-results-drop-warns-on-weak-q3-revenues-cuts-fy26-view-stock-down-18.aspx?type=ern
2. **The Dec 9 date is single-sourced.** Only the fetched finnhub calendar has it;
   a web search could not confirm it and the prior-year Q3 landed 2026-12-11. The
   candidate now says so and tells the reader to confirm on IR. The date still
   counts as a `dated_catalyst` under config/strategy.md because it came off a
   calendar I fetched rather than from memory, but the uncertainty is on the page.
3. Also learned and now in the thesis: the FY2026 cut on 2026-09-03 took revenue
   guidance to $10.35-10.5B (-5% to -7%) and EPS to $9.48-9.73 from $10.95-11.15,
   and the stock fell 15-18% on it. That is the gap-risk precedent that justifies
   saying plainly the 95.50 stop will not hold through this print. Conviction stays
   4 but now on four kinds (dated_catalyst, primary_document, technical_level,
   positioning) rather than three, because the guidance release is a document read.

## [06:28 ET] FALSIFICATION — AAPL. Argued the other side hard; idea survives, weakened.
What the bear case actually turned up, all of it now on the candidate:
- **Apple guided the December quarter's gross margin to 45-46%, BELOW analyst
  expectations**, on higher memory prices and Siri rollout costs, and the stock
  slid on what was reported as a stark holiday outlook from CEO John Ternus.
  sources: https://sg.finance.yahoo.com/news/apple-stock-slides-ceo-john-114606048.html
           https://www.fool.com/investing/2026/11/03/apple-stock-fell-after-a-record-iphone-quarter-heres-the-margin-problem-investors-shouldnt-ignore/
- Apple has no AI revenue story of its own: the advanced Siri system is not
  expected until late 2027 and the team behind the current one was cut in November.
  source: https://www.gurufocus.com/news/9214874/apples-siri-workforce-cuts-and-ai-development-challenges
- The thesis SURVIVES because of the sequence, not in spite of it: AAPL made its
  all-time high AFTER that guide. A market that takes a below-consensus margin
  guide and buys the stock to a record is telling you where money is going, which
  is the whole premise. Win probability trimmed 0.42 -> 0.40 (baseline 0.316)
  because the margin guide is a real, company-stated headwind.
- Corroborating facts found and added: Apple took 57% of US handset sales in Q3
  2026; iPhone revenue of $57.58B beat in the September quarter. Both are
  competitive-position facts, not multiple-expansion arguments.
- One contradiction I could NOT resolve and so did not use: two aggregator sites
  quote AAPL at $342.56 and $328.60 in November. My own fetches disagree with both
  and agree with each other - finnhub quote 358.54 and Yahoo daily bar 358.54 for
  2026-11-27, two independent sources on the same number - so the aggregators are
  stale or intraday. No price in this report comes from them.

## [06:29 ET] POSITION UPDATE — the remaining 11 open positions, every one decided
Levels from fetched daily bars, last bar 2026-11-27. "Stop ATR" is the published
stop's distance from the published entry in ATR14 units; the floor is 2.0 for a
stock and 1.8 for an ETF.

| Sym | Now | Entry | % | Target | Target vs 6m high | Stop | Stop ATR | vs SMA20/50/200 | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PFE | 28.52 | 27.60 | +3.3 | 42.00 | +34% ABOVE 31.44 | **none** | n/a | under/under/over | NEEDS INVALIDATION |
| OXY | 54.17 | 54.00 | +0.3 | 62.00 | under 64.96 ok | 50.15 | 2.47 | under/under/under | hold |
| UNP | 297.89 | 288.60 | +3.2 | 315.99 | IS the high | 277.40 | **1.67** | at/over/over | WIDEN STOP to 275 |
| ABT | 108.07 | 103.00 | +4.9 | 117.34 | IS the high | 96.80 | 2.28 | over/over/over | hold - cleanest in book |
| RTX | 198.48 | 199.00 | -0.3 | 226.50 | under 226.88 ok | 186.00 | 2.60 | over/over/over | hold |
| XLU | 43.73 | 43.30 | +1.0 | 46.60 | under 46.63 ok | 41.80 | 2.68 | over/over/over | hold, rate risk noted |
| CVS | 82.61 | 80.00 | +3.3 | 101.50 | under 110.68 ok | 71.50 | 2.98 | UNDER ALL THREE | hold, weakest |
| XLV | 184.20 | 184.00 | +0.1 | 201.00 | +4.5% above 192.32 | 176.00 | 2.35 | at/over/over | hold |
| HUN | 9.48 | 9.00 | +5.3 | 10.82 | +6% above 10.20 | 8.09 | 2.33 | over/over/under | hold, add trim 10.40 |
| CAG | 15.52 | 14.40 | +7.8 | 19.48 | +16% ABOVE 16.74 | **none** | n/a | over/over/over | NEEDS INVALIDATION |
| VZ | 47.54 | 46.00 | +3.4 | 51.00 | under 51.67 ok | 43.90 | 2.27 | over/over/over | hold |

Three structural defects in the live book, all of which this report's own rules
would reject in a new idea:
1. **UNP's stop is 1.67 ATR from its entry, inside the 2.0 stock floor.** That is
   the single defect most likely to cost money, because a stop inside ordinary
   daily range tests the tape rather than the thesis - the documented cause of all
   ten of the first month's stop-outs. Widened to 275.00, which sits between the
   20-day low (286.25) and the 60-day low (268.26) and is 2.03 ATR from the entry.
   Reward-to-risk goes 2.45 -> 2.01, still clearing the floor. Widening is the
   honest direction; it costs ratio rather than buying it.
2. **PFE has no stop AND a 42.00 target 34% above its six-month high of 31.44.**
   Opened 2026-08-18, the oldest position in the book at 74 days. That shape is a
   long_term idea, and config/strategy.md makes an explicit invalidation mandatory
   for one. Supplied below.
3. **CAG has no stop AND a 19.48 target 16% above its six-month high of 16.74.**
   Same defect, same fix.
Targets worth recording as well-anchored, because it is worth knowing which ones
are: UNP 315.99 and ABT 117.34 ARE the six-month highs; RTX 226.50, XLU 46.60 and
VZ 51.00 sit just under theirs. XLV's 201.00 (4.5% above) and HUN's 10.82 (6%
above, and above the 10.44 200-day) are extensions - HUN gets a trim at 10.40.
CVS is the weakest holding in the book on the tape: below its 20-day (84.94),
50-day (87.47) and 200-day (94.65), -25.4% from the six-month high, and published
three times in ten days. The 71.50 stop is intact and 2.98 ATR away so it is held,
but it needs to reclaim 84.94 or it is simply falling with a thesis attached.

## [06:33 ET] MACRO GAPS FILLED — and ONE CORRECTION TO AN EARLIER NOTE
The same project-named-UA workaround retrieved everything `market_data.py macro`
failed on this morning. Daily bars, last bar 2026-11-27:
- **^GSPC 7297.49**, -7.0% from the six-month high 7844.52, below SMA20 7401.97,
  SMA50 7595.72 and SMA200 7575.20. ATR14 171.15 (2.35%).
- **^VIX 23.81**, SMA20 23.82, SMA50 19.43, SMA200 17.69. The 60-day range is
  14.12 to **40.03** - so there has already been a volatility event and the index
  has come back to a still-elevated 24 against a 17.7 long-run average.
- **CL=F WTI $83.08**, -24.8% from 110.48, below SMA20 87.70, SMA50 92.50 AND
  SMA200 87.18, with a 20-day low of 79.07. Crude has broken down too.
- **GC=F gold $3,668.50**, -22.8% from 4,755.00, below all three averages -
  confirms GLD independently.
- **DXY 104.01**, 0.5% off the 104.53 high, above SMA20 102.93 / SMA50 102.21 /
  SMA200 100.94. Dollar strength, consistent with a hiking Fed.
- **^TNX 4.94**, SMA20 4.97, SMA50 5.07, SMA200 4.80, 60-day range 4.73-5.36.
- BTC-USD now resolves too: 58,815.98, ATR14 2,870.57 (4.88%), SMA50 73,295.92,
  SMA200 71,167.89, 60-day low 55,149.57 - within 1% of the CoinGecko-derived
  55,711 I used, so the two sources corroborate.

**CORRECTION to the 06:14 and 06:26 notes.** I wrote that the 10-year yield "fell
to 4.85% from 4.91%", from FRED DGS10 dated 2026-11-25. Yahoo's ^TNX closes at
**4.94% on 2026-11-27** - so the 10y ROSE into Friday, it did not fall. The FRED
series was simply two days stale. This matters twice:
- It REMOVES the macro leg of the PHM argument ("the 10y fell while the Fed hiked
  the short end"). PHM was rejected on target anchoring, which is unaffected, so
  the conclusion stands - but the reasoning in that note was partly wrong and the
  rejection should not be read as "a good idea blocked by a technicality".
- It STRENGTHENS the TLT downgrade already captured: the long end sold off into
  Friday (TLT -1.18%, ^TNX 4.94%) with the hike 93-94% priced, which is the
  opposite of what a bull-flattener does.
Where FRED and a market close disagree about the same thing, the market close
wins on recency and the FRED print wins on authority; both are now on the page
with their dates, and nothing in this report leans on the 4.85 figure.

**And it makes OXY a flagged hold rather than a comfortable one.** WTI at 83.08
is below its 200-day average for the first time in the fetched window and -24.8%
from the six-month high, while OXY sits at 54.17 below its own SMA20 (56.59),
SMA50 (58.58) and SMA200 (57.29). The 50.15 stop is intact and 2.47 ATR away, and
the 62.00 target is still under the 64.96 six-month high, so no level is changed -
but the commodity underneath the thesis has broken down and that goes on the page.

## [06:35 ET] SELF-AUDIT of the 13 captured candidates, before the floors are applied downstream
Recomputed every number from the fetched inputs rather than from what I wrote.

Reward-to-risk against the floor (2.0 swing, 2.5 long_term, computed from entry):
AAPL 2.16 | DKS 2.00 | HII 3.31 | KHC 2.83 | LULU 2.00 | TLT 2.67 | IWM 2.27 |
UNP 2.01 | HUN 2.00 | OXY 2.08 | PFE 3.51 (vs a 23.50 bear case) |
CAG 2.72 (vs 12.53) | Fed-50bp 19.0. All clear.

Stop distance in ATR14 from entry, against a 2.0 stock / 1.8 ETF floor:
AAPL 2.06 | DKS 2.01 | HII 2.28 | KHC 2.53 | LULU 2.34 | TLT 1.83 | IWM 2.23 |
UNP 2.03 | HUN 2.33 | OXY 2.47. All clear. PFE and CAG are long_term so no floor
applies; the event contract has no ATR source and will read unavailable.

Claimed edge over the 1/(1+R:R) break-even, which is the number that decides
whether an idea makes money rather than whether it looks good:
AAPL +8.4pp | DKS +16.7 | HII +16.8 | KHC +17.9 | LULU +6.7 | TLT +8.8 |
IWM +9.4 | UNP +10.8 | HUN +6.7 | OXY +3.5 | Fed-50bp +5.0.
Every one is positive and every one is under the 20pp "large claim" line. The
three biggest (DKS, HII, KHC) are all positions already 55-94% of the way to
their targets, which is the one honest reason a hit probability should sit well
above a cold-start baseline - and all three are being trimmed rather than held.

Conviction against distinct evidence kinds (the table: 1 kind=2, 2=3, 3=4, 4+=5):
OXY 1 kind -> 2 ok | DKS/HII/KHC/IWM/UNP/HUN/Fed 2 kinds -> 3 ok |
AAPL/PFE/CAG 3 kinds -> 4 ok | **LULU 4 kinds but claimed 4, not 5** - a
deliberate under-statement, because its `dated_catalyst` rests on a single
unconfirmed calendar date, so the fourth kind is weaker than the other three.
Understating is safe; the red team lowers and never raises. **TLT 2 kinds but
claimed 2, not 3** - also deliberate, because its one dated catalyst points
AGAINST the position and a catalyst you expect to hurt you is not confirmation.

Correlation cap (max 3 per driver), counting only what is on the page:
- rate path: TLT, IWM, Fed-50bp = 3. AT the cap, which is why UUP and a CPI
  contract were both rejected after being worked up.
- defensive rotation: KHC, CAG, PFE = 3. AT the cap, which is why XLP was
  rejected. XLV/ABT/VZ/XLU/CVS are holds with no level change and are not
  captured as candidates, so they do not consume the budget.
- consumer: DKS, LULU = 2 | industrials: HII, UNP = 2 | energy/chem: OXY, HUN = 2
- AI-capex unwind, long side: AAPL = 1
Nothing is over.

Robinhood tradeability, verified not remembered: AAPL, DKS, HII, KHC, LULU, UNP,
PFE, CAG, HUN, OXY are US-listed common stock (NYSE/NASDAQ; HUN confirmed NYSE
and $1.66B cap via the profile endpoint). TLT and IWM are US-listed ETFs; IWM is
`sell_short` and carries requires_margin: true. The event contract was confirmed
on Robinhood's own prediction-markets Fed page, which lists "Hike rates by more
than 25bps - 5c" for the December 2026 meeting. No option, no OTC name, no
foreign ordinary, nothing under $1 or under $50M, and nothing that moved more
than 40% on Friday.

## [06:35 ET] RESEARCH COMPLETE
- candidates: 13 unique symbols (15 lines; AAPL and LULU were each re-captured
  after falsification changed their facts, and synthesis takes the last entry).
- **2 genuinely new ideas**: AAPL buy (swing, c4) and the Dec-2026 "Hike >25bps"
  event contract at 5c (c3, 0.5%). Said plainly rather than padded - the tape is
  structurally unanchored in both directions today and three fully worked-up
  ideas (PHM, OLLI, GOOGL) were rejected on arithmetic rather than on story.
- **11 position updates, of which these change what a reader should do**:
  UNP stop WIDENED 277.40 -> 275.00 (it was 1.67 ATR, inside the floor);
  TLT downgraded to conviction 2 with an instruction to cut to a third;
  OXY downgraded to conviction 2 with a trim at 56.60 and a WTI-based exit;
  PFE and CAG reclassified long_term and given the invalidation conditions they
  were missing, with bear-case prices of 23.50 and 12.53;
  trims added at 324 (HII), 27.90 (KHC), 174 (DKS), 10.15 (HUN), 257 (IWM);
  LULU given an explicit pre-earnings decision because its 95.50 stop cannot
  survive the print.
- **3 awaiting-entry orders should be CANCELLED**: GLD SELL @ 406.77 (21.6% above
  a market that has fallen 34.4%), /MBTZ6 SHORT @ 74,075 (21% above spot, and BTC
  is now ON its one-year floor), KXFEDDECISION-26DEC-H0 YES @ 10c (a bet the Fed
  does not move, against 93-94c that it does and the committee's own minutes).
  LEN BUY @ 79.50 is KEPT unchanged - the level is real and builders are leading.
- coverage gaps: no options-implied move for any idea (Yahoo's options endpoint
  returns 401, so `implied` failed on every symbol); no short interest or
  days-to-cover anywhere (nasdaq read-timeout); `market_data.py relstrength`
  unusable, so every relative-strength figure here is one I computed from fetched
  closes; no 10-K or 10-Q read for any name, so `primary_document` appears on
  exactly one idea (LULU's guidance release) and conviction is capped accordingly;
  no Robinhood futures-availability check, which did not bind because no futures
  idea survived; event-contract hunting covered only the Fed series, not the ~956
  economics series Kalshi lists, because anything else in inflation or rates would
  have breached the correlation cap anyway.
- sources that failed: `market_data.py macro` (every market quote - yahoo 429,
  stooq 404 on caret symbols, finnhub refuses indices without a subscription,
  no alphavantage key); `market_data.py history` for EVERY symbol, same cause;
  stooq daily CSV (now behind a JavaScript proof-of-work challenge, NOT bypassed);
  `market_data.py events` (reads yes_bid/yes_ask/last_price/volume, which the
  Kalshi v2 API no longer returns - it is *_dollars and volume_fp now, and the
  CLI also greps only the first 200 open markets, so every macro query returned
  count 0); `short`, `relstrength` and `implied` as above; finnhub stock/candle
  (403, not on this plan); Forbes (403 on WebFetch).
- two code bugs found that are worth fixing outside the research window, both of
  which were silently hiding whole lanes of this report: the `events()` field
  names and query strategy, and the User-Agent `history()` sends to Yahoo - the
  identical chart request succeeds with a UA naming this project and 429s without
  one, which is why today looked like a total price-history outage and was not.

## [06:37 ET] ADDENDUM (budget remained after RESEARCH COMPLETE) — HPQ: rejected as a trade, PROPOSED FOR THE WATCHLIST
Chased the cleanest remaining expression of the memory-cost-relief thesis, since
AAPL is only 1 idea in a driver that allows 3. HP Inc is the most levered memory
BUYER on the board - memory reached 35% of its bill of materials when DRAM and
NAND rose 100% sequentially, and HP quantified the net FY2026 memory headwind at
roughly $0.30 per share against FY2026 non-GAAP EPS guidance of $3.19-$3.29. At
32.15 that is about 9.9x.
  sources: https://futurumgroup.com/insights/hp-q1-fy-2026-earnings-ai-pc-momentum-memory-costs-temper-outlook/
           https://www.barchart.com/story/news/2169529/hpq-q1-deep-dive-ai-edge-strategy-input-cost-pressures-and-guidance-reset
The tape is genuinely strong: 32.15, above SMA20 28.95, SMA50 30.65 and the
2-year SMA200 25.42, +15.6% over 5 sessions against SPY +1.7%, i.e. +16.2pp on
XLK over 20 days. ADV $459M.
**REJECTED as a trade, on two counts:**
1. **The catalyst has already fired and I cannot verify what it said.** The daily
   bars show 2026-11-24 closing 27.94, then 2026-11-25 GAPPING to a 29.95 open and
   closing 31.15 on 39,105,300 shares - roughly 3x normal volume. That is an
   earnings gap (HP's fiscal year ends in October, so FQ4 FY2026 lands in late
   November). A web search could not retrieve that specific release, so I will not
   write a thesis that rests on a number I did not read, and there is no further
   dated catalyst for a quarter.
2. **The target fails the floor against every defensible level.** ATR14 is 1.293,
   so a 2.0-ATR stop is 2.65 wide (29.50, between the 50-day at 30.65 and the
   2-year 200-day at 25.42). Monthly bars show an overhead band tested three
   times - 34.27 (2026-10), 36.23 (2026-09) and 36.93 (the 2-year high) - and
   the ratio against each is 0.80, 1.54 and 1.80. All below 2.0. The only way to
   publish HPQ today is to write a 37.45 target above the 2-year high, which is
   the invented target this report is on record for having shipped before.
**WATCHLIST ENTRY, with the condition that makes it actionable:** a weekly close
above **36.93**, the 2-year high, clears the entire overhead band and is the point
at which a measured move off the 26.96-36.23 base becomes a real anchor rather
than an extrapolation. Until then it is a good business at 9.9x with nothing to
aim at. That is the fourth fully worked-up idea rejected today for the identical
arithmetic (PHM, OLLI, HPQ on overhead; GOOGL on the thesis itself), which is the
strongest possible support for the 06:26 structural finding.

## [06:37 ET] The HPQ numbers independently quantify the AAPL thesis
This is why the detour was worth the time even though it produced no trade. HP's
own disclosures put memory at **35% of bill of materials** after DRAM and NAND
rose **100% sequentially**, and size the net FY2026 earnings hit at about $0.30 a
share. That is the scale of the input-cost shock running through every hardware
maker - and it is the shock that Apple's CEO described as "unprecedented" and
that sits inside Apple's below-consensus 45-46% December-quarter gross margin
guide. TrendForce spot DRAM turning down 2.1-4.1% in the eight days to 2026-11-11,
with contract growth decelerating, is therefore not a small matter: it is the
start of the reversal of a cost line worth tens of basis points of gross margin.
Nothing here changes the AAPL candidate's conviction - it is the same
`counter_argument_answered` evidence already counted, and two entries of one kind
are one confirmation - but it makes the mechanism concrete rather than asserted,
and it is the reason the AAPL thesis says 2027 relief rather than Q1 relief.

## [06:38 ET] WATCHLIST — not actionable today, with the condition that would make each one actionable
Every level below is from a fetched bar, and every entry names what has to happen
rather than just naming the symbol. These are offered to synthesis for the
watchlist (config allows up to 25); none is a recommendation today.

1. **HPQ 32.15** — a weekly close above **36.93**, the 2-year high, clears the
   34.27/36.23/36.93 overhead band. ~9.9x FY2026 guidance and the most levered
   memory-cost beneficiary on the board; today the target has nowhere to sit.
2. **PHM 134.49** — a weekly close above **144.50**, the 2-year high and the top
   of a band tested four times. Leader of the leading group (+13.5pp on SPY and
   +5.4pp on XHB over 60 sessions); blocked only by overhead.
3. **OLLI 92.38** — a close above **99.66** (the six-month high) with the Dec 7
   print already out of the way. Trade-down thesis, 22.5% Q3 EPS beat, but 81.8%
   bullish share is a crowded long and the 110 target has no level.
4. **XLP 92.68** — the cleanest chart in the market (above SMA20 91.10 / SMA50
   87.04 / SMA200 85.52, 0.9% off its high) and unbuyable today ONLY because the
   book already holds three defensive-rotation ideas. It becomes actionable the
   moment KHC, CAG or PFE is closed - watch it as the replacement, not an addition.
5. **UUP 29.72** — same story, blocked by the rate-path cap at three. Would need a
   close above **29.84** and a vacancy in that bucket.
6. **BTC $58,497 / /MBT** — this is the one to be patient about. Price is ON its
   one-year floor (2026-06 low 59,495, 2026-07 low 58,566). A DAILY CLOSE BELOW
   **55,149** (the 60-day low, corroborated by CoinGecko at 55,711) breaks it and
   finally creates a short with room; a weekly close back above **63,562** (SMA20)
   is the first evidence the downtrend is over. Neither has happened. Do not
   re-level the cancelled 74,075 short at anything in between.
7. **ETH $1,614 / /MET** — already BROKE its 2026 floor (2026-06 low 1,566,
   2026-07 low 1,570; printed 1,559). Watch for a weekly close back above
   **1,773** (SMA20) to call the break a failure, or a close under **1,559** to
   confirm it. The short fails the target test today, not the thesis test.
8. **GLD 334.40 / GC=F 3,668.50** — -34.4% from the 2-year high of 509.70 with the
   six-month low of **313.96** printed inside the last ten sessions. A long needs
   that low to hold on a retest; a short needs a close under it. The cancelled
   406.77 short order is 21.6% away and should not be re-leveled into this.
9. **GOOGL 274.96** — NOT a buy while five-year CDS sits at record wides and free
   cash flow is negative $9.1B on $51.4B of quarterly capex. It becomes a
   long-term candidate when either CDS spreads normalise or the February capex
   detail caps 2027 spending. Watch February, not the price.
10. **SMH 440.06 / NVDA 150.49** — a 7.2% and 10.2% daily ATR makes both
    untradeable under these rules in either direction right now. Revisit when the
    ATR halves, which is what the end of a de-rating looks like.
11. **LOGI 103.46** — marginally above SMA20 98.87, SMA50 101.80 and SMA200
    103.06, -20.2% from its high, ADV $93.7M, ATR 2.83%. A second memory-buyer
    beneficiary and the lowest-ATR one; needs a close above the **113.06** 60-day
    high to have a target.
12. **MITK 18.17** — above all three averages (17.55 / 17.50 / 17.72), ADV $10.7M,
    earnings 2026-12-10 amc, -13.7% from the 21.05 six-month high. Small and
    cheap to watch; I did not have time to establish liquidity-adjusted sizing or
    read a filing, so it is a watch rather than a 1% ticket.
13. **XLE 61.67** — above the 200-day at 61.14 and below SMA20/SMA50, with WTI
    at 83.08 BELOW its own 200-day of 87.18. Needs crude back above 87.18 before
    the ETF's 200-day means anything.
14. **KRE 70.35 / KBE 64.57** — both -10.2% from their highs and below all three
    averages. A hiking Fed is asset-positive and credit-negative for banks at the
    same time; wait for the Dec 9 reaction to say which the market is pricing.
15. **LEN 86.09** — the existing BUY order at 79.50 stands (just under the 79.69
    20-day low). It earns a re-look only if LEN closes below its 50-day at 82.16,
    which would say the group is cracking rather than that the level was reached.
16. **KXFEDDECISION-27JAN** (Hike 25bps 53c / Maintain 43c) — a real view is
    available here (JPM, BofA and Deutsche all model a January hike; Logan has
    called for at least two more) and it is UNPUBLISHABLE, because an event
    contract at 53c pays 0.89:1 and cannot clear a 2.0 floor. It becomes
    actionable only if the price falls below **33c** or the Robinhood ladder adds
    a cheaper tail. Recorded so the view is on the page even though the trade is not.

## [06:39 ET] ADDENDUM — OXY re-captured at conviction 3, and why that is not a reversal
Ran the insider check I had skipped on OXY and found two supportive reads, both
predating the crude breakdown: Richard A. Jackson bought 4,770 shares at $52.38
on 2026-06-23 ($249,853) with zero sales in six months, and the analyst revision
direction is IMPROVING, bullish share 48.5% and +3.7 points over four months.
That is a second distinct evidence kind, and config/strategy.md ties the score
mechanically to the count of kinds - 2 kinds is a 3 - so the candidate was
re-captured at conviction 3. **This is not a change of view.** Conviction measures
evidence quality, not expected return; a commodity breaking below its 200-day is
expected-return information and belongs in the thesis, the size and the exit plan,
which are unchanged: 1.5%, trim half at 56.60, exit the remainder on a WTI close
below 79.07. Recording this distinction because conflating the two is exactly how
conviction became a meaningless default in the first 57 published ideas.

## [06:39 ET] SHORT INTEREST — confirmed unavailable, not merely unchecked
`market_data.py short` was retried for AAPL, IWM and DKS, three attempts each,
and every call returned the same nasdaq read-timeout at 20s. So no idea in this
report carries a short-interest or days-to-cover read, and that is a measured
source failure rather than a step skipped. It matters most for the IWM SHORT -
config/strategy.md notes that a crowded short is why a bearish idea can be right
about the business and still lose - and the IWM candidate's conviction of 3 on two
evidence kinds already reflects having no positioning read to count.

## [06:39 ET] FRAMING FOR SYNTHESIS — what data_quality_notes should say
In priority order, the things a reader must be told:
1. **This is a Sunday run.** US equities and futures are closed; the last bar for
   every equity, ETF, index and commodity figure here is 2026-11-27, a shortened
   post-Thanksgiving session. Those are previous closes on a closed market, which
   is the freshest honest price available, NOT stale data. Only the crypto and
   event-contract prices are live. Every equity entry is for the next open,
   Monday 2026-11-30.
2. **The report is lopsided and should say so.** 2 new ideas and 11 position
   updates, and the skew is deliberate: three fully worked-up candidates (PHM,
   OLLI, HPQ) were rejected because what is rising is pinned under multi-year
   resistance, and the crypto and semiconductor shorts were rejected because what
   has broken has no support beneath it to aim at. The tape is not thin, it is
   structurally unanchored. Everything long_term is a reclassification of an
   existing position, not new money.
3. **The single most important fact in the report is the Dec 9 hike.** 91c on
   Robinhood's own page, 93/94 on Kalshi, 97-98% on CME FedWatch per press, with
   January at 53-55c and the Street modelling December plus January plus March.
   Several of this report's own open positions are on the wrong side of it, and
   that is said in the TLT downgrade rather than left for the reader to notice.
4. **Three awaiting-entry orders should be cancelled** (GLD, /MBTZ6,
   KXFEDDECISION-26DEC-H0) and LEN kept unchanged. A stale limit order is the
   cheapest thing in this report to fix.
5. **The data gaps, named with their causes**, not glossed: no options-implied
   move anywhere (Yahoo options 401), no short interest anywhere (nasdaq
   timeouts, retried), no 10-K/10-Q read for any name so `primary_document`
   appears on exactly one idea, and `market_data.py`'s macro, history, events,
   relstrength, short and implied subcommands ALL failed - every price level in
   this report came from a direct fetch worked around by hand, and the two
   underlying code bugs are documented at 06:06 and 06:08.
6. **No price in this report comes from an aggregator.** Where two sources
   disagreed, both are on the page with their dates: finnhub and Yahoo agree to
   the cent on all 17 open positions, CoinGecko and Yahoo agree on BTC's 60-day
   low to within 1%, and FRED's 4.85% 10-year from 2026-11-25 was superseded by
   ^TNX at 4.94% on 2026-11-27 - a correction logged at 06:33 rather than quietly
   fixed.
