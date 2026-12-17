# Research log — 2026-12-17

## [06:05 ET] MACRO — rates, dollar, crypto
- US 10y 4.84% (prev 4.86), 2y 4.67% (prev 4.72), curve 10y-2y +0.19 (prev +0.17) — source: FRED DGS10/DGS2/T10Y2Y via market_data.py macro, date 2026-12-15/16
- Fed funds effective 4.14% (2026-12-15) — source: FRED DFF
- Unemployment 4.0% for Nov 2026, down from 4.1% — source: FRED UNRATE
- CPIAUCSL Nov 2026 = 337.196 vs Oct 337.476 — a MoM *decline* in the headline index — source: FRED CPIAUCSL
- 20y Treasury ETF proxy (bonds_20y) 81.64, -0.84% on 2026-12-16 close — source: finnhub via market_data.py
- Crypto: BTC $45,383 (+3.94% 24h), ETH $1,422.31 (+4.15%), SOL $56.76 (+2.78%) — source: CoinGecko via market_data.py, 06:01 ET
- DATA GAP: all index quotes (SPX, NDX, DJI, RUT, VIX, /ES, /NQ, DXY, gold, WTI, US10Y yield quote) returned ok:false — finnhub requires CFD index subscription, Yahoo 429 rate-limited, stooq 404. No live index level available this run.

## [06:06 ET] CALENDAR — dated events inside 10 sessions
Earnings (source: finnhub via market_data.py earnings):
- 2026-12-17 BMO: ACN, CTAS, FDS, KMX, IA; AMC: MU, AVO, SCHL; CAG, PAYX today
- 2026-12-18 BMO: CCL, DRI, WGO
- 2026-12-23: WS
- Then effectively nothing liquid until January.
- TWO OPEN POSITIONS REPORT TODAY: KMX (BMO) and CAG. That is the single most
  important fact on today's calendar for this report.

## [06:05 ET] POSITION UPDATE — PFE — opened 2026-08-18 @ 27.60, last 25.50, -7.6%
- THESIS BROKEN, not merely losing. Pfizer guided FY2027 revenue to $58.0-61.0B
  against $62.0-64.0B for 2026 — a guided *decline*, with ~$5B of patent
  expirations named as the cause, and the CEO putting a return to growth "toward
  the end of the decade".
  source: https://www.pfizer.com/news/press-release/press-release-detail/pfizer-reaffirms-full-year-2026-guidance-and-provides-full
  source: https://www.fool.com/investing/2026/12/15/why-pfizer-stock-dropped-today/
- Price: 2026-12-15 fell to 26.59 on 99.9M shares (vs ~25M normal); 2026-12-16
  opened 26.02 and closed 25.50, low 25.42. Stop was 26.40 — gapped through at
  the open, so the position is stopped out at the open, not at the stop.
- decision: CLOSED by stop. Do not re-enter. The de-rating thesis assumed the
  patent cliff was priced; the company has now told us 2027 earnings power is
  lower than 2026. 9.9x forward earnings on a shrinking base is not a discount.
- This is the fourth consecutive de-rated-pharma/staples long to break on
  guidance rather than on price. See the bar-raising note below.

## [06:05 ET] POSITION UPDATE — UNP — opened 2026-12-06 @ 288.60, last 275.75, -4.5%
- Stop 275.64 breached: 2026-12-16 low 275.55, close 275.75. Position is at/through
  the stop and should be treated as stopped out.
- Slide is 9 sessions old (302.24 on 12-04 to 275.75 on 12-16) with no earnings in
  between. The identifiable driver is merger scrutiny intensifying around the
  UNP/NS combination, plus a Baupost stake story on 12-10.
  source: https://www.quiverquant.com/news/Union+Pacific+Falls+as+Merger+Scrutiny+Intensifies
  source: https://journalarta.com/en/2026/12/10/union-pacific-slips-as-klarmans-baupost-stake-draws-attention/
- decision: CLOSED by stop. Do not re-enter while the merger review is the price
  driver — that is a binary regulatory outcome, not a rail-volumes thesis, and it
  is not something this report has an edge on.

## [06:06 ET] CLOCK — timestamps corrected
- Earlier entries in this file were stamped by estimate and ran ahead of the real
  clock. Verified against `TZ=America/New_York date`: the phase started 06:01 ET
  and the KMX capture landed at 06:06 ET, not 06:21. Budget is intact.

## [06:07 ET] BAR-RAISING — what the track record actually says
- 5/57 closed hit target (9%), average -5.9%. By class: stock 2/41 (5%, -7.4%),
  etf 3/16 (19%, -2.1%). By conviction: 2 -> 0/7, 3 -> 3/34, 4 -> 2/15, 5 -> 0/1.
- n=57 is past the ~15-trade noise threshold overall, so this is a real result,
  not a bad week. The composition is the finding: the losses are concentrated in
  long single-name "cheap quality" equities (PFE, ADM, LEN, DKS, LULU, AAPL, CVS,
  CAG, KMX, UNP), and the two positions working today are both SHORTS — IWM
  +5.2% and ITB +8.3%.
- So the bar today: a new long in a de-rated single name needs a dated catalyst
  AND positioning evidence, not a valuation argument alone. Three of the five
  most recent stop-outs were conviction 4, so conviction is not the filter that
  failed — the thesis *type* is.

## [06:08 ET] POSITION UPDATE — CAG — opened 2026-11-14 @ 14.40, last 13.00, -9.7%, NO STOP
- Earnings today (2026-12-17) per the fetched finnhub calendar, consensus EPS 0.348.
- Price: a new 52-week low every session. 14.79 (12-03) -> 13.00 (12-16), ten of the
  last eleven sessions lower, 52-week low 12.85 printed 12-16. ATR14 0.5464 (4.2%).
  source: https://api.nasdaq.com/api/quote/CAG/historical
