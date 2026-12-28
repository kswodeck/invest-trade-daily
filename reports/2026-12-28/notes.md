# Research log — 2026-12-28

## [06:03 ET] MACRO — rates, policy, regime
- UST 10y **5.02%** (2026-12-22), prev 5.02 — source: FRED DGS10 https://fred.stlouisfed.org/series/DGS10
- UST 2y **4.85%** (2026-12-22) — source: FRED DGS2
- Fed funds effective **4.14%** — source: FRED DFF
- 10y-2y curve **+0.19** (2026-12-24), widening from +0.17 — bear steepener territory
- Unemployment **4.0%** (Nov 2026), down from 4.1% — source: FRED UNRATE
- CPIAUCSL index 337.196 (Nov) vs 337.476 (Oct) = **-0.08% m/m**, outright monthly decline — source: FRED CPIAUCSL
- TLT **79.67** (-0.28%, finnhub, pre-session) — long bond at/near lows; our TLT long is underwater
- REGIME READ: long end at 5%+ with Fed funds 4.14% and inflation flat/negative m/m = term-premium
  story, not an inflation story. Steepener with soft inflation is historically equity-tolerant but
  brutal for duration and rate-sensitive longs (TLT, ITB short is working, XLU long is the question).
- DATA GAP: Yahoo endpoints returning HTTP 429 across the board this morning — ^GSPC, ^NDX, ^DJI,
  ^RUT, ^VIX, ES/NQ futures, DXY, gold, WTI all `ok: false`. Finnhub covers ETFs/equities only
  (no index or CFD data on this plan). Index/VIX/futures levels are UNKNOWN this run; proxy via ETFs.

## [06:10 ET] DATA QUALITY — no OHLCV history source is reachable this run
- `market_data.py history` fails for EVERY symbol tried (HII, ITB, TLT, SPY). All five fallbacks dead:
  - nasdaq: ReadTimeout on api.nasdaq.com (both stocks and etf paths, 20s), reproduced 3×
  - yahoo: HTTP 429 Too Many Requests on query1 and query2
  - stooq: returns a JS proof-of-work challenge page, no CSV
  - twelvedata / alphavantage: env vars present but EMPTY — no api key
- finnhub `stock/candle` returns `{"error":"You don't have access to this resource."}` on this plan.
- CONSEQUENCE: **no true ATR14 is computable this run.** Prior runs had the same gap —
  `reports/2026-12-24/report.json` carries `atr14: null` / `stop_atr_multiple: null` on all 14 ideas.
- WORKAROUND, stated so it can be audited: finnhub `stock/metric` exposes `3MonthADReturnStd`,
  which is ANNUALISED return stdev in % (TLT 11.38 → 0.72%/day, correct for TLT; HII 40.21 → 2.53%/day).
  Daily sigma = ADReturnStd / sqrt(252). ATR typically runs ~1.25x close-to-close daily sigma, so
  **est_ATR = price * (ADReturnStd/15.87/100) * 1.25**. This is a PROXY, not ATR. Every stop below is
  sized to clear the floor on the proxy with margin, and no stop is reverse-engineered to a ratio.
- Also unavailable: index levels (^GSPC/^NDX/^RUT/^VIX), ES/NQ futures, DXY, gold and WTI spot all
  `ok:false`. ETF proxies used instead (SPY 740.23, QQQ 680.84, IWM 268.07, GLD 332.44 — finnhub, pre).

## [06:12 ET] CALENDAR — the next 10 sessions are genuinely empty
- `market_data.py earnings --days 14`: 140 names, and the FIRST with revenue over $800M is
  **2027-01-05 (STZ, JEF, MSM)**. Nothing of size reports between today and Jan 2.
- Per `config/strategy.md`, a dead calendar means shifting budget OUT of catalyst hunting and INTO
  durable mispricings and position management, not padding the trade lane with weak swing setups.

## [06:14 ET] POSITION REVIEW — volatility proxy for the open book
| Sym | Last | ann.vol% | daily sigma | est ATR | current stop dist | est ATR mult |
| --- | --- | --- | --- | --- | --- | --- |
| HII | 322.18 | 40.21 | 2.53% / $8.16 | $10.20 | 262.0-238.5 = 23.5 | 2.30 |
| ITB | 84.54 | 34.58 | 2.18% / $1.84 | $2.30 | 99.07-93.5 = 5.57 | 2.42 |
| TLT | 79.67 | 11.38 | 0.72% / $0.57 | $0.71 | 80.3-78.6 = 1.70 | 2.38 |
| NRG | 109.45 | 62.27 | 3.92% / $4.29 | $5.37 | 96.77-86.0 = 10.77 | 2.01 |
- source: finnhub stock/metric 3MonthADReturnStd, fetched 06:13 ET
- All four clear their floor on the proxy. None was tightened.

