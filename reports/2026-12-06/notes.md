# Research log — 2026-12-06

## [06:01 ET] SETUP
- Sunday run. US equities and futures (equity index) closed; crypto 24/7, event contracts open.
- Per config/strategy.md weekend rules: shift toward crypto + event contracts for actionable entries;
  treat equities as week-ahead prep with entries for the next open (Mon 2026-12-07).
- Prior context read. Headline numbers that set today's bar:
  - 48 closed of 81 tracked, 5/48 hit target (10%), avg -5.9%. The book is badly long-skewed.
  - stock: 2/34 (6%), avg -7.5% (n=50) — the single worst bucket and the largest. Raise the bar on
    long single-name equity today.
  - etf: 3/14 (21%), avg -1.9% — the least bad bucket.
  - conviction 2: 0/7, avg -10.1%. conviction 4: 2/10, avg -1.4%. Evidence depth is doing real work.
  - long_term 0/5 avg -16.3% (n=7) — but n=7 is noise; note rather than over-fit.
  - 20 open positions, 19 of them long. That is a concentrated bet on one thing: risk-on US equity.
- Working conclusion before any research: today should favour (a) position management on the 20 open
  rows, (b) crypto/event ideas that are actionable on a Sunday, (c) hedges or shorts rather than a
  21st long. Do not add a long single-name equity unless the evidence is 3+ kinds.

## [06:05 ET] CRYPTO TAPE — deep bear market, source: coingecko via market_data.py crypto
- BTC $44,991 (+2.18% 24h), mcap $905B, 24h vol $64.1B
- ETH $1,413.60 (+1.22%), mcap $172.8B
- SOL $59.92 (+5.86%)
- DOGE $0.04663 (+3.75%)
- XRP $0.74986 (+0.50%)
- ADA $0.124608 (+3.40%)
- AVAX $5.52 (+1.79%), LINK $7.47 (+0.45%), LTC $33.11 (-1.25%)
- Read: this is a severe crypto winter, not a dip. The `/MBTZ6` SHORT @ 74,075 published 2026-11-09
  is still listed as awaiting entry — i.e. BTC never traded back up to it and instead fell ~39% to
  $45k. The directional call was right and the entry was above the market, so it earned nothing.
  That is the pullback/breakout entry-placement problem from config/strategy.md in its mirror image:
  a short entry placed above the market only fills if the trade first goes against you.
- Implication for today: a fresh BTC short at $45k is chasing a 39% decline. Any crypto idea needs
  to be either (a) a long at a defensible level with a wide stop, or (b) left alone. Note that SOL
  +5.9% leads on the 24h bounce.

## [06:08 ET] CALENDAR — earnings next 12 sessions, source: finnhub via market_data.py earnings --days 12
208 events. The dated ones that matter here:

Open positions reporting inside the window (these are position-management decisions, not new ideas):
- `ADBE` Wed 2026-12-09 AMC, est EPS 6.4551 — position opened 2026-12-02 @ 218.0, last 218.60, no stop
- `LULU` Wed 2026-12-09 AMC, est EPS 1.1296 — position opened 2026-11-25 @ 106.05, last 102.56 (-3.3%)
- `LEN` Wed 2026-12-16 AMC, est EPS 1.5028 — position opened 2026-11-13 @ 79.50, last 79.67
- `CAG` Thu 2026-12-17, est EPS 0.3477 — position opened 2026-11-14 @ 14.40, last 14.51, no stop

Read-through catalysts for positions already held:
- `TOL` Mon 2026-12-07 — Toll Brothers prints the day the week opens, and `LEN` is a held homebuilder
  reporting 9 days later. TOL is the cleanest advance read on order rates and incentives.
- `CPB` Wed 2026-12-09 and `GIS` Tue 2026-12-15 — packaged food, direct read-through to held `KHC`
  and `CAG`. Two prints before CAG's own.
- `AVGO` Wed 2026-12-09 — the semis print of the window; sets the tape for `IWM` short and risk appetite.

Other dated events in window, not yet screened: AZO SNPS OLLI ASO AVAV (12-08); CHWY RH THO MTN
PLAB (12-09); COST CIEN BIRK SFIX PTIV UEC (12-10); ORCL PLCE (12-14); GIS HEI NDSN TTC (12-15);
NKE JBL MLKN ABM FCEL (12-16); ACN CTAS MU KMX PAYX FDS (12-17); CCL DRI WGO (12-18).

## [06:11 ET] MACRO — Friday 2026-12-04 close, source: market_data.py quote (Sunday run: these are
## previous-close prices from a closed market, not stale intraday data)
- SPY 728.08 (-1.50%)
- QQQ 654.41 (-2.64%)
- IWM 275.80 (-0.33%)
- TLT 80.51 (+0.80%)
- XLU 44.41 (-0.54%)
- XLV 185.38 (+1.57%)
- GLD 346.91 (+1.19%)
- USO 138.58 (-1.14%)
- VIXY 19.60 (+7.16%)
- UUP 30.01 (-0.10%)
- Read: Friday was a tech-led de-risking, not a broad selloff. QQQ -2.64% against IWM -0.33% is 231bp
  of dispersion in one session, with money moving into healthcare (+1.57%), duration (+0.80%) and gold
  (+1.19%) while the vol proxy rose 7%. That is a rotation out of mega-cap growth into defensives.
- This matters two ways for the open book: the held defensives (XLV, XLU, TLT, PFE, ABT, CVS, VZ, KHC,
  CAG) are positioned for exactly this, and the `IWM` SELL_SHORT at 270.50 is positioned against it —
  small caps outperformed by 231bp on a down day.
- SOURCE GAP: `market_data.py macro` hung past 7 minutes and was killed with no output, so I have no
  fetched figure for the 2y/10y, the actual VIX level, DXY, or FRED series today. VIXY and UUP above
  are ETF proxies, not the indices. Recorded here for data_quality_notes — do not let synthesis state
  a rate or VIX level, there is no fetched number behind one.

## [06:22 ET] POSITION UPDATE — LULU — opened 2026-11-25 @ 106.05, last 102.56, -3.3%
- levels fetched (nasdaq, 160 bars): last 102.56, ATR14 4.6311 (4.52%), sma20 106.02, sma50 102.33,
  160d range 90.38-170.20, off high -39.74%, avg $vol30d $299.9M
- earnings CONFIRMED 2026-12-09 amc, consensus EPS 1.1296 (finnhub calendar)
- decision: HOLD, halve the position on 2026-12-08 ahead of the print. Stop stays 95.50, target 127.15.
- why: the chart case is unchanged — closed 102.56 on a reclaimed sma50 of 102.33 with an eight-session
  shelf of lows at 100.01/101.00/101.54/101.55/101.68 that 95.50 sits beneath. What changed is that
  the print moved inside the horizon, so the trade is now a bet on one release.
- arithmetic: stop distance 106.05-95.50 = 10.55 = 2.28 ATR (clears the 2.0 stock floor). Target
  127.15 gives reward 21.10 / risk 10.55 = 2.00 R:R — exactly at the swing floor, which is worth
  naming out loud as the "nudged until it passed" pattern. I did not move either level to get there;
  both are as published on 2026-11-25. Baseline win rate at 2.0:1 is 1/(1+2.0) = 33.3%, claimed 0.36,
  so the asserted edge is 2.7 points. That is deliberately small: a binary print is close to a coin flip.
