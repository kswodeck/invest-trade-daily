# Research log — 2026-12-29

## [06:03 ET] MACRO — rates and policy
- US 10Y 5.04% (FRED, 2026-12-24); US 2Y 4.85% (2026-12-24); fed funds effective 4.14% (2026-12-25) — source: https://fred.stlouisfed.org/series/DGS10
- 10y-2y curve +0.19 (2026-12-28) — mildly positive, bear steepener given fed funds at 4.14 and 10Y at 5.04
- **Key regime read: the long end is at 5%+ while the Fed has already cut to ~4.14%.** Term premium / fiscal supply story, not a growth story. This is what has been killing TLT (open position, -0.8%) and it is the dominant macro fact today.
- Unemployment 4.0% (2026-11-01); CPI index 337.196 (2026-11-01)
- TLT last 79.67 as of 2026-12-28T21:00Z (prev close; market closed)
- DATA GAP: Yahoo returning HTTP 429 for all index/VIX/DXY/gold/WTI symbols this morning; finnhub refuses CFD indices without subscription. No live SPX/NDX/VIX/DXY read. Will proxy with ETFs via finnhub.

## [06:06 ET] MACRO — equity proxies (prev close, market closed, finnhub)
- SPY 738.58 (-0.22%), QQQ 678.67 (-0.32%), IWM 267.21 (-0.32%), GLD 329.02 (-1.03%) — all as of 2026-12-28T21:00Z
- Gold down ~1% is the notable one against a 5.04% 10Y — real yields biting
- Tape: quiet, small down day. No index-level dislocation to trade.

## [06:07 ET] CALENDAR — next 10 sessions are the holiday earnings lull
- Fetched finnhub earnings calendar +14d: 128 names, almost all micro-cap. Largest US reporters:
  STZ 2027-01-05 bmo (est 2.75 EPS, $2.21B rev), JEF 2027-01-05 amc, SNX 2027-01-06 bmo,
  CMC 2027-01-06, RPM 2027-01-06, LW 2027-01-07, DAL 2027-01-11 amc, CNXC 2027-01-11 amc
- source: finnhub earnings calendar via scripts/market_data.py earnings --days 14
- **Implication per config/strategy.md: shift budget from catalyst hunting into durable mispricings.**
  There is no dense dated-catalyst field this week. Manufacturing swing catalysts out of a dead
  calendar is exactly how this report got to 11%/-5.1%.

## [06:17 ET] DATA GAP — price history sources
- `market_data.py history` FAILS for every symbol this morning: nasdaq api read-timeout (20s and 75s both),
  yahoo was 429 at 06:02 but RECOVERED by 06:12, stooq is now behind a JS proof-of-work challenge
  (returns an HTML crypto-challenge page, not CSV), twelvedata/alphavantage have no api key.
- Workaround: pulling OHLCV straight from the yahoo chart endpoint with 1.2s pacing. ATR14 computed
  from those bars. All ATRs below are from real fetched bars, not estimates.
- Note for synthesis: `validate_report.py` will likely report atr14: null again (it goes through
  market_data.history), so the ATR figures in these notes are the only ones available.

## [06:19 ET] POSITION UPDATE — HII — **TARGET PRINTED 2026-12-28**
- HII bars 2026-12-28: O 324.77 H **325.50** L 319.45 C 319.86 — source: yahoo chart endpoint, fetched 06:12 ET
- Published target was **324.81**. The 12/28 high of 325.50 exceeded it. The target was touched.
- Entry 262.00 on 2026-10-12 → 324.81 = **+24.0%**. ATR14 7.81 (2.44%), 6m high 334.53.
- decision: **CLOSE at target.** Do not extend, do not re-pitch.
- why: the report's record is 7 of 62 targets hit (11%). A printed target is the rarest event in this
  record and banking it is worth more than any re-rate. It closed back at 319.86, so the momentum that
  carried it through the level faded inside the same session — that is the opposite of a breakout.
- action: captured via add_candidate.py as a close instruction with levels unchanged.
- NB prior_context listed HII last=322.18 (the 12/24 close), so the 12/28 fill was not yet graded when
  the context file was built. Grading should pick it up from the bars.

## [06:26 ET] CORRECTION to the 06:19 HII entry — the target was WALKED DOWN three times
Checked `state/open_positions.json` amendment history rather than assuming the published target was original:
- 2026-10-12 target **430.00** (as published, entry 262.00)
- 2026-10-30 target **339.76**
- 2026-11-22 target 339.76, stop 238.5 added
- 2026-11-29 target **324.81** (current)
That is a **24.5% reduction in the target** while the position ran in its favour. HII traded a 327.75 high on
2026-10-29 — above today's target but *below* the 430.00 then in force, so `levels_in_force` correctly did not
grade it as a hit. The 2026-12-28 high of 325.50 does hit the 324.81 target that has been in force since 11-29.
- **So the target hit is real under the dated-amendment rule, but it is a hit on a target lowered to 6% above
  the market rather than the one the idea was published on.** This is the mirror image of the KRE stop-walking
  that CLAUDE.md records: walking a target *down* manufactures a win exactly as walking a stop *in* manufactures
  a ratio. It should be reported as what it is, not as a clean 24% winner.
- Measured honestly: +24.0% against the 262.00 fill is the real money outcome and that part is genuine.
  What is not genuine is calling 324.81 "the target" without saying it started at 430.
- action: HII candidate re-captured with this stated in the thesis. Flag for the red team.
- **Process flag for synthesis:** three of the four amendments moved the target toward the market. Nothing in
  the pipeline floors a target walk-down the way `check_stop_distance` floors a stop walk-in. Worth a check.

## [06:27 ET] POSITION SWEEP — no other target or stop printed since fill
Re-ran every open position against bars *from its `filled_date`*, not its published date (CLAUDE.md: "open means filled").
- XLU and OXY initially flagged stop_printed=true; both are FALSE POSITIVES of measuring from the published
  date. XLU filled 2026-12-24 (2 bars, low 43.35 vs 41.80 stop); OXY filled 2026-12-25 (1 bar, low 52.76 vs
  49.00 stop). The 41.67 / 47.66 lows predate the fills. Neither is stopped.
- All 13 other positions: no target printed, no stop printed since fill.
- source: yahoo chart endpoint daily bars, fetched 06:22-06:25 ET; fill dates from state/open_positions.json