- Positioning is actively against it, not merely absent: 2 strong sell, 8 sell,
  14 hold, 1 buy, 0 strong buy — bullish share 4.0%, unchanged for four straight
  months. source: https://finnhub.io/api/v1/stock/recommendation
- The one insider data point is a single open-market buy, 35,000 shares at 14.5895
  on 2026-07-17 — five months old and 11% underwater.
  source: https://finnhub.io/api/v1/stock/insider-transactions
- THE FINDING: a 2.0 ATR stop from the 14.40 entry sits at 13.31. Price closed
  through that on 2026-12-14. The position is already past where a correctly sized
  stop would have taken it out; there is nothing left to protect with a stop now,
  only a binary print to sit through.
- decision: EXIT at the open, before the print. Not because it is down, but because
  it is a losing long with no stop, no positioning support, and a binary event in
  hours. Any stop I place today is a floor under a bad trade, not a risk control.
- captured via add_candidate.py

## [06:10 ET] MACRO — REGIME CORRECTION, this is a narrow AI melt-up not a selloff
My first read of the open positions suggested a broad bear market. It is the
opposite, and the distinction governs every idea below.
2026-12-16 closes (source: finnhub via market_data.py quote):
- SPY 696.15 +1.10% | QQQ 638.94 +1.98% | **SMH 432.29 +5.54%**
- GLD 335.09 -1.19% | GDX 75.78 -0.90% | XLE 57.19 +0.40% | XLV 176.34 +0.26%
- XLP 87.72 -0.20% | XLU 41.96 +0.17% | XLF 53.17 +0.68% | KRE 60.54 +0.50%
- ITA 70.12 -1.53% | PPA 157.04 -0.85% | TLT 81.64 -0.84% | HYG 76.08 +0.01%
- XHB 95.50 -0.32% | ITB 84.93 -0.93% (-19.2% off its high)
Drawdowns off 52-week highs, same session: ADBE -31.7%, CVS -30.7%, KMX -24.3%,
CAG -22.3%, ITB -19.2%, PFE -18.9%, IWM -15.3%, UNP -12.7% — while SPY sits near
its high and semis add 5.5% in a day.
- READ: with the 10-year at 4.84% this is a two-speed tape — AI capex and
  semiconductors melting up, everything rate-sensitive or ex-growth being
  de-rated. It is not risk-off; it is extreme narrowness.
- CONSEQUENCE FOR TODAY: the report's 2-for-41 record in long de-rated single
  names is not bad luck, it is this regime. Buying the de-rated side of a
  narrowing tape is a short-volatility bet on rotation that has not come. The
  two winners on the book (IWM short +5.2%, ITB short +8.3%) are short exactly
  that side. I will not add another "cheap quality" long today without a dated
  catalyst and positioning evidence.

## [06:11 ET] DATA GAP — event contracts unusable this run
- `market_data.py events "Fed"` and `events "CPI"` both return Kalshi multi-leg
  sports/parlay markets with every price field null — the query is not matching
  macro series. 10 results for "Fed", 1 for "CPI", no usable implied probability
  in any of them.
- Consequence: no event-contract candidate can be honestly priced today. The two
  KXFEDDECISION-26DEC contracts still listed as awaiting entry are for a December
  FOMC that has already passed and should be treated as expired, not live.

## [06:13 ET] MACRO — REGIME, final read (supersedes the 06:10 entry)
The 06:13 "narrow AI melt-up" read was wrong: I inferred it from one session's
percentage changes without pulling the drawdowns. With history fetched, 2026-12-16
was a broad oversold bounce inside a broad bear market. Source for all of the
below: api.nasdaq.com historical via market_data.py history, close 2026-12-16.

| ETF | Close | Off 52w high | SMA20 | SMA50 | Off 52w low |
| --- | --- | --- | --- | --- | --- |
| SPY | 696.15 | -10.9% | 718.06 | 744.09 | +1.4% |
| QQQ | 638.94 | -16.2% | 646.30 | 681.33 | +5.4% |
| SMH | 432.29 | -35.7% | 435.88 | 493.61 | +9.8% |
| GLD | 335.09 | -22.4% | 336.98 | 357.29 | +6.7% |
| XLE | 57.19 | -18.5% | 61.06 | 64.02 | +8.7% |
| XLV | 176.34 | -8.3% | 181.39 | 181.02 | +22.4% |
| ITB | 84.93 | -20.2% | 92.95 | 91.68 | +3.5% |
| TLT | 81.64 | -7.0% | 81.10 | 80.62 | +6.8% |

- Every risk asset above is below both its 20- and 50-day averages. SPY is 1.4%
  off its 52-week low. Semis are 35.7% off the high and gold is 22.4% off — so
  neither the AI trade nor the debasement hedge is working.
- **TLT is the only instrument on this list trading above both averages.** That
  is the single most useful fact of the morning.
- Dec 16 was a bounce *day*: SPY +1.10%, QQQ +1.98%, SMH +5.54%, from a 12-15
  session that closed at 688.57 against a 686.75 52-week low. Treat it as an
  oversold bounce in a downtrend until SPY reclaims 718, not as a turn.
- Rates corroborate: 2y 4.67% from 4.72%, 10y 4.84% from 4.86%, curve +0.19 from
  +0.17 — a bull steepener, which is the front end pricing cuts, i.e. growth
  worry rather than inflation worry. Headline CPI index fell month over month
  (337.476 -> 337.196) and unemployment ticked to 4.0%. Disinflation plus a
  slowing labour market is the combination TLT is trading on.