- the honest limit: a 4.52% ATR means an ordinary earnings gap clears a 6.9% stop in one tick. Size,
  not the stop, is the control. Hence 1.5%.
- action: captured via add_candidate.py

## [06:28 ET] POSITION UPDATE — ADBE — opened 2026-12-02 @ 218.00, last 218.60, +0.3%, NO STOP
- levels fetched (nasdaq, 160 bars): last 218.60, ATR14 8.7096 (3.98%), sma20 230.61, sma50 239.53,
  160d range 190.12-294.53, off high -25.78%, avg $vol30d $853.4M
- NOTE: the published target of 294.53 is *exactly* the 160-day high to the cent. That is a chart
  level dressed as a target, and for a long-term idea config/strategy.md requires a valuation anchor
  instead. Reframing accordingly.
- earnings CONFIRMED 2026-12-09 amc, consensus EPS 6.4551 (finnhub)
- positioning (finnhub analysts ADBE): revision_direction **deteriorating**. bullish share 33.3%,
  -5.8pp over four months. buy count 11 -> 10 -> 8 -> 8; sell 5 -> 5 -> 6 -> 6; strong_sell 0 -> 0 -> 0 -> 1.
  beats_last_4 = 2. Last quarter (2026-09-30) MISSED: actual 6.13 vs est 6.2084, -1.26%.
- VALUATION ANCHOR, from fetched actuals not memory. Trailing four reported quarters of non-GAAP EPS:
  2025-12-31 5.50, 2026-03-31 6.06, 2026-06-30 5.96, 2026-09-30 6.13. Sum = **23.65**.
  At 218.60 that is **9.24x trailing EPS**. If the 12-09 consensus of 6.4551 lands, trailing becomes
  23.65 - 5.50 + 6.4551 = 24.61, i.e. 8.9x. EPS is still rising while the multiple collapses.
- ARITHMETIC I AM DISCLOSING RATHER THAN HIDING. I set the bear case first: 8x trailing 23.65 =
  189.20, which independently agrees with the fetched 160-day low of 190.12, so multiple and chart
  land in the same place. Risk from 218.60 = 29.40.
  I then priced the target at a conservative 12x = 283.80, giving reward 65.20 / 29.40 = **2.22:1**,
  which FAILS the 2.5 long-term floor. I did not stop there and leave it, and I did not nudge it a
  hair over the line either. I raised the multiple to 14x = 331.10 on a stated argument about the
  multiple — 14x prices permanent growth impairment but not terminal decline, and sits between
  no-growth (10-13x) and growth-intact (18-22x) for an 85%-plus gross margin business whose EPS went
  5.50 -> 6.13 across the last four prints. That gives 112.50 / 29.40 = **3.83:1**.
  Both ratios are recorded here on purpose. If the red team thinks 12x is the defensible number then
  this idea fails its floor and belongs on the watchlist, and that is the correct outcome.
- CONVICTION NOTE: four distinct evidence kinds are present, which the scale scores as a 5. I am
  claiming 4. The reason is that the `positioning` entry — deteriorating analyst revisions — argues
  *against* a long, and counting a contradicting signal as a confirmation to lift the score is exactly
  the inflation the evidence rule exists to stop. Validation will say 5 is supported; it should not be taken.
- decision: HOLD as a long_term de-rating position. Do NOT add before the 12-09 print. Target
  reframed 294.53 -> 331.10 as a valuation anchor; downside stated as a bear-case price of 189.20
  rather than the nothing it currently has; invalidation condition made explicit.
- action: captured via add_candidate.py

## [06:41 ET] MACRO — THE FED IS PRICED TO **HIKE** ON WEDNESDAY 2026-12-09. This reframes the book.
Source: Kalshi public trade-api v2, series KXFEDDECISION-26DEC. Fetched this morning; last trades
timestamped 2026-12-06T08:41Z-11:10Z, i.e. within the hour. Market closes 2026-12-09T18:59:00Z =
**2026-12-09 13:59 ET**, so the FOMC decision lands Wednesday ~14:00 ET.

| Outcome | yes bid | yes ask | last trade | implied |
| --- | --- | --- | --- | --- |
| `H25` Hike 25bps | 0.96 | 0.97 | 0.97 | **96-97%** |
| `H0` Fed maintains rate | 0.02 | 0.03 | 0.02 | 2-3% |
| `H26` Hike >25bps | 0.01 | 0.02 | 0.01 | 1-2% |
| `C25` Cut 25bps | — | 0.01 | 0.01 | ~1% |
| `C26` Cut >25bps | — | 0.01 | 0.01 | ~1% |

- Sum of the five asks is 1.04, a normal overround. There is **no mispricing to trade here** and I am
  not going to invent one: the universe file requires an explicit probability disagreement and I do
  not have one against a 97-cent consensus three days from resolution. NO EVENT CONTRACT RECOMMENDED
  ON THE FOMC. That is the finding, not a gap.
- WITHDRAW the two stale awaiting-entry Fed contracts. `KXFEDDECISION-26DEC-H0` YES @ 10 (published
  2026-11-21) and `KXFEDDECISION-26DEC-H26` YES @ 5 (published 2026-11-29) are both unfillable and
  obsolete: H0 now trades 2-3 against a 10 limit, H26 1-2 against a 5 limit. Neither will fill and
  neither should.
- WHY THIS MATTERS MORE THAN ANY SINGLE IDEA. A hiking Fed explains every price I fetched today and
  the report has not been reading it that way:
  - TLT 80.51 and GLD 346.91 — the GLD SELL @ 406.77 awaiting entry since 2026-10-25 means gold has
    fallen ~15% below that level; a tightening Fed is why, and the short never filled because it was
    placed above the market.
  - QQQ -2.64% vs IWM -0.33% on Friday: long-duration growth is what a hike repricing hurts most.
  - BTC $44,991, ETH $1,413, SOL $59.92 — a crypto winter is the ordinary consequence of tightening
    liquidity, not an idiosyncratic crypto story.
- THE BOOK IS ON THE WRONG SIDE OF THIS IN TWO PLACES. Held `TLT` BUY (entry 80.30, 5 recommendations
  in 10 days) is long duration and held `XLU` BUY (entry 43.30) is a bond proxy, both into a hike the
  market calls 97% certain. Meanwhile `TBF` BUY @ 26.10 (awaiting entry, published 2026-12-04) is the
  inverse-Treasury expression of the same macro and is the one position pointed the right way.
- THE NUANCE THAT STOPS THIS BEING A ONE-LINE SELL-TLT CALL: a 25bp hike at 97% is already in the
  price. Fully-priced tightening is frequently a "buy the fact" for duration — what damages TLT from
  here is not the hike, it is guidance for *more* hikes. So the TLT decision turns on the statement
  and the dots, not on the hike itself, and the right action is to define that in advance.
- ALSO: Wednesday 2026-12-09 is stacked. FOMC ~14:00 ET, then ADBE, LULU and AVGO all report after
  the close. Two of those three are open positions. Correlation cap matters today.

