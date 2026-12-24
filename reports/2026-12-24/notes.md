# Research log — 2026-12-24

## [06:04 ET] SESSION NOTE — Christmas Eve half day
- US equities close 1:00pm ET today; bond market 2:00pm ET. NYSE/Nasdaq CLOSED
  Fri 2026-12-25. Thin, low-volume tape. Intraday ideas are low quality by
  construction today — wide spreads, no real liquidity, and any 8:30 print lands
  into a half session.
- Implication: bias today toward position management and swing/long_term setups
  framed for the next real session (Mon 2026-12-28), not intraday.

## [06:04 ET] MACRO — rates, from FRED (fetched)
- US 10y: 5.02% (2026-12-22), prev 5.02 — source: FRED DGS10
- US 2y: 4.85% (2026-12-22), prev 4.86 — source: FRED DGS2
- Fed funds effective: 4.14% (2026-12-22) — source: FRED DFF
- 10y-2y curve: +0.17 (2026-12-23), flat vs prior — source: FRED T10Y2Y
- Unemployment: 4.0% (Nov 2026), DOWN from 4.1% — source: FRED UNRATE
- CPIAUCSL index: 337.196 (Nov 2026) vs 337.476 (Oct) = -0.08% MoM, a negative
  monthly print — source: FRED CPIAUCSL
- READ: 10y at 5.02% with fed funds at 4.14% = ~88bp of positive term premium /
  curve steepening above the policy rate. Long end is NOT rallying even with a
  soft CPI month and a falling unemployment rate. That is a term-premium /
  supply story, not a growth story. Directly relevant to the open TLT position.
- sources: https://fred.stlouisfed.org/series/DGS10
  https://fred.stlouisfed.org/series/T10Y2Y https://fred.stlouisfed.org/series/CPIAUCSL