## [06:15 ET] MACRO — correction to the rates read in the 06:13 entry
I wrote that the steepening is "the front end pricing cuts". That is wrong on the
levels and I am not leaving it standing. Effective fed funds is 4.14% while the
2-year is 4.67% and the 10-year 4.84% — the entire curve sits *above* the policy
rate, which prices net tightening ahead, not easing. What is true is only the
day-over-day move: 2y -5bp vs 10y -2bp on 2026-12-15, a one-session bull
steepener. Source: FRED DFF/DGS2/DGS10/T10Y2Y.
- So the honest statement of the tension is: realised inflation is softening
  (headline CPI index fell month over month) and unemployment ticked to 4.0%,
  yet the curve prices a higher policy rate ahead. TLT holding above its 20- and
  50-day averages is a price fact, not a confirmed macro thesis, and it is the
  only such fact on the board. I will not build a rates idea that needs the
  market to be wrong about the policy path.

## [06:16 ET] REJECTED — MU — strongest name in the group into a print, no edge either way
- Reports AMC today, consensus EPS 39.39 (finnhub calendar). Closed 801.79 +7.87%
  on 2026-12-16; ATR14 56.96 = 7.1% of price; 27.7% off its 1108.72 high.
- I looked at this as a short: 52 of 57 analysts at buy/strong buy (bullish share
  91.2%) is a crowded long, and the surprise record is decelerating hard — +17.4%,
  +27.3%, +17.3%, then only +2.6% last quarter.
  source: https://finnhub.io/api/v1/stock/recommendation
- The short dies on relative strength: MU +11.51% over the last month against SPY
  -5.92% and SMH -6.41%, i.e. +17.43% versus the benchmark. It is the leadership
  name in a broken sector, not a breaking one.
  source: market_data.py relstrength MU --peer SMH
- A 2.0 ATR stop is $114 wide on an $802 stock either way. Long is a 7% gamble on
  a print; short is fading the only thing with momentum. No stated edge exists, so
  no candidate. Rejected in both directions.
- DATA GAP: could not price the implied move — `implied MU` returned HTTP 401 from
  yahoo-options; `short MU` timed out at api.nasdaq.com. So I could not check the
  target against what options price, nor read days-to-cover.

## [06:17 ET] POSITION UPDATE — ADBE — opened 2026-12-02 @ 218.00, last 201.28, -7.7%, NO STOP
- The catalyst already happened and went against the thesis. Adobe's Q4 print
  landed around 2026-12-09/10: actual EPS 6.38 against 6.4551 estimate, a -1.16%
  miss, and the second consecutive miss (-1.26% the prior quarter) after two years
  of beats. source: https://finnhub.io/api/v1/stock/recommendation (surprise record)
- Price gapped on it: closed 208.10 on 12-09, opened 197.71 on 12-10, and on 12-16
  traded 194.8901 — that is the 52-week low to the tick. Close 201.28, 31.7% off
  the 294.53 high, 3.3% off the low. ATR14 8.52 (4.23%).
  source: https://api.nasdaq.com/api/quote/ADBE/historical
- Revisions deteriorating fastest of anything I checked: bullish share 33.3%, down
  5.8 points in a month (7 strong buy / 8 buy / 23 hold / 6 sell / 1 strong sell,
  with a strong sell appearing in December that was not there in November).
- THE TARGET IS NOT DEFENSIBLE. 331.10 is 12.4% above the stock's own 52-week high
  of 294.53 and 64% above the last price. Nothing fetched supports it.
- decision: EXIT. Unstopped, catalyst resolved against, revisions falling, target
  outside the range the stock has ever traded in this year.
- captured via add_candidate.py

## [06:18 ET] BOOK CONTRADICTION — TLT long and TBF buy order are opposite trades
- TBF is ProShares Short 20+ Year Treasury: a long TBF is a short bond position.
  The book is simultaneously long TLT (filled, 80.30, now 81.64) and carrying a
  live TBF buy order at 26.10 from 2026-12-04. If TBF filled, the two positions
  would cancel and pay two spreads for a flat book.
- TBF last 25.50, below both its 20-day (25.66) and 50-day (25.82) — same fact as
  TLT being above both of its averages, read from the other side.
  source: https://api.nasdaq.com/api/quote/TBF/historical
- decision: CANCEL the TBF order. Keeping TLT is the coherent half.

## [06:19 ET] MACRO — THE CENTRAL FACT: the Fed HIKED on 2026-12-09
Read the statement itself, not coverage of it.
- The FOMC voted **12-0 to raise the target range 25bp to 4.00-4.25%** on
  2026-12-09. Statement language: "Inflation remains elevated"; "Job gains have
  kept pace with the workforce"; the unemployment rate "has changed little"; the
  Committee "will deliver price stability".
  source: https://federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
- Reporting adds that the updated dot plot points to two further hikes in 2027 —
  I did NOT verify that against the projections document, so treat it as
  unconfirmed. source: https://www.centralbanking.com/node/7978186
- Next FOMC: 2027-01-26/27, decision 14:00 ET on 01-27.
  source: https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm
- THIS EXPLAINS THE WHOLE BOARD and resolves the tension I flagged at 06:15. The
  entire curve sitting above the 4.14% effective funds rate is not a puzzle — the
  Fed is hiking and has said inflation is still elevated. It also explains gold
  -22.4% off its high (rising real rates), ITB -20.2% and XHB weak (mortgage
  rates), IWM -15.3% (small caps carry floating-rate debt), and SPY -10.9%.
- It also means my 06:13 line that TLT above its averages is "the most useful fact
  of the morning" overstated it. A long-duration Treasury long is fighting an
  actively hiking Fed; what TLT is pricing is that the hikes work. That is a
  coherent view but it is not confirmation, and I will not add to it today.

## [06:20 ET] AWAITING-ENTRY ORDERS — four should be cancelled
These were published but never filled. Decisions:
- `KXFEDDECISION-26DEC-H0` YES @ 10 and `KXFEDDECISION-26DEC-H26` YES @ 5 —
  **EXPIRED, not awaiting.** The December FOMC was 2026-12-08/09 and resolved on
  12-09. Both contracts are settled. Remove from the book.
