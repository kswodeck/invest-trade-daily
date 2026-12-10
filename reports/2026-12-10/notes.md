# Research log — 2026-12-10

## [06:03 ET] PRIOR CONTEXT — the bar today
- 19 open positions, 7 awaiting entry. Track record: **5/50 hit target (10%), avg -5.7%**. n=50 closed, so this is NO LONGER noise.
- long_term 0/5, avg -16.3% (n=7) — small sample but ugly.
- stock 2/36 (6%), avg -7.2%. etf 3/14 (21%), avg -1.9% — ETFs are the only thing working.
- conviction 2: 0/7, avg -10.1%. conviction 4: 2/11 (18%), avg -2.1%. Evidence depth IS correlated with outcome.
- IMPLICATION FOR TODAY: raise the bar on single-stock swing longs, which is where the losses are. Conviction-2 lottery tickets have produced nothing in 7 tries — publish at most one and only if genuinely asymmetric.
- Repetition warning: ADBE 5x, LEN 4x, LULU 4x, TLT 4x. Do not re-pitch without a concrete change.
- Open positions needing a decision: 19. Several are deeply profitable (HII +17.0%, KHC +10.2%, VZ +6.6%) and deserve stop raises.

## [06:05 ET] MACRO — rates dominate the tape
- Yahoo Finance is HTTP 429 across the board this run; index/VIX/DXY/gold/crude quotes all FAILED. Finnhub works for ETFs/equities, FRED works for rates. **No VIX, no DXY, no index level this run.** — source: scripts/market_data.py macro
- US 10Y **5.01%** (FRED, 2026-12-08); 2Y 4.83%; 10y-2y curve **+0.14** (2026-12-09); fed funds effective 3.89%; unemployment 4.0% (Nov). — source: https://fred.stlouisfed.org
- A 5% 10-year with fed funds at 3.89% is the defining fact of this tape: the long end is ~112bp above the policy rate and the curve is barely positive. Term premium, not policy, is driving.
- Prior close 2026-12-09 (finnhub, as-of 21:00 UTC): SPY 724.75 (+0.05%), QQQ 653.69 (+0.61%), IWM 272.44 (+0.72%), TLT 81.07 (+0.86%).
- TLT +0.86% on the day = the long end caught a bid into whatever is coming. Open TLT position (entry 80.3) now +0.96%.
- Risk tape is mildly risk-on at the index level with small caps leading (IWM +0.72% > QQQ +0.61% > SPY +0.05%) — which is against both the open IWM short (entry 270.5, now 272.44) and the ITB short.

## [06:08 ET] CALENDAR — dated catalysts inside 10 sessions (finnhub earnings calendar, fetched)
Source: scripts/market_data.py earnings --days 12 (finnhub)
- **2026-12-10 (today)**: CIEN bmo, COST amc, UEC bmo, SFIX amc, BIRK bmo, LOVE bmo, VRA bmo, PL amc
- **2026-12-14**: **ORCL amc** (EPS est 1.9338, rev est 21.75B) — the AI-capex read-through of the week
- **2026-12-15**: GIS, HEI amc, NDSN amc, TTC amc, WOR amc
- **2026-12-16**: **LEN amc** (EPS est 1.5028, rev 8.93B), **NKE amc**, **JBL bmo** (EPS 4.0907), ABM bmo, MLKN amc, FCEL amc
- **2026-12-17**: **MU amc**, **CAG**, ACN, CTAS, PAYX, KMX, FDS, SCHL, AVO
- **2026-12-18**: CCL amc, DRI, WGO
- TWO of these are open positions with the earnings INSIDE the horizon: **LEN (12-16 amc)** and **CAG (12-17)**. Both are currently underwater and CAG has `stop: None`. These are position-update decisions, not new ideas.
- **ITB short (opened 12-08, entry 93.5)** has its thesis resolved by LEN's 12-16 print — the largest homebuilder in the index reports inside the position's life. That is a dated catalyst for an existing position.

## [06:10 ET] CRYPTO — this is a bear market, not a dip
- BTC **$47,890** (-1.52% 24h), 24h vol $42.6B, mcap $964B — source: coingecko via market_data.py
- ETH **$1,467.23** (+1.33% 24h); SOL **$59.74** (-1.38%)
- CONTEXT THAT MATTERS: the awaiting-entry `/MBTZ6` SHORT @ 74,075 (published 2026-11-09) never filled because BTC went DOWN, not up — it is now 35% below that entry. A short that was right and unfillable. Do not re-pitch a short at 74k; the level is a month and 26k away and meaningless now.
- ETH outperforming BTC on the day is the only intra-crypto divergence visible.

## [06:10 ET] SOURCE FAILURE — `events "Fed"` returns noise
- Kalshi search for "Fed" returned 6 markets, all tennis/esports cross-category junk with null bids. No usable Fed decision market from that query. Retrying with explicit terms.

## [06:14 ET] THE DOMINANT STORY — AI-complex drawdown is already deep
Price history, source nasdaq via market_data.py history --days 120 (through 2026-12-09 close):
- **ORCL 99.35** — **-46.2% off its 184.58 range high**. ATR14 7.07 (**7.12%/day**). SMA20 109.91, SMA50 122.97. 30d avg dollar volume $3.9B. Range low 92.27 set 12-08. **Earnings 12-14 amc.**
- **MU 739.08** — -41.1% off a 1255 high, but **+34.8% off a 548.13 low** set ~10 sessions ago. ATR14 69.10 (**9.35%/day**). SMA20 705.37, SMA50 832.91. $26.8B/day. **Earnings 12-17 amc.**
- Both are 7–9% daily-range instruments right now. A 2.0-ATR swing stop on ORCL is 14.1 points (14% of the price) and on MU is 138 points. Any idea here has to be sized and stopped for that, or not published.
- This reframes the whole report: the index is flat-to-up (SPY +0.05%, QQQ +0.61%) while the two biggest AI-capex names are 41–46% off highs. The drawdown is **concentrated, not broad**.

## [06:14 ET] OPEN POSITIONS — price check vs prior_context (prior_context "last" is stale in places)
- **CAG 13.83** (12-09 close) vs prior_context's 14.23. Position entry 14.40 → now **-3.96%**, and 12-09 printed a new low at 13.60 against a 120d range low of 12.815. **stop is None.** Earnings 12-17. ATR 0.6004.
- **LEN 79.22** (12-09 close) vs prior_context's 76.32. Entry 79.50 → ~flat (-0.35%). ATR 3.07. SMA20 81.88, SMA50 81.90 — price is below both. Earnings 12-16 amc. Range 71.78–96.03.
- **ITB 94.55** (12-09 close) vs prior_context's 92.28. Short entry 93.50 → now **-1.12%** (against the position). ATR 2.46. Stop 99.07. LEN's 12-16 print is the event that resolves it.

