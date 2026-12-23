# Research log — 2026-12-23

## [06:01 ET] SETUP
- Run started 06:01 ET, 2026-12-23 (Wednesday). Budget ~60 min; hard deadlines 06:21 (first candidate), ~06:43 (stop new research).
- Holiday week: Dec 24 is a half session (NYSE closes 13:00 ET), Dec 25 closed. Liquidity thin; gap risk into a 3-day weekend for anything held.
- Prices below are PREVIOUS CLOSE (2026-12-22 21:00 UTC), taken pre-market. Market session = pre. That is the freshest honest equity price at 06:00 ET, not stale data.

## [06:02 ET] DATA QUALITY — sources
- `market_data.py macro`: index quotes (^GSPC, ^NDX, ^DJI, ^RUT) ALL FAILED — finnhub requires a CFD subscription for indices, Yahoo returned HTTP 429 (rate limited) on both hosts, stooq 404s on ^-prefixed symbols, no alphavantage key. Index level data unavailable this run.
- `market_data.py quote` on individual equities/ETFs: OK via finnhub.

## [06:05 ET] MACRO — regime
Rates (FRED, latest print):
- US 10y 5.02%, US 2y 4.86%, curve 10y-2y +17bp, fed funds effective 4.14%, unemployment 4.0%
- 10y at 5.02% is the dominant fact of this tape: long end at/above 5% with fed funds at 4.14% = bear steepening, policy easing into a term-premium repricing. This is why TLT sits at 79.88 (long position -0.4% after 40 days) and why TBF (inverse Treasury) was published.
- source: https://fred.stlouisfed.org/ via scripts/market_data.py macro

Tape, prior close 2026-12-22 (finnhub, previous close, pre-market read):
| ETF | close | chg% |
| --- | --- | --- |
| SPY | 728.70 | -0.38 |
| QQQ | 669.19 | -1.30 |
| DIA | 497.12 | -0.05 |
| IWM | 265.58 | -0.75 |
| XLK | 164.74 | **-2.28** |
| XLE |  61.45 | **+1.49** |
| XLP |  87.96 | +0.80 |
| XLU |  43.09 | +0.58 |
| XLF |  55.25 | +0.55 |
| XLV | 178.54 | +0.27 |
| GLD | 329.68 | -0.49 |
| USO | 142.59 | **+3.37** |
| UUP |  29.68 | -0.03 |
| VIXY |  18.37 | +1.10 |

- **The rotation is the story.** XLK -2.28% against XLP +0.80%, XLU +0.58%, XLE +1.49% on a day SPY only lost 0.38%. Money left tech and went to defensives and energy, it did not leave the market. DIA flat vs QQQ -1.30% is the same fact from the index side.
- Crude up 3.37% (USO) with XLE +1.49% — energy move is led by the commodity, not by equity multiple expansion.
- VIXY +1.10% only. No panic. This is rotation, not de-risking.
- source: scripts/market_data.py quote

Crypto (coingecko): BTC $47,194 (+3.54% 24h), ETH $1,515.76.
- BTC at 47.2k against the `/MBTZ6` short published at 74,075 on 2026-11-09 — that is a ~36% decline in six weeks. The short never filled (entry was above market and the market went the other way), so it is not a position. The thesis is now spent, not pending.

## [06:07 ET] CALENDAR — the next 10 sessions are an earnings desert
Fetched `market_data.py earnings --days 14` (finnhub, 105 names). Grouped by date:
- 2026-12-23: CYBL CYCA MLEC (all micro/OTC-tier, not tradeable)
- 2026-12-24: AFB (closed-end fund)
- 2026-12-28: 30 names, every one a micro-cap or closed-end fund (AVK CCD CHW CLRI CVM DJCO ETG ETO EVT HIX MFM MIN MMT PMM PMO ...)
- 2026-12-29 / 30 / 31 / 01-01: 8 / 4 / 3 / 1, same character
- 2027-01-05: **STZ, JEF, MSM, UNF, AZZ, APLD, KRUS, RGP, FC, RELL** — first real session
- 2027-01-06: **RPM, CMC, AYI, NEOG, WDFC, SNX, PSMT, QTRX, TLRY, AIR, APOG, GBX, LNN, CALM, SLP**