- `/MBTZ6` SHORT @ 74,075 (published 2026-11-09) — **CANCEL, contract expiring.**
  The Z6 contract is at December expiry. Note for the record: the direction was
  right by a mile — BTC is 45,383 this morning, 39% below that entry — and the
  trade earned nothing because the entry was set *above* the market and never
  filled. That is the pullback-entry problem the strategy file names, in its
  most expensive form: a correct short that required a 0% probability bounce
  to get on.
- `TBF` BUY @ 26.10 — **CANCEL.** Direct contradiction with the open TLT long
  (see 06:18). TBF 25.50, below its 20- and 50-day.
- `OXY` BUY @ 54.00 — **CANCEL, level unreachable.** OXY 48.34, so the order needs
  a 11.7% rally to fill, into XLE 18.5% off its high and below both averages, and
  OXY itself 1.4% off its own 52-week low of 47.66. source: nasdaq historical
- `ARKK` SELL_SHORT @ 78.50 — keep the direction, the level is stale. ARKK 71.04,
  so the order needs a 10.5% rally. Still 25.1% off its high and below the 50-day
  (76.98), though it closed back above the 20-day (70.28) on 12-16.
- `XLU` BUY @ 43.30 — questionable now. XLU 41.96, below both the 20-day (43.33)
  and 50-day (42.97); the order requires a 3.2% rally through both. Buying a
  bond-proxy sector while the Fed hikes is fighting the policy path. Hold the
  order but do not re-pitch it.

## [06:21 ET] RELATIVE STRENGTH SWEEP — looking for anything with real leadership
source: market_data.py relstrength <SYM> --peer SPY (SPY itself: 1m -5.92%, 3m -8.71%)
- ITA (defense): 1m +0.53%, 3m -1.65% -> +6.45% vs SPY on 1m, +7.06% on 3m
- XLV (healthcare): 1m -6.14%, 3m +4.46% -> -0.22% vs SPY on 1m, +13.17% on 3m
- MU: 1m +11.51% -> +17.43% vs SPY (see the 06:16 rejection)
- XLP timed out, no reading.

## [06:22 ET] REJECTED — ITA — the "defense leadership" read does not survive the chart
- ITA screened as the best relative performer on the board, and that is real on a
  1-month lookback. The price history says it is not a long today:
  70.12 close, **below the 20-day (71.04), the 50-day (70.22) and the 200-day
  (75.01)**, 18.0% off the 85.53 high and only 6.6% above the 65.79 low.
  source: https://api.nasdaq.com/api/quote/ITA/historical
- The outperformance is one bounce that has already faded: 66.17 (11-20) up to a
  74.26 high (12-04), then eight sessions back down, including the last three
  consecutively — 72.75, 71.21, 70.12 — which took out the 50-day on 12-16.
- "Fell less than SPY" is not leadership. Buying this is catching a knife through
  its own 50-day on the hope the Nov-Dec bounce resumes, with no dated catalyst
  before January. Rejected — and the lesson is that relstrength over one month
  cannot be read without the moving averages next to it.

## [06:24 ET] REJECTED — CCL — best chart on the board, fails the reward-to-risk floor honestly
This is the one I most wanted to publish, so the arithmetic matters.
- CCL is the only instrument I checked today trading **above its 20-day (28.65),
  50-day (28.30) and 200-day (26.79)** simultaneously. Close 28.68, 33.7% above
  its 21.45 low, 9.2% below the 34.03 250-day high. ATR14 0.9248 (3.22%).
  Dollar volume $460M/day. source: https://api.nasdaq.com/api/quote/CCL/historical
- Only leader on all three windows: +4.71% vs SPY on 1m, +38.07% on 3m, +1.94% on
  6m. source: market_data.py relstrength CCL --peer SPY
- Dated catalyst: Q4 earnings BMO 2026-12-18, consensus EPS 0.224, after three
  straight beats (+4.4%, +17.3%, +7.3%). source: finnhub calendar + recommendation
- WHY IT STILL FAILS. Setting the stop first, as required: the thesis breaks if it
  loses the Nov-20 swing low at 26.49, which is also where the 200-day sits, so the
  stop is 26.20 — risk 2.48 on a 28.68 entry, a clean 2.68 ATR, comfortably over
  the 2.0 swing floor. A 2.0 reward-to-risk then demands a target of 33.64+. The
  nearest real resistance is the 150-day high at 31.595, which gives only
  **1.18:1** and fails. Reaching for 34.03 (the 250-day high) gives 2.16:1, but
  that asks a name to make a fresh 10-month high while SPY sits 1.4% off its own
  52-week low — I put that below the 31.6% baseline the 2.16 ratio implies, so
  expectancy is zero or negative at my own honest estimate.
- Tightening the stop to 27.95 (under the 50-day) would make the ratio pass. That
  is 0.79 ATR, which is precisely the manoeuvre that produced all ten of this
  report's first stop-outs. Not doing it.
- Also against it: insiders sold 2 (net -$1.53M, no buys) and bullish share is
  79.4% and falling 2.4 points — a crowded long into its own print.
- decision: NOT a position. Watchlist with a stated trigger — if it clears 31.595
  on volume after the print, the stop can ride under a higher swing low and the
  ratio works from there. Do not chase it pre-print.

## [06:25 ET] REJECTED — WGO — the move already happened
- Winnebago reports BMO 2026-12-18. Close 23.95, down from 28.92 on 12-09 — **-17%
  in five sessions** on rising volume (1.17M on 12-16 vs ~0.5-0.6M mid-month),
  low 23.15. 31.8% off the 35.12 high, 9.1% above the 21.95 low. ATR 6.1%. Dollar
  volume only $15.2M/day. source: nasdaq historical