## [06:08 ET] CLOCK CORRECTION
Real wall clock is ~06:08 ET, not the ~06:14 my earlier headers guessed. Timestamps above are overstated by ~6 min; findings and prices are unaffected (all fetched).

## [06:08 ET] POSITION UPDATE — HII — opened 2026-10-12, +17.5% (307.98 vs 262.00 entry)
- decision: **hold, raise stop 238.50 -> 288.00**. Target 324.81 unchanged.
- why: the original stop sat 25% below the market and 16% below the 50-day — it tested nothing. 288 is below both the 50-day (289.14) and the 2026-11-25 swing low (288.33). R:R recomputes to 2.42:1 at 3.25 ATR from entry.
- evidence: 4/4 earnings beats (last two +23.5%, +37.2%); bullish analyst share 61.1%, improving +2.3pp MoM. Insiders: 0 open-market buys, 2 sells — NOT claimed as support.
- action: captured via add_candidate.py. CONVICTION 3 (two distinct kinds: technical_level, positioning).
- note: no HII earnings inside the 12-day calendar window, so no dated_catalyst kind is available and the score stays 3.

## [06:11 ET] NEWS — ORCL: the AI-credit story, earnings 2026-12-14 amc
- 2026-12-04: ORCL **-9.4% to ~$97.5** on a WSJ report that **OpenAI finished November short of its internal revenue target**. No 8-K or earnings around the move — it was a customer-concentration repricing. — source: https://journalarta.com/en/2026/12/07/oracle-orcl-stock-tumbles-9-44-down-15-3-in-a-month/
- 2026-12-07 close **94.80**, intraday low **92.27** — lowest since May 2023. Down ~50% YTD. — source: https://www.trefis.com/stock/orcl/articles/631844/why-is-oracle-stock-falling/2026-12-07
- **Cantor Fitzgerald cut its target $284 -> $207, KEEPING overweight**, citing margin compression from elevated financing costs and **double-digit YoY decline in Q2 EPS**. — source: https://www.marketbeat.com/instant-alerts/price-oracle-nyse-orcl-stock-falls-27-on-analyst-downgrade-2026-12-07/
- Balance sheet is the actual thesis: **~$29B more spent on datacenters/equipment than the business generated in cash over the four quarters to August**, and **$156B total debt** at end-August. Outside estimates put **nearly half of signed-but-undelivered contracts (RPO) with OpenAI**. — source: https://www.gurufocus.com/news/9245125/oracle-stocks-fall-279-to-a-threeyear-low-on-a-120-billion-capex-warning
- A $120B capex warning is in the record too (same source), which is what turns this from a multiple story into a financing story.
- READ-THROUGH: this is not "AI sentiment". It is one lender-financed hyperscaler with a single dominant counterparty whose revenue just missed. The index is flat; the damage is concentrated.

## [06:14 ET] NEWS — MU: a live two-sided analyst fight into 2026-12-17 amc earnings
- **Bernstein cut MU to Market Perform 2026-12-07, PT $1,300 -> $760**, arguing DRAM/NAND prices peak within ~a year and conventional DRAM loses share to HBM in 2027. MU fell ~7-9% that day. — source: https://www.benzinga.com/analyst-stock-ratings/downgrades/26/12/63913807/micron-gets-cut-as-memory-boom-peaks-bernstein
- **Goldman upgraded MU to Buy 2026-12-09**; RBC says the DRAM upcycle runs 4-5 more quarters. — source: https://www.fxleaders.com/news/2026/12/09/micron-dram-upcycle-could-last-for-4-5-quarters-mu-stock-soars/
- **Samsung reportedly raised Q4 DRAM contract prices ~20%**; CEO Mehrotra has guided DRAM contract prices +10-15% sequentially in FQ1 and said supply stays constrained through 2028. — source: https://startupfortune.com/samsungs-reported-20-dram-price-hike-lands-as-bernsteins-micron-downgrade-rattles-memory-stocks/
- THE SHARPEST FACT: **the bear's own new target ($760) sits ABOVE the 2026-12-09 close of $739.08.** Bernstein is calling a cycle peak at a price above the market.
- Analyst data (finnhub): 4/4 beats (+2.6%, +17.3%, +27.3%, +17.4%); **bullish share 91.2% and DETERIORATING (-0.2pp)**. 91.2% bullish is crowded positioning and cuts AGAINST a long — recorded as the counter-argument, not as support.
- **Relative strength (computed): MU 1m +0.81% vs SMH -10.60% and SPY -3.71% — outperforming its own sector by +11.41pp over a month** and by +6.54pp over 6m. Leading a falling group.
- SOURCE FAILURES: `short MU` timed out (nasdaq ReadTimeout); `implied MU` returned HTTP 401 (yahoo-options unauthorized). **No short-interest and no options-implied move available this run** — so no idea today can cite what options price.

## [06:14 ET] MACRO ADDENDUM — the market has been falling for a month
- Computed 1m returns: **SPY -3.71%, SMH -10.60%**. Yesterday's green close (SPY +0.05%, QQQ +0.61%) is a bounce inside a down month, not strength. Any "risk-on" read from one session is wrong.

## [06:16 ET] SECTOR ROTATION — computed relative strength vs SPY (market_data.py relstrength)
| ETF | 1m | 3m | 6m | vs SPY 1m |
| --- | --- | --- | --- | --- |
| XLV | -2.40 | **+10.96** | **+20.26** | +1.31 |
| XLP | +0.55 | **+9.99** | +6.90 | +4.26 |
| XLE | +1.42 | -3.25 | +7.85 | +5.13 |
| XLU | -0.16 | +2.82 | -0.64 | +3.55 |
| XLF | -3.09 | -1.18 | +7.60 | +0.62 |
| **GLD** | **-7.07** | **-11.01** | **-5.84** | -3.36 |
- Leadership is **health care and staples** on 3-6m, energy on 1m. This is a defensive rotation, consistent with SPY -3.71% on the month.
- **CORRELATION CAP ALERT:** the book already holds XLV, ABT, PFE and CVS — four health-care longs. Health care is the leading sector but it is also already the book's largest single driver. **Do not add a fifth health-care long today**; strategy.md caps one driver at 3.
- **GOLD IS THE OUTLIER: GLD -11.01% over 3m and -7.07% over 1m, while the 10Y sits at 5.01%.** Gold falling in a high-term-premium tape is the one clean trend-break on the board, and there is already a `GLD SELL @ 406.77` awaiting entry from 2026-10-25 that never filled. Pulling levels next.