## [06:30 ET] EVENT CONTRACTS — a tooling bug was hiding every price, and the fix changes the macro read
- `market_data.py events "Fed"` and `"inflation"` both return `count: 0`. Two separate causes:
  1. `events()` fetches only the first 200 open markets and filters CLIENT-side. Kalshi has **6,000**
     open markets, so any needle outside that arbitrary first page reads as "no such market".
  2. More seriously, the Kalshi v2 API has **renamed its price fields**. `market_data.py` reads
     `yes_bid`, `yes_ask`, `last_price`, `volume`, `open_interest` — all five are now absent and
     return null on every one of the 6,000 markets. The live fields are `yes_bid_dollars`,
     `yes_ask_dollars`, `last_price_dollars`, `no_bid_dollars`, `no_ask_dollars`, `volume_fp`,
     `open_interest_fp`, quoted in DOLLARS (0.8900) not cents, with `_fp` sizes as strings.
  - This is very likely why all 6 published event-contract ideas show "no closed trades yet": the
     tool has been reporting a liquid market as unpriced. **Needs a code fix outside this phase.**
- Queried directly (series_ticker=KXFEDDECISION, status=open), the prices are there and deep:

| Market | YES bid/ask | last | volume | open interest | closes |
| --- | --- | --- | --- | --- | --- |
| KXFEDDECISION-27JAN-H25 (Hike 25bps) | 88 / 89 | **89** | 2,612,908 | 1,407,460 | 2027-01-27 |
| KXFEDDECISION-27JAN-H0  (no change)  | 10 / 11 | 11 | 1,809,949 | 850,040 | 2027-01-27 |
| KXFEDDECISION-27JAN-C25 (Cut 25bps)  | 0 / 1   | 1  | 948,572 | 860,785 | 2027-01-27 |
| KXFEDDECISION-27MAR-H25 (Hike 25bps) | 61 / 62 | 62 | 117,232 | 80,623 | 2027-03-17 |
| KXFEDDECISION-27MAR-H0               | 35 / 36 | 36 | 73,408 | 50,422 | 2027-03-17 |
| KXFEDDECISION-27APR-H25              | 23 / 24 | 24 | 147,001 | 122,548 | 2027-04-28 |
| KXFEDDECISION-27JUN-H25              | 29 / 32 | 32 | 12,999 | 7,744 | 2027-06-09 |
- source: https://api.elections.kalshi.com/trade-api/v2/markets?status=open&series_ticker=KXFEDDECISION
  fetched 06:29 ET 2026-12-28

## [06:31 ET] REGIME — this is a HIKING cycle, and most of the open book is positioned against it
- **The market prices an 89% chance of a 25bp HIKE on 2027-01-27**, the single most heavily traded
  contract on Kalshi's board (2.6M volume). March adds another 62%. Cuts are priced at 1 cent.
- That reconciles the rest of the data: effective fed funds **4.14%** is consistent with a 4.00-4.25%
  target range, i.e. the Fed appears to have ALREADY hiked at the December 2026 meeting — which is
  also why the two `KXFEDDECISION-26DEC-*` ideas in "awaiting entry" never filled. Those markets have
  closed and both must be CANCELLED, not re-pitched.
- 10y 5.02% / 2y 4.85% / curve +0.19 widening, unemployment FALLING to 4.0%, CPI -0.08% m/m.
  A Fed hiking into falling inflation and a tight labour market is a real-rate / term-premium Fed.
- READ-ACROSS TO THE OPEN BOOK — this is the single most important thing in today's notes:
  - SUPPORTS: `ITB` short (+9.6%), and any short-duration/short-rate-sensitive expression.
  - OPPOSES: `TLT` long (-0.8%, stop 1.3% away), `XLU` long (+0.9%), and the staples longs
    `KHC` / `CAG` to the extent they trade as bond proxies.
  - The book is carrying a duration long and a utilities long into an 89%-priced hike. That is the
    concentration risk of the day, and it is a RATE-PATH correlation, not a sector one.

## [06:36 ET] FOMC — primary document confirms the hiking cycle
- FOMC 2026-12-09: target range raised 25bp to **4.00-4.25%**, vote 12-0, second hike of 2026.
  Dot plot median 4.1% (2026), **4.6% (2027)**, 4.1% (2028), 3.6% (2029), 3.4% longer run.
  Guidance: at least two further hikes expected in the coming year. Chair: Kevin Warsh.
  - source: https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
  - source: https://www.schwab.com/learn/story/fomc-meeting
- Kalshi prices ~2 hikes through H1 2027 (Jan 89, Mar 62, Apr 24), i.e. AT the dots, not below them.

## [06:38 ET] CORRECTION — my own 06:19 TLT hold was wrong and is superseded
- At 06:19 I captured TLT as "hold on a short leash" citing the soft November CPI print. I had not yet
  priced the Fed curve. The 2026-12-24 report had ALREADY called TLT a full close — "the thesis is
  dead" — and it was the third consecutive run to do so. My hold contradicted three prior runs and
  the primary document. Re-captured at 06:41 as CLOSE IN FULL, conviction 4. Synthesis takes the last
  entry per symbol, so the exit is what reaches the report. Logging the reversal rather than quietly
  overwriting it, because the first entry is still in candidates.jsonl.