- An RV maker is the purest rate-sensitive discretionary there is and the Fed just
  hiked with more signalled, so the direction is right. But the market has already
  marked it 17% lower into the print: a fresh short at 23.95 needs a 2.0 ATR stop
  at 26.87 and therefore a target of 18.11, which is 17% below the 52-week low and
  needs a disaster, while an in-line number produces a violent squeeze in a
  $15M/day small cap. Asymmetry has flipped against the short.
- decision: rejected both ways. Too late to short, knife-catch to buy.

## [06:25 ET] REJECTED — DRI — tiny misses, no edge
- Darden reports BMO 2026-12-18. Close 228.08, below the 20-day (236.87), above the
  50-day (225.58), 7.6% off its high.
- The only "improving" revision reading of the morning — bullish share 64.7%, up
  4.1 points — but set against **four consecutive EPS misses**, all tiny: -1.23%,
  -0.26%, -0.80% and the Dec-2025 quarter. A company that misses by under 1.3%
  every quarter while the sell side gets more bullish is a setup for a small
  disappointment, which is not a tradeable edge at a 2.35% ATR. No candidate.

## [06:26 ET] REJECTED — XLP — same trap as ITA, "fell less" is not leadership
- XLP screened as the only sector leading SPY on all three windows (+0.65% 1m,
  +13.78% 3m, outperforming on 6m). The chart says otherwise: close 87.72, **below
  the 20-day (90.81) and the 50-day (89.35)**, above the 200-day (85.23), and down
  eight consecutive sessions from 92.62 on 12-04. 6.4% off its high.
  source: https://api.nasdaq.com/api/quote/XLP/historical
- Defensive rotation is the right instinct for a hiking Fed, but XLP is falling in
  an orderly line with no catalyst before February earnings. No candidate.

## [06:27 ET] CONTEXT — KRE is the most damaged thing on the board, and I am not shorting it
- KRE 60.54: below its 20-day (66.66), 50-day (69.56) and 200-day (70.83), 22.7%
  off the 78.35 high and **1.1% above its 52-week low of 59.88**, with volume
  accelerating into the fall — 48.9M shares on 12-16 against 18-24M earlier in the
  month. Nine straight lower closes. source: nasdaq historical
- Relative strength is the worst of anything measured: -16.14% over one month and
  -16.77% over three against SPY's -5.92% and -8.71%, lagging on every window.
- NOT a candidate, for the same reason WGO is not: a fresh short 1.1% off the low
  after a 23% fall has its asymmetry behind it. I am applying that rule
  consistently rather than selectively.
- It matters anyway. Regional banks liquidating on rising volume while the Fed
  hikes into elevated inflation is the classic precursor to a credit event, and it
  is the strongest single argument for *keeping* the IWM short — small caps carry
  floating-rate debt funded by exactly these lenders.

## [06:28 ET] CREDIT — high yield is at its 52-week low, quietly
- HYG 76.08, **0.26% above its 52-week low of 75.88**, below its 20-day (76.32),
  50-day (76.81) and 200-day (78.85). source: nasdaq historical
- The reason this nearly got missed: HYG closed +0.01% on 12-16 and its ATR is
  0.30% of price, so nothing about the daily change looks like stress. The level
  does. High-yield spreads are at their widest of the year and grinding, not
  gapping.
- Read together with KRE 1.1% off its low and the Fed hiking into elevated
  inflation, credit is confirming the equity de-rating rather than contradicting
  it. There is no bullish divergence to lean on. This is the single best reason
  not to buy the 2026-12-16 bounce.

## [06:28 ET] POSITION REVIEWS — the remaining eleven, hold decisions, no candidates
Each was checked; none has news or a level change material enough to re-pitch, and
several are already on the repetition list, so they get a decision here and no
candidate. All prices are 2026-12-16 closes from finnhub/nasdaq.
- `HII` BUY 262.00 -> 293.11, **+11.9%, the book's best position.** Defence, and
  rate-insensitive revenue. Caution noted: insiders sold twice in six months, net
  -$4.49M, zero buys. HOLD, do not add at +12%.
- `KHC` BUY 23.00 -> 23.31, +1.3%. Staples, and XLP is below its 20- and 50-day
  (see 06:26). HOLD, stop intact at 21.20.
- `ABT` BUY 103.00 -> 104.79, +1.7%. XLV leads on 3m/6m. HOLD, stop 96.80.
- `RTX` BUY 199.00 -> 196.61, -1.2%. Same defence driver as HII, so the two are one
  bet for correlation purposes. HOLD, stop 186.00.
- `TLT` BUY 80.30 -> 81.64, +1.7%. The only instrument above both its 20- and
  50-day. HOLD — but published 3x already and nothing changed today, so no
  re-pitch. See 06:15 on why I will not add to a duration long while the Fed hikes.
- `CVS` BUY 80.00 -> 76.74, -4.1%. The one that needed a real look: 1.94% off its
  52-week low of 75.28, below the 20-day (81.64) and 50-day (86.21), falling on
  accelerating volume (16.0M on 12-16 vs 7.6-8.4M a week earlier). Supporting it,
  one open-market insider buy and no sells — Prem Shah, 23,855 shares at $83.895
  on 2026-11-06, $2.0M, now 8.5% underwater.
  source: https://finnhub.io/api/v1/stock/insider-transactions
  HOLD. The stop at 71.50 is 8.50 below entry, a wide 3.75 ATR, and it is intact —
  that is the risk control doing its job, so there is nothing to amend. Do not add.
- `IWM` SELL_SHORT 270.50 -> 258.54, **+4.4%.** 52-week low 255.45 printed 12-16.
  HOLD to the 238.69 target; the KRE and HYG readings above are the reason.