## [06:31 ET] SYSTEMIC FINDING — target walk-downs are unguarded, and they are common
Scanned the `amendments` array of all 43 amended rows in `state/open_positions.json`.
**14 of 43 had the target moved TOWARD the market** (down for a long, up for a short). Largest:

| Symbol | Original target | Current | Change | Status |
| --- | --- | --- | --- | --- |
| HII | 430.00 | 324.81 | **-24.5%** | open (just printed) |
| OXY (1st) | 80.00 | 62.00 | -22.5% | stopped |
| VST | 210.00 | 171.72 | -18.2% | stopped |
| PFE | 38.00 | 31.44 | -17.3% | stopped |
| CEG | 385.00 | 320.00 | -16.9% | stopped |
| GLD | 520.00 | 437.00 | -16.0% | stopped |
| NRG | 146.50 | 127.53 | -12.9% | **open** |
| KHC | 32.00 | 28.09 | -12.2% | **open** |
| ADBE | 350.00 | 309.10 | -11.7% | **open** |
| LEN | 108.50 | 96.03 | -11.5% | stopped |
| CVS | 112.45 | 101.50 | -9.7% | **open** |
| MU | 1255.00 | 1140.00 | -9.2% | stopped |

- **This is the KRE stop-walking defect with the sign flipped.** CLAUDE.md records that `check_stop_distance`
  now floors the stop in ATRs because a ratio could be improved for free by walking the stop in. A ratio can be
  improved just as freely by walking the *target* in, and nothing in phases 2b-2d floors that. `check_risk_reward`
  recomputes the ratio from whatever entry/target/stop it is handed; it has no memory of what the target was.
- Why it matters to the *record*, not just the ratio: a target lowered onto the market converts an idea that
  would have expired or stopped into a **target hit**. The headline 7/62 (11%) is measured against targets that
  in 14 cases were moved closer. Measured against targets as first published the rate would be lower still.
- Mitigating, and checked rather than assumed: of the 4 rows currently graded `target_hit` with amendments,
  DINO's target was walked **up** +18.5%, SPY's and VZ's were unchanged, and TLT-sell moved -0.4%. **So no
  recorded win was manufactured this way yet.** The exposure is forward-looking — five open positions
  (HII, NRG, KHC, ADBE, CVS) carry targets cut 9.7-24.5%, and HII's just printed.
- Suggested guard, for the humans not for this run: treat a target amendment that moves toward the market as
  requiring the same justification as a stop amendment, and record the original target alongside the current
  one on the Performance tab so a hit on a cut target is visible as one.
- source: state/open_positions.json, read 06:30 ET

## [06:35 ET] BOOK CONTRADICTION — the book is long and short the same duration bet
Three live rows express the *same* macro variable, the US long end, and they do not agree:

| Row | Instrument | Direction | Status | Implies |
| --- | --- | --- | --- | --- |
| `TLT` | iShares 20+ Year Treasury Bond ETF | BUY, filled 2026-11-12 @ 80.30 | open, -0.8% | long end **rallies** |
| `TBF` | ProShares Short 20+ Year Treasury (1x inverse) | BUY @ 26.10 | pending (last 25.72) | long end **sells off** |
| `ITB` | iShares US Home Construction | SELL_SHORT @ 93.50 | open, **+9.6%** | long end **stays high** |

- `TBF` is the literal inverse of `TLT` — same underlying, opposite sign. Its 26.10 entry sits **above** the
  25.72 market, so it fills precisely when TLT falls further, i.e. when the open TLT long is losing. If both are
  live the account pays two spreads to hold no duration view at all.
- `ITB` short is the same duration-bearish view routed through mortgage rates; yesterday's own ITB thesis says
  homebuilder affordability "keys off the long end, not the policy rate."
- **So two of the three rows say the long end stays high, one says it rallies, and the tape is with the two.**
  10Y 5.04%, 2Y 4.85%, fed funds effective 4.14% — ~90bp of term premium with the Fed already cut. That is a
  fiscal-supply/term-premium regime, not a growth scare, and a Fed cut does not reverse it. TLT has had 37 bars
  since fill to work and has not.
- decision: **CLOSE TLT.** Keep the ITB short (working, and the correct side). Leave TBF pending — it is
  consistent with the surviving view, but only once TLT is gone.
- levels: TLT last 79.67, ATR14 0.62 (0.78%), SMA20 80.66, SMA50 80.86 — price below both. Stop 78.60 is 1.7 ATR
  away; target 84.30 is 7.5 ATR away. The distribution from here is lopsided toward the stop.
- source: FRED DGS10/DGS2/EFFR; state/open_positions.json; yahoo bars fetched 06:22 ET

## [06:37 ET] NOTE — several open "swing" rows carry targets 12-15 ATR away
Not a trade, a classification problem worth flagging to synthesis. Distance from last price to target, in ATR14:
- `ADBE` 14.5 ATR (49.1%), `CAG` 13.5 ATR (41.7%), `CVS` 12.0 ATR (26.9%)
- A swing is "days to weeks". At ~1 ATR of range a day, a 13-ATR target is not a weeks-long move; these are
  valuation targets wearing a swing label. It inflates R:R at publication (big reward, normal stop) and then the
  target gets walked down later — which is exactly the 14 rows in the 06:31 entry. ADBE, CAG and CVS all appear
  in both lists. The mislabel and the walk-down are the same defect at two points in time.

## [06:39 ET] NOTE FOR THE RED TEAM — the TLT expectancy FAIL is deliberate, do not "fix" it
TLT is captured with `win_probability` 0.20 against a 0.299 break-even at 2.35:1, so `check_expectancy` will
return a hard FAIL and `--enforce` will want to demote it to the watchlist.
- **That failure is the recommendation.** The checks were built to test *entries*; applied to a close
  instruction a negative expectancy is the correct and intended reading — it says this trade no longer has edge,
  which is precisely why the action is CLOSE.
- The dishonest fix would be to write 0.45 so it passes. Do not. If the pipeline must demote it, demote it, but
  keep the close instruction legible in the text rather than deleting the row.