## [06:51 ET] POSITION UPDATE — IWM — SELL_SHORT opened 2026-11-18 @ 270.50, last 275.80, -2.0%
- levels fetched (nasdaq, 160 bars): last 275.80, ATR14 5.5347 (2.01%), sma20 273.15, sma50 276.09,
  160d range 256.32-305.18, avg $vol30d $6,961.7M
- relstrength IWM vs SPY (computed): 1m +2.16%, 3m -1.36%, 6m -0.80%. leadership =
  "outperforming SPY on 1m". So this short is currently fighting one-month relative strength.
- THE FUNDAMENTAL CASE GOT BETTER AND THE ARITHMETIC STILL FAILS. A 97%-priced 25bp hike is a direct
  hit to Russell 2000 constituents, who carry more floating-rate debt and refinance sooner than
  large caps — that is the cleanest version of this short's thesis and Wednesday delivers it.
- But the published target of 238.69 is **7% below the fetched 160-day low of 256.32**. It needs a
  decisive break to new lows to pay, which is not a swing-horizon claim.
  - Against the honest target, the 160-day low 256.32: reward 270.50-256.32 = 14.18. Risk
    284.50-270.50 = 14.00. **R:R = 1.01, which FAILS the 2.0 swing floor.**
  - Against the published 238.69: 31.81/14.00 = 2.27, which passes only because the target is
    somewhere the instrument has not been in 160 sessions.
  - The stop itself is sound and I am not touching it: 284.50 sits just above the fetched high
    cluster of 283.79/283.72/282.20/281.33, and 14.00 is 2.53 ATR, well clear of the 1.8 ETF floor.
    This is the rare case where the stop is honest and the *target* is the reverse-engineered number.
- decision: REDUCE/CLOSE rather than hold to 238.69. Captured with the defensible 256.32 target and
  the failing 1.01 ratio stated, so that enforcement demotes it to the watchlist. That demotion is
  the intended message, not an accident of the arithmetic.

## [06:13 ET] TIMESTAMP CORRECTION — the clock labels above are wrong and here is the true record
- I wrote the headings above from my own sense of elapsed time instead of calling `date`, which is
  the exact mistake the skill file warns about. Real `date` at this point reads **06:13 ET** against
  headings that had already climbed to 06:51.
- TRUE WINDOW: the run started 06:00:57 ET. Everything logged above happened between 06:01 and
  06:13 ET — about 12 minutes, not 51. The findings, prices and arithmetic in those blocks are all
  from fetched data and stand unchanged; only the clock labels are estimates and they overstate.
- I am not rewriting the blocks above, because notes.md lives under reports/ and amending a log in
  place is the rewriting-of-the-past this repo refuses elsewhere. Correction appended instead.
- Consequence: I have roughly 45 minutes of budget left rather than the ~9 I thought. Everything so
  far has been position management on the existing book. Spending the real remaining time on new
  ideas, crypto (the one class actually open today) and the week-ahead calendar.
- All subsequent timestamps in this file come from a `date` call, not an estimate.

## [06:15 ET] MACRO — the implied CPI distribution, and the two-step that matters
Source: Kalshi public trade-api v2, series KXCPIYOY-26NOV and KXCPI-26NOV, orderbook + last trades
fetched this morning (most recent trades stamped 2026-12-06T06:51Z-10:54Z). Both ladders close
**2026-12-10T13:29:00Z = 2026-12-10 08:29 ET**, so the November CPI release is Thursday 08:30 ET.

November CPI **year-over-year**, "Above X%" ladder (bid/ask):
3.0-3.3: 0.99 bid, no ask | 3.4: 0.98/0.99 | 3.5: 0.90/0.91 | 3.6: 0.64/0.67 | 3.7: 0.21/0.22
3.8: 0.03/0.04 | 3.9 and above: 0.01 ask
Implied buckets from the mids: 3.4-3.5 ~8%, 3.5-3.6 ~25%, **3.6-3.7 ~44% (modal)**, 3.7-3.8 ~18%,
3.8-3.9 ~2.5%. The market's central case is **3.6% YoY**.

November CPI **month-over-month**, "Above X%" ladder:
-0.3: 0.94/0.95 | -0.2: 0.68/0.69 | -0.1: 0.28/0.29 | 0.0: 0.05/0.06 | 0.1 and above: 0.01-0.02
Implied buckets: -0.3 to -0.2 ~26%, **-0.2 to -0.1 ~40% (modal)**, -0.1 to 0.0 ~23%, above 0.0 ~5.5%.
The market's central case is a **NEGATIVE headline month-over-month print of about -0.2%**, and it
puts only ~5.5% on the print being positive at all.

- THE REGIME, stated plainly: inflation running ~3.6% year-over-year, far above target, with the
  monthly run-rate already negative, and a central bank hiking into it. The 3.9%-5.0% strikes on the
  26DEC YoY ladder existing at all says where the distribution has been. This is a tightening cycle
  against a *level* of inflation, not against its current momentum.
- NO CPI EVENT CONTRACT RECOMMENDED, and this is a decision rather than an omission. The ladder is
  tightly priced and I have no independent November CPI model. universe.md requires an explicit
  probability disagreement with a reason the gap exists; I have no such number, and inventing one to
  fill the event-contract lane would be exactly the fabrication the non-negotiables forbid. Two event
  lanes examined today (FOMC and CPI), two declined for no edge.
- THE ACTUAL TRADE IS THE SEQUENCE, AND IT IS THE BEST THING I HAVE FOUND TODAY. Wednesday 14:00 ET
  the Fed hikes with 96-97% certainty. Thursday 08:30 ET, seventeen hours later, CPI is expected to
  print headline inflation **falling** month-over-month. A central bank that tightens the day before
  disinflation shows up in the data is a central bank closer to the end of its cycle than its middle,
  and the instrument that pays for that is long duration.
- This materially strengthens the held `TLT` position rather than weakening it, which is the opposite
  of the read I started the morning with at 06:11 when I only knew the hike was coming. The hike is
  not the risk to TLT; hawkish *guidance* is, and Thursday's print makes hawkish guidance harder to
  sustain. Recapturing TLT with this evidence added — the file is a log and synthesis takes the last
  entry per symbol.
- It also sharpens why `XLU` (held, 44.41, a bond proxy) and `TBF` (awaiting entry at 26.10, the
  inverse-Treasury bet) now point in opposite directions. TBF is the position I would NOT re-pitch
  today: it is short duration into a hike that is already 97% priced and a CPI print expected negative.

## [06:18 ET] CAPTURED — TLT recaptured (conviction 4) and GLD captured (conviction 3)
- TLT: recaptured with the CPI ladder added as evidence and a `counter_argument_answered` entry.
  Four distinct evidence kinds are now present, which the scale scores as a **5**. I am claiming 4.
  Reason, stated so it is not mistaken for sloppiness: TLT is a five-times-in-ten-days repeat on a
  flat position, and scoring the repeat a 5 is precisely the anchoring the prior context warns about.
  win_probability raised 0.35 -> 0.38 against a 2.35 R:R baseline of 29.9%, so the asserted edge is
  8 points. That is the disinflation-the-morning-after argument and nothing else.