## [06:24 ET] SCHEMA CONSTRAINT FOUND — a profit-protecting stop cannot be expressed as a stop above entry
- `check_direction` (scripts/validate_report.py:106) FAILS a `buy` whose downside is >= entry. So the first HII capture (entry 262, stop 288) is invalid as written.
- But `apply_amendment` (scripts/publish_sheets.py:596) **ignores `entry` entirely for a filled position** and records only target + stop. So the correct way to amend a filled position's stop is to publish the entry as **today's reference price** and the new stop below it; the stored fill (262) is untouched.
- Re-capturing HII that way. candidates.jsonl is a log and synthesis takes the last entry per symbol, so the corrected line supersedes.
- HONEST CONSEQUENCE, stated rather than engineered around: at 307.98 with the 324.81 target only 5.5% away and a 2.0-ATR stop floor of 15.98 points, **HII's remaining reward-to-risk is 0.84:1 and cannot clear the 2.0 floor** without either a tighter stop (blocked by the ATR floor) or a target above the 334.53 range high (not defensible without a valuation case I have not done). Both of the dishonest exits are closed, which is the floor working.
- So HII is published as **hold-and-protect with thin remaining reward, flagged as such** — not as a buy. Expect the enforcer to demote it to the watchlist; that is the correct outcome and I am not reverse-engineering levels to avoid it.

## [06:28 ET] REJECTED — MU — 9.35% ATR makes every honest level combination fail a floor
Worked the arithmetic rather than eyeballing it:
- ATR14 = 69.10. A stock swing stop must clear 2.0 ATR = **138.2 points** from a 739.08 entry, so stop <= 600.9. The 2.5-ATR comfort level needs stop <= 566.4.
- Using stop 565 (below the 607.27 swing low, above the 548.13 capitulation low): risk = 174.08, i.e. **23.6% of the price**. Clearing 2.0:1 then demands target >= **1087**, which is +47% and 5 ATR away, with the all-time high at 1255 and the 50-day at 832.91. Not defensible as a weeks-horizon target.
- Tried it as `long_term` instead: a 2.5:1 floor against an honest bear case of 520 (below the 548.13 print) needs target >= **1287**, above the all-time high. Fails. Raising the bear case to 620 to make it work would be claiming a cyclical only falls 16% when its cycle rolls — dishonest.
- Tried a realistic target instead: target 850 (just reclaiming the 832.91 50-day) only clears 2.0:1 with a stop at 683.6, which is **0.80 ATR** and fails the stop floor outright.
- **All four routes fail, and the two that could be forced are exactly the two the floors exist to block.** MU is a genuinely interesting setup that this framework cannot size — it goes to the watchlist, not the report.
- Also against it: bullish analyst share is **91.2%** (crowded) and deteriorating, and the 12-09 close was **+11.1% in one session** (665.15 -> 739.08) on the Goldman upgrade, so entry at market is chasing an 11% day into a 12-17 binary print.

## [06:28 ET] LEVELS — ORCL — the one AI-complex name whose arithmetic does clear
- ATR14 7.07. Stop 82.50 => 14.50 from a 97.00 entry = **2.05 ATR**, clears the 2.0 stock-swing floor.
- Entry 97.00 inside a 92.27-100 zone; **92.27 is real fetched support** (the 2026-12-07 intraday low, the lowest print since May 2023).
- Target 129.50, just above the 122.97 50-day — a mean-reversion target, and **conservative against Cantor's $207 overweight target**.
- R:R = 32.50 / 14.50 = **2.24:1**. Break-even hit rate 30.9%.
- ACTION IS WAIT: earnings 12-14 amc is 2 sessions away and Cantor has already guided to a double-digit YoY EPS decline. Entering before the print is a coin flip on a $156B debt load and a customer that just missed. The condition to wait for goes in the catalyst.

## [06:20 ET] MACRO — THE DOMINANT FACT: THE FED HIKED YESTERDAY. This is a hiking cycle.
- **2026-12-09 FOMC raised the target range 25bp to 4.00-4.25%, unanimous 12-0.** Second hike of 2026. Chair is **Kevin Warsh**. — source: https://www.federalreserve.gov/monetarypolicy/files/monetary20261209a1.pdf
- Interest on reserve balances raised to **4.15%, effective 2026-12-10 (today)**. — same source
- Stated driver: **energy prices keeping inflation elevated**. — source: https://www.kiplinger.com/investing/live/december-fed-meeting-2026-updates-and-commentary
- **Median dot 4.6% by end-2027; markets price TWO MORE 25bp hikes in 2027.** — source: https://finance.yahoo.com/economy/live/fed-meeting-live-updates-federal-reserve-meets-for-final-interest-rate-decision-of-2026-with-dot-plot-in-focus-153511028.html
- EVERY LEVEL OF THE REPORT HAS TO BE RE-READ THROUGH THIS. A tightening Fed with an energy-inflation mandate explains the whole cross-section I measured independently:
  - 10Y **5.01%** vs fed funds now 4.00-4.25% — term premium AND policy both rising.
  - **GLD -11.01% 3m** — rising real rates, not a safe-haven bid. The gold short thesis was directionally right; the level is stale.
  - **XLE +5.13% vs SPY 1m** — energy is the inflation the Fed is responding to, so it is both the cause and the trade.
  - **XLV/XLP leading on 3-6m** — defensive rotation is the correct response to tightening.
  - **SMH -10.6% 1m, ORCL -46% off high** — long-duration growth de-rating into higher discount rates and tighter credit.
- BOOK IMPLICATIONS (what this fact changes about open positions):
  - **ITB short, IWM short: SUPPORTED.** Hiking into housing and small caps.
  - **LEN long: CONTRADICTED** — and it is the same driver as the ITB short, held in the opposite direction.
  - **TLT long (entry 80.30), XLU long: FIGHTING THE FED.** TLT is a duration long into a committee projecting 4.6% by end-2027 and a market pricing two more hikes.
  - **OXY long, XLE: SUPPORTED** by the stated policy driver.
- The 12-08 report already priced the hike correctly: it cited the 12-09 FOMC hike at **0.98 on Kalshi with 7.03M open interest**. So the hike itself was fully anticipated; the NEW information is the dot plot and the two-more-hikes path.

## [06:30 ET] REPO FINDING — the 2026-12-08 "EXIT IN FULL" on LEN never took effect, and the reason is mechanical
- `state/open_positions.json` shows LEN still **status open, position_size_pct 1.0**, `last_amended 2026-12-05`, target 96.03 / stop 71.78.
- The 12-08 report DID publish LEN with `position_size_pct: 0` and "EXIT IN FULL at the open today" in `catalyst.action`.
- Why it was dropped: `apply_amendment` (publish_sheets.py:596) builds `record` from **target and stop only** for a filled position, and returns False early when neither moved. The 12-08 republication used the SAME target 96.03 and stop 71.78, so it returned False — and `position_size_pct`/`conviction` are applied *after* that early return. **A size-0 exit with unchanged levels is silently a no-op.**
- CONSEQUENCE FOR TODAY: to make an exit register, a level must move. Today's LEN capture moves the stop 71.78 -> 73.05 (2.01 ATR, the tightest legal stop under the floor) so the exit instruction and a mechanical backstop both land.
- This is worth a test in `tests/` and is a real bug, not a research artifact. Flagging rather than fixing, since this phase must not edit pipeline code.