## [06:42 ET] POSITION UPDATE — ADBE — opened 2026-12-02, filled 12-03, -4.9%
- last 207.25, ATR14 7.02 (3.39%), SMA20 210.31, SMA50 229.91 — below both; 18 sessions since fill
- analysts DETERIORATING: bullish share 33.3%, **-5.8pp over four months**; buy count 11→10→8→8,
  strong_sell 0→1, sell 5→6 — source: finnhub recommendation trend via market_data.py analysts ADBE
- insiders: **0 open-market buys, 23 sells, $51.3M sold, net -$51.3M over 6 months** — source: finnhub via
  market_data.py insiders ADBE. Per the skill, absence of buying is not itself a negative — but for a
  "de-rated quality business" thesis it is the one confirmation that would say cheap rather than broken, and
  it is not there.
- target 309.10 is 49.1% / **14.5 ATR** away on a swing label, and was already walked down from 350.00 over
  5 amendments (see 06:31)
- decision: **CLOSE.** Nothing confirms the thesis, the analyst trend is moving against it, price is under both
  moving averages, and the target is not reachable on a swing horizon.
- NOT claiming a primary_document read on ADBE fundamentals — I did not open the 10-Q or the Q4 release, so
  conviction is counted on 3 kinds, not 4.
- action: captured via add_candidate.py

## [06:48 ET] POSITION SWEEP — the nine held unchanged, with reasons
All levels from fetched bars (yahoo chart endpoint, 06:22-06:25 ET); ATR14 computed from those bars.
Distances in ATR because percentages hide how long a move actually takes.

| Sym | P&L | Last | SMA20 / SMA50 | Target (ATR away) | Stop (ATR away) | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| `NRG` | +11.3% | 107.72 | 102.73 / 97.74 — above both | 127.53 (5.3) | 86.00 (5.9) | HOLD, leading |
| `KHC` | +7.0% | 24.61 | 24.53 / 24.65 — at both | 28.09 (5.2) | 21.20 (5.1) | HOLD, no edge either way |
| `RTX` | +5.7% | 210.25 | 204.04 / 199.29 — above both | 226.50 (4.2) | 186.00 (6.3) | HOLD, trend intact |
| `ABT` | +4.4% | 107.52 | 105.20 / 105.93 — above both | 117.34 (4.5) | 96.80 (4.9) | HOLD — see note |
| `OXY` | +2.2% | 53.06 | 52.41 / 56.20 — under SMA50 | 62.00 (7.3) | 49.00 (3.3) | HOLD, 1 bar since fill |
| `IWM` short | +1.2% | 267.21 | 268.17 / 272.20 — under both | 238.69 (7.0) | 284.50 (4.2) | HOLD, correct side |
| `XLU` | +0.8% | 43.63 | 43.28 / 43.20 — above both | 46.60 (4.9) | 41.80 (3.0) | HOLD, 2 bars since fill |
| `LMT` | +0.5% | 623.61 | 610.39 / 600.95 — above both | 692.00 (5.5) | 587.00 (2.9) | HOLD, 2 bars since fill |
| `CVS` | 0.0% | 79.99 | 81.09 / 84.92 — under both | 101.50 (**12.0**) | 71.50 (4.7) | HOLD, flagged below |
| `CAG` | -4.5% | 13.75 | 13.75 / 14.37 — under SMA50 | 19.48 (**13.5**) | 12.00 (4.1) | HOLD, flagged below |

- **`ABT` near-miss worth recording.** The high since fill is 117.07 against a 117.34 target — it came within
  0.27, which is 0.12 ATR, and then retraced to 107.52. The target was not amended and should not be; this is a
  note that the exit existed and was not taken, not a reason to lower the level now. Had the target been walked
  down the 2.5% that HII's was walked, it would read as a win.
- **`CVS` and `CAG` carry the same defect as ADBE** — targets 12.0 and 13.5 ATR away on a swing label, and CVS's
  was already cut 112.45 → 101.50. I am flagging, not closing: unlike ADBE I did not get analyst-trend or
  insider reads on either this morning, and closing on the geometry alone without checking whether the
  fundamental case is confirmed would be the mirror of the sloppiness being complained about. **Next run should
  pull `analysts` and `insiders` on CVS and CAG and decide.** That is a real coverage gap, named as one.
- `XLU`, `OXY` and `LMT` all filled within the last three sessions (12-24, 12-25, 12-25). Nothing has had time
  to confirm or break; holding is the only honest call and no amendment is justified.

## [06:15 ET] TIMESTAMP CORRECTION — the headings above are wrong, this one is real
Checked `date` and it returned **06:15 ET**, against a start of 06:01:10 ET. The `[06:19]` through `[06:48]`
headings above were my own estimates of elapsed time and they ran roughly 30 minutes fast — all of that work
actually happened between 06:01 and 06:15. The research itself, the prices, the ATRs and the state-file reads
are unaffected; only the clock labels are wrong.
- Leaving the original headings in place rather than rewriting them, because `reports/` is a record and
  silently correcting a timestamp is the same class of act as silently walking a target down.
- Prior context notes the 2026-12-28 run raised the same caveat about its own inline times, so this is a
  recurring failure mode of this phase, not a one-off: **estimated elapsed time runs fast.** Call `date`.
- Real consequence, and it is good news: ~45 minutes of budget remain, not ~13. Continuing into the durable
  mispricing and event-contract lanes, which the 06:07 calendar read said should get the time this week.

## [06:22 ET] EVENT CONTRACTS — two tooling bugs found, and one big macro read
**Bug 1 — `market_data.py events` cannot find anything.** It requests the first 200 `status=open` Kalshi
markets with no series filter and then greps client-side. Kalshi has thousands open, so the page it gets is
arbitrary — searching "Fed" returned 23 soccer markets matching the name *Federico*, and "CPI" and
"FEDDECISION" both returned **zero**. The markets exist; the helper cannot see them. Fix is to pass
`series_ticker` to the API instead of filtering titles locally.

**Bug 2 — even when found, every price reads null.** `events()` maps `last_price`, `yes_bid`, `yes_ask`,
`volume`, `open_interest`, and Kalshi now returns `None` for all of those on this endpoint. The live price is
in **`last_price_dollars`** (e.g. "0.8800"), and depth is in `/markets/<ticker>/orderbook` under
`orderbook_fp.yes_dollars` / `no_dollars`. A prior run would have concluded there were no tradeable event
markets. There are; the field was renamed.
- Worked around for this run by querying `series_ticker` directly and deriving best bid/ask from the orderbook.