## [06:39 ET] REJECTED — KXFEDDECISION-27JAN-H0 — no edge left; prior run passed it at 13c, it is 10/11c now
- The 2026-12-24 watchlist examined the January pause at 13c and deliberately passed. It is cheaper
  now, i.e. the hike is MORE certain, so the gap the prior run declined to pay for has widened against
  it. Nothing to add; do not re-litigate.

## [06:39 ET] CANCEL — KXFEDDECISION-26DEC-H0 and KXFEDDECISION-26DEC-H26 — markets have CLOSED
- Both sit in "awaiting entry" having never filled. The December 2026 FOMC met 2026-12-09 and the
  contracts have settled; neither ticker appears in Kalshi's open-market list (6,000 markets paged,
  series_ticker=KXFEDDECISION returns Jan 2027 onward only). They are unfillable, not pending.
  They must be CANCELLED/retired, not re-pitched. Note the H0 (no-change) side would have LOST:
  the Fed hiked 25bp.

## [06:40 ET] SCREEN — the 2026-12-24 watchlist re-measured against the hiking regime
Rate hikes are a tailwind for P&C insurer float reinvestment, so the insurance names the prior run
measured and withheld are re-checked first rather than screened from scratch.
| Sym | Last | 52wH (date) | est ATR | 2.0ATR stop | R:R to 52wH | P/E | ROE | verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TRV | 385.98 | 418.00 (2026-11-05) | 6.27 | 372.00 (2.23 ATR) | 2.29 | 9.49 | 26.2% | **CAPTURE** |
| ELV | 387.53 | 450.69 (2026-10-21) | 9.91 | 367.71 (2.00 ATR) | 3.19 | 16.29 | 11.6% | **CAPTURE** |
| ALL | 264.27 | 281.11 (2026-11-05) | 5.20 | 253.87 (2.00 ATR) | 1.62 | 5.62 | 36.3% | REJECT |
- ELV figure reproduces the prior run's 3.20:1 independently — good cross-check on the ATR proxy.

## [06:41 ET] REJECTED — ALL (Allstate) — 1.62:1 at a 2.0 ATR stop, fails the swing floor on measured levels
- The cheapest business screened (5.62x P/E, 36.3% ROE, D/E 0.23) and it still fails, for the reason
  the prior run gave: it is 6.0% below its 52-week high, so there is not enough room to the only
  defensible target to pay for a 2.0 ATR stop. Clearing it would need the stop walked in to ~1.3 ATR,
  which is exactly the move `config/strategy.md` forbids. Rejected a second time, on the same measured
  arithmetic, deliberately.

## [06:52 ET] CORRECTION — ELV volatility figure
- Captured as "32.3% annualised"; the fetched value is **32.47%**. Daily sigma 2.046% / $7.93 and
  estimated ATR $9.91 are correct as captured, so the 367.71 stop is 2.00 estimated ATR as stated and
  the 3.19:1 ratio is unaffected. Logging the misquote rather than silently leaving it.
  - source: https://finnhub.io/api/v1/stock/metric?symbol=ELV&metric=all

## [06:53 ET] CORRELATION CAP — today's rate-path exposure is AT the limit of 3
Counting ideas whose outcome depends on the Fed hike path:
1. `ITB` short (hold to target) — homebuilders into a hiking cycle
2. `TRV` long (new) — P&C float reinvestment at the new policy rate
3. `TLT` CLOSE (exit of a position on the wrong side of it)
- `config/strategy.md` caps this at 3 ideas per driver. The TLT row is an EXIT, so it arguably does not
  consume a slot, but counting it conservatively still leaves no room for a fourth.
- **This is why `TBF` was NOT re-pitched today** even though a short-duration ETF is the single
  cleanest expression of an 89%-priced hike. It was already cancelled on 2026-12-24, re-pitching it
  would be a fourth rate-path bet, and the book is simultaneously being told to exit TLT — publishing
  "sell TLT" and "buy the inverse of TLT" on the same page is one view dressed as two.
- Also NOT taken on the same reasoning: a short Treasury futures expression. Robinhood's rates product
  list was NOT verified this run and `config/universe.md` forbids recommending an unverified contract.