## [06:30 ET] POSITION UPDATE — LEN — opened 2026-11-13 @ 79.50, filled 2026-12-02, close 79.22
- decision: **EXIT IN FULL**, repeating the 12-08 call that did not register. Stop 71.78 -> 73.05 as backstop. Size -> 0.
- why: **0 of last 4 quarters beat** (-9.2%, -1.1%, -3.9%, -13.7%); sell-side **7.1% bullish** (13 sell, 2 strong sell); below SMA20 and SMA50; earnings 12-16 amc; and the 12-09 hike tightens the exact variable causing the misses.
- NOTE, stated deliberately: `win_probability` is 0.20 against a 26.9% break-even, so **this candidate will FAIL `check_expectancy` by design**. An exit recommendation is the claim that the target will not be reached — the validator agreeing the idea loses money at its own numbers IS the argument. Do not read that flag as a malformed candidate.
- CONVICTION 5 (four distinct kinds: dated_catalyst, positioning, technical_level, primary_document).

## [06:30 ET] BOOK RISK — the housing exposure is held in BOTH directions
- Long LEN (entry 79.50, size 1.0) and short ITB (entry 93.50, size 1.5) are the **same driver, opposite sides**, and LEN is a top-weight ITB constituent. They partially cancel, so the book was paying two spreads for a muted net view.
- Resolved in the direction the evidence supports: **close LEN, keep the ITB short.** LEN's 0/4 miss streak and 7.1% bullish street are the bearish housing evidence, and the ITB short is the position that expresses it.
- ITB stored levels (target 82.08, stop 99.07) are already correct — stop is 2.27 ATR, R:R 2.05:1 — so ITB is **held at unchanged levels and deliberately NOT re-pitched**: `apply_amendment` records nothing for an unchanged republication, and repeating it would just be the report talking to itself.

## [06:21 ET] SOURCE FAILURE — event contracts are unavailable this run, so there is no event-contract idea
- `market_data.py events` returned **count 0** for every economic query tried: "Fed rate hike 2027", "FOMC", "CPI inflation", "recession", "KXFEDDECISION", "FEDDECISION-27", "fed decision", "rate". `ok: true` each time with an empty market list — a working call with no results, not a transport error.
- The only query that returned anything was "Fed" (6 markets), all tennis/esports cross-category junk with null bids.
- The 12-08 run DID price KXFEDDECISION-26DEC at 0.98 with 7.03M open interest, so this is a regression in the search path or a Kalshi-side change, not a permanent absence.
- CONSEQUENCE, stated rather than papered over: **no event-contract candidate today.** Event contracts are a wanted category and this is a coverage gap, not a judgement that nothing was mispriced. I will not guess a probability for a market whose price I could not fetch.
- HOUSEKEEPING for the awaiting-entry list: the **December FOMC resolved on 2026-12-09**, so `KXFEDDECISION-26DEC-H0 YES @ 10` (published 11-21) and `KXFEDDECISION-26DEC-H26 YES @ 5` (published 11-29) are decided by yesterday's 25bp hike and are dead entries, not live setups. H0 (no change) resolved NO.

## [06:21 ET] POSITION UPDATE — TLT — opened 2026-11-04 @ 80.30, close 81.07, +0.96%
- decision: **HOLD at unchanged levels. Deliberately NOT re-pitched.**
- Levels check out: stop 78.60 is 2.02 ATR from entry (ETF floor 1.8), R:R (84.30-80.30)/1.70 = 2.35:1. Price is above SMA20 (80.57) and SMA50 (80.18).
- The genuine tension, recorded rather than resolved: this is a long-duration long into a Fed that **hiked yesterday**, says "inflation remains elevated", projects 4.6% by end-2027, with two more hikes priced for 2027. On the face of it the position fights the Fed.
- The tape says otherwise, and the mechanism is coherent: **TLT rose +0.86% ON the hike day.** With the 10Y at 5.01% only 18bp above the 2Y at 4.83%, the front end is already pricing ~70bp of further hikes while the long end prices the growth damage. A Fed tightening into a +0.14 curve inverts it, and that is historically kind to the long end, not hostile.
- So the evidence is genuinely two-sided and I am not claiming an edge I cannot defend. TLT has also been recommended **4x in the last 10 days** — the repetition guard applies, and an unchanged republication records nothing in `apply_amendment` anyway. Holding and saying so is the honest action.

## [06:21 ET] POSITION UPDATE — XLU — opened 2026-11-02 @ 43.30, close 43.72, +0.97%
- decision: **HOLD at unchanged levels, not re-pitched.** Stop 41.80 is 2.54 ATR from entry (clears the 1.8 ETF floor and the 2.25 comfort level); R:R (46.60-43.30)/1.50 = 2.20:1.
- Rate-sensitive into a hiking Fed, but flat on every window measured (1m -0.16%, 3m +2.82%, 6m -0.64%) and sitting on its 20-day (43.76) with the 50-day (42.75) below. Nothing changed today that justifies touching it.

## [06:21 ET] SOURCE FAILURE — no futures prices available, so no futures candidate today
- `quote GC=F`, `MGC=F`, `ES=F` all returned `ok: false` (yahoo 429 across the run; finnhub does not serve these). The `macro` call's `es_futures`, `nq_futures`, `gold` and `wti_crude` legs failed for the same reason.
- CONSEQUENCE: **no `Robinhood Derivatives` idea today, and no gold short.** universe.md prefers a futures contract for exactly the two bearish views the macro supports (gold short on rising real rates, index short), and I will not state a contract price I could not fetch. This is a data gap, not a view that futures were unattractive.
- A gold short was the thesis-consistent trade (GLD -11.01% 3m into a hiking Fed) and is blocked twice over: no /MGC price, and GLD itself closed **+2.35% on 2026-12-09 after a +12.3% bounce off its 313.96 low**, so the stale `GLD SELL @ 406.77` awaiting-entry level is 15% above the market and dead.

## [06:21 ET] REJECTED — GLD short — thesis intact, level stale, instrument unavailable
Right idea a month ago, not a trade today: 352.71 close, +2.35% on the day, +12.3% off the 313.96 low, below the 361.63 50-day. Shorting a 12% two-week bounce needs the entry at resistance and I have no futures price to do it properly. Drop the 406.77 entry from the awaiting list.