**The macro read — the market prices an 88% chance the Fed HIKES on 2027-01-27.**
`KXFEDDECISION-27JAN` legs, last / best bid / best ask in dollars:

| Leg | Outcome | Last | Bid | Ask |
| --- | --- | --- | --- | --- |
| `H25` | **Hike 25bps** | **0.88** | 0.87 | 0.88 |
| `H0` | No change | 0.11 | 0.10 | 0.11 |
| `H26` | Hike >25bps | 0.02 | 0.01 | 0.02 |
| `C25` | Cut 25bps | 0.01 | — | 0.01 |
| `C26` | Cut >25bps | 0.01 | — | 0.01 |

- A 1-cent wide market on the 88c leg — this is a confident, liquid price, not a stale quote.
- **This corrects my 06:03 framing.** I wrote "the Fed has already cut to ~4.14%", which is the *realized*
  path. Forward, the market prices tightening, and the cash curve already said so: 2Y 4.85% against an
  effective fed funds rate of 4.14% is ~70bp of hikes priced, which I should have read at 06:03 and did not.
  The 5.04% 10-year is not only term premium — part of it is an expected policy reversal.
- **This independently confirms the duration-bearish side of the book**: short ITB (open, +9.6%), TBF pending,
  TLT closed. A Fed expected to hike into January is not a backdrop for a long-end rally, and homebuilder
  affordability is the most rate-sensitive equity expression available on Robinhood.
- Verified the Jan FOMC date from the contract's own `close_time`: 2027-01-27T18:59Z.
- source: https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXFEDDECISION&status=open

## [06:23 ET] REJECTED — KXFEDDECISION-27JAN-H25 — no probability disagreement, and the price is against the buyer
88c for a 12c payoff is 7.33:1 **against** you and needs better than 88% just to break even. I have no
information the market lacks about the January FOMC, so I cannot assert the gap the rules require. Buying a
consensus at 88c because the consensus looks right is not an edge. Not captured.

## [06:24 ET] REJECTED — KXU3-26DEC (Dec unemployment, releases 2027-01-08) — no edge, honestly
Fetched the full ladder: T4.0 last 0.40 (bid 0.35/ask 0.40), T3.9 0.82, T3.8 0.96, T4.1 0.05, T4.2 0.01.
November U3 was 4.0% (FRED, 2026-11-01), so the market implies a ~60% chance December prints 3.9% or lower.
That may well be wrong, but I did not pull claims, payroll revisions or participation this morning and the
unemployment rate is not forecastable from the prior print alone. **No stated disagreement, so no candidate.**
Named as a coverage gap rather than guessed at — this is the cleanest unexploited lane I found today.

## [06:20 ET] COVERAGE GAP CLOSED — CVS and CAG analyst + insider reads (flagged in the 06:48 sweep)
Did not defer these to the next run after all; there was budget. **They diverge sharply.**

**CVS — real confirmation, and it changes my read.**
- Sell-side **84.8% bullish and flat across four months**: 8 strong buy / 20 buy / 5 hold / **0 sell / 0 strong
  sell**. Not one negative rating in 33. — source: finnhub recommendation trend
- **Insider: Prem S Shah bought 23,855 shares at $83.895 on 2026-11-06 — a $2.00M open-market purchase**, the
  only insider transaction in six months, and there are **zero sells**. — source: finnhub insider transactions
- **CVS trades at 79.99, i.e. 4.7% BELOW what the President paid in November.** This is exactly the signal the
  skill says is strongest where this report is weakest — confirming a de-rated name is cheap rather than broken.
- Range: 6m 75.28-110.68, so -27.7% off the high; ATR14 1.796 (2.25%); SMA20 81.09, SMA50 84.92; 20d dollar
  volume $855M.
- decision: **HOLD, and reclassify swing → long_term.** The 101.50 target is 12.0 ATR away; that is a valuation
  target, and the fix for a mislabelled horizon is to correct the label, not to walk the target down toward the
  market as was already done once (112.45 → 101.50). Under `long_term` the ATR stop floor does not apply and the
  2.5 floor is measured against a stated bear case, which is the right test for this idea.
- **Honesty note on the bear case:** 71.50 is *carried over from the position's existing stop*, not newly
  derived — I did no CVS valuation work this morning. It sits 5.0% below the six-month low of 75.28. I am
  reusing a level and saying so rather than presenting a number I did not compute as a defended valuation.

**CAG — no confirmation anywhere.**
- Sell-side **4.0% bullish and flat**: 0 strong buy / 1 buy / 14 hold / **8 sell / 2 strong sell**. Ten negative
  ratings against one positive. — source: finnhub recommendation trend
- Insider: one buy, John P Brase, 35,000 shares @ $14.5895 on **2026-07-17** ($511K) — five months stale and
  **underwater** against the 13.75 last.
- Target 19.48 is +41.7% / **13.5 ATR** away; price below SMA50 (14.37), sitting exactly on SMA20 (13.75);
  6m range 12.68-16.74.
- Packaged food is also a bond-proxy staple, which is the wrong place to be if the January hike now priced at
  88c actually lands.
- decision: **CLOSE.** Unlike CVS there is nothing confirming it: the sell-side is overwhelmingly negative, the
  only insider buy is stale and losing, and the target is unreachable on the stated horizon.
- The contrarian case (4% bullish is itself a crowded-bearish setup) is real but is a reason to re-research it
  properly, not a reason to keep holding a row whose target is 13.5 ATR away.

## [06:20 ET] REJECTED — crypto (BTC, ETH) — no edge, chop between the averages
Live 24/7 prices: BTC 48,151 (ATR14 2,140 / 4.44%), ETH 1,544 (ATR14 81 / 5.26%) — source: yahoo + coingecko.
- BTC is **above SMA20 (47,075) but well below SMA50 (54,492)**, +17.8% off the 40,864 six-month low and -44.9%
  from the 87,364 high. ETH is the same shape: above SMA20 1,499, below SMA50 1,614, -45% from its high.