## [06:54 ET] POSITION REVIEW — the remaining eight, all HOLD, none re-pitched
Checked each against its published levels and the estimated-ATR proxy. None needed an amendment, so
none was captured as a candidate — re-pitching an unchanged position is the anchoring failure
`prior_context.md` warns about, and "nothing changed" is the honest answer for these.
| Sym | Last | Entry/Target/Stop | % vs entry | stop in est ATR | note |
| --- | --- | --- | --- | --- | --- |
| KHC | 24.57 | 23.0 / 28.09 / 21.2 | +6.8% | 3.00 | target = 52wH 28.09 (2026-07-29); rel4w -8.9% |
| ABT | 108.03 | 103.0 / 117.34 / 96.8 | +4.9% | 2.67 | rel13w +10.4%; 52wH 129.46 |
| RTX | 211.38 | 199.0 / 226.5 / 186.0 | +6.2% | 3.19 | target just under 52wH 226.88; rel13w +15.6% |
| CVS | 80.43 | 80.0 / 101.5 / 71.5 | +0.5% | 3.46 | 9.32x P/E; target is 8.3% under 52wH 110.68 |
| CAG | 13.53 | 14.4 / 19.48 / 12.0 | -6.0% | 6.00 | WORST in book: rel4w -14.5%. See below. |
| ADBE | 209.3 | 218.0 / 309.1 / 187.7 | -4.0% | 5.11 | 11.17x P/E; target is 14.9 est ATR away |
| NRG | 109.45 | 96.77 / 127.53 / 86.0 | +13.1% | 2.01 | rel4w +15.0%, best in book; AI power demand |
| XLU | 43.69 | 43.3 / 46.6 / 41.8 | +0.9% | 2.83 | rate-sensitive, but rel13w +14.5% — AI power, not bond proxy |
| OXY | 52.54 | 51.93 / 62.0 / 49.0 | +1.2% | 2.25 | 6.38x P/E |

## [06:55 ET] FLAGGED FOR THE RED TEAM — two "swing" ideas carry valuation-shaped targets
- `CAG` target 19.48 is **14.9 estimated ATR** above the market (est ATR $0.40) and sits near the
  20.32 52-week high from 2026-02-12, on a name whose 4-week relative strength is -14.5%, the worst
  in the book. `ADBE` target 309.1 is **16.8 estimated ATR** above the market (est ATR $5.93) and
  near a 356.68 high set 2025-12-29, a full year ago.
- Neither is reachable on a swing horizon at those distances. Both are long-term valuation anchors
  wearing a `swing` label, which is how a position gets held indefinitely without ever being wrong.
  I am NOT amending them unilaterally — `levels_in_force` dates amendments and I have no OHLCV to set
  honest intermediate targets with. Raising it here so the red team can either re-horizon them to
  `long_term` with a stated bear case, or cut the targets to something a swing can reach.

## [06:58 ET] AWAITING ENTRY — the other three, left unchanged on purpose
- `ARKK` SELL_SHORT @ 78.50 (published 2026-12-03): last 77.20, so the trigger sits 1.7% ABOVE the
  market and is still reachable. 52wH 94.82 (2026-10-06), 52wL 62.685 (2026-11-25); rel13w -12.3% but
  rel4w +9.4%, i.e. bouncing into the trigger, which is what a short wants. Level UNCHANGED — not
  re-pitched because long-duration growth equity into an 89%-priced hike would be a FOURTH rate-path
  idea and `config/strategy.md` caps the driver at 3.
- `PFE` BUY @ 26.00 (published 2026-12-22, long_term): last 26.71, trigger 2.7% below the market.
  Level UNCHANGED, nothing new to say, and PFE already appears 2x in the last 10 days.
- `TBF` BUY @ 26.10: last 25.72. Already cancelled on 2026-12-24 and stays cancelled — see the
  correlation-cap entry at 06:53 for why it was not revived despite fitting the regime perfectly.

## [06:59 ET] RESEARCH COMPLETE
- **candidates: 10** (10 lines in candidates.jsonl — TLT appears twice and TRV twice; synthesis takes
  the LAST entry per symbol, which is the corrected one in both cases. See the 06:38 and 06:46 entries.)
  - 2 new names: `TRV` (conviction 4), `ELV` (conviction 3)
  - 1 exit: `TLT` CLOSE IN FULL (conviction 4) — reverses my own 06:19 hold, 4th run to call it
  - 1 stop amendment: `LMT` 592.00 -> 587.00, widened to clear the 2.0 ATR floor
  - 2 holds to target: `HII` (+23.0%, 0.8% from target), `ITB` short (+9.6%, 2.9% from target)
  - 2 cancels: both `KXFEDDECISION-26DEC-*` contracts, settled and unfillable
  - 8 positions reviewed and deliberately NOT captured because nothing changed (06:54 table)
- **The headline finding is the regime, not any single idea:** the Fed hiked 25bp on 2026-12-09 to
  4.00-4.25% (12-0, second hike of 2026, 2027 dot median 4.6%) and Kalshi prices a January hike at
  **89 cents on 2.6M contracts**. The open book was carrying a duration long and a utilities long into
  that. This was invisible to the tooling — see the 06:30 entry.
- **coverage gaps:**
  - NO OHLCV anywhere, so no true ATR14 on any idea. Every stop today is sized against a volatility
    PROXY derived from finnhub `3MonthADReturnStd`; the method is written out at 06:10 so it can be
    checked. `validate_report.py` will return `atr14: null` and cannot verify the ATR floor — treat
    every `stop_atr_multiple` in this report as unverified.
  - No index, VIX, futures, DXY, gold or WTI levels — ETF proxies only.
  - No intraday ideas: with no OHLCV there are no intraday levels to set, and the 06:12 calendar entry
    shows no dated catalyst before 2027-01-05. Nothing intraday cleared the bar; the tape was also
    closed for two of the last three sessions.
  - Insider data NOT checked on TRV or ELV (`market_data.py insiders`) — ran out of budget. The skill
    asks for this on every equity finalist and it is a genuine omission, not a null result.
  - `market_data.py implied` not run on any finalist — options-implied move unchecked.
  - Crypto not researched at all this run; `/MBT` carries no fresh read.
  - Small and micro caps: NOT hunted. With no OHLCV and no liquidity history, the $500K ADV screen
    `config/universe.md` requires could not be run honestly, so the whole lane was skipped rather
    than guessed at. This is the third consecutive run light on small caps.