- GLD: NEW idea, conviction 3, and a **wait**. Entry 335.00-340.50 (ideal 339.00), stop 321.00,
  target 380.18, R:R 2.29, stop 2.13 ATR against the 1.8 ETF floor.
  - Arithmetic disclosed, as with ADBE. The obvious trade is the breakout above the 347.20 swing
    high. At 347.20 with an honest stop at 330.50 (below the 331.04/331.25/332.51 cluster, 1.97 ATR)
    the reward to 380.18 is 32.80 for a ratio of **1.96 — it fails the 2.0 floor**. The only way to
    pass is to tighten the stop, which is the KRE mistake this repo documents. So the breakout is
    declined and the pullback is the only honest version, at the real cost that it may never fill.
  - WITHDRAW `GLD` SELL @ 406.77, awaiting entry since 2026-10-25. Gold is 14.7% below that level;
    the short cannot fill and, on today's read, should not.
- Running correlation check, because four of six captures now lean on the same two events: TLT long,
  GLD long and IWM short all resolve off the 12-09 FOMC / 12-10 CPI sequence, and ADBE and LULU both
  resolve off 12-09 earnings. strategy.md caps it at 3 ideas per driver. TLT and GLD are the same
  bet on falling real rates — that is **two of the three slots**, and IWM short is the third while
  pointing the opposite way on risk appetite. No further rates-driven idea may be captured today.

## [06:19 ET] REJECTED — crypto, the whole class — no fetchable daily history, and no edge either way
- SOURCE FAILURE, recorded for data_quality_notes: `market_data.py history BTC-USD --days 60` returned
  ok:false on every fallback — nasdaq no rows, yahoo HTTP 429 on both query1 and query2, twelvedata
  and alphavantage no api key, stooq connect timeout. **So I have no fetched BTC ATR and therefore
  cannot set a crypto stop that clears the 2.5 ATR floor.** I am not estimating one. Spot prices from
  coingecko are good (BTC 44,991 / ETH 1,413.60 / SOL 59.92); the daily bars are not available.
- PROXY I could fetch: `IBIT` (iShares Bitcoin Trust, Robinhood-tradeable). Fetched nasdaq 160-day
  bars: last **27.55**, ATR14 1.9964 = **7.25% of price**, sma20 35.96, sma50 42.18,
  range 26.825-49.39, off high **-44.22%**, off low **+2.70%**, avg $vol30d $1,759.2M.
  Last five closes: 34.19, 33.72, 29.67, 27.55 — that is **-12.0% across the final two sessions** and
  a close 2.7% above the 160-day low.
- Note the weekend sequence, which the equity close alone would hide: IBIT closed Friday 27.55 after a
  two-day collapse, and coingecko has BTC **+2.18%** over the last 24 hours. So crypto fell hard into
  Friday and has bounced since, with the bounce invisible to any equity-hours price.
- REJECTED LONG: buying 2.7% above a 160-day low in a 44% downtrend with a 7.25% daily ATR requires a
  2.5 ATR stop of 18.1%, and I have no catalyst dated inside the horizon to justify that risk. This
  is a falling knife, not a level.
- REJECTED SHORT: BTC is down roughly 39% from the 74,075 where this report's own `/MBTZ6` short was
  published on 2026-11-09. Shorting here is chasing the move, and that short never filled precisely
  because its entry sat above the market — the same entry-placement error, so I will not repeat it
  pointed the other way.
- ONE REAL WARNING TO CARRY FORWARD: if a future run wants IBIT, its stop floor must be read as
  crypto (2.5 ATR), not as the `etf` its instrument type implies (1.8 ATR). IBIT's 7.25% ATR is
  bitcoin's volatility in an ETF wrapper, and taking the ETF discount on it would be gaming the floor.

## [06:20 ET] POSITION UPDATE — HII — opened 2026-10-12 @ 262.00, last 315.12, **+20.3%**
- levels fetched (nasdaq, 160 bars): last 315.12, ATR14 8.6827 (2.76%), sma20 300.62, sma50 286.34,
  range 255.355-397.62, off high -20.75%. avg $vol30d $152.6M on 484,119 shares — thinnest today.
- Nine of the last twelve fetched sessions closed higher; +12.2% over those twelve.
- THE PROBLEM: the stop has sat at 238.50 since October and the market is 315.12. That is 24.3% of
  give-back before it triggers — it would hand back the entire gain and then some. Not a risk control.
- decision: raise stop 238.50 -> **297.50**, trim half at the 324.81 target (3.1% away), trail the rest.
  297.50 sits between the 300.62 twenty-day average and the fetched 294.98 session low, and is
  2.03 ATR below the market, so it clears the 2.0 stock floor measured from where price actually is.
- ARITHMETIC CAVEAT I am flagging rather than papering over: 297.50 is **35.50 above the 262.00
  entry**, so entry-minus-stop is negative and reward-to-risk is undefined. I left `risk_reward` and
  `win_probability` null instead of writing a number that would mean nothing. Validation should flag
  it; the flag is right and the null is the honest answer, not an omission.
- the real cost of this amendment, stated: a pullback to the 300.62 average is ordinary and comes
  within 1.1% of 297.50, so this deliberately risks being stopped out on noise. The trim at 324.81
  is what actually banks the move; the stop only protects the remainder.
- action: captured via add_candidate.py (conviction 3 — two evidence kinds, technical_level and positioning)

## [06:22 ET] REJECTED — four small/mid caps with dated catalysts this week, all on the same arithmetic
All fetched nasdaq, 160 bars. Each was screened as a long with an honest stop at the floor, then the
target that the 2.0 swing R:R demands was compared with the highs the instrument has actually traded.

- **OLLI** (earnings 12-08) last 93.84, ATR14 4.3148 (**4.60%**), sma20 93.98, sma50 90.97,
  range 60.29-99.66, off high only **-5.84%**, avg $vol $133.1M. The one genuine uptrend I found all
  morning, and a deep-discount closeout retailer is a real trade-down beneficiary at 3.6% inflation.
  REJECTED anyway: stop 85.00 beneath the fetched 87.82 low is 8.84 = 2.05 ATR, which forces a target
  of 111.52 to clear 2.0 R:R — **11.9% above its 160-day high of 99.66**. Entering instead on a
  pullback to 90.50 at the 50-day with stop 81.80 (2.02 ATR) gives only 9.16/8.70 = **1.05**. There is
  no honest configuration: its 4.6% ATR is larger than the 5.84% of room left to its own high.
- **AVAV** (12-08) last 104.06, ATR14 7.0153 (**6.74%**), sma20 105.53, sma50 119.84, range
  84.265-222.4, off high -53.21%. Stop 89.90 below the fetched 90.28 low = 14.16 = 2.02 ATR, which
  demands a target of 132.38 against a recent high cluster topping at 128.51. Target 128.51 gives
  24.45/14.16 = **1.73**. Fails. Also correlated with held HII and RTX, so defence has no slot left.
- **PLAB** (12-09) last 26.33, ATR14 1.6943 (**6.43%**), sma20 26.87, sma50 28.19, range 23.09-56.00.
  Stop 22.90 = 2.02 ATR demands 33.19 against a high cluster topping at 29.36. Fails.
- **UEC** (12-10) last 6.08, ATR14 0.4195 (**6.90%**), sma20 6.31, sma50 7.54, range 5.1615-16.8281,
  off high -63.87%. Stop 5.10 = 2.34 ATR; target 7.74, the fetched high, gives 1.66/0.98 = **1.69**. Fails.