## [06:04 ET] DATA OUTAGE — Yahoo Finance 429 across the board
- All index quotes (^GSPC ^NDX ^DJI ^RUT ^VIX), ES/NQ futures, DXY, gold, WTI
  returned ok:false. finnhub refuses indices ("subscription required for CFD
  indices"), stooq 404s on ^-prefixed symbols, no alphavantage key.
- finnhub DOES serve single-name equities/ETFs (TLT returned 79.89).
- So: no index level, no VIX, no futures quotes today. Any futures or index idea
  cannot be priced and must NOT be published with a made-up level.

## [06:05 ET] DATA OUTAGE — OHLCV history dead for the 8th straight session
- `market_data.py history` fails on every symbol. Source-by-source:
  - nasdaq: api.nasdaq.com read timeout (20s) on both stocks and etf endpoints
  - yahoo: HTTP 429 Too Many Requests, both query1 and query2 hosts
  - twelvedata: no api key — TWELVEDATA_API_KEY is present in env but EMPTY (len 0)
  - alphavantage: no api key — ALPHAVANTAGE_API_KEY present in env but EMPTY (len 0)
  - stooq: now behind a JavaScript proof-of-work browser challenge, returns no CSV
  - finnhub /stock/candle: {"error":"You don't have access to this resource."} (paid tier)
- So: no ATR, no SMA, no swing-high/low can be MEASURED today. Stored ATR14 in
  reports/*/report.json went null from 2026-12-17 onward, confirming 8 sessions.
- WORKAROUND USED, stated openly: ATR14 values quoted today are the last values
  our own validation runs actually fetched, each carried with its as-of date
  (VZ 1.0539 @2026-12-08, ITB 2.6724 @2026-12-16, HII 10.5805 @2026-11-29,
  NRG 4.94 @2026-12-14, TLT 0.7969 @2026-12-14, IWM 5.0162 @2026-12-14,
  CVS 3.913 @2026-11-23, ABT 3.0624 @2026-11-23, RTX 5.8606 @2026-11-22,
  KHC 0.7513 @2026-11-29, CAG 0.6082 @2026-12-07, ADBE 8.6868 @2026-12-09).
  These are real fetched numbers from this repo's own record, NOT estimates —
  but they are stale by 8 to 32 days and must not be presented as today's ATR.
- CONSEQUENCE FOR TODAY'S SHAPE: no new technical entry can be set on a measured
  support level. New ideas today must rest on a dated catalyst, a primary
  document, or a valuation anchor — not on a chart. Position management, where
  the levels already exist and were set when data worked, is the lane that still
  functions. That is why this report leans that way again. It is the outage, not
  an absence of ideas.
- FIX THE ROOT CAUSE: the two empty API keys are the cheapest repair available.
  ALPHAVANTAGE_API_KEY and TWELVEDATA_API_KEY are wired into market_data.py and
  plumbed into the workflow env, they are just blank. Either key would restore
  daily OHLCV and with it ATR, SMAs and every technical level. This is a
  repository-secret problem, not a code problem.

## [06:05 ET] PRICE TABLE — all 12 open positions (finnhub, 2026-12-23 close)
Prices are the previous close, taken at 06:0x ET in a PRE-MARKET session. That
is a closed market, not stale data.

| Sym | Last | Entry | Target | Stop | P/L | Dist to target | Dist to stop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| KHC  | 23.90  | 23.00  | 28.09  | 21.20  | +3.9%  | +17.5% | -11.3% |
| HII  | 317.30 | 262.00 | 324.81 | 238.50 | +21.1% | +2.4%  | -24.8% |
| ABT  | 106.77 | 103.00 | 117.34 | 96.80  | +3.7%  | +9.9%  | -9.3%  |
| RTX  | 209.39 | 199.00 | 226.50 | 186.00 | +5.2%  | +8.2%  | -11.2% |
| TLT  | 79.89  | 80.30  | 84.30  | 78.60  | -0.5%  | +5.5%  | -1.6%  |
| CVS  | 79.34  | 80.00  | 101.50 | 71.50  | -0.8%  | +27.9% | -9.9%  |
| CAG  | 13.22  | 14.40  | 19.48  | none   | -8.2%  | +47.4% | n/a    |
| IWM  | 266.77 | 270.50 | 238.69 | 284.50 | +1.4%  | -10.5% | +6.6%  |
| VZ   | 50.86  | 46.00  | 51.00  | 43.85  | +10.6% | +0.3%  | -13.8% |
| ADBE | 205.06 | 218.00 | 309.10 | none   | -5.9%  | +50.7% | n/a    |
| ITB  | 84.20  | 93.50  | 82.08  | 99.07  | +9.9%  | -2.5%  | +17.7% |
| NRG  | 108.79 | 96.77  | 127.53 | 86.00  | +12.4% | +17.2% | -20.9% |
- source: https://finnhub.io/api/v1/quote (one call per symbol, all ok:true)
- THREE positions are inside 2.5% of target: VZ (+0.3%), HII (+2.4%), ITB (-2.5%).
  Against a 6-of-61 target-conversion record, that is today's main business.
- TWO have no stop at all (CAG, ADBE) and both are losers. That is the open risk.

## [06:06 ET] POSITION UPDATE — VZ — opened 2026-11-22, +10.6%
- decision: TAKE THE PROFIT. Work the 51.00 limit into the half session; market
  out by 12:45 ET if unfilled rather than carrying it over the holiday.
- why: 0.28% of upside left against 13.8% of standing stop distance. Remaining
  distance is 0.13 ATR on a 1.0539 ATR14 (as of 2026-12-08) — inside noise.
- action: captured via add_candidate.py, conviction 3, levels unchanged.

## [06:06 ET] POSITION UPDATE — ITB — short opened 2026-12-08, +9.9%
- decision: COVER into the 82.08 target, at least half at market today.
- why: 2.52% to target vs 17.66% to stop. The rate leg is persisting but not
  worsening — 10y pinned at 5.02%, unchanged w/w — and a persisting headwind
  holds a level rather than delivering the last leg.
- action: captured via add_candidate.py, levels unchanged.

## [06:07 ET] REGIME — THE FED IS HIKING. This is the day's most important finding.
Verified from the Kalshi contract record, not from memory:
- `KXFEDDECISION-26DEC-H0` ("Fed maintains rate") is **status finalized,
  result NO**, and the event's `expiration_value` reads **"Hike 25bps"**. The
  December 2026 FOMC RAISED the target range 25bp.
  source: https://api.elections.kalshi.com/trade-api/v2/markets/KXFEDDECISION-26DEC-H0
- The January 27 2027 ladder now prices a SECOND consecutive hike as the base case:

  | Contract | Outcome | yes_bid | yes_ask | last | prev | open interest |
  | --- | --- | --- | --- | --- | --- | --- |
  | KXFEDDECISION-27JAN-H26 | Hike >25bps        | 1c  | 2c  | 2c  | 2c  | 590,621 |
  | KXFEDDECISION-27JAN-H25 | Hike 25bps         | 87c | 88c | 88c | 83c | 1,197,078 |
  | KXFEDDECISION-27JAN-H0  | Fed maintains rate | 12c | 13c | 13c | 15c | 689,367 |
  | KXFEDDECISION-27JAN-C25 | Cut 25bps          | 0c  | 1c  | 1c  | 1c  | 809,741 |
  | KXFEDDECISION-27JAN-C26 | Cut >25bps         | 0c  | 1c  | 1c  | 1c  | 150,630 |
  source: https://api.elections.kalshi.com/trade-api/v2/markets/KXFEDDECISION-27JAN-H25
- H25 firmed 83c -> 88c and H0 softened 15c -> 13c, so the hike is being priced
  MORE firmly, not less. Cuts are a 1c tail: the market assigns ~2% combined to
  any easing in January.
- This reconciles every macro number fetched this morning, and I had the frame
  backwards until this point:
  - Effective fed funds 4.14% (2026-12-22) is a POST-hike rate, not a pre-cut one.
  - 10y at 5.02% refusing to rally on a NEGATIVE monthly CPI print is not a
    puzzle - it is a long end repricing to a central bank that is still going.
  - 10y-2y at only +0.17 with the long end at 5.02% is a bear flattening/front-end
    catch-up, which is what a hiking cycle looks like.
- CONSEQUENCES, carried into the position calls below:
  - Every "the Fed will cut" position in this book is on the wrong side of a
    verified policy direction. TLT is the pure expression and is being closed.
  - The ITB (homebuilder) short and the IWM short are on the RIGHT side of this.
    Small caps and homebuilders are the two most rate-sensitive equity cohorts.
  - Any new long idea today must survive another 25bp in five weeks. Anything
    whose thesis needs lower rates does not get published today.

## [06:08 ET] REJECTED — KXFEDDECISION-27JAN-H0 YES @ 13c — no defensible edge
- The tempting trade is 13c for a January hold, 7.7:1 if the Fed pauses, and the
  negative November CPI print (-0.08% MoM) is a genuine argument for a pause.
- Rejected anyway, because an event contract needs a STATED probability
  disagreement and I cannot defend one. Against the pause case: unemployment FELL
  to 4.0% from 4.1%, so the labour side is not asking for a pause; the curve is
  steepening with the 10y at 5.02%, which is the long end demanding more
  tightening rather than less; and the Fed having just hiked in December makes an
  immediate January pause an institutional reversal, which is precisely what the
  13c is pricing. One soft inflation month against those three is not a 20-point
  mispricing. 13c is approximately fair and "cheap lottery ticket" is a hunch,
  not a thesis. Per config/universe.md the edge must be an explicit probability
  disagreement; I do not have one, so this is a note, not a candidate.
- Also relevant to sizing discipline: this report has 6 event contracts tracked
  and ZERO closed, so the category has no demonstrated hit rate either way.

## [06:08 ET] CALENDAR — the earnings void is real, verified not assumed
- Fetched finnhub earnings calendar 2026-12-24 -> 2027-01-08: 114 rows, only 40
  carry an EPS estimate, and NOTHING of size prints before 2027-01-05.
- Between today and 2027-01-04 the entire estimate-carrying list is: MODV 12-28,
  TAYD 12-29, DVLT 12-30, AMPG 01-04, ANGO 01-04. All micro caps.
- First real cluster is 2027-01-05 to 01-07: STZ, JEF, MSM, UNF, AZZ, APLD
  (01-05); CMC, RPM, SNX, AYI, PSMT, WDFC, TLRY, CALM, GBX (01-06); CRI, HELE,
  LW, SMPL (01-07).
- source: https://finnhub.io/api/v1/calendar/earnings
- READ: there is no dated earnings catalyst inside a normal swing horizon today.
  Combined with the OHLCV outage (no measurable technical level), the two
  legitimate lanes left are position management and valuation-anchored
  long_term ideas. That is the honest shape of 2026-12-24, and it is a
  consequence of the date plus the outage, not of a thin search.

## [06:09 ET] NOTE ON TIMESTAMPS
Entries above carried estimated times that ran ahead of the wall clock; they
have been corrected against `TZ=America/New_York date`. Real elapsed at this
point is 8 minutes, not the ~35 I had assumed. Clock checked by command from
here on, per the skill instruction, rather than by feel. The practical effect is
that there is substantially more research budget left than I had been pacing
for, so the plan below is widened from "finish the position rows" to "position
rows, then hunt genuinely new long-term ideas".

## [06:11 ET] POSITION UPDATE — TLT — opened 2026-11-04, -0.5%
- decision: CLOSE IN FULL at market today. Third consecutive run calling it.
- why: the thesis was falsified by its own best test. A negative November CPI
  month (-0.08% MoM) plus unemployment falling to 4.0% produced exactly zero
  basis points of 10y rally. Then the regime finding settled it — the Fed HIKED
  in December and January is 88c to hike again. A long-duration long is on the
  wrong side of a verified policy direction.
- cost of delay, stated: 80.34 available 2026-12-21, 79.89 now = -0.56%. Stop
  distance has eroded from 2.13 ATR at entry to 1.62 ATR today.
- action: captured, conviction 4, levels unchanged, exit.scale_plan carries it.

## [06:12 ET] ANALYST TRENDS — fetched, four-month recommendation_trend
| Sym | Bullish % | Dec ratings (SB/B/H/S/SS) | Four-month direction |
| --- | --- | --- | --- |
| NRG  | 85.7% | 6/12/3/0/0   | stable, buy 13->12, zero sells all year |
| ADBE | 33.3% | 7/8/23/6/1   | DETERIORATING: buy 11->10->8->8, first strong_sell 12-01 |
| CAG  |  4.0% | 0/1/14/8/2   | frozen — literally unchanged Sep/Oct/Nov/Dec |
| ARKK |  n/a  | no coverage (ETF) | n/a |
- source: https://finnhub.io/api/v1/stock/recommendation
- CAG at 4.0% bullish is the lowest in the book. Four months of unchanged
  ratings is capitulation that already finished — there are no sellers left to
  exhaust, which is the opposite of a contrarian setup.

## [06:13 ET] CALENDAR CHECK — no position has earnings inside the window
- Queried the fetched calendar for all 12 positions plus the awaiting-entry
  names. CAG, ADBE, NRG, KHC, ABT, RTX, CVS, HII, VZ, PFE, OXY: NONE appear
  between 2026-12-24 and 2027-01-08. Confirmed present: STZ 2027-01-05 bmo,
  JEF 2027-01-05 amc.
- This is a verified absence, not an assumption, and it matters: it removes
  "wait for the print" as a reason to hold anything in this book.

## [06:14 ET] POSITION UPDATE — CAG — opened 2026-11-14, -8.2%
- decision: CLOSE IN FULL at market today, into the 13.22 bounce (+2.64% on
  2026-12-23, the best exit print in several sessions).
- why: 19.48 target needs +47.4% from the mark; no stop at all; 4.0% analyst
  bullishness frozen for four months. Second run calling this exit.
- action: captured, with a 12.00 ATR-derived backstop for anyone who does not
  close today. Stated as an ATR floor, not a support level.

## [06:15 ET] POSITION UPDATE — ADBE — opened 2026-12-02, -5.9%
- decision: SELL HALF, and impose a hard 187.70 stop on the balance.
- why: a 309.10 target 50.7% above the mark with NO stop is a long-term
  valuation claim in swing clothing. Coverage is drifting down (buy 11->8, first
  strong_sell 12-01). But ratings drift is weak evidence, so a full close would
  be acting on less than a half close — hence the split.
- the stop is the non-negotiable half of this; the trim is the judgement call.
- action: captured, conviction 3.

## [06:15 ET] SOURCES THAT FAILED THIS RUN (running list)
- market_data.py history — ALL symbols, all five sources (detail at 06:05 above)
- market_data.py macro — every index, VIX, ES/NQ futures, DXY, gold, WTI
- market_data.py implied ADBE — yahoo options HTTP 401 Unauthorized
- market_data.py short ADBE — api.nasdaq.com read timeout
- market_data.py insiders — returns ok:true but no parsed buy/sell counts for
  CAG, ADBE or NRG; only raw Form 4 URLs, so no insider read was possible today
- market_data.py events "<topic>" — returns ok:true with count 0 for "Fed",
  "inflation" and "recession"; unfiltered returns only 40 sports parlays. The
  Kalshi topic filter is not reaching economic series. WORKED AROUND by calling
  https://api.elections.kalshi.com/trade-api/v2/markets/<ticker> directly, which
  returned full prices — that is how the regime finding above was made, and it
  is worth wiring into market_data.py as a fallback.

## [06:18 ET] EARNINGS SURPRISE RECORDS — fetched, and they changed two decisions
| Sym | Beats of last 4 | Most recent surprise | Bullish % | Read |
| --- | --- | --- | --- | --- |
| CVS  | 4/4 | +25.2% (Q 2026-09-30) | 84.8% | +38.0/+15.8/+8.8 behind it. Strongest in book |
| KHC  | 4/4 | +23.8% | 7.4%  | hated AND beating AND up — thesis working |
| RTX  | 4/4 | +0.35% | 65.6% | beats converging in size: +16.1 -> +12.6 -> +4.6 -> +0.35 |
| CAG  | 3/4 | +43.9% | 4.0%  | hated AND beating but DOWN — thesis early, not wrong |
| NRG  | 2/4 | +39.1% | 85.7% | volatile merchant power: -13.1% and -17.6% in between |
| ABT  | 1/4 | -0.68% | 75.8% | 25 bullish ratings against 3 misses of 4 |
- source: https://finnhub.io/api/v1/stock/earnings
- TWO DECISIONS CHANGED ON THIS DATA, stated plainly because being wrong earlier
  in the same run is worth recording:
  1. CAG was captured at 06:14 as CLOSE IN FULL on the frozen 4.0% rating. The
     +43.9% beat in the September quarter makes that wrong — a frozen consensus
     into a 43.9% beat is the de-rated staple this strategy hunts, not a verdict.
     REVISED to halve + impose the 12.00 stop. Re-captured, overwriting.
  2. CVS was carrying conviction 2 on a single insider buy. Four-for-four beats
     averaging ~+22% plus 84.8% bullish with ZERO sell ratings is two more
     independent confirmations. Raised to 4 and sized up to 2% inside the
     already-published 77.50-81.00 zone. The conviction moved on evidence
     fetched, not on the price, which has gone nowhere in 49 days.
- The CAG/KHC pair is the cleanest natural experiment in the book: same setup
  (max-hated staple that beats), KHC +3.9% and CAG -8.2%. Holding the one that
  works in full and halving the one that does not is the discipline; holding both
  because the thesis is the same is how a book fills with losers.

## [06:19 ET] POSITION UPDATES CAPTURED — all 12 open positions adjudicated
| Sym | Decision | Why, in one line |
| --- | --- | --- |
| VZ   | TAKE PROFIT, work 51.00 limit | 0.28% to target = 0.13 ATR |
| HII  | CONTINUE HARVEST, sell rest  | 2.37% to target = 0.71 ATR |
| ITB  | COVER into 82.08, half at mkt| 2.52% to target = 0.79 ATR |
| TLT  | CLOSE IN FULL                | thesis falsified; Fed is HIKING |
| CAG  | HALVE + stop 12.00           | revised from close; +43.9% beat |
| ADBE | HALVE + stop 187.70          | no stop under a +50.7% target |
| CVS  | HOLD AND ADD to 2%           | 4/4 beats, 84.8% bull, CEO buy |
| NRG  | HOLD in full, scale at 100   | 3.79 ATR of room left to target |
| IWM  | HOLD short through Jan FOMC  | 88c hike is the mechanism |
| KHC  | HOLD in full, do not add     | 4/4 beats, 5.58 ATR of room |
| ABT  | HOLD, conviction cut 4 -> 3  | 25 bull ratings vs 1-of-4 beats |
| RTX  | HOLD, review trigger 220.00  | 2.92 ATR of room; HII is 0.71 |
- The harvest/hold line is drawn on ONE measured quantity — distance to target in
  ATRs — and not on how each name feels. Under ~0.8 ATR: harvest. Over ~2.9 ATR:
  hold. Nothing landed in between today.

## [06:20 ET] CRYPTO — bitcoin at 48,214, and it kills a standing idea
- BTC 48,214 (+2.17% 24h, $26.3B volume), ETH 1,562.98 (+3.03%), SOL 60.46
  (+2.58%) — source: https://api.coingecko.com/api/v3/simple/price
- CONSEQUENCE: the `/MBTZ6` SHORT published 2026-11-09 at 74,075 never filled,
  and bitcoin is now 34.9% BELOW that entry. The trigger sits 53.6% above the
  market and is unreachable. Separately the contract itself is Z6 = December
  2026 and is at or inside expiry. The idea is dead twice over and is being
  retired rather than re-pitched; per config/universe.md a futures contract may
  not be recommended inside its final trading week without saying so, and this
  one is past that.
- NOT re-pitched as a new short either: BTC down ~35% from the level the short
  wanted means the easy part of that trade happened without us, and with no
  OHLCV history available there is no way to set an entry, target or the 2.5 ATR
  stop the crypto/futures class requires. An unlevelled futures short is not
  publishable. Noted as a gap, not guessed at.

## [06:21 ET] DEAD IDEAS — both December Fed contracts resolved, remove them
- `KXFEDDECISION-26DEC-H0` YES @ 10c (published 2026-11-21): status finalized,
  result NO, expiration_value "Hike 25bps". Lost.
- `KXFEDDECISION-26DEC-H26` YES @ 5c (published 2026-11-29): status finalized,
  result NO, expiration_value "Hike 25bps", last 1c, closed 2026-12-09.
  "Hike >25bps" — the Fed hiked exactly 25bp, so this also lost.
- Both are still listed as "awaiting entry" in prior_context.md, which is a
  tracking artefact: an event contract whose event has RESOLVED cannot be
  awaiting an entry. They should be graded, not carried. Flagging for the
  position tracker rather than treating them as live.
- source: https://api.elections.kalshi.com/trade-api/v2/markets/KXFEDDECISION-26DEC-H26

## [06:25 ET] SCREEN — 34 liquid names on beat record vs coverage trend
The two things that still work today are the earnings-surprise record and the
four-month recommendation trend, so the screen was built from exactly those.
Ranked by beats of last 4, then average surprise.
source: https://finnhub.io/api/v1/stock/earnings + /stock/recommendation

| Sym | Beats | AvgSurp% | Bull% | BullChg | Sells | BuyDelta(4mo) | LastQ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MPC | 4/4 | +48.8 | 52.2 | -7.8 | 0  | -3 | +9.0%  |
| ALL | 4/4 | +43.5 | 45.2 | -1.5 | 3  |  0 | +40.1% |
| TRV | 4/4 | +34.6 | 25.7 |  0.0 | 5  |  0 | +22.5% |
| MRK | 4/4 | +22.4 | 65.7 | -6.5 | 0  | -3 | +18.5% |
| ELV | 4/4 | +22.1 | 71.4 | +5.9 | 0  | +1 | +47.8% |
| VLO | 4/4 | +20.7 | 48.0 | -5.8 | 2  | -2 | +12.3% |
| BMY | 4/4 | +16.6 | 41.2 | -1.7 | 1  | -1 | +17.0% |
| CVX | 4/4 | +16.3 | 81.2 | -2.1 | 0  | +1 | +7.0%  |
| SJM | 4/4 |  +9.6 | 60.9 | -2.7 | 0  |  0 | +23.6% |
| HAL | 4/4 |  +9.3 | 75.8 | -0.7 | 1  | -1 | +1.7%  |
| GILD| 4/4 |  +6.9 | 83.8 | +2.7 | 0  | +1 | +14.3% |
| AIG | 4/4 |  +5.8 | 46.4 | +3.5 | 0  | +1 | +8.2%  |
| CB  | 4/4 |  +5.4 | 51.4 |  0.0 | 2  |  0 | +9.3%  |
| EOG | 4/4 |  +4.4 | 44.7 | -2.5 | 0  |  0 | +8.2%  |
| MCK | 4/4 |  +2.9 | 81.8 | +2.6 | 0  | -1 | +8.0%  |
| LMT | 3/4 | +10.1 | 59.4 | **+13.0** | 1 | **+6** | +6.2% |
| GIS | 3/4 |  +5.2 |  7.4 | -3.3 | 9  | -1 | +12.2% |
| PRU | 3/4 |  +9.4 |  0.0 |  0.0 | 10 |  0 | +10.9% |
| CPB | 2/4 |  -0.1 |  0.0 | -3.6 | 12 | -1 | +7.2%  |
(NOC, GD, LHX, TXT returned no usable data; CI 1/4, JNJ/COR/SLB/DVN/FANG/XOM/
 TSN/HRL/MET/PGR all 3/4 with single-digit average surprises.)

## [06:27 ET] FUNDAMENTALS — finnhub /stock/metric WORKS. Worth wiring in.
This endpoint is NOT exposed by market_data.py and it answered every symbol
asked. It is the only valuation source available this run and it unlocked the
whole long_term lane. Recommend adding a `metrics` subcommand.
source: https://finnhub.io/api/v1/stock/metric?symbol=<SYM>&metric=all

| Sym | Px | P/E | EPS | BVPS | P/B | ROE% | DivY | 52wL | 52wH | %fromL | %fromH | Beta | D/E |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ALL | 260.90 | **5.52** | 44.58 | 129.76 | 1.74 | **36.3** | 2.61 | 191.13 | 281.11 | +36.5 | -7.2 | 0.12 | 0.23 |
| OXY |  51.93 | 6.36 |  8.15 |  43.18 | 1.28 | 20.6 | 1.20 |  39.45 |  67.45 | +31.6 | -23.0 | 0.40 | 0.27 |
| MPC | 364.73 | 6.83 | 51.16 |  84.40 | 4.78 | 76.7 | 2.21 | 161.93 | 493.98 |+125.2 | -26.2 | 0.65 | 1.42 |
| VLO | 367.29 | 7.37 | 44.59 | 100.31 | 3.99 | 51.5 | 3.27 | 160.97 | 461.52 |+128.2 | -20.4 | 0.64 | 0.39 |
| CVS |  79.34 | 9.18 |  8.59 |  62.89 | 1.36 | 14.1 | 3.49 |  69.51 | 110.68 | +14.1 | -28.3 | 0.60 | 0.75 |
| EOG | 146.37 | 9.27 | 15.48 |  63.66 | 2.18 | 26.1 | 2.95 | 102.28 | 165.93 | +43.1 | -11.8 | 0.47 | 0.24 |
| TRV | 383.15 | 9.44 | 38.43 | 141.51 | 2.52 | 26.2 | 2.25 | 268.00 | 418.00 | +43.0 |  -8.3 | 0.44 | 0.34 |
| PRU | 110.05 | 9.67 | 11.13 |  85.90 | 1.33 | 12.4 | 5.22 |  91.89 | 128.78 | +19.8 | -14.5 | 0.86 | 0.86 |
| MET |  91.29 |11.08 |  7.91 |  35.22 | 2.69 | 19.5 | 3.27 |  67.33 | 106.72 | +35.6 | -14.5 | 0.84 | 0.89 |
| CI  | 262.76 |11.51 | 22.59 | 164.45 | 1.66 | 14.1 | 1.74 | 242.75 | 318.05 |  +8.2 | -17.4 | 0.23 | 0.72 |
| AIG |  76.48 |11.96 |  6.13 |  74.96 | **1.00** | 8.2 | 2.21 | 71.25 | 87.29 | +7.3 | -12.4 | 0.50 | 0.27 |
| BMY |  56.10 |12.40 |  4.51 |  11.45 | 5.45 | 43.9 | 4.58 |  52.06 |  68.64 |  +7.8 | -18.3 | 0.18 | 1.83 |
| HAL |  30.51 |12.54 |  2.39 |  13.34 | 2.38 | 18.5 | 1.68 |  26.36 |  43.59 | +15.7 | -30.0 | 1.01 | 0.64 |
| ELV | 383.40 |16.02 | 23.46 | 206.75 | 1.89 | 11.6 | 1.24 | 274.84 | 450.69 | +39.5 | -14.9 | 0.61 | 0.69 |
| CPB |  20.07 |20.03 |  0.99 |  12.93 | 1.71 |  7.5 | 3.60 |  18.60 |  29.99 |  +7.9 | -33.1 | 0.02 | 1.83 |
| MRK | 137.88 |136.9 |  0.98 |  18.20 | 7.99 |  5.3 | 2.87 | 100.40 | 156.92 | +37.3 | -12.1 | 0.17 | 1.20 |
| KHC |  23.90 |  n/a | -2.86 |  30.36 | **0.80** | -8.4 | 4.58 | 21.04 | 28.09 | +13.6 | -14.9 | 0.09 | 0.53 |
| CAG |  13.22 |  n/a | -3.98 |  13.42 | 1.20 |-26.3 | 4.91 |  12.53 |  20.32 |  +5.5 | -34.9 |-0.02 | 1.21 |
| GIS |  30.25 |  n/a | -1.66 |  13.93 | 2.96 |-10.7 | 3.62 |  29.49 |  49.59 |  +2.6 | -39.0 |-0.01 | 1.83 |
| GILD| 161.97 |  n/a | -3.15 |  10.44 |14.27 |-21.8 | 3.98 | 116.88 | 179.68 | +38.6 |  -9.9 | 0.36 | 2.22 |
(Negative EPS in KHC, CAG, GIS, GILD is impairment/charge-driven, not an
 operating loss — which is also why their P/B rather than P/E is the anchor.)

## [06:30 ET] WHY NO NEW SWING IDEA CAME OUT OF THAT SCREEN — the binding constraint
Four names cleared the evidence bar outright (ALL, TRV, ELV, LMT) and none
became a candidate. The reason is one constraint, stated plainly:
- **A new swing idea needs a stop, and a stop needs an ATR I cannot measure.**
  No OHLCV history is available for any symbol (06:05 above), and none of ALL,
  TRV, ELV, LMT, MPC, AIG or BMY has ever appeared in a prior report, so there
  is no stored ATR14 to fall back on either.
- The only volatility I CAN measure is the single-session true range from the
  finnhub quote: TRV 3.58 (0.93% of price), ELV 5.23 (1.36%), ALL 3.40 (1.30%),
  MPC 6.68 (1.83%), LMT 8.24 (1.33%). But 2026-12-23 was a pre-holiday session
  with compressed ranges, so that number UNDERSTATES normal volatility — and a
  stop set from it is precisely the too-tight stop that took out all ten of the
  first month's stop-outs, every one of them inside 1.6 ATR.
- Setting the stop conservatively wide instead breaks the ratio, and I worked it
  through rather than asserting it. ALL at 260.90 with a defensible wide stop at
  248.00 needs 281.00 to reach even 1.56:1 — and 281.11 IS its 52-week high, so
  the 2.0 floor would require a target above a level the stock has never traded
  through. Per config/strategy.md that is an idea that failed the floor, not an
  idea that needs a better target.
- OXY and ARKK were publishable as re-pitches for exactly the reason the others
  were not: both have a stored ATR14 from our own prior fetched runs (1.3431 on
  2026-12-12, 3.475 on 2026-12-03) and a standing level set when data worked.
This is the honest shape of the day. It is a data constraint, not a thin tape —
the tape offered four good names this morning and the report could not safely
level any of them.

## [06:31 ET] WATCHLIST — screened, evidenced, not yet actionable
Carry these forward; all numbers above are fetched and dated.
- **ALL (Allstate), 260.90** — P/E 5.52 on EPS 44.58, ROE 36.3%, D/E 0.23, beta
  0.12, 4/4 beats averaging +43.5% with +40.1% last quarter. The cheapest
  high-ROE business on the board. Not actionable: no measurable ATR, and it sits
  7.2% below its 52-week high so there is no long_term 2.5:1 against a
  mechanism-based bear case — normalising a 36.3% ROE to a long-run ~13% implies
  EPS near 15.96 and a 12x bear value of ~191, which is also its 52-week low of
  191.13. Two methods agreeing on a -26.8% bear case against a defensible target
  near 340 is 1.13:1. Enter when ATR can be measured.
- **TRV (Travelers), 383.15** — 4/4 beats averaging +34.6%, and only 25.7%
  bullish with 5 sell ratings. The widest results-versus-coverage gap found.
  P/E 9.44, ROE 26.2%. Same ATR blocker; also 8.3% off its 52-week high.
- **ELV (Elevance), 383.40** — the only name with 4/4 beats AND rising coverage
  AND zero sells: +47.8% last quarter, bullish share up 5.9 points. Deliberately
  NOT published even if levels were available, because CVS is already held and
  being added to today and both are managed-care — same MLR and CMS driver, and
  config/strategy.md caps correlated ideas at three to one driver. Flagged so
  tomorrow does not stumble into the concentration.
- **LMT (Lockheed), 620.56** — the biggest coverage swing on the board: bullish
  share +13.0 points and buy ratings +6 across four months. Held back for the
  same correlation reason — defense is already carried by RTX, and HII is being
  sold today precisely to get that exposure down to one.
- **AIG, 76.48** — 4/4 beats, rising coverage, zero sells, and trading at
  **1.00x book**. The catch is that an 8.2% ROE roughly justifies 1x book, so
  this is a cheap price on a low-return business rather than a mispricing.
- **MPC, 364.73** — the largest average surprise on the board at +48.8%, but the
  street is walking away as it happens (bullish -7.8, buy ratings -3). That
  divergence is worth a dedicated look rather than a snap judgement.
- **BMY, 56.10** — 12.4x, 43.9% ROE, 4.58% yield, 4/4 beats, 7.8% off its
  52-week low. Rejected as a long_term candidate on an honest bear case rather
  than a flattering one: anchoring the downside to the nearby 52-week low gives
  3.10:1, but the actual mechanism is the Eliquis/Revlimid/Opdivo patent cliff,
  and EPS to 3.00 at 10x is roughly 30, which makes it 0.48:1. Using the 52-week
  low there would have been picking the anchor that makes the ratio pass.

## [06:29 ET] EVENT CONTRACTS — hunted, nothing publishable, and why
- The `market_data.py events` path is broken (returns count 0 for every topic),
  so Kalshi was queried directly. The Fed ladder came back in full and produced
  the regime finding, which is the single most valuable thing in this run.
- But a regime finding is not a trade. Per config/universe.md an event contract
  needs an explicit probability disagreement, and my read — the Fed is hiking —
  is exactly what the 88c H25 price already says. Agreeing loudly with a market
  is not an edge.
- Also scanned the open-events list for other economic series. The endpoint
  returned 200 events dominated by far-dated 2036 contracts (KXGDPYEAR-36,
  KXUSCPIYEAR-37FEB01, KXFEDFUNDSYEAR-37JAN01, KXU3EOY-37JAN09) and a direct
  query for near-dated KXFEDFUNDSYEAR markets returned none. The list endpoint
  also returns null prices, so each candidate needs a per-ticker fetch, which is
  not a budget problem but is a dead end without a thesis to test.
- Conclusion: zero event contracts published today. That is a deliberate pass,
  not a coverage gap — and worth saying given this report has 6 event contracts
  tracked with ZERO closed, so the category has never demonstrated anything.

## [06:30 ET] VENUE CHECK — all 17 candidates
Every symbol captured today is a US exchange-listed common stock or ETF already
either held in this book or published by this report previously, so no new
venue question arose. All `Robinhood Stocks`. Three are short and carry
`requires_margin: true`: ITB, IWM, ARKK. No options, no OTC, nothing under $1,
no foreign ordinaries, nothing above the 40%-prior-session move limit. The one
futures idea in the book (`/MBTZ6`) is being retired rather than carried, on
expiry plus an unreachable trigger (06:20 above).

## [06:30 ET] ARITHMETIC CHECK — recomputed every candidate before finishing
Ran reward-to-risk, ATR stop distance and win-probability-vs-baseline over all
17 captured candidates independently of the thesis text. All 17 clear both
floors. The three worth the red team's attention, flagged here rather than left
to be found:
- **ARKK stop distance 1.87 ATR against a 1.8 ETF floor** — clears by 0.07 ATR
  on an ATR14 measured 2026-12-03, i.e. 21 days stale. If today's true ATR is
  any wider this fails and the idea should be cut, not re-levelled.
- **TBF 1.90 ATR against 1.8** — same thinness, on a 2026-12-04 ATR. Moot, since
  the recommendation is to cancel.
- **VZ claims 0.78 against a 0.30 baseline, a 48-point edge**, and HII 0.70 vs
  0.27 and ITB 0.70 vs 0.33 are similar. These exceed the 20-point "large claim"
  threshold on purpose: all three are harvest calls on positions sitting 0.13,
  0.71 and 0.79 ATR from a target that is already nearly touched, so the high
  probability is a statement about distance remaining, not about edge over the
  market. If the red team disagrees with that framing, the right fix is to lower
  the probability, not to move the target.
- TLT (0.30 vs 0.30), XLU (0.31 vs 0.31) and TBF (0.33 vs 0.33) sit exactly AT
  baseline by design — all three are exit or withdrawal recommendations, and
  claiming zero edge is precisely the argument for not holding them.

## [06:31 ET] CORRELATION CHECK — against the 3-per-driver cap
- **Rate path (Fed hiking):** IWM short, ARKK short, XLU withdrawal, TLT close,
  TBF withdrawal. That is five rows on one driver and it would breach the cap —
  except three of them (XLU, TLT, TBF) are instructions to EXIT or NOT ENTER, so
  the book is left with two live rate-driven positions, IWM and ARKK. Within cap.
- **Managed care:** CVS held and added to. ELV deliberately withheld to the
  watchlist to keep this at one. Within cap.
- **Defense:** RTX held, HII sold today. Goes from two to one. Within cap.
- **Staples:** KHC held, CAG halved. Two, and the halving reduces it. Within cap.
- **Energy:** OXY only. Within cap.

## [06:32 ET] RESEARCH COMPLETE
- candidates: 17 unique symbols, 18 captures (CAG captured twice — the second
  overwrites the first after the earnings-surprise record changed the decision).
- shape, stated honestly: 12 position-management rows covering every open
  position, 3 withdrawals/amendments of unfilled ideas (XLU, TBF, PFE), and 2
  re-pitches (OXY at an improved entry, ARKK at an unchanged trigger). ZERO
  genuinely new names. That is not a thin search — a 34-name screen ran and
  produced four names that cleared the evidence bar (ALL, TRV, ELV, LMT), none
  of which could be levelled because no ATR is measurable. See 06:30 above.
- the day's most valuable output is the regime finding, not a trade: the Fed
  HIKED in December and January is priced 88c to hike again. Several standing
  ideas in this book were built on the opposite assumption and are being
  retired today because of it.
- coverage gaps:
  - no index, VIX or futures level could be fetched, so broad-tape positioning
    is read from SPY/QQQ/IWM ETF closes only
  - no crude price, which is the main input to the OXY thesis
  - no options-implied move for any name, so no target was checked against what
    the market prices
  - no short interest for any name, so crowding is unread in both directions
  - no insider data parsed this run, so the CVS CEO purchase is carried from our
    2026-11-23 fetch rather than re-confirmed
  - no measurable ATR or support level for any symbol — the binding constraint
- sources that failed: yahoo (429 on quotes/history, 401 on options), nasdaq
  (read timeout on history and short interest), stooq (JS proof-of-work wall),
  finnhub /stock/candle (paid tier), alphavantage and twelvedata (keys present
  in env but EMPTY, length 0), market_data.py events (count 0 on every topic),
  market_data.py insiders (ok:true but nothing parsed).
- TWO CHEAP REPAIRS, both outside this run's reach:
  1. Populate ALPHAVANTAGE_API_KEY or TWELVEDATA_API_KEY — either restores OHLCV
     and with it ATR, every technical level, and the new-idea lane that was shut
     today. This is a repository-secret problem, not a code problem.
  2. Add a `metrics` subcommand wrapping finnhub /stock/metric. It answered
     every symbol asked this morning and is the only valuation source that
     worked; it is what made the PFE bear case and the whole fundamentals table
     possible, and it is currently not exposed by market_data.py at all.

## [06:35 ET] PRICE HISTORY CAME BACK MID-RUN — this supersedes the 06:30 block
Retried the dead sources near the end of the budget and Yahoo started answering.
Important detail for whoever debugs this next: `market_data.py history` STILL
fails with 429 on every symbol, and it is already sending a browser-ish UA, so
this is not a User-Agent problem. A plain `curl` against the same endpoint with
`range=3mo&interval=1d` (no `includePrePost`) succeeded three times in a row,
spaced ~15s apart. The difference looks like burst rate-limiting: market_data.py
tries query1 then query2 back to back and both get refused, while a single
spaced request gets through. **Suggested fix: a short sleep plus retry between
the two Yahoo hosts, not a UA change.**
- Fetched real 3-month daily history (64 bars each to 2026-12-23) for ALL, TRV,
  ELV, LMT, MPC, AIG, XLF, SPY and computed ATR14 and levels directly.
  source: https://query1.finance.yahoo.com/v8/finance/chart/<SYM>?range=3mo&interval=1d

| Sym | Last | ATR14 | %px | SMA20 | SMA50 | 20dLow | 20dHigh | 60dLow | 60dHigh |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ALL | 260.90 |  5.999 | 2.30 | 260.34 | 259.37 | 243.80 | 276.90 | 219.51 | 281.11 |
| TRV | 383.15 |  7.399 | 1.93 | 392.65 | 394.98 | 368.75 | 415.29 | 353.79 | 418.00 |
| ELV | 383.40 | 10.512 | 2.74 | 378.63 | 404.98 | 345.01 | 397.36 | 345.01 | 450.69 |
| LMT | 620.56 | 12.917 | 2.08 | 608.23 | 597.08 | 570.26 | 628.76 | 497.00 | 657.00 |
| MPC | 364.73 | 11.589 | 3.18 | 360.99 | 396.95 | 329.01 | 388.13 | 329.01 | 493.98 |
| AIG |  76.48 |  1.415 | 1.85 |  77.60 |  79.62 |  72.39 |  82.95 |  72.39 |  83.91 |

## [06:36 ET] RELATIVE STRENGTH — computed from fetched closes, and it reordered everything
`market_data.py relstrength` fails (it depends on the same broken history path),
so this was computed directly from the closes above.
| Sym | 20-session | 60-session |
| --- | --- | --- |
| **LMT** | **+5.78%** | **+21.15%** |
| ALL |  -3.51% | +15.74% |
| TRV |  -4.42% |  +5.49% |
| ELV |  -1.99% |  -2.38% |
| XLF |  -1.05% |  +2.80% |
| SPY |  +2.18% |  -3.89% |
- This inverted the ranking the fundamentals screen produced. TRV had the most
  attractive evidence on paper — 4/4 beats averaging +34.6% against only 25.7%
  bullish coverage, the widest results-vs-coverage gap of 34 names — and it is
  LAGGING its own sector by 3.4 points over 20 sessions and the market by 6.6.
  config/strategy.md asks this question precisely to avoid "catching something
  falling relative to everything around it", and TRV is that.
- LMT is the opposite and is the one idea published: leading on BOTH horizons.

## [06:37 ET] NEW IDEA — LMT long 620.56, target 692.00, stop 592.00, 2.50:1
- captured via add_candidate.py, conviction 4, 2% size.
- Levels located independently and the ratio fell out of them rather than being
  solved for: the stop is set just under the fetched 50-day SMA of 597.08
  (= 2.21 ATR, clears the 2.0 stock floor), the target is the fetched 52-week
  high of 692.00. 71.44 reward over 28.56 risk = 2.50:1.
- Entry is AT the market and above both SMAs — a continuation entry, not the
  reflex pullback discount that filled 42% of the time in month one.
- Scored 4 although the evidence list carries four distinct kinds (which the
  table scores 5). Marked down deliberately: the missing kind is a valuation
  anchor, and at 21.8x with D/E 2.04 there isn't one. Flagged in key_risk.

## [06:38 ET] CORRECTIONS to earlier blocks in this same file
Two things written earlier are now wrong and are corrected rather than edited
away, since the reasoning matters:
1. **The 06:30 block said no new name could be levelled.** That was true when
   written and is no longer true — history returned at 06:35. Re-worked with
   real ATRs, the conclusions mostly SURVIVE, which is worth stating:
   - **ALL still fails**, now measurably. Stop below the 20-day low of 243.80
     (risk 17.90 = 2.98 ATR) against the 281.11 52-week high gives 1.13:1; even
     at a minimum 2.0 ATR stop of 248.90 it is 1.68:1. The estimate-based
     rejection at 06:30 was right for the right reason.
   - **TRV clears on levels (2.03:1)** with the stop below its 368.75 20-day low
     and the target at the 418.00 52-week high — but is rejected on the relative
     strength above instead. Different reason, same answer.
   - **ELV clears at 3.20:1** on a minimum 2.0 ATR stop of 362.38 against the
     450.69 52-week high. It is still withheld, on two grounds that measurement
     does not touch: it is lagging on both horizons, and CVS is already held and
     added to today on the same managed-care driver.
2. **The 06:31 watchlist said LMT was held back for correlation.** That
   over-applied the rule. config/strategy.md caps correlated ideas at THREE per
   driver; HII is being sold today, so RTX plus LMT is two. LMT is published and
   the defense concentration is disclosed in its key_risk instead.

## [06:39 ET] RESEARCH COMPLETE (supersedes the 06:32 block)
- candidates: 18 unique symbols, 19 captures (CAG twice — the later overwrites).
- 12 position-management rows covering every open position; 3 withdrawals or
  amendments of unfilled ideas (XLU cancel, TBF cancel, PFE entry gated); 2
  re-pitches (OXY at an improved entry, ARKK unchanged trigger); and 1 genuinely
  new name, LMT.
- the most valuable output is still the regime finding rather than any trade:
  the Fed HIKED in December 2026 and January 27 is priced 88c to hike again.
  TLT, XLU and TBF are all being retired because of it.
- coverage gaps that remain: no index, VIX or futures level; no crude price,
  which is the main input to the OXY thesis; no options-implied move for any
  name; no short interest; no parsed insider data. Price history was recovered
  for 8 symbols only, late and by hand — the other 11 candidates still carry
  ATRs from our own prior runs, each dated in its evidence block.
- sources that failed: nasdaq (timeout, history and short interest), stooq (JS
  proof-of-work wall), finnhub /stock/candle (paid tier), alphavantage and
  twelvedata (keys present in env but EMPTY), market_data.py events (count 0 on
  every topic), market_data.py insiders (ok:true, nothing parsed),
  market_data.py relstrength and implied (both depend on the broken history).
- three cheap repairs, in priority order:
  1. Populate ALPHAVANTAGE_API_KEY or TWELVEDATA_API_KEY — both are read by
     market_data.py and both are empty strings. A repository-secret fix.
  2. Space the two Yahoo host attempts in `_bars_yahoo` with a short sleep and
     retry; plain curl succeeded repeatedly where the back-to-back pair 429s.
  3. Expose finnhub /stock/metric as a `metrics` subcommand. It answered every
     symbol all morning and is what made the fundamentals table, the PFE bear
     case and the LMT target possible.

## [06:40 ET] FINAL ARITHMETIC SWEEP — all 18 clear
Recomputed reward-to-risk, ATR stop distance and win-probability-vs-baseline
across all 18 unique candidates one last time. All clear both floors.
- Two were fixed in this pass. XLU and TBF had win probabilities of 0.31 and
  0.33 against baselines of 0.3125 and 0.3333 — a rounding artefact that put
  them a hair UNDER break-even, which validation treats as a hard expectancy
  failure. Both are withdrawals, so the honest claim is exactly zero edge, and
  they are now set to the precise break-even rate with that said in key_risk.
  This is stating a no-edge claim precisely, not nudging a number to pass.
- Conviction is scored at or BELOW what each evidence list supports on every
  single candidate — never above. Nine carry four distinct kinds while scored 4
  rather than 5. Validation's `check_conviction_evidence` will flag the gap; it
  is deliberate and errs in the safe direction, and the red team should feel
  free to leave them.
- Final count: 18 unique symbols, 21 captures. CAG, XLU and TBF were each
  captured more than once as decisions were revised during the run; synthesis
  takes the last entry per symbol, which is the intended one in all three cases.