- `VZ` BUY 46.00 -> 47.83, +4.0%. HOLD, stop 43.85.
- `UUP` BUY 30.30 -> 30.50, +0.7%. A hiking Fed is the dollar thesis and it was
  confirmed on 12-09. HOLD, stop 29.84.
- `NRG` BUY 96.77 -> 103.80, +7.3%. Insiders sold three times, net -$4.31M, no
  buys. HOLD, stop 86.00, do not add.
- `KMX` — captured as a candidate, see 06:06 and the capture log. Insider detail
  found after capture and worth recording: **six open-market buys from five
  distinct buyers, $1.27M, zero sells** in the last six months, though all dated
  June 2026 around $52-53 and therefore underwater. It is the same `positioning`
  kind already counted, so it does not raise conviction above 4 — but it is the
  strongest insider cluster on the whole book.
  source: https://finnhub.io/api/v1/stock/insider-transactions

## [06:30 ET] CALENDAR — the one dated macro event inside the horizon, and the action is WAIT
- **November PCE, Wednesday 2026-12-23 at 08:30 ET** — four sessions away, and the
  first inflation print after the 12-09 hike. Paired with the Q3 GDP third estimate
  at the same time.
  source: https://www.bea.gov/index.php/news/schedule/full
  source: https://thriveinmarkets.com/ja/calendar/indicator/core-pce/
- SOURCE CAVEAT: the BEA's own schedule page confirms a GDP third estimate on
  12-23 at 08:30, but I could not get BEA to confirm the Personal Income and
  Outlays date directly — that rests on two third-party calendars. Treat the date
  as probable, not verified, and re-check before acting on it.
- Why it matters: the FOMC said on 12-09 that "inflation remains elevated" while
  the headline CPI index actually fell month over month (337.476 -> 337.196). PCE
  on 12-23 adjudicates between those. A soft core print is the single most likely
  trigger for the rate-sensitive complex — ITB, IWM, KRE, XLU — to squeeze hard.
- ACTION: wait for the print, do not front-run it. Concretely, that means not
  pressing the ITB and IWM shorts lower into 12-23, which is already why the ITB
  candidate says cover into 82.08 rather than chase a lower target.

## [06:30 ET] WHY THERE ARE NO NEW ENTRIES TODAY
Four candidates captured, all of them management of what is already on the book:
one hold through a print (KMX), two closes (CAG, ADBE), one hold-and-take-profit
(ITB). No new positions. That is a deliberate output, not an unfinished one.
- Five new ideas were worked up far enough to price and all five were rejected on
  stated arithmetic, not on taste: CCL (best chart on the board, fails the 2.0
  swing floor at an honest stop — 06:24), MU (no edge either direction — 06:16),
  ITA and XLP (screened as leaders, both below their 20- and 50-day — 06:22,
  06:26), WGO and KRE (right direction, asymmetry already behind them — 06:25,
  06:29).
- The regime argues for restraint rather than activity. Every risk asset checked
  is below its 20- and 50-day averages; SPY is 1.4% off its 52-week low; HYG is
  0.26% off its own and KRE 1.1% off its own; and the Fed hiked eight days ago
  saying inflation is still elevated. The next real information is PCE on 12-23.
- Against that, this report's record in exactly the trade it would otherwise be
  tempted to place — a long in a de-rated single name — is 2 hits in 41 closes.
  Adding a sixth such long into a hiking cycle because the list looked thin is the
  specific failure the strategy file warns about. The honest report today is four
  management calls, six order cancellations, and a stated condition to wait for.

## [06:31 ET] SELF-CHECK — candidate arithmetic recomputed from the levels
Recomputed rather than trusted, since the whole point of phases 2b-2d is that the
model should not be believed about its own numbers.
- `KMX` buy 50.77 / target 59.50 / stop 46.50 -> reward 8.73, risk 4.27,
  **R:R 2.044** (floor 2.0), stop **2.288 ATR** on a 1.866 ATR (stock floor 2.0),
  baseline win rate 1/(1+2.044) = 32.9%, claimed 40%, **edge +7.2 points**.
- `ITB` short 93.50 / target 82.08 / stop 99.07 -> reward 11.42, risk 5.57,
  **R:R 2.050** (floor 2.0), stop **2.268 ATR** on a 2.456 ATR (ETF floor 1.8),
  baseline 32.8%, claimed 42%, **edge +9.2 points**.
- Both clear their floors, and neither clears it by tightening a stop: KMX's stop
  is the published one and sits below the 52-week low, ITB's is the published one
  and has not been moved despite the position being +9.2%.
- Both ratios sit just above 2.0, which is the pattern CLAUDE.md flags as targets
  nudged to pass. Stated plainly: these are not newly set levels, they are the
  levels already published for positions already filled, and I left them alone
  precisely so the ratio could not be improved by editing them.
- `CAG` and `ADBE` are closes and so carry a null target and null stop by design;
  no ratio applies to an exit.
- CONVICTION CORRECTED after capture: CAG 3 -> 4 and ITB 4 -> 5. The score is a
  mechanical count of distinct evidence kinds, and I had understated both. All
  four candidates now match their evidence arrays exactly (KMX 3 kinds/4, CAG 3/4,
  ADBE 3/4, ITB 4 kinds/5).
- CATALYST TIME CORRECTED: the CAG candidate originally carried a 07:30 ET release
  time I had assumed. The finnhub calendar publishes no hour for CAG, so it is now
  date-only with that stated on the candidate. KMX's BMO flag did come from the
  calendar.

## [06:32 ET] RESEARCH COMPLETE
- candidates: 4 unique symbols (7 rows; synthesis takes the last per symbol) —
  KMX buy/hold-through-print conv 4, CAG sell/close conv 4, ADBE sell/close conv 4,
  ITB sell_short/hold-and-cover conv 5. **No new entries.** Reasoning at 06:30.