- **sources that failed:** yahoo (HTTP 429, all symbols), api.nasdaq.com (ReadTimeout, 3 attempts),
  stooq (JS challenge page), twelvedata + alphavantage (env vars present but EMPTY), finnhub
  stock/candle (not on plan), `market_data.py events` (returns 0 for every query — stale Kalshi field
  names AND a 200-market client-side filter over a 6,000-market board).
- **worth fixing in code before tomorrow:** `events()` in `scripts/market_data.py` reads five Kalshi
  fields that no longer exist. It has been silently reporting the most liquid market on the board as
  unpriced, which plausibly explains why all 6 published event-contract ideas never filled.

## [06:19 ET] CORRECTION — the inline timestamps above are ESTIMATES and they drifted
- I labelled entries 06:03 through 06:59 from my own sense of elapsed time instead of calling `date`.
  The real clock at the point I wrote the "06:59 RESEARCH COMPLETE" block was **06:19 ET**. The run
  started 06:01, so roughly 18 minutes had actually passed, not 58. Every inline timestamp above is
  therefore ordered correctly but overstated by up to ~40 minutes. The skill says to check the clock
  with `date` rather than trust my sense of elapsed time, and I did not.
- CONSEQUENCE, and it is a good one: **the RESEARCH COMPLETE block above was premature.** There is
  roughly 40 minutes of budget left. Research continues below; timestamps from here are real `date`
  output. The gap list in that block is superseded by whatever gets closed below.