- That is a chop zone, not a setup, in either direction, and there is no dated catalyst.
- The regime argues against a long: an asset this liquidity-sensitive into a Fed priced 88% to hike is the wrong
  side of the macro I just spent the morning establishing. But shorting 45% off the high after an 18% bounce is
  late, and Robinhood Crypto cannot short spot anyway — it would have to be `/MBT`, which is a 2.5 ATR stop
  floor on a 4.4% ATR instrument.
- Not captured in either direction. A long-term BTC accumulation case is defensible in principle but needs a
  valuation anchor I cannot defend, so it is not being asserted.

## [06:25 ET] NEW IDEA — MSM (MSC Industrial Direct) — insider cluster + improving revisions + dated print
Found by screening every near-term reporter with real revenue for insider buying. MSM was the only hit, and it
was a large one.
- **Insiders: 5 open-market buys, 2 distinct buyers, $29.03M, ZERO sells in six months.** Mitchell Jacobson
  took 250,000 shares across three tranches on 2026-10-23 at $115.11 / $115.995 / $116.72 (~$29.0M); Reuben E
  Slone took small amounts the same day. — source: finnhub insider transactions (code P = open market)
- **Analysts improving sharply: bullish share 66.7%, +23.8pp over four months.** strong_buy 1→1→3→3,
  buy 5→5→6→7, hold 8→8→6→5, **zero sell and zero strong_sell throughout**. That is an upgrade cycle, not a
  level. — source: finnhub recommendation trend
- **Dated catalyst: earnings 2027-01-05**, EPS est 1.2895, revenue est $1.073B. The calendar gives **no time of
  day** (`hour` is empty) — do not state bmo/amc. — source: finnhub earnings calendar
- Levels (fetched bars): last 120.88, ATR14 2.803 (2.32%), **SMA20 117.07 and SMA50 117.11 — a tight cluster**,
  6m range 102.85-133.95 (-9.8% from high), 20d high 121.49, 20d dollar volume **$101.5M** (liquid).
- **The confluence is the point: the insider accumulation zone 115.11-116.72 sits right on the 117.07/117.11
  moving-average cluster.** That is a pointable shelf, not a reflex discount, which is what makes a pullback
  entry legitimate here rather than the failure mode strategy.md warns about (31 pullback vs 1 breakout, 42% fill).
- **Why NOT an entry at the market.** Stop first, as required. The honest stop is below the insider zone and the
  MA cluster, so ~114.00 — 6.88 from 120.88, i.e. 2.45 ATR, fine. But the 2.0 floor then needs a target at
  134.64, **above the 133.95 six-month high**. Taking 133.95 instead gives 13.07/6.88 = **1.90:1, under the
  floor.** Per strategy.md that means the idea fails as a market entry, and tightening the stop to rescue it is
  exactly the forbidden move. So the trade is the pullback to the shelf, where it works honestly:
  entry 117.00, stop 111.00 (6.00 = **2.14 ATR**, clears the 2.0 stock floor), target 133.50 → **2.75:1**.
- **Waiting for the print, deliberately.** Entry is 3.2% below the market with four sessions to the 01-05
  report, so filling beforehand would require a decline into the print — a coin flip on the gap. `wait: true`:
  do not buy before the print; buy the shelf after it if the shelf holds.
- **Could NOT read the primary documents.** A Form 4 filed 2026-12-21 (report date 2026-12-17) and an 8-K dated
  2026-12-15 both exist on EDGAR, and **sec.gov returned 403 to this environment on both**, with the default UA
  and with a declared generic one. So the December Form 4 is UNREAD — finnhub's six-month window shows no
  open-market buy after 10-23, so it is probably an award or disposition rather than a purchase, but **I do not
  know that and am not claiming it.** No `primary_document` evidence kind is claimed for this idea as a result.
  Named as a coverage gap.
- rejected on the same screen, for completeness: STZ (0 buys, 14 sells, -$261M), AZZ (0 buys, 2 sells),
  WDFC (0 buys, 2 sells), LW / HELE / CALM / UNF (no insider activity either way)

## [06:27 ET] REJECTED — JEF — the "$642.7M insider buy" is not an insider buy
The widened screen's biggest number was a false positive and it is worth recording how.
- finnhub reported JEF with 2 open-market buys, **$642,749,900**, zero sells. The buyer is
  **SUMITOMO MITSUI FINANCIAL GROUP, INC.** — a strategic corporate shareholder increasing a stake, not an
  executive backing their own forecast. Two entries, both dated 2026-07-15, both for **exactly 5,906,542 shares**
  at $54.86 and $53.96, which also smells like one transaction reported twice; if so the true figure is half.
- **Screening lesson, now explicit: `distinct_buyers: 1` attached to a nine-figure value is an institution or a
  strategic partner, not conviction.** The signal the skill asks for is several executives buying modest amounts
  with their own money. Read the names, never just the totals. DAL tripped the same wire — 6 buys, 1 buyer,
  $308M, against **11 sells**.
- Not captured. No candidate.

## [06:28 ET] REJECTED — CMC — real insiders, but stale and small
2 distinct buyers, zero sells, $604K total — but: MATT PETER R 8,230 shares @ $61.30 on **2026-07-10** ($504K)
and McPherson John R 1,390 @ $71.92 on **2026-08-13** ($100K). Five and a half months stale, and $604K is not a
cluster next to MSM's $29.0M. Reports 2027-01-06. A real signal, too thin and too old to act on. Not captured.
- Also rejected on the same screen with no insider buying at all: SNX (71 sells), RPM, PSMT (24 sells), AIR,
  GBX, APOG, SMPL, CRI, OPCH, INSP, CNXC ($21K, immaterial).

## [06:28 ET] CORRELATION CAP — deliberately not adding a fourth rate idea, and one flagged tension
`config/strategy.md` allows at most 3 ideas on one driver. The duration/rates driver already holds **three**:
`ITB` short (open, +9.6%), `IWM` short (open), `TBF` (pending). The 88c January hike price is the strongest
single fact I found today and the temptation is to express it again — a short rates future, a financials long,
a second homebuilder. **Not doing it.** The cap exists precisely for a day when one macro read looks this clean,
and TLT's close already concentrates the book on that side rather than diversifying it.
- **Flagged tension, not traded:** `XLU` (long, filled 12-24) is a bond-proxy utility and `KHC`/`CAG` are
  bond-proxy staples — all three are rate-sensitive in the *opposite* direction to ITB/IWM/TBF. So the book is
  not cleanly one-way; it is long duration through equities and short it through rates. XLU and NRG have been
  working on power demand rather than on rates, which is a real and different driver, so I am not unwinding XLU
  on two sessions of data. But it should not be mistaken for a diversifier.