**THE PATTERN, and it is worth more than any of the four ideas.** A beaten-down name with a 6-7% ATR
cannot clear a 2.0 reward-to-risk against a 2.0 ATR stop unless its target is placed outside the range
it has actually traded. The two floors interact: the ATR floor sets the risk, and on a high-volatility
instrument that risk is so large that only a fictional target clears the ratio. So there are exactly
two ways such an idea has ever "passed" — tighten the stop, or invent the target. This repo's history
records both: the KRE stop walked in from 74.20 to 75.20, and all ten of the first month's stop-outs
inside 1.6 ATR. The floors are not failing to find ideas here; they are correctly refusing a whole
class of them. In this regime the ideas that clear honestly are the LOW-volatility ones — TLT at a
1.01% ATR and GLD at 2.44% both passed, every 4.6-6.9% ATR name failed.

## [06:23 ET] REJECTED — four large caps with dated catalysts — and the pattern is now conclusive
- **COST** (12-10) last 1105.04, ATR14 18.1646 (**1.64%**, the lowest I screened), sma20 1090.50,
  sma50 1021.12, range 883.10-1123.6699, off high **-1.66%**, avg $vol $2,852.5M. A clean uptrend.
  Stop 1066.00 beneath the fetched 1067.92 low = 39.04 = 2.15 ATR; target 1123.67, the 160-day high,
  gives 18.63/39.04 = **0.48**. To clear 2.0 the target would have to be 1183.12, 5.3% above anything
  it has traded. Low volatility did not save it — there is simply no room left above.
- **ACN** (12-17) last 256.63, ATR14 10.8111 (4.21%), sma20 241.32, sma50 231.00, range 118.15-271.76,
  off high -5.57%, having run +12.9% in four sessions from 227.66. Room to the 271.76 high is 15.13 =
  **1.4 ATR**. Nothing to work with. Fails.
- **NKE** (12-16) last 34.74, ATR14 1.7464 (5.03%), sma20 36.51, sma50 36.62, range 31.97-47.645.
  Stop 31.20 below the fetched 31.97 low = 3.54 = 2.03 ATR. Target 40.68, the top of the fetched high
  cluster, gives 5.94/3.54 = **1.68**. Clearing 2.0 needs 41.82, and the only reason that number is
  reachable-looking is that it is 2.8% past the cluster — reward 7.08 / risk 3.54 = exactly 2.00, which
  is the nudged-until-it-passed signature. Refused on that basis alone.
- **MU** (12-17) last 727.08, ATR14 67.563 (**9.29%**), sma20 708.67, sma50 855.29, range 435.9-1255.0,
  off high -42.07%. Stop 583.00 below the fetched 585.25 low = 144.08 = 2.13 ATR; target 827.58, the
  top of the fetched cluster, gives 100.50/144.08 = **0.70**. Fails badly.

**EIGHT week-ahead names screened — OLLI, AVAV, PLAB, UEC, COST, ACN, NKE, MU — and not one clears a
2.0 swing reward-to-risk with an honest stop at the ATR floor.** The failures split cleanly in two:
- Near their highs, so no room to a defensible target: COST -1.66% off high (1.0 ATR of room),
  ACN -5.57% (1.4 ATR), OLLI -5.84% (1.3 ATR).
- Far below their highs but too volatile, so the required stop is wider than the trip to any real
  resistance: MU 9.29% ATR, UEC 6.90%, AVAV 6.74%, PLAB 6.43%, NKE 5.03%.

Stated as the rule it actually is: **a qualifying long needs roughly 4.5 ATR or more of clearance to a
real resistance level, because a ~2.1 ATR stop times the 2.0 ratio demands it.** Today's two passes fit
exactly — TLT has 4.93 ATR of room to 84.30 on a 2.10 ATR stop (2.35), GLD has 4.96 ATR of room to
380.18 on a 2.13 ATR stop (2.29). Nothing else screened came close.
So today's report is going to be lopsided toward position management plus two macro ideas, and that is
the honest shape of the opportunity set rather than a shortfall. strategy.md is explicit that an honest
lopsided report beats a balanced one assembled by forcing a mix.

## [06:26 ET] POSITION UPDATES — AAPL, KHC, CAG, and a finding that spans the whole book
- **AAPL** opened 2026-11-29 @ 358.50, last 345.87, **-3.5%**. decision: **CLOSE OR REDUCE HARD.**
  Fetched: ATR14 7.3392 (2.12%), sma20 351.17, sma50 344.70, range 265.07-360.83.
  Both ends of this position were built wrong. Entry 358.50 is **0.64% below the 160-day high** of
  360.83 — it bought the top of the range. Target 393.00 is **8.9% above** anything AAPL has traded in
  the window. And the 342.00 stop sits **inside** the noise: fetched lows run 343.72/344.27/344.78/
  345.13/345.44/345.88 above it with 340.56 and 338.30 below, so it is in the middle of the band price
  is oscillating in, 3.87 from the market = **0.53 ATR**. Widening it beneath 338.30 to 337.50 gives a
  respectable 2.86 ATR but cuts R:R to **1.64**. No configuration clears the floors. conviction 2, 0.5%.
- **KHC** opened 2026-09-20 @ 23.00, last 25.54, **+11.0%**. decision: raise stop 21.20 -> **23.95**,
  trim half at 28.09. Fetched: ATR14 0.7684 (3.01%), sma20 25.17, sma50 24.16, range 21.75-28.09.
  The old stop was 17.0% below the market and would have handed back the whole gain plus 7.8%. New
  stop is 2.07 ATR below the market, beneath the 24.07/24.09/24.31 low cluster. Room to target is
  3.3 ATR, which is why this one still works where today's screens did not. Read-across risk: CPB
  12-09 and GIS 12-15; KHC has no print of its own in the window.
- **CAG** opened 2026-11-14 @ 14.40, last 14.51, +0.8%, **NO STOP SINCE OPENING**. decision: add stop
  **13.18**, cut target 19.48 -> **16.735**, reduce to 1%. Fetched: ATR14 0.6082 (**4.19%**), sma20
  14.93, sma50 14.44, range 12.53-16.735. Earnings **12-17**, consensus EPS 0.3477.
  A 4.19%-ATR name carrying no stop into its own print is the most straightforwardly fixable risk in
  the book. Target 19.48 was 16.4% above the range high. At honest levels — stop 13.18 (2.01 ATR),
  target 16.735 (the range high) — R:R is **1.91 and fails the 2.0 floor**, hence reduce, not hold.

**THE FINDING THAT SPANS THE BOOK, and it is the most important thing in this file after the Fed.**
Of the open positions I priced against fetched structure this morning, the published target lies
**outside the instrument's own 160-day range** in four cases:
  - `AAPL` target 393.00 vs range high 360.83 — **+8.9% outside**
  - `CAG` target 19.48 vs range high 16.735 — **+16.4% outside**
  - `IWM` short target 238.69 vs range low 256.32 — **7.0% below the low**
  - `ADBE` target 294.53 = the range high **to the cent**, a chart level presented as a target