## [06:21 ET] POSITIONING — insiders, revisions and the surprise record on both finalists
**ELV — the signal the skill says to hunt, and I nearly published without it:**
- **4 open-market buys, 2 distinct buyers, $1.75M** in the last 6 months (14 sells, $5.23M):
  - PERU RAMIRO G — 1,000 sh @ **383.86** on **2026-11-19** (within 1.0% of today's 387.53)
  - BOUDREAUX GAIL (CEO) — 2,045 sh @ 368.25 and 680 sh @ 366.41, both 2026-07-17
  - PERU RAMIRO G — 1,000 sh, 2026-07-17
- Analyst revisions **IMPROVING**: bullish share 71.4%, **+5.9pts** over four months, strong_buy 7,
  buy 13 (from 12), hold 8 (from 10), and **zero sell ratings** in any of the four months.
- Earnings: **4/4 beats** — +47.8% (Q3 26), +18.9%, +15.1%, +6.5%; average +22.1%.
- This materially changes the ELV idea. I captured it earlier at conviction 3 calling it "pure
  mean-reversion with no macro driver". The driver is not macro, it is a de-rated name with officers
  buying at today's price, a street adding ratings and four consecutive beats. Re-captured at 5.
- source: https://finnhub.io/api/v1/stock/insider-transactions?symbol=ELV
- source: https://finnhub.io/api/v1/stock/recommendation?symbol=ELV

**TRV — the opposite shape, and it cuts against the idea:**
- **ZERO open-market buys**, 0 distinct buyers; 28 sells totalling $99.1M over six months.
- Analyst revisions **FLAT**: bullish share 25.7%, change 0.0pts, and the 3/6/21/5 split is literally
  IDENTICAL in all four months (Sep, Oct, Nov, Dec) — 5 sell ratings and 21 holds, unchanged.
- Earnings: **4/4 beats** — +22.5% (Q3 26), +83.4%, +7.9%, +24.6%; average **+34.6%**, which
  reproduces the 2026-12-24 watchlist figure exactly.
- So TRV is a business beating by an average of 34.6% that 30 analysts have not revised once in four
  months and whose insiders have sold $99M into. Insider SELLING is weak evidence on its own (comp
  plans), but the combination of a frozen street and no buying is a real mark against it.
- TRV kept at conviction **4, deliberately under-claimed**: it has 4 distinct evidence kinds, which
  the table scores as a 5, but the positioning evidence now points BOTH ways and claiming a 5 off a
  mixed signal is the inflation `config/strategy.md` is written against.
- source: https://finnhub.io/api/v1/stock/insider-transactions?symbol=TRV

## [06:21 ET] DATA GAP — short interest unavailable
- `market_data.py short` fails for both finalists: nasdaq ReadTimeout, the same host that is already
  down for OHLCV. No short-interest or days-to-cover read on anything today.

## [06:23 ET] SMALL/MID-CAP SCREEN — gap closed, and it produced nothing, for a reason worth stating
Earlier I wrote that the small-cap lane was skipped because the $500K ADV screen could not be run.
That was wrong: finnhub `stock/metric` carries `10DayAverageTradingVolume`, so liquidity IS screenable.
Screened the 25 names with a revenue estimate between $50M and $800M reporting inside the next 10
sessions — a real dated catalyst plus genuine small/mid size.
| Sym | Earns | Last | mcap $M | ADV $M | ann.vol | est ATR | 52wH (date) | dist to 52wH in ATR | R:R at 2.0ATR stop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TGTX | 01-11 | 65.91 | 9,962 | 260 | 44.4% | 2.31 | 71.71 (2026-12-04) | **2.5** | **1.26 FAIL** |
| AZZ | 01-05 | 126.09 | 3,773 | 30 | 38.7% | 3.84 | 162.20 (2026-06-25) | 9.4 | 4.70 |
| WDFC | 01-06 | 229.99 | 2,942 | 40 | 32.1% | 5.81 | 298.90 (2026-07-10) | 11.9 | 5.93 |
| CALM | 01-06 | 63.57 | 2,969 | 70 | 39.9% | 2.00 | 95.25 (2026-07-29) | 15.8 | 7.92 |
| UNF | 01-05 | 192.57 | 3,356 | 40 | 41.0% | 6.22 | 306.67 (2026-07-29) | 18.3 | 9.17 |
| APLD | 01-05 | 11.76 | 3,556 | 300 | **113.4%** | 1.05 | 50.73 (2026-05-28) | 37.1 | 18.6 |
| PENG | 01-05 | 39.88 | 2,417 | 80 | **120.4%** | 3.78 | 89.86 (2026-07-09) | 13.2 | 6.61 |
| INSP | 01-11 | 54.23 | 1,571 | 30 | 45.9% | 1.96 | 102.65 (2026-01-09) | 24.7 | 12.4 |
- ALL clear the $500K ADV floor comfortably ($30M-$300M), so liquidity was never the binding problem.
- **ALL REJECTED, and the reason is structural rather than name-specific.** With no OHLCV I have no
  swing highs, no moving averages and no volume shelves — the only defensible target level available
  is the 52-week high. That produces exactly two outcomes and no third: a target close enough to reach
  (TGTX, 2.5 ATR) whose R:R then fails the 2.0 floor, or a comfortable R:R (AZZ through INSP, 4.70 to
  18.6) whose target is 9-37 ATR away and therefore not a swing objective at all. Publishing the
  latter would be dressing a 52-week-high moonshot as a two-week trade, which is precisely what I
  flagged CAG and ADBE for at 06:55.
- `APLD` and `PENG` additionally carry 113% and 120% annualised volatility. At that level a 2.0 ATR
  stop is a 15-19% move, which is a lottery ticket by sizing, and neither has a thesis I researched
  beyond the screen. Not published on a screen alone.
- REJECTED — TGTX — reachable target (2.5 ATR to the 2026-12-04 high) but 1.26:1, fails the 2.0 floor
- REJECTED — AZZ, WDFC, CALM, UNF, INSP, PENG, APLD — only defensible target is 9-37 ATR away

## [06:24 ET] CRYPTO — checked, nothing clears the bar, and the reason is specific
- Live spot (coingecko, fetched 06:24 ET): BTC **$48,320** (-2.85% 24h, $22.3B volume),
  ETH **$1,538.70** (-3.42%), SOL **$58.79** (-2.51%), DOGE **$0.0472** (-3.12%).
- Regime: crypto is in a severe drawdown INTO a tightening cycle. The 2026-12-24 run retired
  `/MBTZ6`, published SHORT at 74,075 and never filled; BTC is 34.8% below that trigger. A short is
  now very late and a long is catching a knife against a Fed with two more hikes priced.
- Checked Kalshi's crypto event contracts as the cleaner expression. **KXBTCD / KXBTC / KXETHD are all
  SAME-DAY ladders** — every market found closes 2026-12-28, settling hourly. The edge would have to
  be an intraday price forecast, which I have no basis for with no OHLCV.
- Worth recording: the ETH 17:00 ladder is tightly and consistently priced around spot —
  $1,510-or-above 79/80, $1,550-or-above 37/38, $1,590-or-above 7/8 against $1,538.70 spot. That is a
  coherent implied distribution with no visible kink. There is no mispricing to point at.
- REJECTED — BTC/ETH/SOL/DOGE spot — no levels available (no OHLCV, no 52-week range from any
  reachable source), so no defensible stop can be set on a 2.5 ATR crypto floor.
- REJECTED — `/MBT` short — directionally supported by the hike path but 34.8% late, and the contract
  month could not be verified. `config/universe.md` forbids recommending an unverified contract and
  the December contract is at or past expiry; I did not confirm whether `/MBTF7` or `/MBTH7` is the
  front month on Robinhood, so no futures idea is published today.
- REJECTED — Kalshi crypto ladders — same-day settlement, efficiently priced, no stated probability
  disagreement available. `config/universe.md` requires an explicit disagreement, not a hunch.

## [06:24 ET] CONCENTRATION — the whole book by driver, after today's changes
Counting the 14 open positions plus today's two new names against the 3-per-driver cap:
| Driver | Ideas | Count | At cap? |
| --- | --- | --- | --- |
| Defence / shipbuilding | HII, RTX, LMT | 3 | **AT CAP** — no more defence |
| Fed hike path | ITB short, TRV (new), TLT (exit) | 3 | **AT CAP** — why TBF and ARKK were left alone |
| Healthcare | ABT, CVS, ELV (new), PFE (pending) | 4 | see below |
| AI / power demand | NRG, XLU | 2 | one slot left; APLD declined partly on this |
| Packaged food / staples | KHC, CAG | 2 | one slot left |
| Energy | OXY | 1 | |
| Software | ADBE | 1 | |
- The healthcare row looks like a breach and on the cap's own terms is not one: the driver is what the
  outcome DEPENDS on, and these four do not share one. ABT is medical devices, PFE is pharma patent
  cliff, and only **CVS and ELV share medical cost trend** — two, inside the cap. But they do share
  it, genuinely and in the same direction, so a bad MLR season hits both. ELV was sized at 3% rather
  than larger for this reason and the red team should see the pairing.
- Defence at 3 is the loudest number in the book and all three are winners (+23.0%, +6.2%, +0.7%).
  No defence name may be added, and HII is being closed into its target, which frees a slot.

## [06:25 ET] TARGET FEASIBILITY — options-implied is unavailable, so here is the equivalent sum
- `market_data.py implied` fails for both finalists: **yahoo-options HTTP 401 Unauthorized**. The
  options-implied straddle move cannot be read this run on any symbol. Gap stands, unclosed.
- Substitute, which asks the same question from the volatility already fetched: how many standard
  deviations of a 20- and 30-session horizon does each target sit away? `sigma_N = daily_sigma * sqrt(N)`.
| Sym | move to target | daily sigma | 20d sigma | in sigma | 30d sigma | in sigma |
| --- | --- | --- | --- | --- | --- | --- |
| HII | 0.82% | 2.53% | 11.33% | **0.07** | 13.88% | 0.06 |
| ITB | 2.91% | 2.18% | 9.74% | **0.30** | 11.93% | 0.24 |
| LMT | 11.51% | 2.12% | 9.50% | **1.21** | 11.63% | 0.99 |
| TRV | 8.30% | 1.30% | 5.81% | **1.43** | 7.12% | 1.17 |
| ELV | 16.30% | 2.05% | 9.15% | **1.78** | 11.21% | 1.45 |
- Read: HII and ITB are inside a rounding error of their targets, as the position notes say. LMT and
  TRV sit near 1 sigma over a month — ordinary moves, which is the right place for a swing target to
  be. **ELV at 1.78 sigma over 20 sessions is the most demanding target published today** and needs
  roughly 30 sessions to look ordinary; the catalyst note already says accumulate rather than chase,
  and the horizon expectation should be a month-plus, not two weeks.
- This is NOT the options-implied move and must not be reported as one. It uses realised 3-month
  volatility, so it says nothing about what the options market is charging.

## [06:25 ET] FOR THE RED TEAM — the TLT exit will FAIL the expectancy check, and I left it failing
- I set `win_probability: 0.15` on the TLT close. At 2.35:1 the break-even is 1/(1+2.35) = 0.299, so
  the stated expectancy is NEGATIVE, roughly -0.15R. `check_expectancy` treats expectancy at or below
  zero as a hard failure, and `validate_report.py --enforce` will demote the row to the watchlist.
- **That is the correct and intended reading, and I did not tune the number to avoid it.** 0.15 is my
  honest estimate that 84.30 is reached before 78.60, and the entire point of the row is that the
  position should be closed rather than carried to that target. An idea I am telling the reader to
  exit SHOULD score a negative expectancy; that is what "exit" means.
- Noting for comparison, without implying bad faith: the 2026-12-24 run published the same exit at
  `win_probability: 0.30` against a 0.299 break-even, for an expectancy of **+0.01R** and a pass. One
  hundredth of an R is not a forecast, it is the check being cleared from the inside — the same shape
  of move as the 2.04-2.33 reward-to-risk cluster CLAUDE.md records.
- **The structural problem, which is a code issue and not a judgement call:** every check in
  `validate_report.py` assumes a row is a proposal to ENTER. The schema has no way to express an exit
  — `Robinhood Stocks` permits only `buy` and `sell_short`, so closing a long must be published as a
  `buy` row carrying exit instructions in `exit.scale_plan` and `catalyst.action`. An honest exit will
  therefore fail expectancy every single time, and the only ways to pass are to misstate the
  probability or to be demoted. Worth an `action: "close"` or an `is_exit` flag on the idea schema.
- DECISION FOR THE RED TEAM: if the demotion would bury the instruction, promote the row back and keep
  `win_probability` at 0.15 with the expectancy failure visible and explained. Do NOT raise the
  probability to make it pass. This is the fourth consecutive run calling this exit and the reader
  needs to see it, but not at the price of a number nobody believes.

## [06:26 ET] RESEARCH COMPLETE (supersedes the premature block written at the mislabelled "06:59")
Real elapsed: started 06:01 ET, this block written 06:26 ET.

**candidates: 8 distinct symbols across 14 lines.** Synthesis takes the LAST entry per symbol; the
duplicates are deliberate corrections, each logged above with its reason (TLT hold -> close, TRV
volatility misquote then positioning data, ELV conviction 3 -> 5, both Fed cancels 5 -> 3).
Every conviction score is at or below what its distinct-evidence-kind count supports; none overclaims.

| Symbol | Action | Conv | R:R | wp | Size |
| --- | --- | --- | --- | --- | --- |
| ELV | **NEW** buy 387.53, target 450.69, stop 367.71 | 5 | 3.19 | 0.48 | 3% |
| TLT | **CLOSE IN FULL** at the open | 4 | 2.35 | 0.15 | — |
| TRV | **NEW** buy 385.98, target 418.00, stop 372.00 | 4 | 2.29 | 0.42 | 2% |
| HII | HOLD to target, 0.8% away | 3 | 2.67 | 0.85 | 2% |
| ITB | HOLD short to target, 2.9% away | 3 | 2.05 | 0.70 | 2% |
| LMT | STOP AMENDED 592.00 -> 587.00 (was 1.72 est ATR, now 2.03) | 3 | 2.13 | 0.40 | 2% |
| KXFEDDECISION-26DEC-H0 | CANCEL — settled, unfillable | 3 | — | — | — |
| KXFEDDECISION-26DEC-H26 | CANCEL — settled, unfillable | 3 | — | — | — |

Plus 8 positions reviewed and deliberately NOT captured (nothing changed — 06:54 table), and 3
awaiting-entry rows left at unchanged levels (ARKK, PFE, TBF — see 06:58 and the correlation entry).

**The finding of the day is the regime, not any single idea.** The Fed hiked 25bp on 2026-12-09 to
4.00-4.25% (12-0, second hike of 2026, 2027 dot median 4.6%) and Kalshi prices a January hike at 89
cents on 2.6M contracts. The open book was carrying a duration long and a utilities long into that,
and the tooling could not see it because `market_data.py events` reads five Kalshi fields that no
longer exist. That bug is the single most valuable thing in these notes.

**coverage gaps, all of them real and none of them guessed around:**
- **No OHLCV from any source**, so no true ATR14 on anything. Every stop today is sized against a
  proxy from `3MonthADReturnStd`; method written out at 06:10. Treat every `stop_atr_multiple` in this
  report as UNVERIFIED — `validate_report.py` will return `atr14: null`.
- **No options-implied move** (yahoo-options HTTP 401). Substituted a realised-volatility sigma
  calculation; it is NOT the same thing and must not be reported as one.
- **No short interest or days-to-cover** on anything (nasdaq ReadTimeout).
- **No index, VIX, futures, DXY, gold or WTI levels.** ETF proxies only.
- **No intraday ideas** — no OHLCV means no intraday levels, and no dated catalyst lands before
  2027-01-05. Honest skew, not an omission to apologise for.
- **No futures idea**, because Robinhood's contract list was not verified and `config/universe.md`
  forbids recommending an unverified contract. This is the clearest unforced gap: a short rates or
  short crypto futures expression fits the regime and I could not confirm the front month.
- **No crypto idea** — checked spot and the Kalshi ladders; see 06:24 for why each was rejected.
- **Small/mid caps screened** (25 names with dated catalysts inside 10 sessions) and all rejected on
  measured arithmetic — see the table. The lane is covered this run, not skipped.
- Insider and analyst checks ran on both new finalists and CHANGED one of them materially.

**sources that failed:** yahoo chart (429 all symbols), yahoo options (401), api.nasdaq.com
(ReadTimeout — history AND short interest), stooq (JS challenge), twelvedata + alphavantage (env vars
present but EMPTY), finnhub stock/candle (not on plan), `market_data.py events` (stale field names
plus a 200-of-6,000 client-side filter), `market_data.py macro` (11 of 12 market quotes null).

**code fixes worth making before tomorrow, in priority order:**
1. `events()` in `scripts/market_data.py` — read `yes_bid_dollars`/`yes_ask_dollars`/
   `last_price_dollars`/`volume_fp`/`open_interest_fp` (dollars, not cents) and filter server-side via
   `series_ticker` instead of paging 200 of 6,000 markets.
2. Set `TWELVEDATA_API_KEY` / `ALPHAVANTAGE_API_KEY` — both are present and EMPTY, which is why the
   history fallback chain has no working link once yahoo and nasdaq are down.
3. Give the idea schema a way to express an EXIT, so an honest close stops failing expectancy — see
   the entry immediately above.

## [06:28 ET] ADDENDUM — OHLCV retried once more at the end of the run, still dead
- `history TRV` and `history ELV` retried at 06:28 ET: api.nasdaq.com still ReadTimeout, yahoo still 429.
  Roughly 25 minutes after the first attempt, so this is a sustained outage rather than a blip.
  The volatility proxy stands as the basis for every stop in this report, and the ATR floor stays
  UNVERIFIED. Nothing above is revised.