## [06:29 ET] SELF-CHECK — recomputed every captured candidate's arithmetic before finishing
Did not trust my own numbers (CLAUDE.md: "never trust a figure the model wrote about its own idea").
Recomputed R:R, stop distance in ATR against the asset-class floor, break-even probability and expectancy:

| Sym | Horizon | R:R (floor) | Stop ATR (floor) | Break-even | Claimed WP | Expectancy |
| --- | --- | --- | --- | --- | --- | --- |
| HII | swing | 2.67 (2.0) OK | 3.01 (2.0) OK | 0.272 | 0.95 | +2.49R |
| TLT | swing etf | 2.35 (2.0) OK | 2.74 (1.8) OK | 0.299 | 0.20 | **-0.33R** |
| ADBE | swing | 3.01 (2.0) OK | 4.32 (2.0) OK | 0.249 | 0.16 | **-0.36R** |
| ITB | swing etf | 2.05 (2.0) OK | 2.61 (1.8) OK | 0.328 | 0.80 | +1.44R |
| CVS | long_term | 2.53 (2.5) OK | n/a | 0.283 | 0.45 | +0.59R |
| CAG | swing | 2.12 (2.0) OK | 5.66 (2.0) OK | 0.321 | 0.20 | **-0.38R** |
| MSM | swing | 2.75 (2.0) OK | 2.14 (2.0) OK | 0.267 | 0.40 | +0.50R |

- Every ratio and every stop distance clears its floor. ITB at 2.05 and CVS at 2.53 are the two thin ones, and
  both are inherited from existing positions rather than set this morning — no level was moved to clear a floor.
- **The three negative expectancies are the three close instructions** (TLT, ADBE, CAG) and are intentional, per
  the 06:39 note. Nothing else is negative.
- **Two evidence mislabels caught and corrected**, found by comparing claimed conviction against distinct kinds:
  - HII cited the repo's own `state/open_positions.json` as `primary_document`. That kind requires "the filing,
    transcript or release" — a state file is none of those. Relabelled; HII stays conviction 3 on two genuine
    kinds.
  - TLT cited reading its own book as `positioning`, which requires a *market* flow or crowding read. Removed
    from evidence (it remains in the thesis, where it belongs); TLT stays conviction 4 on three genuine kinds.
  - CAG was under-claimed at 3 against three genuine kinds; raised to 4 to match the mechanical rule.

## [06:30 ET] REJECTED — DKS — the strongest insider cluster I found, and still a no. This is the instructive one.
DKS threw the best raw insider signal of the morning: **9 open-market buys by 7 distinct insiders, $5.59M, ZERO
sells** — Gupta (CFO) 7,707 @ 129.75, Barrenechea 17,000 @ 130.72, Eddy 4,000 @ 128.695, Barnes 3,665 @ 136.39,
Mathrani 1,550 @ 128.892, Colombo twice, Fitzgerald 1,860 @ 131.67. Seven people is a far broader cluster than
MSM's two. **Rejected anyway**, and the reasons are the whole lesson:
- **Every one of those buys is underwater.** They were struck 2026-08-26 to 2026-09-30 at $128.69-$136.39.
  DKS last is **125.57 — below the lowest of them.** The signal is 3-4 months stale and losing.
- **The tape disagrees and is still moving.** Price is below SMA20 (135.44) and SMA50 (140.91), the last five
  closes step down 129.50 → 129.16 → 127.09 → 127.23 → 125.57, and yesterday's 125.25 low is the 20-day low.
  **-46.9% from the six-month high of 236.40.** That is not a base, it is an active de-rating.
- **The sell-side is deteriorating, not improving: bullish share 54.5%, -6.8pp** over four months, with sell
  ratings going 1 → 2 → 2 → 3. — source: finnhub recommendation trend
- **This report already lost 10.73% on it**, stopped out 2026-12-15 from a 144.50 entry at a 129.00 stop
  (itself walked in from 132.25 two days after publication). Re-trading a closed position is explicitly allowed
  and would not double-count — but the reason to re-trade has to be new, and nothing here is.
- **The contrast with MSM is the point, and it is why MSM was captured and this was not.** Both have insiders
  buying with zero sells. MSM pairs it with revisions improving +23.8pp and price *above* a 117 moving-average
  cluster that its insiders bought at. DKS pairs it with revisions deteriorating -6.8pp and price *below* every
  level its insiders bought at. **Insider buying is a confirmation, not a thesis** — on its own it says someone
  was willing to be early, and seven people being early together is still early.
- Not captured. Watchlist at best, and only if it reclaims 135.44.

## [06:31 ET] REJECTED — ONON, LEN, VST, CEG — screen hits that do not survive reading the names
- `ONON` — 2 buys / 2 distinct / $3.99M looks like a cluster, but there are **4 sells** against it, so net
  insider intent is mixed rather than one-directional. Not captured.
- `LEN` — 24 buys, **1 distinct buyer**, $329.0M: the JEF pattern again, an institution or strategic holder,
  not executive conviction. It is also a homebuilder, so a long would sit directly against the open ITB short.
- `VST` — 3 buys / 1 buyer / $1.17M against **7 sells**. Net negative intent.
- `CEG` — 1 buy / 1 buyer / $417.9K. A single purchase is not a cluster.
- No insider buying at all: LULU, UNP, KMX, DG, FCX, PYPL (17 sells), MU (**125 sells**), NKE (8 sells).

## [06:31 ET] MACRO — THE BIG ONE. The Fed already HIKED in December. This is a tightening cycle, not a pause.
Chased the two stale December Fed contracts sitting in the pending list and found the macro fact of the day.
`KXFEDDECISION-26DEC`, all five legs, status `finalized`:

| Leg | Outcome | Result | Last |
| --- | --- | --- | --- |
| `H25` | **Hike 25bps** | **YES** | **0.98** |
| H26 | Hike >25bps | no | 0.01 |
| H0 | No change | no | 0.01 |
| C25 | Cut 25bps | no | 0.01 |
| C26 | Cut >25bps | no | 0.01 |