**Consequence for today's report:** there is no dated earnings catalyst inside a swing
horizon that starts today. The first is 9 sessions out (Jan 5) and sits past a
holiday week with two shortened/closed sessions. Per config/strategy.md this is
exactly the day to shift budget out of catalyst hunting and into position
management and durable mispricings rather than padding the trade lane.
- source: https://finnhub.io/api/v1/calendar/earnings via scripts/market_data.py earnings

## [06:08 ET] CRYPTO — full bear market, not a dip
coingecko, 06:06 ET: BTC $47,192 (+3.51% 24h) | ETH $1,515.70 (+2.57%) | SOL $58.86 (+1.80%)
| DOGE $0.0494 (+2.84%) | ADA $0.1270 (+0.90%) | LINK $7.68 (+0.30%) | AVAX $5.67 (-0.86%)
| LTC $41.83 (-1.30%)
- Entire complex is down on a 6-week view; the +2-3% prints are a bounce inside that, not a turn.
- BTC 24h volume $33.4B on a $950B cap — still liquid.
- No shorting in RH Crypto spot; a bearish crypto view has to be /MBT or /MET. A *bullish*
  one is spot-tradeable. Noted for the long side only if I can defend a valuation.
- source: https://api.coingecko.com/api/v3/simple/price

## [06:12 ET] DATA QUALITY — **TOTAL OHLCV HISTORY OUTAGE** (load-bearing, read this first)
`market_data.py history <any symbol>` fails for **every** symbol tried (ADBE, NRG, ITB,
CVS, CAG, SPY). All five bar sources are down simultaneously:
1. `nasdaq` — ReadTimeout on api.nasdaq.com, both the stocks and etf paths (20s timeout)
2. `yahoo` — HTTP 429 Too Many Requests on query1 AND query2
3. `twelvedata` — no api key configured
4. `alphavantage` — no api key configured
5. `stooq` — now behind a JavaScript proof-of-work browser challenge; the CSV endpoint
   returns an HTML interstitial, not data. Verified by direct curl.

**What this costs: ATR is uncomputable this run.** So are SMAs, 120-day ranges, and
prior swing levels — i.e. every input `config/strategy.md` requires for setting a stop
from real price history.

**How I am handling it, and why this is not a workaround:**
- I will NOT invent an ATR or a swing level, and I will NOT set a swing stop I cannot
  justify against a measured range. Every one of the first ten stop-outs in this
  report's history had a stop tighter than 1.6 ATR; guessing at the floor is precisely
  the failure the floor was added to stop.
- Budget moves to the three lanes that do not need ATR:
  (a) **position management** — decided from entry/target/stop in prior_context against
      a fetched last price, no ATR needed;
  (b) **`long_term`** — `stop` may be null and the requirement is an explicit
      invalidation condition plus a bear-case price, which is fundamental work;
  (c) **event contracts** — priced in probability, no price path and no stop.
- Anything I do capture as `swing` must carry a stop I can defend from something other
  than ATR, or it does not get captured.
- Phase 2b recomputes ATR from source. If it reaches a working source it should be
  trusted over anything here; if it cannot, the stop-distance check will read
  unavailable and that is the honest state, not a pass.
- Note: the 2026-12-22 run also reported a data outage. This looks like a second
  consecutive day, not a one-off blip.