## [06:21 ET] REJECTED — XLP long — leading sector, no room left in it
Staples are the 3m leader (+9.99%) and thesis-consistent with tightening, but XLP closed 91.39, only **-2.52% off its 93.75 range high**, with ATR 1.4381. A floor-compliant ETF stop (1.8 ATR = 2.59, so stop 88.30 below the 88.56 50-day) needs a target of **97.57+ to clear 2:1 — 4% above the all-time range high**. Buying 2.5% off the high and requiring a new high to make the arithmetic work is the reverse-engineering the floor exists to stop. No trade.

## [06:21 ET] REJECTED — XLE long — real relative strength, marginal arithmetic
XLE 62.82, +5.13% vs SPY on 1m and the best 1m sector reading on the board. But it sits **below its 50-day (64.44)**, 3m return is -3.25%, and the best honest construction (stop 60.40 under the 59.63 swing low = 2.14 ATR, target 67.70 above the 50-day) is **exactly 2.02:1** — at the floor, not clear of it. Worse, the "policy is responding to energy inflation" leg of the thesis comes from press commentary and **NOT from the FOMC statement, which I read and which does not mention energy at all**. With one energy long already open (OXY) I am not adding a floor-scraping second on a narrative I cannot source to a primary document. Watchlist.

## [06:21 ET] POSITION UPDATE — IWM short — opened 2026-11-18 @ 270.50, close 272.44, +0.0%
- decision: **HOLD at unchanged levels, not re-pitched.** Levels verified sound: stop 284.50 is **2.61 ATR** from entry (ETF floor 1.8, comfort 2.25 — clears both); R:R (270.50-238.69)/14.00 = **2.27:1**.
- Thesis strengthened by yesterday: shorting small caps into a Fed that hiked to 4.00-4.25% with two more hikes priced for 2027 is the most policy-consistent position in the book. IWM is below its 50-day (275.56) and sitting on its 20-day (272.03).
- Flagged honestly: the 238.69 target is **7% BELOW the 256.32 150-day low**, so it requires a new low rather than a return to one. The levels pass, but that target needs a genuine risk-off event, not just drift.
- Also: IWM recommended 2x in 10 days, and universe.md prefers **/M2K** over IWM for a short (IWM shorting needs margin). Switching instrument mid-position is not an amendment, so the note is for the next fresh small-cap short rather than for this position.

## [06:27 ET] POSITION UPDATE — ADBE — THE DAY'S MOST IMPORTANT ACTION. Opened 2026-12-02 @ 218.00, stop None
- **ADBE reported fiscal Q4 2026 last night (2026-12-09 amc) and the position's own catalyst resolved against it.**
- Fetched: regular-session close **208.10, -5.66%** (prev close 220.58, range 206.65-218.55). ATR14 8.9325 (4.29%). SMA20 227.12, SMA50 238.41. Range 190.12-294.53, **-29.35% off high**.
- News-sourced after-hours: **~194.00-195.21, a further -6.19% to -6.78%** — so the gap continued below the fetched close. Reported as after-hours, NOT as a close.
- The print: revenue $6,866M (+11% YoY) BEAT ~$6.83B; non-GAAP EPS $6.38 BEAT ~$6.33; GAAP EPS $4.80. But **total ARR $28.10B grew 9.5% against the company's own 10.2% target — a miss on the only metric that matters for a subscription business.** FY2027 guide: non-GAAP EPS $28.00-28.20, revenue $27.90-28.10B. — source: https://www.adobe.com/cc-shared/assets/investor-relations/pdfs/90216202/ay5t34tarergf.pdf
- decision: **EXIT IN FULL.** Target 331.10 -> 227.00 (the 20-day; 331.10 is +59% from spot and is an anchor, not a forecast). **Stop installed at 189.50**, just below the 190.12 52-week low, 2.08 ATR. Size -> 0.
- why this matters most: ADBE was **published 5x in 10 days — the single most-repeated symbol in the book — and was carrying `stop: None`.** prior_context flagged the repetition as an anchoring warning; the print is the concrete information that resolves it. An unstopped position 29% off its high that just gapped twice is the largest uncontrolled risk remaining after CAG.
- NOTE, same as LEN and deliberate: with an honest 227.00 target this is **1.02:1 and `check_risk_reward` will FAIL it**, and expectancy fails too. For an exit recommendation that failure IS the finding — the arithmetic saying the position does not pay is the reason to be out. Do not read it as a malformed candidate.
- Both level changes (target AND stop) move, so `apply_amendment` will register this one and the size-0 will actually take effect — unlike the LEN no-op of 12-08.
- CONVICTION 5 (four distinct kinds: dated_catalyst, primary_document, technical_level, positioning).

## [06:28 ET] MACRO — **NOVEMBER CPI RELEASES TODAY, 2026-12-10 08:30 ET.** The day's dominant dated event.
- Confirmed release time **08:30 ET today**. — source: https://nowflation.com/cpi-release-dates
- Consensus: **headline -0.1% m/m** (range -0.1% to 0.0%), **core +0.2% m/m** — but **Dow Jones consensus is +0.3%**, so the street does not agree on core, which is exactly where the surprise lives. — source: https://www.cnbc.com/2026/12/09/cpi-inflation-november-2026.html
- **Headline ~3.7% y/y, core ~2.9% y/y.** Goldman has core at ~0.16% m/m; Wells Fargo has headline at ~-0.21% m/m. — sources: https://marketintellabs.com/research/november-cpi-preview-expectations , https://kucoin.com/news/flash/u-s-november-cpi-data-to-be-released-on-dec-10-market-awaits-inflation-trend
- Independent confirmation of the hike: this source also records the 12-08/09 FOMC as a **25bp hike to 4.00-4.25%** — a second source agreeing with the primary statement I read. — source: https://tldrdailynews.com/news/business/economy/november-cpi-report-set-for-release-thursday-amid-mixed-inflation-expectations-hjwxglbr5
- Index futures were reported **lower ahead of the print**. — source: https://www.benzinga.com/markets/equities/26/12/64023892/stock-market-today-dow-jones-sp-500-futures-fall-ahead-of-cpi-report-avgo-adbe-mtn-resorts-in-focus
- **THIS GOVERNS EVERY ENTRY IN TODAY'S REPORT: nothing should be executed before 08:30 ET.** A 6am pre-open level set 2 hours ahead of a CPI print is a level, not an entry. The ORCL idea is already marked wait; every other action here is an exit or a stop, which are the only things that should be done at the open regardless of the print.

## [06:28 ET] CORRECTION to my 06:20 macro note — the "energy drove the hike" claim does not hold
- I recorded press commentary (Kiplinger) attributing the hike to "energy prices keeping inflation elevated". **Two fetched facts contradict it:** (1) I read the FOMC statement and it **does not mention energy at all**; (2) today's CPI consensus expects headline **-0.1% m/m driven by LOWER energy prices**.
- So energy is a *disinflationary* contributor this month, not the cause of the hike. The hike is better explained by **core at ~2.9% y/y** and the statement's bare "Inflation remains elevated".
- This strengthens the XLE rejection logged at 06:21: the policy leg of that thesis was the weakest part and it is now actively contradicted. Keeping XLE off the report, not on the watchlist as an energy-inflation play.