And two positions carry **no stop at all** (`CAG`, `ADBE`), both on names reporting earnings inside
twelve sessions. This is a systematic pattern, not four coincidences: targets were being set where
the ratio needed them to be rather than where price could plausibly go, which is the mirror image of
the stop-tightening that CLAUDE.md already records. The repo guards the stop side with MIN_STOP_ATR
and nothing guards the target side. **Every one of these four fails its floor once the target is
pulled back inside the fetched range** — which is exactly why the overall record reads 5 of 48 at
target. The ideas were not unlucky; their targets were never reachable.

## [06:27 ET] BOOK AUDIT — all 11 remaining open positions priced against their own fetched range
Every figure from `market_data.py history <sym> --days 160`. Columns: published target vs the fetched
160-day high; stop distance from entry in ATRs; published R:R; R:R recomputed with the target pulled
back to the range high; and ATRs of room from last price to the published target.

| sym | last | ATR% | range | target | tgt vs hi | stop ATR | R:R pub | R:R @rng hi | room ATR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PFE | 28.86 | 2.05 | 23.62-31.44 | 31.44 | **+0.0%** | 2.02 | 3.20 | 3.20 | 4.35 |
| OXY | 54.56 | 2.63 | 47.77-64.95 | 62.00 | -4.5% | 2.69 | 2.08 | 2.85 | 5.19 |
| UNP | 302.24 | 2.14 | 248.50-315.99 | 315.99 | **+0.0%** | **1.73** | 2.45 | 2.45 | 2.12 |
| ABT | 103.81 | 2.87 | 81.97-117.34 | 117.34 | **+0.0%** | 2.08 | 2.31 | 2.31 | 4.54 |
| RTX | 206.26 | 2.07 | 170.78-226.88 | 226.50 | -0.2% | 3.05 | 2.12 | 2.14 | 4.75 |
| XLU | 44.41 | 1.33 | 39.03-47.30 | 46.60 | -1.5% | 2.54 | 2.20 | 2.66 | 3.71 |
| CVS | 86.05 | 3.13 | 76.10-110.68 | 101.50 | -8.3% | 3.16 | 2.53 | 3.61 | 5.74 |
| XLV | 185.38 | 1.97 | 141.97-192.32 | 201.00 | **+4.5%** | 2.19 | 2.12 | **1.04** | 4.27 |
| HUN | 9.31 | 4.14 | 8.00-16.09 | 10.82 | -32.7% | 2.36 | **2.00** | 7.79 | 3.92 |
| DKS | 142.54 | 5.97 | 120.15-244.38 | 175.50 | -28.2% | **1.82** | **2.00** | 6.44 | 3.87 |
| VZ | 48.45 | 2.13 | 40.76-51.66 | 51.00 | -1.3% | 2.03 | 2.38 | 2.70 | 2.47 |

**FIVE DISTINCT DEFECTS, each now measured rather than suspected:**
1. **Four targets equal the 160-day high to the cent.** PFE 31.44, UNP 315.99, ABT 117.34 — and ADBE
   294.53 from earlier. Three decimal-exact coincidences do not happen; the target was read off the
   range high. It is not a valuation and not a projection, it is the top of the window.
2. **Four targets sit outside the range entirely.** XLV +4.5% above its high, AAPL +8.9%, CAG +16.4%,
   and IWM short 7.0% below its low. These ask for prices the instrument has not printed in 160 sessions.
3. **Two stops are tighter than the ATR floor they are supposed to clear.** UNP at **1.73 ATR** and
   DKS at **1.82 ATR**, both stocks needing 2.0. These are precisely the sub-1.6-to-2.0 ATR stops
   CLAUDE.md blames for all ten of the first month's stop-outs, still live in the book today.
4. **Two ratios are exactly 2.00.** HUN (1.82/0.91) and DKS (31.00/15.50) land on the floor to two
   decimals. LULU earlier was exactly 2.00 as well. Three positions at precisely the minimum is the
   nudged-until-it-passed signature, now visible from the other side of the trade.
5. **Two positions carry no stop at all** — CAG and ADBE — both reporting earnings within twelve sessions.

**WHAT BREAKS WHEN THE NUMBERS ARE MADE HONEST:**
- `XLV` target pulled inside the range to 192.32 gives **1.04 R:R — fails outright.**
- `DKS` stop widened to the 2.0 ATR floor (127.48) gives **1.82 R:R — fails.**
- `UNP` stop widened to the 2.0 ATR floor (275.66) still gives **2.12 — survives**, but it has only
  2.12 ATR of room to target, the thinnest clearance in the book.
- `PFE`, `OXY`, `ABT`, `RTX`, `CVS`, `XLU`, `VZ`, `HUN` all hold up: stops clear their floors and the
  ratio survives the target being pulled to the range high. **Eight of eleven are sound.** CVS is the
  best-constructed position in the book — stop 3.16 ATR, 3.61 R:R even at the range high, 5.74 ATR of room.

**THE STRUCTURAL CONCLUSION.** The repo guards the stop side of the ratio with MIN_STOP_ATR and
ASSET_STOP_FACTOR and guards the target side with nothing at all. So pressure moved to the target,
which is where I now find it: eight of the nineteen positions reviewed today have a target at or beyond
the top of their own traded range. A ratio inflated by an unreachable target looks identical on the page
to one earned honestly, and it explains a record of 5 of 48 reaching target far better than bad luck
does. **A range-based target check — flag any target outside the fetched high/low window — would be the
single highest-value addition to validate_report.py, and it is the recommendation I would most want
carried out of today.**

## [06:29 ET] POSITION UPDATES — XLV, DKS, UNP captured; and the eight positions left unchanged
- **XLV** @ 184.00, last 185.38, +0.8%. decision: **REDUCE to half, target cut 201.00 -> 192.32.**
  Target was 4.5% above the fetched 160-day high. Pulled inside the range: reward 8.32 / risk 8.00 =
  **1.04, fails the 2.0 floor.** The stop at 2.19 ATR is fine; there is simply no room above. Only
  1.90 ATR of travel left to the range high. The sector call is right — XLV was Friday's strongest
  line at +1.57% against QQQ -2.64% — and the target was still unreachable. Those are separate facts.
- **DKS** @ 144.50, last 142.54, -1.4%. decision: **REDUCE to a third or less.** ATR 5.97%, the widest
  in the book. Stop 129.00 is **1.82 ATR**, under the 2.0 stock floor; widening to 127.48 gives
  **1.82 R:R**, which fails. No configuration passes. Published ratio was exactly 2.00 with a
  sub-floor stop — the signature. Target 175.50 is 28.2% below the range high, so the target is the
  honest part here and the stop is the defect. conviction 2, 0.5%.
- **UNP** @ 288.60, last 302.24, **+4.7%**. decision: widen stop 277.40 -> **275.66** to meet the
  2.0 ATR floor (it was 1.73), trim half into 315.99. Survives being made honest at **2.12 R:R** —
  unlike DKS. But target = the range high to the cent and is only **2.12 ATR** from the market, the
  thinnest clearance of the eleven audited. I deliberately did NOT trail the stop to 289.30 the way I
  did on HII and KHC: that would put the stop above entry and make the ratio meaningless, and with so
  little room left the trim is the honest control.
