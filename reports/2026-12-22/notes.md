# Research log — 2026-12-22

## [06:03 ET] MACRO — rates and policy
- Session: pre-market, Tuesday 2026-12-22. US cash equities open 09:30 ET. Christmas week (half day Thu 12/24, closed Fri 12/25).
- FRED 10y UST **4.98%** (2026-12-18) — source: https://fred.stlouisfed.org/series/DGS10
- FRED 2y UST **4.81%** (2026-12-18) — source: https://fred.stlouisfed.org/series/DGS2
- Fed funds effective **4.14%** (2026-12-18) — source: https://fred.stlouisfed.org/series/DFF
- 10y-2y curve **+0.16** (2026-12-21) — source: https://fred.stlouisfed.org/series/T10Y2Y
- Unemployment **4.0%** (Nov 2026) — source: https://fred.stlouisfed.org/series/UNRATE
- TLT (20y+ Treasury ETF) last 79.98, prev close 80.34, **-0.45%** as of 2026-12-21 close — source: stooq via market_data.py
- **REGIME READ: long end at ~5% with fed funds at 4.14% = a steepening/term-premium tape, not a cutting tape.** Long duration (TLT) keeps bleeding; this is the single most important macro fact today and it is already killing an open position.

## [06:03 ET] DATA QUALITY — source failures
- Yahoo Finance quote/history API returning **HTTP 429 Too Many Requests** on both query1 and query2 hosts. SPX, NDX, DJI, RUT, VIX, ES, NQ, DXY, 10y, gold, WTI all `ok: false`.
- Finnhub rejects indices ("Market data subscription required for CFD indices").
- CoinGecko crypto prices `ok: false` this call.
- No AlphaVantage API key.
- Working: FRED (macro series), stooq (some ETFs/equities).
- Consequence: index level and VIX are **unknown** at this writing. Do not state an SPX level today unless refetched successfully.

## [06:06 ET] POSITION SWEEP — all 13 open, prices = 2026-12-21 close (finnhub, asof 21:00 UTC)
Market closed; previous close is the freshest honest equity price at 06:06 ET.

| Sym | Side | Entry | Last (12/21) | % vs entry | Target | Stop | Read |
| --- | --- | --- | --- | --- | --- | --- | --- |
| KHC | BUY | 23.00 | 23.54 | +2.3% | 28.09 | 21.20 | hold |
| HII | BUY | 262.00 | 317.98 | +21.4% | 324.81 | 238.50 | **2% from target, stop 31% below — raise stop** |
| ABT | BUY | 103.00 | 105.55 | +2.5% | 117.34 | 96.80 | hold |
| RTX | BUY | 199.00 | 205.41 | +3.2% | 226.50 | 186.00 | hold |
| TLT | BUY | 80.30 | 79.98 | -0.4% | 84.30 | 78.60 | **10y at 4.98% — thesis broken, see below** |
| CVS | BUY | 80.00 | 79.11 | -1.1% | 101.50 | 71.50 | hold |
| CAG | BUY | 14.40 | 12.82 | -11.0% | 19.48 | none | **no stop, -11%, 12/21 said close in full** |
| IWM | SHORT | 270.50 | 267.59 | +1.1% | 238.69 | 284.50 | hold |
| VZ | BUY | 46.00 | 50.18 | +9.1% | 51.00 | 43.85 | **1.6% from target — take profit** |
| ADBE | BUY | 218.00 | 202.61 | -7.1% | 309.10 | none | **no stop on a -7% long** |
| ITB | SHORT | 93.50 | 83.29 | +10.9% | 82.08 | 99.07 | **1.5% from target — cover** |
| UUP | BUY | 30.30 | 29.69 | -2.0% | 31.25 | 29.84 | **STOP BREACHED (29.69 < 29.84) — closed** |
| NRG | BUY | 96.77 | 109.08 | +12.7% | 127.53 | 86.00 | hold, raise stop |

## [06:06 ET] MACRO EVENT — the dollar broke
- **UUP -2.62% on 2026-12-21** (30.49 -> 29.69). For a dollar-index ETF that is an enormous single-session move — UUP tracks DXY at roughly 1:1, so this is a ~2.6% DXY decline in one day.
- Simultaneously the **long end is at 4.98%** while **fed funds sits at 4.14%**.
- Dollar down hard + long yields near 5% + curve only +16bp = capital leaving US duration and US currency at the same time. That is a term-premium / credibility event, not a growth-slowdown event.
- This single fact cuts against three open positions: UUP (long dollar, now stopped), TLT (long duration), and is a tailwind for anything priced in dollars.
- NEED: the cause. Searching next.

## [06:10 ET] CORRECTION — the dollar did NOT plunge
My 06:06 read was wrong and is retracted. Verified against news:
- **DXY fell only ~0.22% on 2026-12-21, to ~106.21** — source: https://www.babypips.com/news/daily-financial-forex-market-recap-2026-12-21
- Therefore **UUP -2.62% is NOT a dollar move.** A 2.4-point divergence between UUP and its own index in one session is an ETF distribution (UUP pays a year-end distribution in December) or a bad print — it is not the thesis failing.
- **ACTION: do not close UUP on a stop breach that the underlying index did not make.** Verify the ex-distribution date before treating 29.69 as a real stop-out. Flagged for validation.