## [06:28 ET] NEWS — AVGO beat and RAISED its AI outlook, which cuts against my own ORCL framing
- **AVGO beat Q4 on earnings and revenue and raised its AI revenue outlook; +1.55% premarket.** — source: https://www.benzinga.com/markets/equities/26/12/64023892/stock-market-today-dow-jones-sp-500-futures-fall-ahead-of-cpi-report-avgo-adbe-mtn-resorts-in-focus
- Recorded against myself: I characterised the AI complex as de-rating on a financing/demand problem (ORCL -46%, SMH -10.6% 1m). AVGO raising AI guidance says **the demand leg is intact and the problem is specific to ORCL's balance sheet and its OpenAI concentration** — which is the narrower claim my ORCL thesis actually makes, so the thesis survives, but the broader "AI capex is rolling over" reading does not and I am not relying on it.
- NVDA filed its 10-Q warning of **material export control penalties**; +0.5% premarket. Noted, not traded — a filed risk disclosure is not a dated catalyst.

## [06:31 ET] NEW IDEA — AVGO — the beat-and-raise that refutes the tape's own thesis
- Reported 2026-12-09 amc. Verified figures: revenue **$35.44B, +97% YoY** (from $18B) vs $34.88B expected; adj EPS **$3.91** vs $3.81; **AI semiconductor revenue $22.3B, +245% YoY** vs $21.3B expected, ~63% of total; **Q1 FY2027 revenue guided $38.7B (~+100%) vs a $37.2B street**, AI chips $26B; **FY2027 AI revenue guidance RAISED to $125B from $115B**. GAAP EPS $3.22 vs $3.91 non-GAAP. — source: https://www.cnbc.com/2026/12/09/broadcom-avgo-q4-2026-earnings-report.html
- **Shares rose only ~4% in extended trading**, after falling four straight months and more than a third from the June record. The muted reaction to a guidance raise of this size is the opportunity and also the warning.
- Fetched levels: close **316.37**, SMA20 328.55, SMA50 335.03, ATR14 18.9921 (**6.00%**), range 278.00-495.00, **-36.09% off high**, $9.45B/day dollar volume.
- Relative strength: **+9.63pp vs SMH on 1m, +9.90pp on 3m, +8.69pp on 6m** — outperforming its own sector on every window.
- LEVELS: entry 324.00 (zone 316-332, ABOVE the 316.37 close — a breakout-style entry justified by the after-hours move, not a reflex discount), stop **282.00** (below the 300.75 swing low of 12-04, just above the 278.00 range low) = **2.21 ATR**, target **412.00** = R:R **2.10:1**, 4.63 ATR (inside the 6.0 guide), 17% BELOW the 495 high rather than a new high.
- CONVICTION 5 (four distinct kinds: primary_document, positioning, technical_level, counter_argument_answered).
- Stated against myself in `counter_argument`: I cannot explain why a $10B guidance raise only moved the stock 4%, which is why the position scales in half-and-half rather than entering full.
- Crowding flagged in `key_risk`: 93.0% bullish sell-side. There is no pessimism left to convert and it fell 36% anyway.
- **Entry is gated on 08:30 ET CPI** — a hawkish core print hits every long-duration semi name regardless of this guidance.

## [06:31 ET] CORRELATION CHECK on today's captures
- AI/semis driver: **ORCL (wait) + AVGO (new)** = 2. Under the 3 cap. They are also opposed in character — ORCL is a balance-sheet wait, AVGO a guidance-raise long — so this is not one bet twice.
- Housing driver: **LEN (exit) + ITB (hold, not re-pitched)** = net 1 directional short after the LEN exit. Resolved, see 06:30.
- Staples: **CAG (fix+hold) + KHC (untouched)** = 2. Under the cap.
- Health care: 4 already open (XLV, ABT, PFE, CVS) — **AT/OVER the cap, so nothing added.** Explicitly declined to add a fifth despite XLV being the 3m/6m sector leader.
- Rates/duration: TLT + XLU held unchanged, IWM short held unchanged. Nothing added.

## [06:33 ET] OPEN POSITION SWEEP — the remaining 11, all checked against fetched 2026-12-09 closes
Discharging the obligation to decide on every open position, not just the interesting ones. Prices fetched, room-to-stop computed:
| Sym | Close | Day | vs entry | Room to stop | Decision |
| --- | --- | --- | --- | --- | --- |
| PFE | 28.37 | -1.25% | +2.79% | +7.46% | hold, unchanged |
| KHC | 24.63 | -2.80% | +7.09% | +16.18% | hold, unchanged |
| OXY | 54.40 | -0.04% | +0.74% | +8.47% | hold, unchanged |
| ABT | 105.08 | -2.41% | +2.02% | +8.55% | hold, unchanged |
| RTX | 205.62 | +1.00% | +3.33% | +10.55% | hold, unchanged |
| CVS | 83.76 | +0.54% | +4.70% | +17.15% | hold, unchanged |
| XLV | 183.81 | -0.70% | -0.10% | **+4.44%** | hold — least room in the book, watch |
| HUN | 9.00 | +3.21% | +0.00% | +11.25% | hold; stop 8.09 is 2.29 ATR, valid |
| DKS | 139.67 | -1.28% | -3.34% | +8.27% | hold, unchanged |
| VZ | 48.40 | -1.28% | +5.22% | +10.38% | hold, unchanged |
- **None is near its stop and none has earnings inside the next 10 sessions** — I checked the fetched calendar and the only open positions reporting by 12-19 are LEN (12-16) and CAG (12-17), both handled above.
- **The two positions carrying `stop: None` were CAG and ADBE. Both are fixed today.** No open position is now unstopped.
- Health care sold off yesterday as a group (ABT -2.41%, PFE -1.25%, KHC -2.80%), consistent with XLV -2.40% on 1m. Nothing position-specific.
- HUN is -44.05% off its 16.085 high with $23.6M/day dollar volume — thin but far above the $500K floor, and it bounced +3.21% back to exactly the 9.00 entry. No action.
- Deliberately NOT re-pitching any of these: `apply_amendment` records nothing for an unchanged republication, so re-publishing them would be the report repeating itself.