- **REVIEWED AND LEFT UNCHANGED — eight positions that hold up.** `PFE` (stop 2.02 ATR, 3.20 R:R even
  at the range high, 4.35 ATR room), `OXY` (2.69 ATR, 2.85, 5.19), `ABT` (2.08 ATR, 2.31, 4.54),
  `RTX` (3.05 ATR, 2.14, 4.75), `CVS` (3.16 ATR, 3.61, 5.74), `XLU` (2.54 ATR, 2.66, 3.71),
  `VZ` (2.03 ATR, 2.70, 2.47), `HUN` (2.36 ATR, 7.79, 3.92). Each clears its ATR floor and each
  survives its target being pulled back to the fetched range high. No amendment captured for these
  because there is nothing to amend — hold as published. **`CVS` is the best-constructed position in
  the book** on every measure checked, and `PFE`/`ABT` carry targets equal to their range high to the
  cent yet still clear comfortably, which is the case where that habit happened not to cost anything.
- `XLU` note: it is a bond proxy and therefore consistent with today's falling-real-rates read, but I
  did NOT capture it as a rates idea. TLT, GLD and the IWM short already occupy the three slots
  strategy.md allows per driver, and adding XLU would breach the correlation cap. Held unchanged.

## [06:30 ET] INSIDERS — ADBE — checked per the skill requirement on every equity finalist. Not supportive.
- Fetched finnhub, 6-month window: **1 open-market buy, 1 distinct buyer, $1.95M** — Ricks David A,
  10,000 shares at **194.513** on 2026-06-25 — against **13 sells totalling $31.45M**. Net **-$29.51M**.
- Read honestly: this does not support the long. The skill is explicit that an absence of buying is
  not a negative and that sells are weak evidence alone, but one buyer in six months against thirteen
  sellers is the second measured flow signal pointing away from the thesis, after deteriorating
  analyst revisions. ADBE recaptured with both folded into the single `positioning` entry — same
  evidence kind, so it does not raise the count, and conviction stays at the claimed 4 with three
  genuinely supporting kinds (valuation_anchor, dated_catalyst, technical_level).
- The one detail cutting the other way is the **price** the single insider paid: 194.513, which sits
  close to the 189.20 bear case I derived independently from 8x trailing EPS. A director was willing
  to pay roughly that level with his own money. It is one data point, not a confirmation, and I am
  not counting it as one.
- If the red team wants to lower ADBE to 3 on the strength of two negative positioning reads against
  a valuation thesis, that is a defensible call and the evidence for it is on the card.

## [06:30 ET] RESEARCH COMPLETE
- **candidates: 15 entries, 13 distinct symbols** (ADBE and TLT each captured twice; synthesis takes
  the last entry per symbol, and in both cases the later one is the improved version — ADBE with
  insider data folded in, TLT with the CPI ladder added).
- **Run window: 06:00:57 ET to 06:30 ET.** Timestamps from 06:22 to 06:51 in the blocks above were
  estimated rather than read from `date` and overstate elapsed time badly; see the TIMESTAMP
  CORRECTION block. Every timestamp from that block onward is from a `date` call. No finding, price
  or calculation is affected — only the clock labels.

**THE SHAPE OF TODAY, and it should be stated plainly in the report rather than smoothed over.**
Twelve of the thirteen symbols are position management on an existing book of 20. **Exactly one new
idea cleared the bar: GLD, and it is a wait.** That is not a thin run, it is what an honest screen
returned — eight week-ahead earnings names were priced against their own fetched structure and not
one cleared a 2.0 reward-to-risk with a stop at the ATR floor.

**The three findings worth more than any single idea:**
1. **The Fed is priced to HIKE 25bp on Wednesday 2026-12-09 at ~14:00 ET, at 96-97 cents**, and
   November CPI lands Thursday 08:30 ET with the ladder pricing headline inflation **falling**
   month-over-month (modal -0.2%, ~5.5% odds of a positive print) against 3.6% year-over-year. A
   central bank tightening the day before disinflation appears in the data is nearer the end of its
   cycle than the middle. That sequence is the basis for TLT and GLD.
2. **Eight of the nineteen positions reviewed carry a target at or beyond the top of their own traded
   range**, four of them equal to the 160-day high *to the cent* (PFE, UNP, ABT, ADBE) and four
   outside it entirely (XLV +4.5%, AAPL +8.9%, CAG +16.4%, IWM 7.0% past its low). The repo guards the
   stop side of the ratio and guards the target side with nothing, so the pressure moved to the target.
   This explains a 5-of-48 hit rate far better than bad luck. **A range-based target check in
   validate_report.py is the highest-value change I can recommend from today.**
3. **A ~2.1 ATR stop times a 2.0 ratio demands ~4.5 ATR of clearance to a real resistance level.**
   High-ATR names cannot supply it and names near their highs have no room. Both failure modes were
   measured today, which is why nothing new passed except GLD.

**Coverage gaps — what I could not check:**
- `market_data.py macro` hung past 7 minutes and was killed with **no output**. So there is **no
  fetched figure anywhere in this run for the 2y/10y, the actual VIX level, DXY, or any FRED series.**
  VIXY 19.60 (+7.16%) and UUP 30.01 (-0.10%) are ETF proxies from Friday close, not the indices.
  Synthesis must not state a rate or VIX level — nothing backs one.
- **No crypto daily history at all.** `history BTC-USD` failed on every fallback: nasdaq no rows,
  yahoo HTTP 429 on both hosts, twelvedata and alphavantage no API key, stooq connect timeout. So no
  BTC ATR, so no crypto stop, so no crypto candidate. Spot prices from coingecko are sound. IBIT was
  used as the volatility proxy (ATR 7.25%, 44.2% off its high, 2.7% above its 160-day low).
- `market_data.py events` is effectively broken for macro topics: the query "Fed" returned five
  cross-category parlay markets matched on the name "Federico", all with null prices. **Every event
  price in this run came from direct Kalshi trade-api calls instead** — the market endpoint also
  returns null bid/ask, so the orderbook and trades endpoints are the only working price source.
  Worth fixing; the events lane is unusable through the CLI as it stands.
- Not reached: AVGO (12-09, the semis print of the window), ORCL (12-14), COST beyond the level screen,
  the remaining ~190 names on the 12-day earnings calendar, any 8-K or filing sweep, and short-interest
  data on anything. No insider check except ADBE.
- Two event lanes examined and **both declined for no edge** — the FOMC ladder at a 1.04 overround and
  the CPI ladder tightly priced with no independent model of mine to disagree with. Declining is the
  finding; there is no event-contract recommendation today and that is deliberate.

**Stale awaiting-entry items that should be withdrawn** (all four unfillable or obsolete):
`KXFEDDECISION-26DEC-H0` YES @ 10 (trades 2-3), `KXFEDDECISION-26DEC-H26` YES @ 5 (trades 1-2),
`GLD` SELL @ 406.77 (gold is 14.7% below it), `/MBTZ6` SHORT @ 74,075 (BTC is ~39% below it).

**Correlation status at close:** TLT long, GLD long and IWM short are three ideas on the same
rates driver — the cap from strategy.md is three, so it is full. XLU was deliberately left
uncaptured for that reason despite fitting the view. ADBE and LULU both resolve on 12-09 earnings.

## [06:32 ET] ADDENDUM after RESEARCH COMPLETE — the nine unreached names, screened; nothing added
Crude screen first, over the names the completion block listed as gaps: stop at 2.1 ATR below last,
target at the fetched 160-day high.