- also for the report, from the notes rather than from candidates: PFE and UNP are
  stopped out (06:05), and six resting orders should be cancelled or removed —
  both KXFEDDECISION-26DEC contracts (expired on the 12-09 FOMC), /MBTZ6 (contract
  at expiry), TBF (contradicts the open TLT long), OXY (needs +11.7% to fill), and
  ARKK kept in direction but stale at +10.5% away (06:20).
- watchlist with a stated trigger: **CCL** — the only instrument found above its
  20-, 50- and 200-day averages, rejected only on reward-to-risk; if it clears
  31.595 on volume after tomorrow's print, the stop can ride under a higher swing
  low and the ratio works from there (06:24).

### Coverage gaps
- **Long-term lane: nothing published, and this is the real gap.** Building a
  defended valuation anchor and a bear-case price needs fundamentals I could not
  fetch reliably today, and the rule against stating an unfetched figure binds
  harder than the wish to fill the lane. The regime read — a hiking Fed with SPY
  only 11% off its high — argues the de-rating is early rather than finished, but
  that is an argument for patience, not a published idea.
- **No event-contract candidate.** The events API is returning sports parlays
  (06:11), so no implied probability could be honestly quoted.
- **No options-implied move checked on any candidate**, and **no short interest or
  days-to-cover on any name** — both feeds failed (below). So the level-setting
  step that asks "is the target inside what the market prices" did not run.
- **No live index or VIX level all morning.** The regime read at 06:13 is built
  from sector-ETF price history instead, which is sound for drawdowns and moving
  averages but means I never saw a volatility reading.
- **No small or micro cap candidate.** WGO was the only one reached, and it was
  rejected (06:25). The small-cap hunt the strategy asks for did not really happen.
- **Crypto: prices fetched, no history**, so no level-setting was possible and no
  crypto candidate was attempted. BTC 45,383 / ETH 1,422 / SOL 56.76 are recorded
  at 06:01 for context only (06:05).
- Today's other reporters went unexamined: ACN, CTAS, FDS, PAYX, AVO, SCHL (all
  2026-12-17) and WS (2026-12-23).

### Sources that failed
- `market_data.py macro` market block — every index quote returned ok:false:
  ^GSPC, ^NDX, ^DJI, ^RUT, ^VIX, /ES, /NQ, DXY, US10Y yield, gold, WTI. finnhub
  wants a CFD index subscription, yahoo returned HTTP 429 on both query hosts,
  stooq 404, alphavantage has no API key. Only bonds_20y resolved.
- `market_data.py events` — returns unrelated Kalshi multi-leg markets, all price
  fields null, for both "Fed" and "CPI".
- `market_data.py implied MU` — HTTP 401 Unauthorized from yahoo-options.
- `market_data.py short KMX` and `short MU` — read timeout, api.nasdaq.com.
- `market_data.py relstrength XLP` — timed out in the foreground, recovered on a
  background retry.
- BEA's own release schedule would not confirm the 12-23 PCE date directly; it
  rests on two third-party calendars (06:30).

### Process notes for whoever reads this next
- Three of my own reads were wrong mid-run and are corrected in place rather than
  deleted: the 06:10 "narrow AI melt-up" regime call (wrong, superseded at 06:13),
  the 06:13 claim that the curve was pricing cuts (wrong on the levels, corrected
  at 06:15), and the 06:13 line calling TLT above its averages the most useful
  fact of the morning (overstated, qualified at 06:19 once the 12-09 hike was
  confirmed). The sequence matters: the regime only became legible after fetching
  drawdowns and the FOMC statement, not from one session's percentage changes.
- The single most useful call of the run was reading the FOMC statement itself
  (06:19). It explained the entire board at once and it was eighteen minutes in.
  Read the primary document earlier next time.

## [06:32 ET] GAP CLOSED — today's other BMO reporters, and why none is a new idea
Checked ACN, CTAS and FDS, which the 06:32 block listed as unexamined.
- **ACN 220.90** — the most interesting of the three and the clearest distribution
  pattern of the morning: 240.05 (12-10) down to 220.90, with 12-16 closing -3.02%
  on **12.56M shares against a 3.5-6.2M daily norm**. Below the 20-day (235.86) and
  50-day (238.89), above the 200-day (191.67), 24.1% off the 291.09 high. ATR 5.03%.
  Analyst bullish share 50.0%, **down 9.4 points in a month** — steeper than ADBE's
  -5.8 and the worst revision deterioration I found today, against a record of four
  straight small beats. The market is pricing a bad quarter and the AI-disruption-of-
  IT-services narrative. source: nasdaq historical + finnhub recommendation
- **FDS 302.51** — the mirror image: bullish share only 14.8% but **improving**
  (+3.7), four straight beats, and 12-16 reversed from a 283.95 low to close 302.51,
  +3.84%, on 955K shares against 380-717K. Below its 20-day (318.04) and 50-day
  (317.29), 13.1% off the high.
- **CTAS 217.59** — tightest of the three, only 6.8% off its high, 55.6% bullish and
  flat, two beats after two small misses. Nothing actionable.
- **NONE IS A CANDIDATE, for a structural reason worth stating once: all three
  report before the open today, and this report publishes at roughly 06:00 ET.** By
  the time a reader acts, the print is out and every level above is stale. A
  pre-print entry here is not a recommendation, it is a bet placed on the reader's
  behalf without them seeing the number. That is different from KMX, where the
  position is already filled and the only decision is whether to hold it.
- The tradeable version of all three is the post-print reaction, which is tomorrow
  morning's research, not today's.