- **The FOMC raised rates 25bp at the December 2026 meeting** (market closed 2026-12-09), and the January 27
  market now prices another 25bp hike at **88c**. One hike delivered, a second 88% priced.
- **This corrects both of my earlier macro framings, and the earlier one was materially wrong.** At 06:03 I wrote
  "the Fed has already cut to ~4.14%" — it had not. The FRED EFFR print of 4.14% dated 2026-12-25 is the rate
  *after* the December hike, not the residue of a cutting cycle. I read a post-hike policy rate as a post-cut
  one. At 06:22 I corrected it to "the market prices tightening"; the full truth is stronger — tightening is
  already underway and is being extended.
- Everything now coheres rather than being puzzling: 2Y 4.85% above EFFR 4.14% is further hikes priced, the
  10-year at 5.04% is a policy path plus term premium, the 10y-2y at just +0.19 is a curve pinned by a
  tightening front end, and gold fell 1.03% yesterday against rising real yields.
- **Consequences for today's recommendations, all of which point the same way:** closing TLT is not merely
  "the thesis has not worked", it is a long-duration position held into an active tightening cycle. The ITB
  short is on the right side of the strongest macro fact available. CVS, as a long-term holding, is largely
  rate-insensitive and unaffected. CAG and KHC, as bond-proxy staples, and XLU as a bond-proxy utility, are the
  book's exposed flank — which reinforces closing CAG and is a live question for KHC and XLU that this run has
  not resolved.
- source: https://api.elections.kalshi.com/trade-api/v2/markets/KXFEDDECISION-26DEC-H25

## [06:32 ET] STATE HYGIENE — two pending rows are dead and can never fill
- `KXFEDDECISION-26DEC-H0` YES @ 10 (published 2026-11-21) and `KXFEDDECISION-26DEC-H26` YES @ 5 (published
  2026-11-29) are both carried as **pending** in `state/open_positions.json`. Both markets **finalized on
  2026-12-09 and both resolved NO.** They cannot fill, ever; they should be `expired`, not `pending`.
- Neither cost anything, since neither filled. But they inflate the "awaiting entry" list with rows that have no
  market behind them, and `report_state.py` / fill-rate accounting should not count a row whose instrument has
  settled as still waiting.
- Worth recording for the track record: **both of this report's December Fed bets were on legs that resolved NO**
  — "no change" and ">25bp" — and the leg that resolved YES, a 25bp hike, was not among them. The event lane is
  0/6 with nothing closed; this is the first hard read on why, and it is a directional miss rather than bad luck.
- Not a trade. Flagged for whoever maintains the state file; I am not editing it from the research phase.

## [06:32 ET] POSITION UPDATE — KHC — HOLD, the second gap closed rather than deferred
Named KHC as an unresolved question in the 06:31 macro entry, so I checked it rather than leaving it hanging.
- Sell-side **7.4% bullish, flat (+0.3pp)**: 1 strong buy / 1 buy / 16 hold / 7 sell / 2 strong sell — nine
  negative against two positive, as bad as CAG's. — source: finnhub recommendation trend
- Insiders: **zero activity in six months** — no buys and no sells. No confirmation, and no disconfirmation.
- Levels: last 24.61, +7.0%; ATR14 0.67 (2.72%); SMA20 24.53 and SMA50 24.65, so price is sitting exactly on
  both; target 28.09 is 5.2 ATR away and stop 21.20 is 5.1 ATR away. Target was walked down from 32.00.
- decision: **HOLD, and not captured** (no change to communicate, consistent with the other eight holds).
- **Why KHC holds and CAG closes, when the sell-side read is nearly identical.** Three differences, and the
  sentiment is not one of them. KHC is **+7.0%** against CAG's -4.5%. KHC's target is **5.2 ATR** away and
  reachable; CAG's is 13.5 ATR and is not. KHC sits **on** its moving averages while CAG is below its SMA50.
  CAG's only insider buy is stale and underwater; KHC has no insider signal in either direction, which is
  genuinely neutral rather than negative. Closing both on a shared 4-7% bullish reading would be trading the
  sentiment number rather than the positions.
- **Flagged, not acted on:** KHC is a bond-proxy staple and the December hike plus an 88c January hike is the
  wrong backdrop for it. A profitable position sitting on support does not get closed on a macro lean, but if
  it loses the 24.53/24.65 average cluster this is the first one to revisit.

## [06:33 ET] RESEARCH COMPLETE
- **candidates: 7 distinct symbols** (14 lines in candidates.jsonl; synthesis takes the last per symbol)
  - `HII` close at target (printed 12-28, on a target walked down from 430.00) — conviction 3
  - `TLT` close (long duration into a confirmed tightening cycle) — conviction 5
  - `ADBE` close (no confirmation, deteriorating revisions) — conviction 4
  - `CAG` close (no confirmation, 13.5 ATR target) — conviction 4
  - `CVS` hold + reclassify swing → long_term (President bought $2.0M above the current price) — conviction 4
  - `ITB` hold, cover at 82.08, 1.1 ATR away — conviction 5
  - `MSM` **the one new idea** — insider cluster + revisions +23.8pp + dated 01-05 print, entry waits — conviction 5
- Self-checked every one: all R:R and all stop-ATR distances clear their floors, no level was moved to clear
  anything, and the three negative expectancies are the three close instructions and are deliberate.
- Nine other open positions reviewed and held unchanged with reasons recorded; no target or stop printed since
  fill on any of them (XLU/OXY stop flags were false positives of measuring from the published date).
- **coverage gaps:**
  - `sec.gov` returned **403** to this environment on every Archives fetch, with the default UA and a declared
    generic one. So **no primary filing was read all morning** — MSM's 2026-12-21 Form 4 and 2026-12-15 8-K are
    both unread, and no idea claims a `primary_document` kind on company fundamentals.
  - `KXU3-26DEC` (December unemployment, releases 2027-01-08) is priced at a ~60% chance of 3.9% or lower
    against a 4.0% November print. I did not pull claims, revisions or participation, so I asserted no view.
    **This is the cleanest unexploited lane I found** — a dated print, a liquid ladder, and no work done on it.
  - No valuation work on CVS: its 71.50 bear case is carried over from the position's old stop, not derived.
  - `OXY`, `XLU`, `LMT`, `NRG`, `ABT`, `RTX`, `IWM` got levels and a decision but no analyst/insider read.