What IS working: finnhub single-name quotes (prev close + that day's O/H/L),
FRED macro series, coingecko crypto, finnhub earnings calendar.

## [06:24 ET] DATA QUALITY — event contracts unavailable this run
`market_data.py events "<topic>"` returns `count: 0` for Fed, "interest rate", CPI,
inflation, recession, bitcoin, and S&P. A bare query returns 40 markets, and all 40 are
`KXMVECROSSCATEGORY` multi-leg sports parlays (NBA player props, soccer, tennis,
college basketball) — **every one with `yes_price: null` and `no_price: null`.**
- So there is no macro/economic event market reachable, and no prices even on what is
  reachable. Per `config/universe.md` an event-contract idea must state the market's
  implied probability against mine; with no price there is no implied probability and
  therefore no thesis. **I am capturing zero event contracts today** — that is a data
  outage, not a judgement that none were attractive.
- Also note: the two pending `KXFEDDECISION-26DEC-*` YES orders (10c and 5c) are on the
  *December* Fed decision, which has already occurred. Those are spent, not pending, and
  synthesis should not carry them as live.
- source: scripts/market_data.py events

## [06:25 ET] OPEN POSITIONS — full mark, prev close 2026-12-22 (finnhub, fetched 06:22 ET)
| Sym | Side | Entry | Target | Stop | Last | % vs entry | to target |
| --- | --- | --- | --- | --- | --- | --- | --- |
| KHC | BUY | 23.00 | 28.09 | 21.20 | 23.64 | +2.8% | +18.8% |
| HII | BUY | 262.00 | 324.81 | 238.50 | 317.49 | **+21.2%** | **+2.3%** |
| ABT | BUY | 103.00 | 117.34 | 96.80 | 105.98 | +2.9% | +10.7% |
| RTX | BUY | 199.00 | 226.50 | 186.00 | 206.84 | +3.9% | +9.5% |
| TLT | BUY | 80.30 | 84.30 | 78.60 | 79.88 | -0.5% | +5.5% |
| CVS | BUY | 80.00 | 101.50 | 71.50 | 79.17 | -1.0% | +28.2% |
| CAG | BUY | 14.40 | 19.48 | none | 12.88 | **-10.6%** | +51.2% |
| IWM | SHORT | 270.50 | 238.69 | 284.50 | 265.58 | +1.8% | -10.1% |
| VZ | BUY | 46.00 | 51.00 | 43.85 | 50.41 | **+9.6%** | **+1.2%** |
| ADBE | BUY | 218.00 | 309.10 | none | 205.89 | -5.6% | +50.1% |
| ITB | SHORT | 93.50 | 82.08 | 99.07 | 83.76 | **+10.4%** | **-2.0%** |
| NRG | BUY | 96.77 | 127.53 | 86.00 | 107.82 | +11.4% | +18.3% |

**The three that demand action today: HII (+2.3% from target), VZ (+1.2% from target),
ITB short (2.0% from target).** The base rate is the argument: 6 of 61 closed trades
(10%) ever reached target. A position sitting within ~2% of target is in the rarest
decile this report produces, and the recorded behaviour has been to hold such positions
until they give it back — the -5.4% average across 61 closed trades is substantially
that. Harvesting here is the correction the track record asks for, not timidity.
Holiday-week context reinforces it: Dec 24 is a half session and Dec 25 is closed, so
these sit through a three-day gap on thin liquidity.

## [06:31 ET] POSITION UPDATE — HII — opened 2026-10-12, +21.2% (317.49 vs 262.00 entry)
- decision: TAKE PROFIT. Work the 324.81 limit, sell into 317–325, do not carry the full size through the Dec 24 half session / Dec 25 close.
- why: from 317.49 the target is 2.31% away and the stop 24.88% away — a ~11:1 distance asymmetry. Analyst trend is constructive (buy 7→8 in Dec, 0 sells in 4 months, 61.1% bullish), so this is a trim into strength, not an exit on deterioration.
- captured: conviction 3 (positioning + counter_argument_answered). win_prob 0.60 stated against the 0.272 entry-based baseline, and the thesis says explicitly that the baseline is computed from the 262 entry and understates a position already 21% in profit.
- source: https://finnhub.io/api/v1/stock/recommendation?symbol=HII

## [06:33 ET] POSITION UPDATE — VZ — opened 2026-11-22, +9.6% (50.41 vs 46.00)
- decision: HOLD, work the 51.00 sell limit, do not raise the target, do not add.
- why: target 1.17% away vs stop 13.01% away. Analyst holds converting to buys (Oct 7/10/18 → Dec 7/11/16) but bullish share only 52.9%, the thinnest coverage of anything reviewed today.
- captured: conviction 3.
- source: https://finnhub.io/api/v1/stock/recommendation?symbol=VZ

## [06:36 ET] POSITION UPDATE — ITB — short opened 2026-12-08, +10.4% (83.76 vs 93.50)
- decision: HOLD the short, work the 82.08 buy-to-cover limit, do not chase lower.
- why: cover target 2.01% below the mark vs a stop 18.28% above it. Rate backdrop intact — 10y 5.02% is 88bp above fed funds 4.14%, so mortgage-setting yields are not easing.
- captured: conviction **2** — honestly only one evidence kind was obtainable. No relative-strength or volume read (OHLCV outage) and ETFs carry no analyst-revision data. Thinness stated in key_risk, and it requires margin.

## [06:39 ET] POSITION UPDATE — TLT — opened 2026-11-04, -0.5% (79.88 vs 80.30)
- decision: **CLOSE IN FULL at the open.** Do not wait for the 78.60 stop.
- why: the thesis was falling long yields and the fetched data contradicts it. 10y 5.02% vs fed funds 4.14% = long end 88bp above policy; 10y-2y +17bp and steepening. That is a term-premium repricing, the one regime where policy cuts do not help a 20-year bond fund. Target 84.30 from 79.88 is +5.53%, needing ~35bp of long-yield decline at an effective duration near 16 — against direction. Stop is only 1.6% below the mark, so it is much closer to stopping than to working. 40 days for -0.5%.
- also: TLT has been recommended 4× in the last 10 days. That is the anchoring pattern, not conviction.
- captured: conviction 3 (valuation_anchor via duration math + counter_argument_answered).

## [06:42 ET] POSITION UPDATE — CAG — opened 2026-11-14, -10.6% (12.88 vs 14.40), NO STOP
- decision: **CLOSE IN FULL at the open.**
- why: staples were bid on 2026-12-22 (XLP +0.80% while SPY -0.38%) and CAG fell anyway — idiosyncratic weakness, not sector drag. COO John P. Brase bought 35,000 @ $14.5895 on 2026-07-17 and is 11.7% underwater. Published target 19.48 is +51.2% from the mark, which is not a swing move in packaged foods. Already recommended for closure 2026-12-21 and still open.
- captured: conviction 3.

## [06:44 ET] POSITION UPDATE — ADBE — opened 2026-12-02, -5.6% (205.89 vs 218.00), NO STOP
- decision: **CLOSE IN FULL at the open.** Revisit only when ATR can be measured.
- why: XLK -2.28% on 2026-12-22, worst of eleven sectors, while XLP/XLU/XLE/XLF/XLV all closed green — software specifically is being distributed. Insider flow 23 sells vs 1 buy, and that buy is six months stale ($194.513, 2026-06-25). Target 309.10 is +50.1% from the mark.
- the decisive point: the position has no stop AND no stop can be set today, because all five OHLCV sources failed so there is no ATR and no measured support. The choice is between no stop and a guessed stop; flat is the only version with bounded risk. A guessed stop is exactly how all ten of this book's first stop-outs came to sit under 1.6 ATR.
- captured: conviction 3.

## [06:51 ET] NEW IDEA — PFE — long_term accumulation, conviction 4 (best idea of the run)
Insider/analyst/earnings divergence, every leg fetched this morning:
- TTM EPS **$3.05** = 0.87 (Q3'26) + 0.77 (Q2'26) + 0.75 (Q1'26) + 0.66 (Q4'25), all fetched actuals → **8.61x trailing** at the 26.27 mark.
- **Four consecutive beats with ACCELERATING magnitude**: +14.3%, +3.5%, +11.4%, +17.6%.
- **Three distinct open-market insider buyers, ~$2.96M, 1 sell**: CEO Albert Bourla 38,000 @ $26.34 (08-12); director Mortimer J. Buckley, ex-Vanguard CEO, 37,632 @ $25.52 (08-05); director Ronald E. Blaylock 39,231 @ $25.46 (08-05).
- **Street is on the other side**: 37.1% bullish, 19 hold / 2 sell / 1 strong_sell, strong_buy falling 6→5→5→4 across Sep–Dec.
- Levels: accumulate 24.50–26.00 (ideal 25.50), target 34.00 (11.15x), target_2 36.60 (12x), bear case 22.50. R:R at 25.50 = 2.83 vs the 2.5 long_term floor.
- **Level moved DOWN from the 26.00 published 2026-12-22, and the reason is arithmetic, not impatience:** at 26.00 against a $22.50 bear case the ratio is 2.29, UNDER the 2.5 floor. Rather than nudge the target up to 12x to rescue a 26.00 entry — which is the exact gaming pattern the floor exists to catch — the entry moved to where the conservative 11x target qualifies. 25.50 also sits just under the insiders' own lowest cost (25.46), so the rule is "pay no more than the insiders paid".
- Invalidation (no stop, per long_term): two consecutive quarters of YoY EPS decline, or guidance withdrawn/cut on LOE erosion.
- Honest mechanical caveat: entry is BELOW the 26.27 market and this report fills ~42% of pullback entries, so the likeliest single outcome is no fill at all.
- sources: finnhub insider-transactions / earnings / recommendation for PFE

## [06:56 ET] POSITIONS REVIEWED AND HELD WITH NO CHANGE (5) — deliberately NOT captured
Each was marked against a fetched quote and judged. None gets a candidate row, because
a "hold, nothing changed" row is padding: it consumes a line of the report and tells the
reader nothing they cannot read off the position itself. Recording the review here is
the honest place for it.
- `KHC` BUY 23.00 → 23.64, +2.8%, 83 days. Target 28.09 (+18.8% away), stop 21.20. Insiders: 0 buys, 0 sells in six months — no signal either way. Hold.
- `ABT` BUY 103.00 → 105.98, +2.9%, 63 days. Target 117.34 (+10.7%), stop 96.80. Insiders: 0 buys, 8 sells — weak, but sales alone are weak evidence. Hold.
- `RTX` BUY 199.00 → 206.84, +3.9%, 48 days. Target 226.50 (+9.5%), stop 186.00. Defense bid intact alongside HII. Hold.
- `IWM` SELL_SHORT 270.50 → 265.58, +1.8%, 34 days. Target 238.69 (-10.1% away), stop 284.50. The 10y at 5.02% keeps pressure on small-cap floating-rate debt, so the thesis is intact and the position is nowhere near either barrier. Hold.
- `NRG` BUY 96.77 → 107.82, +11.4%, 9 days. Target 127.53 (+18.3%), stop 86.00. Strongest analyst support in the book at 85.7% bullish (6 strong_buy / 12 buy / 3 hold / 0 sell), though buy ratings slipped 13→12 in December. Note the stop sits 20% below the mark, which is a lot of give-back room — but I am NOT tightening it, because with no ATR obtainable any new stop would be a guess, and walking a stop in on a winner is the exact abuse the ATR floor was added to stop. Hold unchanged.

## [06:58 ET] REJECTED — ideas looked at and not captured, one line each
- REJECTED — event contracts, all — no prices available. Kalshi returned 40 markets, all sports parlays, every one with null yes/no prices. No implied probability means no probability disagreement means no thesis (config/universe.md).
- REJECTED — `/MBTZ6` BTC short — the published 74,075 short never filled and BTC is now 47,192, down ~36%. The thesis is spent, not pending; re-pitching a short 36% below its entry is chasing.
- REJECTED — `KXFEDDECISION-26DEC-H0` / `-H26` YES — both reference the DECEMBER Fed decision, which has already occurred. Spent, not pending. Synthesis must not carry these as live.
- REJECTED — all crypto longs (BTC/ETH/SOL/DOGE/ADA/LINK/AVAX/LTC) — a bounce of +0.3% to +3.5% inside a six-week decline is not a turn, and no valuation anchor is defensible for any of them. A bearish view would need /MBT or /MET and the no-ATR problem makes the mandatory futures stop unsettable.
- REJECTED — `OXY` (pending @ 54.00) — mark 52.37, so still below entry. Only 1 insider buyer ($249,853, R. Jackson @ 52.38, 2026-06-23). One confirmation is a conviction 2 and the pending level needs no amendment. Left pending unchanged.
- REJECTED — `DVN` — 1 insider buy ($199,876, Clay Gaspar @ 51.08) against 1 sell, mark 42.74 — buyer 16% underwater with no second confirmation. Thin.
- REJECTED — `VST` — 3 buys but only ONE distinct buyer (James A. Burke, ~$1.17M across 08-24 to 09-01 at 135.00-135.99) against 6 sells, and the mark is 148.22, ABOVE his cost. One buyer is one confirmation, and buying above an insider's basis inverts the signal.
- REJECTED — `XOM` +1.78%, `CVX` +1.96% — energy strength is real (USO +3.37%, XLE +1.49%) but chasing a one-day commodity move with no catalyst, no ATR and no valuation work done is a vibe, not an idea.
- REJECTED — every new swing equity idea requiring a fresh stop — no ATR and no support levels obtainable (five-source OHLCV outage), so no stop could be placed against a measured range. This is the single largest reason today's report is light on new entries, and it is a data outage, not a thin tape.
- REJECTED — Jan 5-6 earnings names (STZ, JEF, MSM, RPM, CMC, AYI, NEOG, WDFC, TLRY) — real dated catalysts but 9-10 sessions out, past a half session and a market holiday, and none could be given levels without price history. Candidates for a later run once OHLCV is back.

## [07:04 ET] NOTE TO SYNTHESIS AND RED TEAM — three structural mismatches, not errors
1. **TLT was re-captured** (entry 9 supersedes entry 5; synthesis takes the last per symbol)
   with `win_probability` lowered 0.30 → **0.20**, which is BELOW the 0.299 break-even
   baseline implied by its 2.35 R:R. That is deliberate and honest. From 79.88 the stop
   is 1.60% away and the target 5.53% away, so continuing to hold has negative
   expectancy — **which is the entire recommendation.** 0.30 was a number nudged to clear
   the check; 0.20 is the estimate. Please keep the row as a CLOSE instruction rather than
   demoting it to the watchlist, since demotion drops the only action it carries.
2. **`CAG` and `ADBE` carry `stop: null` and no `bear_case_price`.** Both are
   close-in-full recommendations; a downside level on a position the reader is being told
   to exit at market today is not a risk control, it is noise. The absent stop is itself
   part of the argument for closing (see each row's thesis).
3. **Seven of nine rows are position management and R:R is computed from the ORIGINAL
   entry**, which is correct for the record but understates the probability on positions
   already deep in profit. HII (+21.2%), VZ (+9.6%) and ITB (+10.4%) all state
   `win_probability` well above their entry-based baselines, and each one says in its
   own `counter_argument` that the baseline is computed from entry and that the claim
   rests on current barrier distances. That is a 27-33pp claimed edge in each case and it
   is argued, not asserted.

## [07:06 ET] RESEARCH COMPLETE
- **candidates: 9** (8 distinct symbols — TLT captured twice, the later entry supersedes)
  - CLOSE IN FULL: TLT, CAG, ADBE
  - TAKE PROFIT / let the target fill: HII, VZ, ITB
  - HOLD at unchanged levels: CVS
  - NEW ENTRY: PFE (long_term, conviction 4 — the strongest idea of the run)
- positions reviewed and held with no row written: KHC, ABT, RTX, IWM, NRG (5)
- **Shape of this report, stated plainly: one new entry and eight position-management
  rows. That is the honest consequence of a five-source price-history outage landing on
  an earnings-desert holiday week, not a judgement that the tape was thin.** Without ATR
  or support levels no new swing stop could be placed against a measured range, which
  closes the swing lane; with Kalshi returning only null-priced sports parlays the event
  lane closes too. What remained open was position management (needs only marks, which
  worked) and long_term fundamental work (needs no stop) — and the one idea that cleared
  the bar, PFE, came out of the long_term lane for exactly that reason.
- **coverage gaps:**
  - No ATR, no SMAs, no swing/support levels, no 120-day ranges for ANY symbol.
  - No relative-strength reads (`relstrength` depends on the same bar loaders).
  - No `implied` options-move checks for the same reason, so no target was tested against
    what the options market prices.
  - No index levels (SPX/NDX/DJI/RUT/VIX) — ETF proxies used for the regime read instead,
    which is adequate for direction and useless for levels.
  - No event-contract prices at all.
  - Small and micro caps: not screened. Liquidity screening needs dollar volume, which
    needs bar data. **This is the lane that lost most**, since config/universe.md asks it
    be hunted deliberately and today it could not be entered at all.
  - Crypto: priced but not actionable — no valuation anchor defensible for a long, and a
    short needs a futures stop that cannot be set without ATR.
  - Did not read a single primary filing end-to-end. Note that NO candidate claims the
    `primary_document` evidence kind, which is why the top conviction today is 4 and not 5.
- **sources that failed:** api.nasdaq.com history (ReadTimeout, all symbols) | Yahoo
  query1+query2 (HTTP 429, quotes and bars) | stooq (JavaScript proof-of-work
  interstitial, verified by direct curl) | twelvedata (no api key) | alphavantage (no api
  key) | finnhub index quotes (CFD subscription required) | Kalshi topic search (count 0
  on every macro query; bare query returns 40 sports parlays with null prices)
- **sources that worked:** finnhub quote / insider-transactions / recommendation /
  earnings-surprises / earnings-calendar | FRED macro series | CoinGecko | SEC EDGAR
  filing index