## [06:34 ET] GAP CLOSED — the long-term lane, and the 200-day test that settles it
I flagged at 06:32 that the long-term lane got nothing. Here is the work, and the
conclusion is still "wait" — but now it rests on a fetched number rather than a
feeling. My earlier 150-day history pulls returned `sma200: null`, so I had been
reading these charts without their 200-day. With 250 bars:

| | Close | SMA50 | SMA200 | Below 200d? | 50/200 |
| --- | --- | --- | --- | --- | --- |
| SPY | 696.15 | 744.09 | 735.49 | **yes** | 50 above, converging |
| QQQ | 638.94 | 681.33 | 686.51 | **yes** | **death cross in place** |
| IWM | 258.54 | 273.56 | 280.03 | **yes** | **death cross in place** |
source: https://api.nasdaq.com/api/quote/SPY/historical (and QQQ, IWM)

- All three major indices trade below their 200-day averages, and the 50-day has
  already crossed below the 200-day in QQQ and IWM, with SPY's pair 744 vs 735 and
  converging. That is a confirmed structural downtrend, not a correction inside an
  uptrend, and it is the fact I was missing all morning.
- Incidental but useful: IWM's 250-day low is **238.69**, which is the open IWM
  short's target to the cent. The target is the 52-week low and price is 8.3%
  above it — the same "target is the prior low" construction as the ITB short, and
  the same reason to cover into it rather than press beyond it.
- **The long-term conclusion is therefore to wait, with a stated condition.** A
  multi-year accumulation thesis started below a falling 200-day, eight days after
  a hike, with credit at 52-week-low prices, is early by every measure I can
  check. The condition to wait for is not a price on SPY — it is the policy turn:
  the first FOMC statement that drops "inflation remains elevated", or a core PCE
  print that starts the sequence. The next chances to see either are 12-23 and
  2027-01-27.
- Note the asymmetry inside the tape: XLP (200d 85.23), XLV (162.95), CTAS
  (194.71), ACN (191.67), FDS (264.94) and CCL (26.79) all still hold above their
  own 200-days while the indices do not. Defensives and a few quality names are
  where a long-term buyer should be looking first when the condition above is met.
  That is the shopping list, not a buy order.

## [06:34 ET] POSITION REVIEW ADDENDUM — insider selling on two holds
- `ABT`: **6 open-market sells, net -$51.35M, zero buys** in six months. By far the
  largest insider distribution on the book. Sales are weak evidence on their own
  and often mechanical, so this does not change the HOLD at a 96.80 stop — but at
  $51M it is worth the reader knowing, and it argues against adding.
- `KHC`: 1 sell, net -$0.43M, no buys. Immaterial. HOLD unchanged.
  source: https://finnhub.io/api/v1/stock/insider-transactions
- Recapping the insider picture across the book, since it is the one signal the
  strategy file calls genuinely predictive: buying is in KMX (5 distinct buyers,
  $1.27M, no sells) and CVS (1 buyer, $2.0M, no sells). Selling is in ABT
  (-$51.4M), HII (-$4.5M), NRG (-$4.3M), CCL (-$1.5M), KHC (-$0.4M). The two names
  with insider accumulation are the two worst-performing longs on the book, which
  is exactly the configuration the skill describes — insiders buying a de-rated
  name is the cheap confirmation that it is cheap rather than broken.

## [06:35 ET] FINAL COUNT — supersedes the 06:32 RESEARCH COMPLETE block
The 06:32 block was written at the 30-minute mark with budget still left, and I
used the remainder to close two of the gaps it declared. It is accurate about
method but out of date on the count and on two gaps. Current state:

- **candidates: 5 unique symbols** (8 rows; synthesis takes the last per symbol)
  | Symbol | Action | Conv | R:R | Stop ATR | Win prob vs baseline |
  | --- | --- | --- | --- | --- | --- |
  | `IWM` | hold short, cover into 238.69 | 5 | 2.272 | 3.17 | 40% vs 30.6% |
  | `ITB` | hold short, cover into 82.08 | 5 | 2.050 | 2.27 | 42% vs 32.8% |
  | `KMX` | hold long through today's print | 4 | 2.044 | 2.29 | 40% vs 32.9% |
  | `ADBE` | close the long | 4 | n/a (exit) | n/a | n/a |
  | `CAG` | close the long before the print | 4 | n/a (exit) | n/a | n/a |
- Still **no new entries**, for the reasons at 06:30. All five are management of
  positions already on the book. Every conviction score equals its count of
  distinct evidence kinds; both ratios on the shorts and the one on KMX were
  recomputed from the levels at 06:31 and 06:35, not carried over from what I
  first wrote.
- Correlation check: IWM and ITB are two expressions of one driver — the hiking
  Fed pressing rate-sensitive assets — which is inside the cap of 3. KMX is a long
  and partially offsets it. Nothing else shares a driver.
- IWM was added after 06:32 for consistency with ITB: both are winning shorts
  whose published target is the prior 52-week low, and both needed the same
  instruction, which is to cover into that target rather than press through it.

### Gaps closed after 06:32
- **Today's other BMO reporters** — ACN, CTAS and FDS examined at 06:32. None
  became a candidate, for the structural reason recorded there: they report before
  this report reaches a reader.
- **The long-term lane** — worked at 06:34. Conclusion is still to wait, but it now
  rests on the 200-day readings, which my earlier 150-bar pulls had returned as
  null: SPY, QQQ and IWM all trade below their 200-day averages, with the 50/200
  death cross already in place in QQQ and IWM. The condition to wait for is stated
  there, and so is the shopping list of names still holding their own 200-days.

### Gaps that remain open
Unchanged from 06:32 and all genuine: no event-contract candidate (feed broken),
no options-implied move and no short interest on any name (both feeds failed), no
live index or VIX level all morning, no small or micro cap candidate, and no
crypto candidate because no crypto price history was available to set levels from.
The small-cap lane is the one I would most want back — WGO was the only name in it
that got reached.