| sym | last | ATR% | range | off high | room ATR | crude R:R |
| --- | --- | --- | --- | --- | --- | --- |
| AVGO | 317.18 | 6.27 | 278.00-495.00 | -35.9% | 8.95 | 4.26 |
| ORCL | 97.52 | 7.71 | 96.66-250.25 | -61.0% | 20.32 | 9.68 |
| CIEN | 278.01 | 8.19 | 216.87-637.51 | -56.4% | 15.78 | 7.51 |
| CHWY | 20.21 | 4.18 | 17.40-29.25 | -30.9% | 10.69 | 5.09 |
| RH | 97.87 | 6.99 | 96.25-200.99 | -51.3% | 15.08 | 7.18 |
| TOL | 145.56 | 2.99 | 123.14-166.23 | -12.4% | 4.74 | 2.26 |
| CPB | 23.39 | 4.29 | 18.60-24.54 | -4.7% | 1.15 | 0.55 |
| GIS | 33.51 | 3.68 | 31.18-42.20 | -20.6% | 7.05 | 3.36 |
| BIRK | 33.28 | 4.50 | 29.93-50.73 | -34.4% | 11.64 | 5.54 |

**MY OWN SCREEN IS WRONG AND I AM RECORDING WHY RATHER THAN ACTING ON IT.** Seven of nine "pass",
and the pass is an artefact: using the 160-day high as the target is only legitimate when the name is
*near* it. For ORCL at -61.0%, CIEN at -56.4% and RH at -51.3% the range high is a price from before
a collapse, and treating it as a swing target is precisely the defect I spent this morning
documenting across eight open positions. A screen that would have me buy ORCL with a target 157% away
is reproducing the error, not finding ideas. **The target must be the nearest real resistance — the
recent high cluster or a moving average — not the range extreme.** Re-screened on that basis:

- **GIS** (12-15 earnings) REJECTED. last 33.51, ATR 1.2323 (3.68%), sma20 34.65, sma50 33.80 — below
  both. Stop 31.00, beneath the fetched 31.175 range low, is 2.51 = 2.04 ATR. Against the top of the
  real high cluster (36.68/36.46/36.40/36.27) reward is 3.17 for **1.26 R:R**. It only "passed" by
  aiming at 42.20, which is 26% away. Fails.
- **TOL** (reports **Monday 12-07**) REJECTED — and this one passes the arithmetic, so the rejection
  is a judgement call and is recorded as such. last 145.56, ATR 4.3586 (2.99%), sma20 148.29,
  sma50 142.66, only 12.4% off its high, so unlike ORCL the 166.23 range high *is* a plausible
  recovery target. Stop 136.50 beneath the fetched 141.44/141.75/142.01 low cluster is 9.06 = 2.08
  ATR, and the target gives **2.28 R:R**. It clears both floors honestly. I am still not taking it,
  for three reasons: (1) it reports in one session and I have no view on the print, so this would be
  a coin flip dressed as a setup; (2) it would directly contradict the `LEN` reduction captured an
  hour ago — I cannot recommend reducing one homebuilder because a 97%-priced hike lands Wednesday
  and buy another the same morning; (3) the rates driver is already at the three-idea cap with TLT,
  GLD and the IWM short. **Flag it for Tuesday**: after the print and after the FOMC, with the same
  levels, TOL is a legitimate candidate and the reason to skip it will have expired.
- **CPB** (12-09) REJECTED outright: -4.7% off its high with 1.15 ATR of room. Nothing there.
- **AVGO, ORCL, CIEN, RH, CHWY, BIRK** all REJECTED on the high-ATR failure mode already documented —
  6.27% to 8.19% ATR for the first four means the floor-compliant stop is so wide that only an
  out-of-range target clears the ratio. AVGO at a 6.27% ATR is the clearest case: the semis print of
  the week, and still not tradeable at an honest ratio.

**FINAL STATE: 15 entries, 13 distinct symbols, 1 new idea (GLD, a wait), 12 position amendments.
Nothing added after the completion block.** Of roughly 19 distinct names priced against real structure
this morning, exactly two cleared a 2.0 reward-to-risk with a floor-compliant stop and a target inside
their own traded range — and one of those two was rejected on judgement. That ratio is the single most
useful thing this run learned, and it is a statement about the floors working, not about a thin tape.

## [06:34 ET] ARITHMETIC SELF-CHECK — every captured candidate recomputed from source. Two real errors found.
Ran an independent recomputation of all 13 symbols: reward-to-risk from entry/stop/target, stop
distance in ATRs against the asset-class floor, win_probability against its 1/(1+R:R) baseline, and
the distinct-evidence-kind count against the claimed conviction. The point of doing this to my own
work is the one CLAUDE.md makes — never trust a figure the model wrote about its own idea.

**TWO GENUINE ERRORS, both now corrected by recapture:**
1. **KHC — the claimed 2.83 R:R was stale and wrong.** I raised the stop from 21.20 to **23.95**,
   which sits **above** the 23.00 entry, so entry-minus-stop is negative and reward-to-risk is
   undefined. The 2.83 I wrote was computed against the superseded 21.20 stop. This is the identical
   degenerate case I had already recognised and nulled on HII an hour earlier — and then walked
   straight into on the next capture. `risk_reward` and `win_probability` are now null, matching HII,
   and the evidence detail no longer asserts 2.83 for this amendment.
2. **ADBE — 3.83 should be 3.93.** I computed the ratio off the 218.60 last price,
   (331.10-218.60)/(218.60-189.20) = 3.827, while the schema's ratio is measured from the 218.00
   entry: (331.10-218.00)/(218.00-189.20) = **3.927**. Corrected to 3.93. A 0.10 drift, immaterial to
   the conclusion, but it is the kind of silent entry-versus-last-price slip that compounds.

**FLAGS THAT ARE DELIBERATE, NOT ERRORS** — recorded so the red team can tell them apart:
- `IWM` R:R 1.01, `XLV` 1.04, `CAG` 1.91, `DKS` 1.82, `AAPL` 0.14 all sit **below the 2.0 floor on
  purpose**. Each is a recommendation to reduce or close, captured with honest numbers so that
  enforcement demotes it to the watchlist. The demotion is the message.
- Negative expectancy on the same five — `AAPL` wp 0.12 against a 0.876 baseline, `IWM` 0.33 against
  0.497, `XLV` 0.42 against 0.490, `CAG` 0.30 against 0.343, `LEN` 0.30 against 0.318 — is also
  deliberate. Asserting *negative* edge is the coherent claim to make about a position one is
  recommending getting out of. On LEN and CAG the margin is thin enough to look accidental, so:
  it is not. I think both have negative expectancy at their honest levels, and that is why both say reduce.
- `HII` and `KHC` carry null `risk_reward` by design — stop above entry on both.
- `DKS` stop 2.0001 ATR and `UNP` 2.0006 ATR trip a floor check on rounding alone; both are at the floor.
- `LULU` R:R is exactly 2.00 and `TLT` 2.35, `GLD` 2.29, `LEN` 2.14, `UNP` 2.12 all verified to the
  second decimal against fetched ATRs. No claimed figure anywhere now disagrees with its recomputation.

**Final: 17 entries, 13 distinct symbols.** ADBE, TLT and KHC were each captured more than once;
synthesis takes the last entry per symbol, and in every case the last one is the corrected version.