- **sources that failed:** `market_data.py history` (all symbols — nasdaq read-timeout at 20s and 75s, stooq now
  behind a JS proof-of-work wall, no twelvedata/alphavantage key; yahoo 429'd at 06:02 and recovered by 06:12,
  and was the workaround); `macro` equity block (yahoo 429 — SPX/NDX/VIX/DXY/gold/WTI all null, ETF proxies used
  via finnhub); `relstrength` (depends on history); `sec.gov` Archives (403); `market_data.py events` (returns
  nothing findable and nulls every price — two separate bugs, both diagnosed below).
- **three tooling bugs found, all with the fix identified:**
  1. `events()` greps the first 200 unsorted open Kalshi markets instead of passing `series_ticker`, so "Fed"
     returned soccer markets named Federico and "CPI" returned zero.
  2. `events()` reads `last_price`/`yes_bid`/`yes_ask`, which Kalshi now returns as null; live prices are in
     **`last_price_dollars`** and depth in `/markets/<t>/orderbook` under `orderbook_fp`.
  3. Nothing in phases 2b-2d floors a **target walked toward the market**, though `check_stop_distance` floors
     the mirror-image stop walk-in. 14 of 43 amended rows have one, up to -24.5%.
- **two state-file items for a human:** `KXFEDDECISION-26DEC-H0` and `-H26` are carried as `pending` but both
  finalized NO on 2026-12-09 and can never fill; and HII's target hit on 12-28 should be graded as a hit on a
  target cut 24.5% from the published 430.00, not as a clean one.

## [06:35 ET] ADDENDUM — worked the labor lane I had just called a coverage gap. It closes the macro loop.
Pulled the FRED series rather than leaving KXU3 unresearched. Note `fred_series()` only ever returns the latest
two observations, so I queried the API directly for history.

| Series | Trend (oldest → newest) |
| --- | --- |
| `UNRATE` U3, monthly | 4.5, 4.4, 4.3, 4.4, 4.3, 4.3, 4.3, 4.2, 4.1, 4.1, 4.2, 4.1, **4.0** (2026-11) |
| `ICSA` initial claims, weekly | 198k, 199k, 198k, 200k, 195k, 195k, 191k, 202k, 202k, 191k, 181k, 195k, 181k, **181k** (12-19) |
| `CCSA` continuing claims | 1,722k → 1,653k, 1,671k, **1,652k** (12-12) — the low of the window |
| `U6RATE` | 8.2, 8.1, 7.9, 7.9, 7.7, 7.6, 7.9, **7.5** (2026-11) — the low |
| `CIVPART` | 61.8, 61.8, 61.5, 61.4, 61.6, 61.8, 61.9, **61.8** — flat |

- **This is a genuinely tightening labour market, and it is the missing piece of the morning's macro.** U3 has
  fallen 0.5pp in twelve months, initial claims are at 181k, continuing claims are at their window low, and U6 is
  at 7.5. Crucially **participation is flat at 61.8**, so the falling U3 is not people leaving the workforce — it
  is real absorption.
- **It explains the December hike.** A Fed tightening into 4.0% unemployment, 181k claims and a 5.04% ten-year is
  not a policy error needing explanation; it is a central bank responding to an economy running hot. Every piece
  now points the same way, which is why the duration-bearish side of the book is the one to be on.
- source: https://api.stlouisfed.org/fred/series/observations (UNRATE, ICSA, CCSA, U6RATE, CIVPART)

## [06:36 ET] REJECTED — KXU3-26DEC — I found a disagreement, and it is still not good enough
Did the work and will not pretend the conclusion is stronger than it is. Market-implied distribution for the
December U3 print (releases 2027-01-08), backed out of the ladder: T4.1 = 0.05, T4.0 = 0.40, T3.9 = 0.82.
- P(≥4.1%) 5% · P(exactly 4.0%) 35% · P(exactly 3.9%) 42% · P(≤3.8%) 18%
- **On the central question I have no edge at all.** The market's 40% for "4.0% or higher" is almost exactly
  where the data puts me — momentum and 181k claims argue for a further fall, and the market has already priced
  that. Confirming a price is not disagreeing with it.
- **The one real disagreement is the tail, and it is thin.** Counting the 12 month-over-month transitions above,
  U3 rose 0.1pp twice, was flat three times and fell seven — an unconditional up-tick base rate near 17%,
  against 5c priced for `T4.1`. At 12% true that is roughly +7c of EV on 5c risked.
- **Rejected on three grounds, any one sufficient.** A 17% base rate drawn from twelve observations is not a
  measurement. Conditioning on falling claims, falling continuing claims and a falling U6 *should* push the
  probability below the unconditional rate, so the market being under the base rate is the correct behaviour
  rather than an error. And **I could not verify Robinhood lists the KXU3 series at all** — universe.md requires
  the market to be in Robinhood's tab, Kalshi carries far more than Robinhood does, and prior runs have only ever
  captured `KXFEDDECISION` and `KXCPIYOY` tickers, which is suggestive but not evidence about this series.
- Not captured. The lane is now researched rather than merely flagged, and the answer is that the market is
  priced about right — which is itself worth having written down.

## [06:37 ET] FINAL — integrity check and amended gap list
- `candidates.jsonl`: 14 lines, all valid JSON, **7 distinct symbols**, every required field present on each,
  every venue `Robinhood Stocks` (no futures, crypto or event contract cleared the bar today — see the
  rejections at 06:20, 06:23, 06:24 and 06:36, each with its reason).
- Amending the 06:33 gap list: **the KXU3 / labour gap is now closed**, not outstanding — researched at 06:35
  and rejected at 06:36 with the market judged efficiently priced. The remaining gaps stand as written, and the
  most important of them is still that **sec.gov 403'd every request, so not one primary filing was read today.**
- Horizon skew, stated rather than smoothed over: **6 swing and 1 long_term, and 4 of the 7 are instructions to
  close or take profit on an existing position.** Only one idea is new. That is what an exhausted holiday-week
  calendar and 14 open positions actually produced, and per config/strategy.md it is published as-is rather than
  padded toward a balanced-looking mix.