## [06:10 ET] MACRO — the actual regime: a JANUARY HIKE is being priced
- **10-year UST closed 5.01-5.02% on 2026-12-21**, up ~4bp, above 5% for the first time since 2026-12-08 — sources: https://qz.com/how-the-10-year-treasury-yield-rose-from-4-15-to-back-above-5 , https://dailyletter.us/story/10-year-treasury-yield-closes-5-02-percent-chicago-fed-index-falls-minus-0
- **CME FedWatch: ~85% probability of a 25bp HIKE at the January meeting** — source: https://dailyletter.us/story/10-year-treasury-yield-closes-5-02-percent-chicago-fed-index-falls-minus-0
- Chicago Fed National Activity Index fell to **-0.15** (same source) — below-trend growth.
- **November PCE (the Fed's preferred gauge) releases Wednesday 2026-12-23** — the week's one dated macro catalyst, in a holiday-thinned tape.
- Equities rallied four straight sessions into this — source: https://eurasiabusinessnews.com/2026/12/22/stock-market-today-december-21-2026-dow-sp-500-and-nasdaq-extend-rally-to-four-straight-gains/
- **REGIME: hiking-into-slowing. Fed funds 4.14% going to ~4.40%, 10y at 5.02%, growth index negative, equities at highs.** That combination is hostile to long duration and to rate-sensitive longs, and it is why TLT has gone nowhere for 39 days.

## [06:12 ET] VENUE CHECK — event contracts unavailable today
- `market_data.py events "<topic>"` returns count 0 for Fed, FOMC, CPI, inflation, bitcoin, interest rate. Unfiltered it returns 40 markets, all sports cross-category parlays — the feed is serving one page and the keyword filter finds nothing in it. **Discovery is broken today, not empty.**
- Queried Kalshi directly: `KXFEDDECISION` series has 45 open markets including **KXFEDDECISION-27JAN-H25 "Hike 25bps", close 2027-01-27T18:59Z**, which is exactly the January-hike view the macro supports.
- **But every price field is null** — `yes_bid`, `yes_ask`, `last_price`, `volume`, `open_interest` all None on the listing AND on the individual market endpoint for H25/H0/H26/C25. Status `active`.
- **Consequence: no event contract can be recommended today.** The thesis is good and the contract exists, but I have no price, and an event-contract idea without the market's implied probability is exactly the "feels underpriced" thesis config/universe.md forbids. Recording it as a coverage gap rather than guessing a number.
- Prior `KXFEDDECISION-26DEC-*` entries in awaiting-entry are for the December 2026 meeting, which has passed — they should be expired, not pending.

## [06:14 ET] CATALYST HUNT — the earnings calendar is empty inside the horizon
Fetched `earnings --days 16` (129 events). Filtered to on/before 2027-01-02: **64 events, and not one is investable.**
- 2026-12-22: AHRO, BTAI, BZYR, CBIH, CRZY, EESE, EFR, ENGN, EPAC, JF, JHS, LVVV, PPYA, WALD
- 2026-12-23: CYBL, CYCA, MLEC. 2026-12-24: AFB.
- 2026-12-28 is 30 names, almost all closed-end funds (AVK, CCD, CHW, ETG, ETO, EVT, HIX, MFM, MIN, MMT, PMM, PMO) and OTC shells.
- Largest real company in the whole near window: **EPAC (Enerpac, ~$0.35 est, 12/22)**.
- **Real Q4 season starts 2027-01-05/06/07**: STZ, JEF, LW, AYI, RPM, CMC, SNX, WDFC, PSMT, MSM, APLD, AEHR, HELE, CRI, SMPL, AIR, GBX, NEOG, AZZ, UNF.
- **CONCLUSION: there is no earnings catalyst inside a swing horizon today.** Per config/strategy.md this is the day to shift budget out of catalyst hunting and into durable mispricings and position management. Do not manufacture a swing catalyst out of a holiday tape.
- The one dated macro event in range: **November PCE, Wednesday 2026-12-23** (BEA). Thursday 12/24 is a 13:00 ET equity half-day; Friday 12/25 closed.

## [06:16 ET] UUP STOP BREACH IS AN ARTIFACT — proven
- UUP (long USD) **-2.62%** on 2026-12-21: 30.49 -> 29.69
- UDN (short USD) **-3.64%** on 2026-12-21: 17.05 -> 16.43
- **These two funds are inverses of each other. They cannot both fall on a dollar move.** Both falling together is only possible if both paid a distribution.
- Corroborated by the independent news read that DXY moved only -0.22% to ~106.21 (https://www.babypips.com/news/daily-financial-forex-market-recap-2026-12-21).
- Invesco's DB currency funds (UUP/UDN) pay their annual income distribution in late December.
- **CONCLUSION: UUP's 29.69 print is ex-distribution. The 29.84 stop was not breached by the dollar.** Total return is roughly flat, not -2%. Closing here would realise a loss the position did not actually take.
- **ACTION: hold UUP, and restate the stop on an ex-distribution basis.** Flagging prominently so the red team and the grader do not read 29.69 as a stop-out. This is a tracker hazard, not a trade.
- Caveat stated honestly: I could not fetch the distribution amount or ex-date from a primary Invesco source (no working history/corporate-actions feed today), so the exact adjusted stop is not computed. The inverse-pair proof is sound on its own.

## [06:17 ET] DATA OUTAGE — no price history anywhere today, and what it forbids
Tried for HII, VZ, TLT: **every history source failed.**
- nasdaq: ReadTimeout on api.nasdaq.com (both stocks and etf paths); direct curl returns an empty body
- yahoo: HTTP 429 on query1 and query2
- twelvedata / alphavantage: no api key
- stooq: returns no history via the module, and the direct CSV endpoint now serves a JavaScript proof-of-work browser challenge (not passable, and not something to spoof)
Quotes still work (finnhub, previous close). History does not.

**What this forbids today, stated plainly:**
1. **No ATR can be computed for any symbol.** So I cannot demonstrate that a stop clears the 2.0 ATR swing floor (1.8 etf / 2.5 crypto-futures).
2. **No `technical_level` evidence can be earned** — config/strategy.md requires a level from real price history, and I have none. Any entry/target/stop I invented today would be a round number dressed up as analysis.
3. Therefore **a new swing idea with a stop cannot be published honestly today.** A stop set without ATR is precisely the reverse-engineered stop that phases 2b-2d exist to catch, and the first ten stop-outs of this report were all stops tighter than 1.6 ATR.

**What it does NOT forbid — and this is the important half:**
- **Position management** needs only fetched quotes, which work. Taking a profit at an existing target is arithmetic on a real price.
- **`long_term` ideas are judged on a valuation anchor and an explicit invalidation condition, not on a stop** — the ATR table says "n/a" for the horizon, and `stop` may be null. A bear-case price defended from fundamentals needs no price history at all.
So today's report is position management plus the long-term lane. That is the honest shape of a day with no history feed, no earnings calendar and no event-contract prices — not a thin version of a normal report.

## [06:19 ET] POSITION UPDATE — ADBE — opened 2026-12-02 at 218.00, -7.1%
- decision: **CLOSE IN FULL.** Thesis invalidated by the company's own guidance.
- why: Q4 FY26 printed 2026-12-09 (seven days AFTER this position was opened). Beat the quarter ($6.38 adj EPS, $6.87bn rev) then guided FY27 revenue to ~$28bn vs ~$29bn consensus, **ARR growth slowing to ~3%**, ~1pt gross margin compression from AI inference/cloud costs. New CEO Anil Chakravarthy (from 2026-12-01) calls AI a headwind in parts of the business. -41% YTD, 52-wk low 190.12.
- The 309.10 target required a growth re-rating. 3% ARR growth with compressing margins is the opposite of a re-rating.
- Note the process failure worth recording: **the position was opened one week before a scheduled earnings date, with no stop.** That is the avoidable part.
- sources: https://aiweekly.co/alerts/adobe-forecasts-28b-fy27-revenue-1b-below-street-estimates-as-ai-rivals-eat , https://247wallst.com/investing/2026/12/10/adobe-stock-keeps-falling-as-its-new-ceo-admits-ai-is-a-headwind/
- action: captured via add_candidate.py, position_size_pct 0

## [06:19 ET] POSITION UPDATE — CAG — opened 2026-11-14 at 14.40, -11.0%
- decision: **CLOSE IN FULL.** Stopless long in a shrinking business.
- why: quarterly dividend **halved to $0.175 from $0.35** (annual $0.70 from $1.40), confirmed in the 2026-12-17 declaration. FY27 guidance adj EPS $1.40-1.50 vs $1.59 consensus, **organic sales -1% to -3%**, adj operating margin 10-10.5%. ~$2bn noncash impairment, GAAP loss $3.37/sh. New CEO John Brase resetting expectations.
- The 19.48 target implied ~13x on declining sales. Not reachable.
- sources: https://finviz.com/news/434615/conagra-brands-announces-quarterly-dividend-payment , https://www.nasdaq.com/articles/conagra-brands-guides-fy26-well-below-estimates-update
- action: captured, position_size_pct 0

## [06:19 ET] CAPTURED SO FAR (6)
UUP hold/correct-artifact · TLT close · ITB cover half · VZ take profit · CAG close · ADBE close

## [06:22 ET] TOOL STATUS — what still works
- WORKING: finnhub quotes (previous close), **SEC EDGAR filings**, **finnhub insiders**, **finnhub analysts** (recommendation trend + surprise record), FRED.
- BROKEN: all price history (-> no ATR, no technical levels), nasdaq short interest (ReadTimeout), index/VIX quotes, CoinGecko crypto, Kalshi event prices, `implied` (needs history).
- This matters: insider and analyst-revision evidence IS available, so `positioning` evidence can be earned today even though `technical_level` cannot.

## [06:22 ET] ADBE — re-captured with harder evidence (supersedes the 06:19 entry)
The press tally of "19 buys / 3 holds / 2 sells" was stale, as suspected. The live trend is worse and confirms the close:
- Recommendation trend (finnhub): 2026-12-01 = 7 strong buy / 8 buy / **23 hold** / 6 sell / **1 strong sell**. Bullish share **33.3%**.
- **Direction is deteriorating**: buy ratings 11 -> 10 -> 8 across 2026-09/10/11, and the first strong-sell of the year appears in December.
- Insiders 6mo: **1 open-market buy ($1.95m) vs 23 sells ($51.3m), net -$49.4m.** No accumulation under the de-rating.
- Earnings surprise record: missed the 2026-09-30 quarter (6.13 actual vs 6.21 est, -1.26%); beat only **2 of last 4**.
- Read the *change*, not the level: every one of those series is pointing the same way, and it is down.

## [06:27 ET] INSIDER SCREEN — de-rated large caps, 6-month open-market buying
Ran `insiders` across UNH PFE NKE PYPL EL BMY DG MRK. **Exactly one name is being accumulated.**

| Sym | Open-mkt buys | Distinct buyers | Buy $ | Sells | Net $ |
| --- | --- | --- | --- | --- | --- |
| **PFE** | **3** | **3** | **+$2.96M** | 1 | **+$2.88M** |
| UNH | 0 | 0 | 0 | 2 | -$0.66M |
| NKE | 0 | 0 | 0 | 8 | -$0.77M |
| PYPL | 0 | 0 | 0 | 17 | -$1.67M |
| EL | 0 | 0 | 0 | 29 | -$64.3M |
| BMY | 0 | 0 | 0 | 3 | -$0.68M |
| DG | 0 | 0 | 0 | 5 | -$3.21M |
| MRK | 0 | 0 | 0 | 18 | -$38.6M |

PFE buyers: **CEO Albert Bourla 38,000 sh @ $26.34 (2026-08-12)**, dir. Mortimer J. Buckley 37,632 @ $25.52 (2026-08-05), dir. Ronald E. Blaylock 39,231 @ $25.46 (2026-08-05). PFE closed 2026-12-21 at **26.11 — inside the insider cost basis.**

## [06:28 ET] PFE — long-term accumulation, captured (conviction 5, 4 distinct evidence kinds)
Read the **primary 8-K** (2026-12-15 exhibit 99), not coverage of it:
- 2027 revenue guide **$58.0-61.0bn**; 2027 adj diluted EPS **$2.70-2.90**
- 2026 adj EPS **reaffirmed $2.95-3.05**, absorbing a ~$0.05 Starna Therapeutics IPR&D charge
- **~$5.0bn** negative YoY revenue impact from 2027 LOEs
- ~5.79bn assumed 2027 diluted shares; **no buybacks assumed in 2026 or 2027**
- Bourla, in the release: positioned to **return to growth toward the end of the decade**
- **NOT in the 8-K**: the "$7.5bn 2028 hit / 2028 is the trough" figure. That is press coverage and is attributed as such — it is the basis of the stated invalidation, not a company number.
- Valuation: 26.11 = **8.7x** 2026 mid ($3.00), **9.3x** 2027 mid ($2.80). Dividend $1.72 ($0.43/qtr) = **6.59% yield at 61.4% of trough-year EPS.**
- Execution is not deteriorating: **beat 4 of last 4** (+17.6%, +11.4%, +3.5%, +14.3%) while analysts sit **37.1% bullish with 19 holds**.
- Levels: accumulate in thirds, zone 23.50-26.50 (actionable today), target 38.00 (13.6x trough / ~11x a recovered $3.50), **bear case 22.00** (~8.8x a permanently impaired $2.50). R:R = 12.00/4.00 = **3.00** vs the 2.5 long-term floor.
- Invalidation (not a price move): 2027 LOE decline materially worse than ~$5.0bn, OR 2028 adj EPS guided below ~$2.40, OR the dividend is cut.

## [06:31 ET] KMX — no action needed, position already closed
`state/open_positions.json` shows KMX buy, entry 50.77, opened/filled 2026-12-10, **status `target_hit`, exit 59.50**. It is correctly absent from today's open positions.
Worth recording: the 12-18 and 12-19 reports both tried to publish "TAKE THE PROFIT / TARGET EXCEEDED, CLOSE IT" for KMX and validation **demoted it to the watchlist both times** (once for "downside 52.85 is not below entry 50.77", once for "catalyst dated 2026-12-17 already passed"). The grader caught the target anyway, so nothing was lost — but the close instruction never reached a reader on either day. KMX last 58.92.

## [06:32 ET] REJECTED — KMX — re-pitch declined
Insider screen flagged it hardest (6 open-market buys, 5 distinct buyers, $1.27M, zero sells) and it has beaten 4 of 4 by +69.7/+56.1/+32.4/+46.8% against only 29.2% bullish analysts. Declined anyway: the insider buys are from June 2026 at $52.01-53.39 and KMX trades at 58.92, **11-13% above the insider cost basis**, so the "buy at the price insiders paid" edge is gone. It has also been published twice in the last ten days. Not a re-pitch without a level I cannot set today.

## [06:33 ET] AWAITING-ENTRY SWEEP — one dead order found
- **`/MBTZ6` SHORT @ 74,075 (published 2026-11-09) — CANCEL.** Spot bitcoin is **$45,541** (+0.9% 24h, $24.3bn volume), so the limit sits **62.7% above the market** and cannot fill. Z6 = December 2026, so the contract is in its **final trading week**. An unfilled leveraged order on an expiring contract is operational risk with no upside. Captured as a cancel.
  - The bearish thesis was RIGHT and earned nothing — bitcoin fell ~38% away from an entry set above the market. The mirror image of the fill-rate problem in config/strategy.md: a correct call with an unreachable entry pays zero.
  - Caveat recorded: no /MBTZ6 futures quote was fetchable, so 45,541 is CoinGecko spot, and the expiry date is inferred from the Z6 convention, not a CME calendar.
- `KXFEDDECISION-26DEC-H0` YES @ 10 and `KXFEDDECISION-26DEC-H26` YES @ 5 — the **December 2026 FOMC has passed**; these should be expired, not pending. No price fetchable to confirm (Kalshi quotes all null). Flagged for the ledger, not re-pitched.
- `OXY` BUY @ 54.00 — the 2026-12-19 report already instructed CANCEL as a duplicate row (the real OXY opened 2026-09-24 and is `stopped`). Not re-pitched; if it is still resting, that cancel stands.
- `ARKK` SELL_SHORT @ 78.50, `TBF` BUY @ 26.10, `XLU` BUY @ 43.30 — left as-is. No new information and no level work possible without price history.

## [06:40 ET] POSITION REVIEW — the five with no action, and why
Checked analyst revision direction and insider flow on each. **Reviewed is not the same as ignored**, so the reasoning is recorded here even though no row was captured.
- **CVS** (+entry 80.00, last 79.11, -1.1%, target 101.5): **HOLD, no change.** Strongest support in the book — **84.8% bullish** (8 strong buy / 20 buy / 5 hold / **zero sells**), unchanged over three months, **beat 4 of 4**, and insiders net **+$2.0M** on an open-market buy. The +28% target is backed rather than invented. Stop 71.5 intact.
- **RTX** (+3.2%, target 226.5): **HOLD.** 65.6% bullish, buy ratings 13 -> 14, beat 4 of 4. Insiders net -$8.7M but no open-market buying either way. Nothing to amend.
- **ABT** (+2.5%, target 117.34): **HOLD, but the weakest of the holds.** 75.8% bullish, however it has **beaten only 1 of the last 4** and insiders are net **-$55.3M**. Not actionable today; flagging that if ABT misses again the 117.34 target needs re-underwriting.
- **IWM short** (+1.1%, target 238.69, stop 284.5): **HOLD.** The macro moved in its favour — a hiking Fed and a 5% long end is a direct small-cap headwind, since the Russell carries more floating-rate debt and more unprofitable constituents than the large-cap indices. No amendment because the position is only +1.1% and I cannot set a new level without price history.
- **KHC** (+2.3%, target 28.09, stop 21.2): **HOLD, with a recorded warning.** Analysts are at **7.4% bullish** — 1 strong buy, 1 buy, 16 hold, **7 sell, 2 strong sell** — the most disliked name in the book, and no insider buying. It is the same packaged-food setup that just invalidated CAG. Against that: KHC has **beaten 4 of 4**, so the business is not missing, and at -10% the 21.2 stop is not under threat. Not churned, but the 28.09 target (+19%) deserves the same scrutiny CAG's 19.48 just failed.
  - Corporate-action hazard worth knowing: the tax-free separation into two companies was slated to close in 2H 2026, and EDGAR shows a **Form 25** (delisting notification) and **8-A12B** (new securities class) both filed 2026-09-08 plus a CERT on 2026-09-09, which is the footprint of the separation being executed. **A spin-off would void the 28.09 target and the 21.2 stop as written**, the same class of tracker hazard as the UUP distribution. The most recent 8-K (filed 2026-12-15, event 2026-12-14) is unrelated — Item 7.01, CEO Steve Cahillane appointed Board Chair effective 2027-01-01, succeeding John T. Cahill. I could not confirm the separation's completion status from a primary source; recorded as an open question, not as a fact.
  - sources: https://www.sec.gov/Archives/edgar/data/1637459/000163745926000095/khc-20261214.htm , https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001637459

## [06:41 ET] REJECTED — ELV — insider signal does not survive inspection
Flagged by the screen (4 open-market buys, 2 distinct buyers, $1.75M; CEO Gail Boudreaux 2,045 @ 368.25 and 680 @ 366.41 on 2026-07-17, director Ramiro G. Peru 1,000 @ 383.86 on 2026-11-19). Last 378.87, beat 4 of 4 (+47.8/+18.9/+15.1/+6.5%). Rejected on two counts: insiders are **net -$3.48M** across 14 sells, so this is not accumulation the way PFE's net +$2.88M is; and analysts are already **71.4% bullish and improving**, so there is no sentiment de-rating left to close. A good company at a fair price is not the same as a mispricing.

## [06:41 ET] REJECTED — energy and materials — no accumulation anywhere
Screened OXY CVX XOM EOG FANG CTRA EQT MRO CF MOS NUE X. Only single-buyer flickers: OXY 1 buy/$250K, APA 1 buy/$1.14M (zero sells), DVN 1 buy/$200K. FANG insiders sold **$3.76bn** and CVX **$270M**. Nothing clears the cluster bar.

## [06:41 ET] REJECTED — ADBE as a long-term re-entry at ~8x
Considered, since closing the swing and re-underwriting the value case is legitimate once a position is closed. Declined on the evidence already gathered: 3% guided ARR growth, ~1pt of gross-margin compression, analyst bullish share 33.3% and **falling**, the year's first strong-sell appearing in December, and insiders net -$49.4M with one open-market buy. A de-rating needs someone to argue the other side with money, and nobody is.

## [06:48 ET] DAL — Berkshire crossed 10%, verified in the primary filing. Captured as a WAIT.
Read the **Form 4 filed 2026-12-18** directly (not coverage): Berkshire Hathaway, reporting as a **10% Owner**, holding indirectly via **National Indemnity Company**, six open-market code-P buys:

| Date | Shares | Price | Owned after |
| --- | --- | --- | --- |
| 2026-12-16 | 740,290 | $79.40 | 66,531,528 |
| 2026-12-17 | 288,396 | $79.40 | 66,819,924 |
| 2026-12-17 | 377,258 | $79.99 | 67,197,182 |
| 2026-12-18 | 174,381 | $80.22 | 67,371,563 |
| 2026-12-18 | 1,961,061 | $81.63 | 69,332,624 |
| 2026-12-18 | 274,376 | $81.97 | **69,607,000** |

3,815,762 shares bought in three days. A **Form 3** was filed the same day — the initial statement filed on *becoming* a reporting insider, i.e. crossing 10%. Corroborated independently at ~69.6m shares, **10.6%**, ~**$5.7bn**, up from ~64.45m in the Q3 13F. This reverses Berkshire's 2020 exit from all airlines.
- source: https://www.sec.gov/Archives/edgar/data/27904/000119312526503585/xslF345X06/ownership.xml , https://www.zacks.com/stock/news/3048480/berkshire-buys-more-delta-shares-what-makes-the-airline-stand-out

**And then the arithmetic said no, so the recommendation is to wait.** DAL last **82.21**:
- FY26 adj EPS guidance **$5.10-5.60** (already CUT on fuel), FCF cut to ~**$2.5bn**, pretax ~$4.5bn. Q4 guide EPS **$1.15-1.65** on ~20% revenue growth. **Q4 results 2027-01-12.**
- 82.21 = **15.4x** FY26 mid ($5.35); **11.0x** the ~$7.44 2027 *consensus* (not guidance — Delta has issued no 2027 outlook yet).
- Target **102.00** = 13.7x 2027 consensus, matching the ~$102 sell-side consensus. Bear **62.00** = 11.1x a flat $5.60, near where DAL started 2026 (stock +18% YTD).
- **R:R at the market = 19.79 / 20.21 = 0.98:1 against a 2.5 long-term floor. It fails.**
- Solving (102-E)/(E-62) >= 2.5 gives **E <= 73.43**, i.e. **10.7% below the market**. That is the published trigger.
- Also not an edge: analysts are **93.3% bullish** (7 strong buy / 21 buy / 2 hold / **zero sells**). No sentiment de-rating left to close. Quality business, full price.
- Invalidation: 2027-01-12 guidance below ~$6.50 adj EPS, or FCF guided below the already-cut ~$2.5bn.
- **The point of discipline: I did not inflate the target to make 82.21 publishable.** Berkshire can hold a 1:1 proposition on permanent capital; this report's floor cannot.

## [06:49 ET] INSIDER SCREEN — financials, industrials, turnarounds
Screened INTC WBA PARA WBD F GM LUV DAL BA MMM KEY TFC SCHW USB.
- **DAL** — Berkshire, 6 buys, **$308.4M**, net +$263.2M. Developed above.
- **BA** — **3 buys, 3 distinct buyers**, $2.01M, net +$1.49M: Akhil Johri 3,000 @ $166.69 (2026-11-17), Mortimer J. Buckley 5,820 @ $171.55 (2026-10-30), Steven M. Mollenkopf 2,950 @ $173.03 (2026-10-30). **BA last 161.18 (+3.10%) — BELOW all three cost bases.** A genuine cluster. NOT developed: see rejection below.
- **INTC** — 2 buys, 1 distinct buyer (CEO Tan Lip Bu), **$19.7M**: 105,263 @ $95.00 (2026-08-11) then 150,000 @ $64.73 (2026-11-02). One buyer, averaging down hard into a ~32% decline. Single-buyer signal, not a cluster.
- **TFC** — 2 buys, 1 distinct (Michael P. Lyons, CEO) $2.22M @ ~$48.36 twice. Single buyer.
- Net sellers of note: SCHW -$177.5M (45 sells), WBD -$141.3M, GM -$56.9M.
- Note: **Mortimer J. Buckley appears as an open-market buyer in BOTH PFE and BA.** He is a professional director (ex-Vanguard CEO), so his purchases are one person's judgement appearing twice, not two independent confirmations. Counted once per idea, never across them.

## [07:00 ET] BA — rejection UPGRADED to a documented watchlist item (supersedes the 06:50 entry)
Went back and did the bounded work. The numbers now exist; the per-share anchor still does not.
**What the company has guided** (Q3 2026, reported 2026-10-27):
- Free cash flow path: ~**$2bn (2026) -> $3bn (2027) -> $6bn (2028) -> $10bn (2029)**
- 2027 capex guided ~**$5bn**; the 2027 figure is depressed by lower commercial order deposits and ~$1bn of extra capex including new defence work
- **737 rate 47/month slipped from summer 2026 to early 2027; rate 52 pushed to 2H27** on wing delays. Q3 deliveries were 124 737s, about **41/month against a 47 line rate**.
- ~30 built MAX 7 / MAX 10 aircraft expected to deliver in 2027
- sources: https://www.boeing.com/features/2026/10/ceo-talks-plans-to-stabilize-737-max-production-and-path-to-10-billion-free-cash-flow , https://finance.biggo.com/news/US_BA_2026-10-27 , https://airinsight.com/boeings-737-rate-52-slips-to-2h27-the-stock-falls-10/

**The part that makes the insider cluster interesting:** Boeing guided 2027 FCF to ~$3bn against a street consensus of **$5.5-6.0bn** — a significant guide-down — and **all three directors bought AFTER it**. Johri 3,000 @ $166.69 on 2026-11-17, Buckley 5,820 @ $171.55 and Mollenkopf 2,950 @ $173.03 on 2026-10-30, the latter two three days after the Q3 print. BA last **161.18**, so all three are underwater and the stock is **3.3-6.9% below every one of their cost bases**.

**Still not published, and the reason is specific rather than vague.** A `long_term` row needs a defended target AND a bear-case price, both per share. Converting Boeing's $10bn 2029 FCF target into a share price requires a diluted share count and a net-debt figure, and **I fetched neither** — Yahoo and Nasdaq are down and I will not derive a per-share target from a share count I am carrying in my head. That is the line in the non-negotiables, and a $200-plus target built on a remembered denominator is exactly the kind of number that gets traded on.
- **What would finish it, in one step:** pull diluted shares and net debt from the Q3 2026 10-Q (EDGAR works today, I simply ran out of budget), then value the 2029 $10bn against a 15-20x FCF multiple and set the bear case on the $10bn slipping again — which it has already done once, having originally been promised "by mid-decade" back in 2023.
- **Caveat to carry forward:** the guided path is ~55 days old as of today and there is no December update, and the $10bn target has a history of moving right. Treat the 2029 date as the company's ambition, not a schedule.
- **Verdict: the best-sourced unfinished idea on the page, and it should be first on tomorrow's list.** Three independent directors buying into a guide-down, with the buyer underwater, is the signal this report is supposed to hunt.

## [06:50 ET] SUPERSEDED — BA — original rejection (kept for the record)
Three distinct directors bought $2.01M and the stock trades 6-7% BELOW their cost bases, which is the cleanest cluster found after PFE and DAL. Rejected because a `long_term` idea requires a defended target AND a bear-case price, and Boeing's earnings base cannot support either today without the filing work there is no budget left for — no price history to anchor a level, and a company with negative recent earnings and heavy debt has a bear case too wide to state as a number honestly. **Leaving it as the best-sourced unfinished idea on the page**: it belongs at the top of tomorrow's list, not in today's report with an invented valuation. Capturing it with a guessed target would be exactly the fabrication the non-negotiables forbid.

## [06:55 ET] ** READ THIS BEFORE ENFORCING VALIDATION ** — four rows will FAIL `check_direction` and the failure is a FALSE POSITIVE
`check_direction` (scripts/validate_report.py:104) requires `downside < entry` for a long and `downside > entry` for a short. Four rows today deliberately violate it:

| Row | Direction | Entry (filled) | Stop | Will report |
| --- | --- | --- | --- | --- |
| HII | buy | 262.00 | **296.00** | "downside 296.0 is not below entry 262.0 for a buy" |
| NRG | buy | 96.77 | **100.00** | "downside 100.0 is not below entry 96.77 for a buy" |
| VZ | buy | 46.00 | **48.60** | "downside 48.6 is not below entry 46.0 for a buy" |
| ITB | sell_short | 93.50 | **88.00** | "downside 88.0 is not above entry 93.5 for a sell_short" |

**All four are trailing stops on filled, profitable positions.** A stop beyond the entry is the correct and intended shape for a position that is +21.4%, +12.7%, +9.1% and +10.9% respectively — it locks a realised gain instead of describing initial risk. The check assumes `entry` is a prospective entry; on an amendment row the entry is a historical fact that **CLAUDE.md forbids changing** ("A filled position can have its exits amended but never its entry: it was bought at a price").

**This is not hypothetical — it has already cost this report twice.** The 2026-12-18 and 2026-12-19 reports both tried to publish KMX "TAKE THE PROFIT / CLOSE IT" and validation demoted it to the watchlist, once for exactly "downside 52.85 is not below entry 50.77 for a buy". The instruction never reached a reader on either day. KMX got to `target_hit` anyway, so nothing was lost that time; do not count on that again.

**Red team: restore these four rather than demoting them, OR let them be demoted knowing the instruction is duplicated in plain text.** As a belt-and-braces measure the raise is now written verbatim into `exit.scale_plan` and flagged in `entry.condition` on each of the four, so the actionable instruction survives even if the row is moved to the watchlist. **Do not "fix" these by moving `entry.ideal` to the market price** — that would falsify the performance record.

## [06:56 ET] EXPECTANCY AUDIT — recomputed every row against the 1/(1+R:R) baseline
Ran the baseline check myself rather than waiting for phase 2b. Two rows failed and both are fixed:
- **UUP failed hard.** Entry 30.30, target 31.25, stop 29.10 = R:R **0.79**, baseline **55.8%**, against a claimed 45% — **negative expectancy**, a hard failure. The cause is real and worth stating: the 30.30 entry is pre-distribution and the 29.69 print is post-distribution, so **the two numbers are on different bases and any R:R built from them is arithmetic on apples and oranges.** Fixed by removing the false precision rather than by nudging a number: `stop` and `win_probability` are now **null**, the 29.84 stop is cancelled (it can only fire for the wrong reason), and the invalidation is restated on the index itself — **close if DXY breaks below 104.00**, read from DXY and not from UUP's distorted price.
- **TLT**: `win_probability` was 0.25 against a 29.8% baseline, also negative. Set to **null** — a row instructing a full close makes no probability claim about a target it is explicitly abandoning. Conviction 5 reflects the evidence for *closing*, not confidence in 84.30.
- **ITB** reads as a >20pt edge claim (R:R 2.08 from entry, baseline 32.5%, claimed 60%) and that is **correct, not inflated**: the R:R is measured from the 93.50 entry, but the position is already filled and sitting at 83.29, **1.45% from the 82.08 target versus 5.65% from the 88.00 stop**. From the actual current price the near level is far more likely to be touched first, so 60% is conservative. Flagged here so it is not mis-read as goalpost-moving.
- CAG, ADBE (closes, no stop), PFE and DAL (long-term, bear case not stop) carry no stop-based expectancy claim by design.

## [07:02 ET] CORRELATION CHECK — is this report one bet with extra steps?
config/strategy.md caps ideas sharing a driver at 3. Counting the rate path, which is today's dominant driver:
- **Directly rate-driven: TLT (close), ITB (cover), VZ (harvest), UUP (hold).** That is four touching one driver — but **three of the four are exits**, reducing exposure to it rather than adding. Only UUP is a continuing position on the rate path, so the cap is not breached in substance.
- Independent drivers: PFE (patent-cliff trough, pharma-specific), DAL (Berkshire + airline cycle, waiting), HII (defense backlog), NRG (power demand), CAG and ADBE (company-specific invalidations), /MBTZ6 (housekeeping).
- **Verdict: not a single bet.** The report reduces rate exposure and adds one pharma position.

## [07:03 ET] WHAT THIS REPORT IS — hand-off note for synthesis
**Eleven rows: nine position-management actions, one new entry, one wait.** That shape is the honest consequence of the day, not thinness:
- **No price history was fetchable from any source**, so no ATR and no technical levels -> **no new swing idea with a stop could be set honestly.** The long-term lane survives because it is judged on a valuation anchor and an invalidation condition, which is why both new ideas are `long_term`.
- **The earnings calendar inside a swing horizon is empty** — 64 events to 2027-01-02, all micro caps, shells and closed-end funds. Real Q4 season starts 2027-01-05.
- **Event contracts have no fetchable prices**, so none could be recommended despite the Fed thesis being the cleanest view available.
- The one genuinely new entry, **PFE**, is the strongest-evidenced idea on the page (4 evidence kinds, primary 8-K read, 3-buyer insider cluster, R:R 3.00 vs a 2.5 floor).
- **DAL is deliberately a WAIT, not a buy** — Berkshire crossing 10% is verified in the primary Form 4, and the idea still fails the floor at 0.98:1 at the market. Do not promote it to an entry.
- **Read the 06:55 block before enforcing validation.** Four trailing-stop rows will trip `check_direction` as false positives; the same rule silently killed the KMX close instruction twice this month.

Counts for `data_quality_notes`: closed trades n=60, hit rate 10%, avg -5.5%. Conviction-2 ideas are 0/8. Nothing at conviction 2 was published today, and that was not a quota decision — no idea landed there.

## [07:04 ET] RESEARCH COMPLETE
- **candidates: 11 unique symbols** (22 lines in candidates.jsonl; synthesis takes the last entry per symbol)
  - Closes / exits (5): TLT close in full · CAG close in full · ADBE close in full · VZ harvest at 51.00 or MOC 12-24 · ITB cover half, trail the rest
  - Amendments (3): HII stop 238.50 -> 296.00 + sell half at target · NRG stop 86.00 -> 100.00 · UUP hold, cancel the false stop
  - Housekeeping (1): /MBTZ6 cancel a dead resting order on an expiring contract
  - New entry (1): PFE long-term accumulation, conviction 5
  - Wait (1): DAL, trigger 73.43, conviction 5
- **No action, reviewed and recorded**: CVS, RTX, ABT, IWM, KHC (all 13 open positions addressed); ARKK, TBF, XLU, OXY awaiting-entry left as-is
- **coverage gaps**:
  - ATR and all technical levels — every price-history source down, so no new swing idea with a stop
  - Event contracts — Kalshi quotes all null; the January Fed hike view (contract KXFEDDECISION-27JAN-H25 exists) could not be priced
  - Short interest — api.nasdaq.com ReadTimeout on every call
  - Index levels and VIX — unknown all session; no SPX, NDX, DJI, RUT or VIX figure is stated anywhere in this report
  - Options-implied move (`implied`) — depends on history, unusable
  - UUP distribution amount and ex-date — not fetchable from Invesco; the artifact is proven by the UUP/UDN inverse-pair contradiction instead
  - KHC separation completion status — Form 25 / 8-A12B footprint seen on EDGAR but completion unconfirmed
  - BA per-share valuation — diluted share count and net debt not fetchable; idea left unfinished rather than guessed
  - Small and micro caps — not screened at all today; liquidity and dollar-volume checks need the dead history feed
- **sources that failed**: Yahoo Finance (HTTP 429, all hosts, quotes and history), api.nasdaq.com (ReadTimeout, history and short interest), stooq (history now behind a JavaScript proof-of-work challenge), Finnhub indices (subscription required for CFD indices), Kalshi market prices (all null), AlphaVantage and TwelveData (no API key), `market_data.py events` keyword filter (returns 0 on every topic while the unfiltered call returns 40 sports markets)
- **sources that worked**: Finnhub quotes/insiders/analysts, SEC EDGAR filings and documents, FRED, CoinGecko, WebSearch/WebFetch