## [06:33 ET] COVERAGE GAP — small and micro caps got no dedicated pass
CLAUDE.md asks this report to hunt below the mega-cap tier and today it did not. Stating it rather than back-filling: the research budget went to (a) the FOMC hike nobody had priced into the book, (b) the ADBE print that landed on an unstopped position overnight, and (c) the AVGO guidance raise. Those were the right calls on value, but the asymmetric lane is uncovered today. **I am not manufacturing a conviction-2 micro cap in the last ten minutes** — that lane is 0/7 with an average -10.1% in the track record, and a rushed one would be exactly the failure mode. UEC (uranium) and CIEN (optical) both report bmo today and would have been the places to look.

## [06:35 ET] SELF-CHECK — ran the real validator functions against every captured candidate
Imported `scripts/validate_report.py` and ran check_direction, check_risk_reward, check_stop_distance, check_target_feasibility, check_expectancy, check_conviction_evidence, check_conviction_and_size, check_entry_vs_live and check_instrument_choice on each. Results, so the red team starts from a known state:
| Sym | RR | Failures | Intended? |
| --- | --- | --- | --- |
| AVGO | 2.10 | none (stop_distance WARN only) | — |
| ORCL | 2.24 | none (stop_distance WARN only) | — |
| CAG | 2.01 | none (stop_distance WARN only) | — |
| LEN | 2.72 | FAIL expectancy | **YES — it is an exit** |
| ADBE | 1.02 | FAIL risk_reward, FAIL expectancy | **YES — it is an exit** |
| HII | 0.84 | FAIL risk_reward | **YES — it is a hold, not a buy** |
- **Every `check_conviction_evidence` passed**, so the conviction scores match the distinct-evidence-kind counts and nothing is inflated.
- **No `win_probability` claims more than +20pp of edge** over its break-even: CAG +4.8pp, ORCL +11.1pp, AVGO +12.7pp, HII +0.7pp. The two exits are negative by design.
- The three FAILs are the three position-management recommendations, and in all three cases the failing arithmetic IS the message. Phases 2c/2d should read them as such and NOT "fix" them by widening targets.

### Criticism of my own work, recorded rather than hidden
**Five of six ideas sit between 2.01 and 2.30 ATR on stop distance — all WARN, all just over the 2.0 floor and all under the 2.5 level where this report's stop-outs historically clustered.** That is a pattern, and it is the mild form of the exact behaviour CLAUDE.md warns about: I set each stop near the minimum that still let the reward-to-risk clear, rather than at the distance the instrument deserves.
I checked whether each could be widened to 2.5 ATR and kept its floor:
- **CAG: cannot.** A 2.5-ATR stop (12.33) forces a target above the 16.735 range high. Left as is.
- **ORCL: could** (stop 79.33), but only by cutting R:R 2.24 -> 2.01 and pushing the target to 5.02 ATR. Judged a worse balance; left as is.
- **AVGO: could** (stop 277.00, below the 278.00 range low, 2.47 ATR), but it forces the target to 420 to hold 2:1. I left the 282/412 construction, which I think is the better trade, but **277 is the structurally better stop because 282 sits ABOVE the 150-day low and would be swept by a sweep of that low.** This is the single change I would most want the red team to consider.

## [06:32 ET] AMENDMENT REGISTRATION VERIFIED against state/open_positions.json
Checked every position action against what is actually stored, because the 12-08 LEN exit was lost to a silent no-op:
| Sym | stored (target, stop, size) | published | registers? |
| --- | --- | --- | --- |
| HII | (324.81, 238.5, 3) | (324.81, **288.0**, 3) | YES — stop moves |
| LEN | (96.03, 71.78, 1.0) | (96.03, **73.05**, **0**) | YES — stop moves, so size-0 lands |
| CAG | (19.48, **None**, 4) | (**16.60**, **12.45**, **2**) | YES — both move |
| ADBE | (331.1, **None**, 2.5) | (**227.0**, **189.5**, **0**) | YES — both move |
All four move at least one level, so `apply_amendment` will record them and the size changes will take effect. **Neither of today's two exits repeats the 12-08 failure.**

## [06:33 ET] RESEARCH COMPLETE
- **candidates: 8 lines, 6 unique symbols** (HII and AVGO each captured twice; synthesis takes the last entry per symbol).
  - **AVGO** — buy, conviction 5, NEW. The headline idea: beat-and-raise, FY27 AI guidance $115B -> $125B, stock 36% off its high. entry 324 / stop 277 / target 420, R:R 2.04, stop 2.47 ATR.
  - **ORCL** — buy, conviction 4, NEW but **WAIT for the 12-14 print**. entry 97 / stop 82.50 / target 129.50, R:R 2.24.
  - **ADBE** — **EXIT IN FULL**, conviction 5. Reported last night, ARR growth 9.5% vs a 10.2% target, gapped to ~194 after hours on a position with no stop. The day's most important action.
  - **LEN** — **EXIT IN FULL**, conviction 5. 0/4 beats, 7.1% bullish street, earnings 12-16. Repeats a 12-08 exit that was silently lost.
  - **CAG** — hold but **install the missing stop** at 12.45 and halve size 4% -> 2%; target cut 19.48 -> 16.60. Conviction 5.
  - **HII** — **hold and raise the stop** 238.50 -> 288.00. Conviction 3. Explicitly NOT a buy at 307.98 (0.84:1).
- **Shape of today: deliberately lopsided toward position management — 4 of 6 ideas are actions on existing positions, and 2 are new.** That is not thinness, it is what the overnight tape demanded: a Fed hike nobody in the book was positioned for, two earnings prints that landed on open positions (ADBE, and LEN/CAG upcoming), and two positions carrying no stop at all. Fixing an unstopped position 29% off its high is worth more than a seventh new idea. No filler was added to pad the count.
- **Horizon skew: all six are `swing`. No intraday and no long_term today**, and neither was suppressed for balance — intraday was impossible to specify honestly 2 hours ahead of an 8:30 CPI print with no index futures prices available, and the two long_term candidates I worked (MU, CAG-as-long_term) both failed the 2.5:1 floor against an honest bear case. See the MU rejection at 06:28.
- **coverage gaps:**
  - **Event contracts: none. `market_data.py events` returned count 0 for every economic query.** A wanted category, lost to a source failure, not to judgement.
  - **Futures: none. No futures price was obtainable** (`GC=F`, `MGC=F`, `ES=F` all failed; yahoo 429 all run). This also killed the thesis-consistent gold short.
  - **Crypto: no idea.** BTC $47,890 / ETH $1,467 / SOL $59.74 fetched, but no dated catalyst or level work done — the budget went to the FOMC and the two prints.
  - **Small and micro caps: no dedicated pass.** Stated at 06:33 rather than back-filled with a rushed lottery ticket; that lane is 0/7 and -10.1% average in the record.
  - No VIX, no DXY, no index level, no WTI, no short interest (nasdaq timeout), no options-implied move (yahoo-options 401) anywhere this run.
- **sources that failed:** yahoo finance (HTTP 429, entire run — killed spx/ndx/dow/russell2000/vix/es/nq/dxy/us10y/gold/wti), yahoo-options (HTTP 401 — `implied` unusable), nasdaq short interest (ReadTimeout), Kalshi economic markets via `events` (ok:true, count 0), investors.broadcom.com (HTTP 403 on WebFetch), the FOMC statement PDF (unparseable binary — recovered via the HTML press release).
- **sources that carried the run:** finnhub (quotes, earnings calendar, analyst trend, insider transactions), nasdaq (price history/ATR/SMA), FRED (rates), coingecko (crypto), federalreserve.gov HTML press release (primary FOMC statement), CNBC (AVGO figures).
- **one correction made against myself:** the 06:20 note attributed the Fed hike to energy-price inflation on press commentary. I read the FOMC statement — it does not mention energy — and today's CPI consensus expects headline **-0.1% m/m because energy FELL**. Corrected at 06:28, and it strengthened the XLE rejection rather than changing a published idea.
- **governing caveat for the whole report: November CPI prints at 08:30 ET today.** Every entry here is gated on it. The two exits and the two stop installations are the only actions that should be taken at the open regardless of the print.

## [06:35 ET] ADDENDUM — used the remaining budget on the rate-sensitive consumer lane. Went looking for a short, found a long.
Hypothesis tested: a Fed that hiked to 4.00-4.25% with two more priced should hurt financed big-ticket consumer purchases, so KMX (used autos) and WGO (RVs) should be shorts into their 12-17 and 12-18 prints.

## [06:35 ET] REJECTED — KMX short — the base rate destroys the thesis
KMX has beaten consensus EPS in **4 of 4 quarters by +56.1%, +32.4%, +46.8% and +34.5%**, and analyst revisions are IMPROVING (+1.2pp). Shorting a serial 30-56% beater into its own print on a macro view is how a correct macro call loses money. Thesis abandoned, not softened.

## [06:35 ET] REJECTED — WGO — thin and directionless
WGO 28.92, ATR 1.2785 (4.42%), **below SMA20 (30.95) but above SMA50 (28.78)** — no trend to trade either way — and 30d dollar volume is only **$18.3M/day**, so a short carries squeeze and borrow risk disproportionate to the view. Earnings 12-18. No trade.

## [06:35 ET] NEW IDEA — KMX long — the inverse of what I went looking for
- Fetched: close **50.77**, ATR14 1.9836 (3.91%), SMA20 51.068, SMA50 52.5084, range **35.17-65.28**, -22.23% off high, **+44.36% off low**, $112.6M/day dollar volume.
- **4/4 beats at +56.1%, +32.4%, +46.8%, +34.5%** — the strongest beat record of anything I looked at today, including AVGO.
- Sell-side only **29.2% bullish and improving +1.2pp** — the opposite of AVGO's 93.0% crowding problem. There is pessimism here left to convert.
- Earnings **12-17**, confirmed on the fetched calendar.
- LEVELS: entry 50.77, stop **46.50** (below the 48.76 swing low of 12-04) = **2.15 ATR**, target **59.50** (-8.9% below the 65.28 high) = R:R **2.04:1**, target 4.40 ATR.
- **THE CONTRADICTION I AM NOT HIDING:** the book is short ITB and short IWM, both bets that rate sensitivity hurts. A KMX long is the other side of that driver. The defence — that used vehicles are a *substitute* that can gain when new big-ticket purchases become unaffordable — is plausible and **I did not verify it**, so it goes in the counter_argument as an open question rather than as evidence. This is the same long/short-same-driver problem I resolved against LEN this morning, and a reader is entitled to see that I noticed it in my own idea too.
- Also noted: like AVGO, KMX sits BELOW both its moving averages despite the beats. **Good results are not being rewarded in this tape** — a pattern across both of today's new longs, and the main reason both are sized at 2-3% rather than higher.

## [06:36 ET] CRYPTO — examined properly and rejected, which is better than leaving it a gap
`history BTC-USD` and `ETH-USD` both FAILED, but **IBIT** (iShares Bitcoin Trust, Robinhood-tradeable as an ETF) gave real levels and is the honest proxy:
- IBIT close **28.37**, ATR14 1.9628 (**6.92%**), SMA20 33.72, SMA50 40.98, range 26.05-49.39, **-42.56% off high**, +8.91% off the 26.05 low, $2.07B/day.
- The last 5 sessions: ~34 -> 26.05 -> 28.37. **Bitcoin fell roughly 25% in a week** (coingecko: BTC $47,890) and is bouncing off the low.

## [06:36 ET] REJECTED — IBIT long — only works on the most flattering asset-class classification
- As an `etf` (1.8 ATR floor): stop 24.80 below the 26.05 range low is **1.82 ATR** — it clears by 0.02 ATR. Target 35.60 gives R:R 2.02:1.
- As `crypto` (2.5 ATR floor, which is what the risk actually is — IBIT gaps on weekend bitcoin moves it cannot trade through): stop must go to 23.46, risk 4.91, and 2:1 then needs **38.19**, a +35% move near the 40.98 50-day. Fails.
- So the idea exists only if I classify a bitcoin instrument as a basket that "cannot gap on one company's news", which is precisely the wrong reading of why that factor is 1.25.
- On top of that: **no catalyst**, the SMA20 is 19% above the price, and buying crypto beta into a Fed that hiked with two more hikes priced is macro-inconsistent. Evidence would be one kind (technical_level) = **conviction 2**, a bucket that is **0/7 with -10.1% average** in this report's record.
- No trade. Logged so the gap reads as examined-and-declined rather than unreached.

## [06:36 ET] FINAL COUNT — supersedes the 06:33 RESEARCH COMPLETE count
- **candidates.jsonl: 9 lines, 7 unique symbols.** HII and AVGO were each captured twice (corrected versions); synthesis takes the last entry per symbol.
- **3 new ideas: AVGO (conv 5), KMX (conv 4), ORCL (conv 4, marked WAIT).**
- **4 position actions: ADBE EXIT, LEN EXIT, CAG install-stop-and-halve, HII raise-stop-and-hold.**
- Final validator state, re-run against all nine lines:
  - Clean (stop_distance WARN only): **CAG 2.01, ORCL 2.24, AVGO 2.04, KMX 2.04**
  - Intentional failures: **HII** (RR 0.84 — a hold, not a buy), **LEN** (expectancy — an exit), **ADBE** (RR 1.02 + expectancy — an exit)
  - **check_conviction_evidence passes on all seven**, so no conviction score is inflated above its distinct-evidence-kind count.
  - **No win_probability claims more than +20pp of edge.** Largest is AVGO at +9.4pp over its 32.9% break-even.
- Both exits move a level, so neither repeats the silent no-op that lost the 12-08 LEN exit.
