# Research log — 2026-12-18

## [06:02 ET] SETUP
- Friday 2026-12-18, research start 06:01 ET, 60-minute budget. Clock checked with `date`, not estimated.
- Read config/strategy.md, config/universe.md, reports/2026-12-18/prior_context.md before any fetch.

## [06:02 ET] PRIOR CONTEXT — what the record says, and what it changes today
- 14 open positions, 7 awaiting entry, 59 closed of 88 tracked.
- **Overall 5/59 hit target (8%), avg -5.8%.** This is no longer a small sample.
- By asset class: stock 2/43 (5%), avg -7.2% over n=54. ETF 3/16 (19%), avg -2.1% over n=25.
  That gap is 43 vs 16 closed trades — the stock lane is the one losing, and it is
  past the ~15-trade noise floor named in config/strategy.md. **Raising the bar on
  single-name long equity today**: a de-rated large cap with "cheap + a catalyst" is
  exactly the shape that produced 2/43, so it needs more than that to publish.
- By conviction: 2 scores 0/8 (-9.4%), 3 scores 3/35 (-6.4%), 4 scores 2/15 (-3.3%).
  Monotonic in the right direction, which says the evidence count is doing real work.
  Conviction 2 has yet to produce a winner in 8 closes — keep publishing them (strategy
  explicitly wants the lane) but at lottery-ticket size only, never 2%+.
- Recent stop-outs LEN, DKS, LULU, AAPL, UNP: four of five were consumer/discretionary
  longs. The consumer long has been a repeat loser. Do not add another today.
- Repetition watch: ITB 5x, KMX 3x, NRG 2x, TLT 2x, IWM 2x, XLU 2x. ITB is at the
  anchoring threshold the skill warns about — it is +9.2% and working, so manage it,
  do not re-pitch it as a fresh idea.

## [06:05 ET] DATA QUALITY — Yahoo is rate-limiting, finnhub is carrying the run
- `market_data.py macro` returned ok:false for every index, VIX, DXY, gold, WTI and
  both crypto legs: Yahoo returned HTTP 429 on every symbol, finnhub refuses indices
  ("Market data subscription required for CFD indices"), stooq 404s on `^` symbols,
  no AlphaVantage key. So **no VIX, no DXY, no index level today**.
- ETF proxies via finnhub DO work and are the workaround: SPY/QQQ/IWM/TLT/GLD/UUP all
  returned. Prices are previous-close (2026-12-17T21:00Z), session `pre` — at 06:0x ET
  that is the freshest honest equity price, not stale data.
- Crypto via CoinGecko works.

## [06:05 ET] MACRO — the tape
- Previous close 2026-12-17, all finnhub, asof 2026-12-17T21:00:00Z:
  - SPY 719.14 **+3.30%** — source: finnhub quote
  - QQQ 667.39 **+4.45%** — source: finnhub quote
  - IWM 264.92 +2.47%
  - TLT 80.58 **-1.30%**
  - GLD 339.19 +1.22%
  - UUP 30.34 -0.52%
- A +4.45% Nasdaq-proxy day is a multi-sigma event, not a drift. Everything today has
  to be framed as "the day after a violent risk-on repricing", and the first question
  is what caused it, because that determines whether it extends or reverses.
- Rates (FRED): US10Y 4.90% (2026-12-16), US2Y 4.71% (2026-12-16), fed funds effective
  4.14% (2026-12-16), 10y-2y curve +0.18 (2026-12-17), unemployment 4.0% (2026-11),
  CPI index 337.196 (2026-11).
- **Note the combination: stocks +3-4%, bonds DOWN, gold UP, dollar DOWN.** That is not
  a dovish-Fed rally (which lifts bonds).
  **CORRECTION, 06:24 ET — I first read this as a debasement/reflation signature. It is not,
  and the gold data refuted it.** GLD's 52-week range is 313.96-509.70 and it closed 339.19:
  gold is 33% *below* its high and only 8% above its 52-week low, with spot at ~$3,675.60 on
  2026-12-17 against a record near $5,598 set in late January 2026, on track for its worst
  annual year since 2013. The +1.22% was one day inside a 35% drawdown, not a signal. The
  correct frame is the opposite one: a tightening Fed is draining every long-duration asset
  at once.
- Crypto (CoinGecko, 06:04 ET): BTC 44,608 (-2.0% 24h), ETH 1,440.79 (+1.25%),
  SOL 55.41 (-2.46%). **Crypto did not join the equity melt-up** — BTC is down on the
  day equities ripped 3-4%. That divergence is itself a finding.

## [06:07 ET] DATA QUALITY — **daily price history is fully unavailable today**
`market_data.py history <sym>` returns ok:false for every symbol tried (KMX, SPY),
on three separate retries. All five sources are down at once:
- `nasdaq` (the designated primary for runners) — ReadTimeout on both the `stocks` and
  `etf` asset classes, repeatedly.
- `yahoo` — HTTP 429 on query1 and query2.
- `stooq` — now serving a JavaScript proof-of-work browser challenge instead of CSV;
  confirmed by fetching `https://stooq.com/q/d/l/?s=spy.us&i=d` directly. Not a format
  change we can parse around.
- `twelvedata`, `alphavantage` — no API key.

**Consequence, stated plainly: no ATR, no moving averages, no swing highs/lows from the
CLI today.** Live/previous-close quotes via finnhub DO work, and CoinGecko works. So I
can price things but cannot derive the volatility-scaled stop the strategy requires from
`market_data.py`. Per non-negotiable #2 I will not invent an ATR. Where I set a stop today
it is anchored to a price I actually fetched (a prior close, a published 52-week level) and
the note says which — and phase 2b will recompute ATR itself and flag what it cannot verify.
This materially limits how many new entries today deserve to be published.

## [06:08 ET] MACRO — what caused the 12/17 melt-up, and the BoJ
- NVDA +~12%, Philadelphia semiconductor index +8.6%; the chip index's **biggest two-day
  gain since November 2002**. Nasdaq ~+4.1% (971 pts). Described as a semiconductor-led
  rebound after steep losses over the prior month, buyers returning after a drawdown —
  not a policy event. Lutnick Senate testimony is cited by some outlets as a driver and
  disputed by others; I am not treating it as established.
  — source: https://finance.yahoo.com/markets/live/stock-market-today-thursday-december-17-dow-sp-500-nasdaq-lutnick-hearing-micron-earnings-on-deck-091548221.html
  — source: https://kenmacro.com/nasdaq-rally-december-2026-nvidia-boj/
- **The Nasdaq 100 is still more than 12% below its all-time high after this rally.** That
  is the single most important framing fact today: a +4% day inside a >12% drawdown is the
  shape of a bear-market rally at least as often as a bottom, and the report's own record
  (5/59 to target, avg -5.8%, four of the last five stop-outs long equity) was earned in
  exactly this tape. I am not going to chase the second day of it.
- **BoJ raised to 1.5% today, 2026-12-18, on a 7-2 vote** (dissents Asada, Sato) — highest
  since 1995, third hike of 2026, 75bp cumulative this year, and the bank said it "will
  continue to raise the policy interest rate". Yen spiked to 160.92/USD then gave the move
  back. US-Japan differential narrows to ~250-275bp.
  — source: https://www.bloomberg.com/news/articles/2026-12-18/yen-pares-gains-after-boj-raises-rates-with-two-dissents
  — source: https://mlq.ai/news/bank-of-japan-raises-rates-to-15-in-7-2-vote-and-signals-more-hikes/
  This is the known hike, already delivered and already faded — the carry-unwind tail risk
  for the 12/17 equity rally is the *next* one, not this one. Not tradeable as news today.

## [06:09 ET] CALENDAR — the next 10 sessions are nearly empty of earnings
From the fetched finnhub calendar, only four names report today (CCL, DRI, WGO bmo; SIF)
and the 12/21-12/28 window is micro-caps, closed-end funds and ADRs — no major reporter.
So catalyst hunting on earnings is a low-yield use of today's budget; per config/strategy.md
("a day with no earnings and a quiet calendar should shift time from catalyst hunting into
durable mispricings") I am moving that time to position management and the macro/event lane.
Dated macro events that remain:
- **Tue 2026-12-22** — Conference Board Consumer Confidence (December)
- **Wed 2026-12-23 08:30 ET** — November PCE price index + Q3 GDP third estimate + durable
  goods + new home sales, all on one tape, into thin pre-Christmas liquidity
  — source: https://www.macrobond.com/resources/macro-charts/week-of-december-21-2026
  — source: https://economy.com.pk/us-economic-calendar-december-2026-cpi-fed-gdp-pce/
- Thu 2026-12-24 early close / Fri 2026-12-25 closed.

## [06:10 ET] POSITION REVIEW — live marks for all 14 open positions
All finnhub, 2026-12-17 close. Against prior_context entries:
| Sym | Entry | Now | % | Target | Stop | Read |
| --- | --- | --- | --- | --- | --- | --- |
| KHC | 23.00 | 23.50 | +2.2% | 28.09 | 21.20 | hold, nothing changed |
| HII | 262.00 | 297.17 | +13.4% | 324.81 | 238.50 | hold, working, stop far below |
| ABT | 103.00 | 103.69 | +0.7% | 117.34 | 96.80 | hold |
| RTX | 199.00 | 196.59 | -1.2% | 226.50 | 186.00 | hold |
| TLT | 80.30 | 80.58 | +0.3% | 84.30 | 78.60 | **under review — see RATES below** |
| CVS | 80.00 | 78.27 | -2.2% | 101.50 | 71.50 | hold |
| CAG | 14.40 | 12.98 | -9.9% | 19.48 | none | **under review — no stop, -9.9%** |
| IWM | 270.50 | 264.92 | +2.1% short | 238.69 | 284.50 | **under review — short into a +2.5% day** |
| VZ | 46.00 | 48.47 | +5.4% | 51.00 | 43.85 | hold, working |
| ADBE | 218.00 | 202.45 | -7.1% | 331.10 | none | **under review — no stop, -7.1%** |
| ITB | 93.50 | 84.96 | +9.1% short | 82.08 | 99.07 | hold, near target |
| KMX | 50.77 | 56.29 | +10.9% | 59.50 | 46.50 | **CAPTURED — take profit** |
| UUP | 30.30 | 30.34 | +0.1% | 31.25 | 29.84 | hold |
| NRG | 96.77 | 106.11 | +9.7% | 127.53 | 86.00 | hold, working |
- Awaiting entry, re-marked: ARKK 74.97 (+5.5% on 12/17, short entry 78.50 — the melt-up is
  carrying it *toward* the short entry, level unchanged and still not reached);
  TBF 25.83 (buy entry 26.10, not reached); XLU 42.72 (buy 43.30, not reached);
  OXY 49.24 (buy 54.00, 9.7% below entry — nowhere near).

## [06:11 ET] POSITION UPDATE — KMX — opened 2026-12-10, +10.9%
- decision: **take the profit**; stop raised 46.50 -> 52.85 for anyone holding on
- why: the December print was the entire reason for the position and it landed 12/17 BMO —
  adj EPS 0.76 vs ~0.43 consensus, revenue +15% to 6.68B, buybacks restarted. Stock +13.9%
  to 56.29. Forward R:R from here is 3.21 up vs 3.44 of open gain at risk = 0.93:1.
  An idea whose catalyst is spent and whose forward ratio is under 1:1 is a position to
  close, not to hold. The 4.20:1 validation will compute off the original 50.77 entry is an
  artifact of a stop above entry, not a new setup — flagged in the thesis so the red team
  reads it correctly.
- action: captured via add_candidate.py (candidate 1)

## [06:10 ET] MACRO — **the Fed is HIKING, and this reframes the whole book**
This is the most important finding of the run and it was not in prior context.
- **FOMC 2026-12-09 raised the target range 25bp to 4.00%-4.25%, 12-0**, the second hike
  of 2026, after an October hold. IORB to 4.15% from 3.90% effective 2026-12-10.
  — source: https://verifiedinvesting.com/blogs/us-economic-metrics/fomc-decision-december-2026
  — source: https://www.advisorperspectives.com/dshort/updates/2026/12/09/feds-interest-rate-decision-december-9-2026
- **The December dot plot's median end-2027 rate is 4.6% — two more hikes in 2027.**
  — source: https://journalarta.com/en/2026/12/10/fomc-december-2026-fed-rate-hike-dot-plot/
  — source: https://dca-calculator.com/en/guides/fomc-december-2026-results
- Core PCE reported at ~3.26% y/y for October 2026. Inflation is above 3%, not near 2%.
- **Kalshi, fetched live this morning** (prices are `*_dollars`, see the tooling note below):
  - `KXFEDDECISION-27JAN-H25` "Hike 25bps" **yes 0.81/0.82, last 0.82, OI 878,640,
    volume 1,550,177** — an 82% implied probability of a 25bp hike at the Jan 26-27 FOMC.
  - `KXFEDDECISION-27JAN-H0` "Fed maintains" yes 0.16/0.17, OI 587,936.
  - `KXFEDDECISION-27MAR-H25` yes 0.60/0.61, OI 72,014 — a second hike 60% priced.
  - `KXFED-27MAR-T4.50` "Above 4.50%" yes 0.54/0.55 — consistent: one hike takes the upper
    bound to exactly 4.50%, so "above" needs the second.
- **So the 12/17 equity melt-up happened into a tightening Fed, not a dovish one.** That is
  why bonds fell and gold rose on the same day stocks ripped: it was a semiconductor
  positioning squeeze, not a liquidity repricing. It does not change the discount rate, and
  I am treating it as a rally inside a >12% drawdown rather than as a turn.

## [06:10 ET] TOOLING BUG — `market_data.py events` is returning no prices, and that is fixable
`events` reads `yes_bid`/`yes_ask`/`last_price`/`volume`; Kalshi's v2 API now returns
`yes_bid_dollars`/`yes_ask_dollars`/`last_price_dollars`/`open_interest_fp`/`volume_fp` and
the old integer-cent keys are gone, so every market came back with `None` for every price.
Two separate problems on top of that: `events` fetches only `limit*5` (max 200) open markets
*unsorted* and filters client-side, so economic series never appear at all — the keyword
searches for "Fed", "CPI", "inflation", "bitcoin", "S&P", "recession" and "GDP" each returned
**0 markets** while the unfiltered call returned 40 soccer and NBA markets. The fix is to
pass `series_ticker` to the API and read the `_dollars` fields. I worked around it with a
direct query for this run; **flagging it for a code change rather than patching it mid-run.**

## [06:11 ET] REJECTED — KXFEDDECISION-27JAN-H25 — no defensible probability disagreement
At 0.82 with 878k open interest this is the deepest market I found, and my only argument
against it would be a base rate: two hikes spread over eight 2027 meetings is ~25% a
meeting, so 82% on January specifically looks front-loaded versus the dots. That argument
is worth nothing without the December statement and press conference, which I have not
read. config/universe.md requires a stated probability disagreement and not a hunch; a base
rate against a market this deep, with the primary document unread, is a hunch. No trade.

## [06:11 ET] REJECTED — KXU3-26DEC ladder — right question, untradeable spreads
November U-3 is 4.0% (FRED). The fetched ladder implies P(Dec >=4.0%) 70-73%
(`T3.9` 0.70/0.73), P(>=4.1%) 36-42% (`T4.0` 0.36/0.42), P(>=4.2%) 5-7% (`T4.1` 0.05/0.07),
resolving on the 2027-01-08 Employment Situation. The distribution is sane and I have no
edge in it; worse, the only strike I might argue with, `T4.0`, is 6 cents wide on a 36-cent
price with 206 open interest. A 14%-of-price spread is the whole edge. No trade.

## [06:13 ET] POSITION UPDATE — ADBE — opened 2026-12-02, -7.1%
- decision: **close the position**
- why: the thesis was tested by the 2026-12-09 fiscal Q4 print and failed on the only line
  that matters. FY27 revenue guided ~28B vs ~29B consensus and **FY27 ARR growth guided to
  about 3%**. For a subscription business ARR growth *is* the business; 3% is the
  AI-disruption bear case confirmed by management, not a fixable temporary problem. Stock
  -5.7% in session and lower after hours, ~32% below the August high.
  The position carried a 331.10 target (+63% from a 218.00 entry) and **no stop**. Street
  consensus is 232. Against a 150 bear case for a contested legacy-software franchise that
  is 0.21:1 from entry, 0.56:1 from the 202.45 mark, versus a 2.5:1 long_term floor.
  Insiders agree: 6-month window shows 1 open-market buy (1.95M) against 13 sales (31.45M),
  net -29.51M, plus an 11.16M sale reported 12/17. Phillip Securities downgrade.
- action: captured via add_candidate.py (candidate 2)
  — sources: https://www.thestreet.com/latest-news/adobe-adbe-q4-2026-earnings-call-stock-update
  — https://finance.yahoo.com/markets/stocks/articles/adbe-stock-drops-8-hours-223652107.html

## [06:14 ET] POSITION UPDATE — CAG — opened 2026-11-14, -9.9%
- decision: **close the position**
- why: target 19.48 against a street high of 15.00 (UBS neutral) and BMO initiating at 14.00
  on 12/17, on a company whose own FY27 8-K guides **organic net sales -3% to -1%**, adj op
  margin 10.0-10.5%, adj EPS 1.40-1.50. The target was never a defended valuation anchor.
  No stop. 12.98 against a 52-week low of 12.53, -21.6% over 52 weeks, below both the 50-
  and 200-day. Restated honestly the idea is 0.81:1 from the mark against a 2.5:1 floor.
  The 5.4% yield is real and reaffirmed 12/17 — but GAAP earnings are currently negative,
  so "covered on adjusted EPS" is doing a lot of work. Also trims a packaged-food
  concentration the book already expresses through KHC.
- action: captured via add_candidate.py (candidate 3)
  — source: https://www.sec.gov/Archives/edgar/data/0000023217/000002321726000022/tmb-20260715xex99d1.htm

## [06:15 ET] **THE BOOK CONTRADICTS ITSELF — TLT long and TBF buy are opposite trades**
Reading the open and pending lists together, which prior context presents separately:
- `TLT` BUY, filled 2026-11-04 at 80.30, target 84.30, stop 78.60 — a bet that long Treasuries
  **rally**.
- `TBF` BUY @ 26.10, published 2026-12-04, still awaiting entry — TBF is ProShares Short 20+
  Year Treasury, the **inverse of TLT**. Buying it is a bet that long Treasuries **fall**.
Confirmed on fetched prices, which move as exact mirrors: on the 2026-12-17 session
TLT -1.2984%, TBF +1.2941%, TBT (2x inverse) +2.6751%.
These cannot both be right, and holding both would pay the spread on a position with no
directional exposure at all. Worse, the TBF entry at 26.10 sits *above* the 25.83 mark,
so TBF only fills as bonds sell off — which is precisely when TLT is heading for its 78.60
stop. The pending order is, accidentally, a doubling-down against an existing position at
the moment it is losing. Neither list alone shows this; it only appears when they are read
together, which is an argument for prior_context.md to cross-check direction across the two.

## [06:15 ET] RATES — why TLT is the one to keep, and the trade is the bull flattener
The hiking cycle is an argument for selling the *front* end, not the long end, and the tape
agrees: the 10Y printed 5.17% in September and ~5.15% on 2026-11-13 and is **4.90% now**
(FRED, 2026-12-16) — long yields fell ~25bp *while* the Fed hiked on 12/09. The 2Y at 4.71%
against a 4.00-4.25% target range already carries roughly two hikes. 10y-2y is +0.18. A
credible Fed tightening into 3.3% core PCE is the textbook bull-flattener, and TLT's 84.30
target needs about 27bp more of that on ~17 years of duration — inside a 52-week range of
76.43 to 90.86 (stockanalysis.com, confirming the 80.58 close), so it is asking for a move
back to the middle of its own year, not a new high.
  — source: https://www.frbsf.org/research-and-insights/data-and-indicators/treasury-yield-premiums/
  — source: https://stockanalysis.com/etf/tlt/
The honest caveat kept in view: the SF Fed decomposition puts the 10Y term premium at 1.24%,
and a term-premium-driven selloff is a fiscal story that a hiking Fed does not fix. That is
what the 78.60 stop is for. **Decision: hold TLT unchanged, stand down the TBF order.**

## [06:16 ET] POSITION UPDATE — ITB — opened 2026-12-08, +9.1% short
- decision: hold, **raise stop 99.07 -> 89.23**, leave the cover limit resting at 82.08
- why: 82.08 is not an arbitrary target — it is **exactly ITB's 52-week low** (52-week high
  115.26, AUM 2.03B, source stockanalysis.com/etf/itb). The thesis was paid by the Fed: a
  25bp hike on 12/09, two more in the dots, January 82% priced. The comparable long on this
  book, LEN, was stopped out 12/15. The 99.07 stop is 16.6% above the 84.96 mark and
  controls nothing; 89.23 is the midpoint of the 93.50->84.96 move and still locks ~+4.6%.
  Forward R:R is 2.88 up against 4.27 of open gain at risk = 0.67:1, so this is harvest and
  protect, explicitly **not** a sixth pitch of a symbol already published five times.
- action: captured via add_candidate.py (candidate 5)

## [06:17 ET] POSITION — IWM — opened 2026-11-18, +2.1% short, **hold unchanged, no candidate**
Short from 270.50, target 238.69, stop 284.50, mark 264.92. IWM rose 2.47% on 12/17 with the
rest of the tape, so the position gave ground, but nothing in the thesis changed and the Fed
news strengthens it: small caps carry the most floating-rate debt and the least pricing power,
and the market now prices an 82% chance of another hike on 2027-01-27 with two in the dots.
Stop 284.50 is 7.4% above the mark and is doing real work at that distance. IWM has been
published twice; with no new information there is nothing to amend, so **no recommendation is
emitted for it** rather than a restated one. Hold.

## [06:21 ET] NEW IDEA — MU — Micron reported last night, beat, raised, and is being sold
This is the one genuinely dated, fully-evidenced new setup on the tape today.
- Read the primary document (Exhibit 99.1 to the 8-K filed 2026-12-17): Q1 FY27 revenue
  **63.61B**, GAAP gross margin **86.7%**, non-GAAP **87.0%**, GAAP diluted EPS **41.19**,
  non-GAAP **39.93**, operating cash flow **48.25B** in one quarter. Q2 FY27 guided to
  **68.0B +/- 1.5B**, ~87% GM, non-GAAP EPS **43.50 +/- 1.00**. CEO Mehrotra: record revenue
  and EPS "both exceeding the high end of our guidance ranges".
  — source: https://www.sec.gov/Archives/edgar/data/723125/000072312526000042/a2027q1ex991-pressrelease.htm
- Price: closed 859.81 (+7.24%) on a 811.67-877.00 range, **premarket 810.78, -5.70%, fetched
  at 06:17 ET** — already back below yesterday's low. 52-week range 221.69-1,255.00, so it is
  35% below its high. Forward PE **4.48**, trailing 7.76, market cap 975.83B, street target
  1,352.80. 50dma 796.44 and 200dma 800.37, converged four points apart.
  — source: https://stockanalysis.com/stocks/mu/ and /statistics/
- Positioning: **zero open-market insider buys in six months against 122 sales totalling
  167.40M**; recommendation trend 18 strong buy / 34 buy / 5 hold / 0 sell, unchanged since
  October; short interest 2.16% of float. Crowded long, no revision impulse, nobody inside buying.
- **Verdict: wait, do not buy the open.** A beat-and-raise of this size being sold 5.7% is the
  market declining to capitalise 87% gross margins, and it is probably right that 87% is not a
  durable state — normal peak memory GM is 50-60%. The condition is a close back above **877.00**
  (the fetched 12/17 session high), which is the only thing that would show the fade failed.
  Below the 796/800 MA cluster the idea is void and is explicitly not to be bought lower.
  Entry 877.50 breakout / target 1,255.00 (the 52-week high, not the street number) / stop 745.00,
  = 2.85:1 on real levels. Claimed win probability 0.35 against a 0.26 break-even — a deliberately
  small 9-point edge claim, because the direction is contested and I am not pretending otherwise.
- action: captured via add_candidate.py (candidate 6)

## [06:22 ET] REJECTED — SMH / semis short — the right instinct, no honest levels to express it
SMH closed 468.28 **+8.33%**, NVDA 137.77 **+11.75%**, on the chip index's biggest two-day gain
since November 2002, with the NDX still >12% below its high — and then the sector's marquee
earnings beat and faded. That is a textbook exhaustion signature and I wanted to be short it.
I cannot: every daily-history source is down (see the 06:07 note), so I have no ATR, no prior
swing and no moving average for SMH, and a short on an 8% up-day with a stop I invented is the
exact ratio-gaming CLAUDE.md records as having shipped once already. A view I cannot level is
not a trade. Noting it as the strongest *unexpressed* view on the board today.

## [06:23 ET] POSITION UPDATE — HII — opened 2026-10-12, +13.4%
- decision: hold, **raise stop 238.50 -> 279.59**, target unchanged at 324.81
- why: 238.50 is 19.8% below the 297.17 mark on a stock with a **5-year beta of 0.16**. That
  is not a risk control. 279.59 is the midpoint of the 262.00->297.17 move and sits below the
  **50-day MA at 293.37**, so a pullback to trend survives and a break of trend does not; it
  locks ~+6.7%. The 324.81 target is kept because it has a reason — the **200-day MA is
  315.73**, above both price and the 50-day, so this is a recovery and the target is a reclaim.
  Forward R:R 1.57:1, hence hold-and-protect rather than add.
  Liquidity note: 352,824 shares 20-day average (~105M/day), thinner than the rest of the book.
  — source: https://stockanalysis.com/stocks/hii/statistics/
- action: captured via add_candidate.py (candidate 7)

## [06:24 ET] POSITION — NRG — opened 2026-12-12, +9.7%, **hold unchanged, NO stop raise**
Deliberately the opposite answer to HII, and the reason is the instrument, not the P&L.
Mark 106.11, entry 96.77, target 127.53, stop 86.00. Fetched: 50dma **97.37**, 200dma
**124.51**, beta **1.19**, forward PE 10.84, market cap 22.29B, short 2.96%.
- The target is sound for the same reason HII's is: 127.53 sits just above the 200-day at
  124.51, so it is a reclaim of the longer trend rather than a number.
- But the stop must **not** be tightened. The position is **four days old** and has moved
  +9.7% in four sessions on a 1.19 beta, and the 50-day is 9% below the mark. Every candidate
  level is too tight: 96.00 (just under the 50-day and the entry) gives risk of 0.77 against
  30.76 of reward = **39.9:1**, which is exactly the "29:1 on a 0.19 ATR stop" pathology
  CLAUDE.md records; 101.44 (the move midpoint) is tighter still and sits *above* the 50-day,
  so an ordinary pullback to trend would take it out. An 86.00 stop is 11% below entry, which
  for this instrument at this age is a defensible initial stop, not a decoration.
- **No recommendation emitted.** Raising a stop is right when the stop has stopped doing work
  (HII, 65 days, beta 0.16) and wrong when the position is young and volatile (NRG, 4 days,
  beta 1.19). Same rule, opposite answers — recorded here so it reads as applied, not reflexive.
  — source: https://stockanalysis.com/stocks/nrg/statistics/

## [06:24 ET] REJECTED — gold, both directions — downtrend intact, nothing to add
GLD closed 339.19 (+1.22%), premarket **334.37 (-1.42%) at 06:20 ET**, 52-week range
**313.96-509.70**: 33% below the high and 8% above the low. Spot ~$3,675.60 on 2026-12-17
against a record near $5,598 in late January 2026, heading for the worst annual showing since
2013, and the selloff is explicitly Fed-driven. Central banks bought 675t Jan-Sep (+6% y/y)
and a record 288.9t in Q2 and it did not matter — private deleveraging overwhelmed official
buying. So: not a long, because the macro driver that is beating it (rising real rates, two
more hikes priced) is still running; and not a short either, 8% off a 52-week low with record
official-sector bidding underneath and no ATR to set a stop with. SLV 39.29 (+2.72%) and
GDX 77.26 (+1.95%) are the same trade and get the same answer.
  — source: https://www.fxstreet.com/news/gold-price-annual-forecast-deepening-pullback-or-prime-buying-opportunity-in-2027-202612180905
  — source: https://www.investing.com/analysis/golds-feddriven-selloff-exposes-the-limits-of-central-bank-buying-200693719
  — source: https://stockanalysis.com/etf/gld/

## [06:25 ET] REGIME — one sentence that ties the whole tape together
Every long-duration asset is in a drawdown at the same time and the cause is the same:
NDX >12% below its high, **gold -33% from its high**, **BTC 44,608 against a 74,075 short
entry published 2026-11-09**, long bonds with the 10Y at 4.90% after 5.17% in September — all
of it against a Fed that hiked on 2026-12-09, has two more hikes in its own dots and an 82%
chance of the next one priced for 2027-01-27, with core PCE near 3.3%. This is liquidity
withdrawal, not a growth scare, and it is the tape in which this report compiled 5 target-hits
in 59 closed trades at an average of -5.8% while being structurally long. The book's three
regime-consistent positions — short ITB, short IWM, long UUP — are the three that are working.

## [06:26 ET] PENDING ORDER AUDIT — three of the seven resting orders are dead, verified at source
Prior context lists 7 awaiting entry. Checked each against live data rather than assuming:

- **`KXFEDDECISION-26DEC-H0` YES @ 10 — RESOLVED, result `no`.** Queried the Kalshi v2 market
  record at 06:25 ET: `status: finalized`, `result: 'no'`, last 0.0100, closed 2026-12-09T18:59Z.
- **`KXFEDDECISION-26DEC-H26` YES @ 5 — RESOLVED, result `no`.** Same record, same timestamps.
- For contrast the sibling **`KXFEDDECISION-26DEC-H25` ("Hike 25bps") resolved `yes` at 0.9800** —
  the Fed did exactly 25bp on 12/09, so both legs this report held lost and the one it did not
  hold won. Worth stating plainly: **holding H0 and H26 together was an undeclared straddle**
  that paid only if the Fed did anything *other* than exactly 25bp. Neither filled, so nothing
  was lost, but nobody described it as a straddle and it should not have read as two ideas.
  Both captured for removal (candidates 9 and 10).
- **`/MBTZ6` SHORT @ 74,075 — dead twice over.** BTC is 44,576, so the order is 66% above the
  market and never fills; and CME bitcoin futures last trade on the last Friday of the contract
  month, which in December 2026 is Christmas Day, so the contract rolls off on or before
  2026-12-24 — today is inside its final trading week, which config/universe.md says must never
  pass unremarked. The bearish view was *right* and earned nothing because the entry sat above
  the market the whole way down. Cancel, do not roll (candidate 8).

The remaining four are live and are left alone, with reasons:
- `ARKK` SELL_SHORT @ 78.50 — mark 74.97 after +5.53% on 12/17. A short entry 4.7% above the
  market is correctly placed *into* strength, and the semiconductor squeeze is carrying price
  toward it. Leave it. This is what a pullback-vs-breakout entry should look like on a short.
- `XLU` BUY @ 43.30 — mark 42.72, 1.4% below. Live and close. Left alone, though note XLU is
  rate-sensitive and the Fed news is a headwind to it; if it is not filled within a week it
  should be re-underwritten rather than left to age.
- `OXY` BUY @ 54.00 — mark 49.24, so the entry is **9.7% above** the market. Only 6 days old so
  it is not stale, and as a breakout entry it is legitimate rather than a reflex discount, but
  it is the one to watch: a long that needs a 9.7% rally to start is a long that will mostly
  not happen. Left alone today; flagged for re-underwriting if unfilled next week.
- `TBF` BUY @ 26.10 — **cancel**, see the 06:15 note. It is the inverse of the open TLT long.

## [06:27 ET] REMAINING OPEN POSITIONS — holds, no candidates emitted
No new information reached any of these, so per the "do not re-pitch" rule nothing is restated:
- `KHC` 23.50 vs 23.00 entry (+2.2%), target 28.09, stop 21.20 — hold. Packaged food; with CAG
  recommended for exit this becomes the book's single expression of that driver, which is the
  right number, not zero.
- `ABT` 103.69 vs 103.00 (+0.7%), target 117.34, stop 96.80 — hold, unchanged.
- `RTX` 196.59 vs 199.00 (-1.2%), target 226.50, stop 186.00 — hold. Same defence driver as HII;
  two positions, inside the three-idea correlation cap.
- `CVS` 78.27 vs 80.00 (-2.2%), target 101.50, stop 71.50 — hold.
- `VZ` 48.47 vs 46.00 (+5.4%), target 51.00, stop 43.85 — hold. Target is only 5.2% away; if it
  trades 51 it should be taken rather than extended.
- `TLT` 80.58 vs 80.30 (+0.3%), target 84.30, stop 78.60 — **hold, unchanged**, and the TBF
  order is cancelled rather than this position closed. Reasoning in the 06:15 rates note.
- `UUP` 30.34 vs 30.30 (+0.1%), target 31.25, stop 29.84 — hold. A hiking Fed supports it; the
  offset is that the BoJ hiked to 1.5% today and signalled more, narrowing the differential to
  ~250-275bp, so the dollar leg has a live counterweight it did not have in November.

## [06:28 ET] CORROBORATION — the memory shortage is documented downstream, and it strengthens MU
Chased the second-order question — Micron's 87% gross margin is somebody else's cost of goods —
and the answer came back as independent confirmation that the shortage is real and extends:
- **HP: memory and storage went from 15-18% of a PC's parts cost at the start of its fiscal
  year to close to 40% by its October quarter, and its PC operating margin fell from 5.8% to
  3.0%.** HP raised prices and said so explicitly ("proactively took pricing adjustments to
  address channel health").
  — source: https://www.willamettenews.com/post/hp-and-dell-say-the-memory-chip-squeeze-will-keep-pushing-up-pc-prices-into-2027-weeks-before-ces
- **IDC projects 2027 PC shipments down 11.2% to 227 million units** on the RAM shortage.
  — source: https://shattered.io/ram-shortage-2027-pc-shipments-idc-11-2-percent-227-million-dec-9/
- Both HP and Dell managements expect memory costs to keep rising in 2027, more slowly.
  Dell raised its full-year AI-server revenue forecast to 78B from 74B.
- The shortage has its own Wikipedia entry ("2025-present global memory supply shortage"), which
  is a crude but real marker of how long it has been running.
  — source: https://en.wikipedia.org/wiki/2025%E2%80%93present_global_memory_supply_shortage
- Nuance that matters and cuts the other way: **NAND** could roll into oversupply in 2027, while
  **DRAM** is expected to stay tight because HBM and server memory consume the advanced capacity.
  Micron's pricing power is concentrated in exactly the tight half.
**Why this matters for MU:** the single strongest objection to owning it is that an 87% gross
margin must mean-revert, and this is downstream evidence from two customers' own P&Ls and a
third-party unit forecast that the shortage has further to run than one quarter. It does not
prove 87% persists — it proves the condition producing it is still intensifying as late as the
October quarter. MU re-captured with this added as a sixth source and the counter-argument
strengthened. The wait condition at 877.00 is unchanged.

## [06:29 ET] REJECTED — WDC, STX, SNDK, DELL, HPQ — right insight, one session too late, no levels
All five are the same trade as MU and all five moved on the same 12/17 session: **WDC 380.03
(+9.27%), STX 630.78 (+11.14%), SNDK 96.55 (+4.93%), DELL 349.76 (+8.39%), HPQ 28.98 (+2.19%)**.
- The memory-complex longs (WDC, STX, SNDK) are up 5-11% in a day and I have no daily history to
  set an entry, target or stop from. Buying a 9-11% up-day on invented levels is the error this
  report has already shipped once.
- The OEM-squeeze short (HPQ is the cleanest, with PC operating margin already halved to 3.0%)
  is the more interesting side, but **config/strategy.md requires a hard stop on short equity,
  no exceptions**, and a hard stop requires an ATR I cannot compute today. It is also largely
  known: HP has already reported the margin compression and guided to it.
- One expression of this view is enough in any case — config/strategy.md caps ideas on one
  driver at three, and MU plus the existing book is the sane amount of memory-cycle exposure.

## [06:29 ET] EXPECTANCY AND CONVICTION SELF-CHECK — recomputed from the captured file
Ran the arithmetic over candidates.jsonl rather than trusting what I wrote into it. Findings
and what I did about each:
- **KMX** — entry/target/stop give **4.20:1**, against the 0.93 I claimed. Both numbers are
  real and they measure different things: 4.20 is the ratio from the original 50.77 entry now
  that the stop sits *above* it, 0.93 is the forward ratio from the 56.29 mark. I kept the
  claim at 0.93 because that is the number the decision rests on, and said so in the thesis so
  the mismatch reads as deliberate rather than as an error. **Re-captured with
  `win_probability: null`** — my first pass claimed 0.40 against a 0.192 baseline, a 21-point
  edge assertion on a position I am recommending be *closed*. There is no forward position to
  state a probability for.
- **TBF** — expectancy on the stated levels is **-0.146**, i.e. negative, which config/strategy.md
  calls a hard failure. That is the argument, not a defect: the recommendation is to cancel the
  order. Also re-captured with `win_probability: null` for the same reason as KMX.
- **ADBE 0.21:1 and CAG 0.15:1** against a 2.5:1 long_term floor — both will fail validation and
  both are *meant* to. The finding in each case is that the position cannot be justified at any
  honest ratio, which is why the recommendation is to exit.
- **Conviction vs evidence count.** The mechanical rule (4+ distinct kinds = 5) would score KMX,
  ADBE, CAG and ITB a 5 on four kinds each; I left them at 4, 4, 3 and 4. Deliberate
  under-claim: in each the `counter_argument_answered` entry rests on secondary reporting rather
  than an independent measurement, so I do not think it is a fourth independent confirmation.
  Validation will flag the gap and the red team only lowers, so erring low is the safe side.
  MU is the one claiming 5, on six kinds including a primary document I actually read.
- Clean on the floors: **MU 2.85:1** (baseline 0.26, claimed 0.35, +9 points — expectancy 0.35),
  **ITB 2.67:1**, **HII 3.57:1**, **/MBTZ6 2.45:1**. No ratio is parked just above its floor.
- HII carries **two** evidence kinds and is scored 3, which is exactly what the table says. It is
  the thinnest idea in the file on evidence and I have left it that way rather than padding it
  with a third source about the same fact.

## [06:30 ET] ⚠ ACTION SUMMARY — what a reader must actually do today
Six of the ten captured candidates are instructions to *reduce* the book, and because their
reward-to-risk numbers are deliberately bad they will fail validation and may be demoted to the
watchlist. **A demotion must not be read as "no action".** The instruction per symbol:
| Symbol | Action | Why in one line |
| --- | --- | --- |
| `KMX` | **TAKE PROFIT** at ~56.29, +10.9% | Earnings catalyst spent 12/17; forward R:R 0.93:1 |
| `ADBE` | **CLOSE**, ~202.45, -7.1% | FY27 ARR guided ~3% on 12/09 — thesis invalidated |
| `CAG` | **CLOSE**, ~12.98, -9.9% | 19.48 target is 30% above the street high; no stop; new lows |
| `TBF` | **CANCEL** the 26.10 order | It is the inverse of the open TLT long |
| `/MBTZ6` | **CANCEL** the 74,075 short | Contract expires this week; order sits 66% above market |
| `KXFEDDECISION-26DEC-H0` / `-H26` | **REMOVE** both | Finalized `no` on 2026-12-09 — dead markets |
| `ITB` | **HOLD**, raise stop to 89.23, cover limit 82.08 | +9.1%; 82.08 is the 52-week low |
| `HII` | **HOLD**, raise stop to 279.59 | +13.4% on a 0.16 beta with a 19.8% stop |
| `MU` | **WAIT** — no position unless it closes above 877.00 | Beat, raised, and sold 5.7% premarket |
Everything else on the book is an explicit unchanged hold: KHC, ABT, RTX, CVS, VZ, TLT, UUP, NRG,
IWM, plus the live resting orders ARKK, XLU and OXY.

## [06:31 ET] OVERNIGHT SWEEP — and one fact that changes how today's levels should be read
- **Today, 2026-12-18, is quarterly expiry** — US index futures and options plus monthly stock
  options all expire, which reliably distorts price around the open and into the close.
  — source: https://www.home.saxo/content/articles/macro/market-quick-take---huge-options-expiry-day-ahead-after-massive-tech-rally---18-december-2026-18122026
  **This materially reinforces the MU instruction.** The idea is conditioned on a *close* above
  877.00 precisely so that an expiry-driven intraday print cannot trigger it. Nothing in this
  report should be entered on an intraday level today.
- Futures premarket: Nasdaq-100 **-0.92%**, S&P 500 **-0.52%**, Dow roughly flat — the rally is
  pausing and **Micron is named as the reason**, its beat-with-disappointing-guidance read
  weighing on chips. That is consistent with the 810.78 premarket print I fetched at 06:17.
  — source: https://www.tipranks.com/news/stock-market-today-dec-18-micron-mu-slides-despite-q1-earnings-beat-weighing-on-futures-after-tech-rally
- Yesterday restated from reporting: **S&P 500 +3.19%, its second-largest one-day gain of 2026**;
  Dow +1,057 points (+2.2%). My fetched SPY +3.30% is the ETF against the index, consistent.
- Brent crude **$89.02, -0.71%**. Noted for the resting OXY buy at 54.00 — oil is not the problem
  with that order, the 9.7% gap between the entry and the 49.24 mark is.
- Europe snapped a five-day losing streak. No overnight shock found; the BoJ hike (06:10 note)
  was the scheduled event and it has already faded.

## [06:32 ET] RESEARCH COMPLETE
- **candidates: 10 distinct symbols** (13 lines in candidates.jsonl; KMX, TBF and MU were each
  re-captured once with an improvement, and synthesis takes the last entry per symbol).
  One genuinely new idea (MU, conditional on a close above 877.00), four position management
  calls (KMX take profit, ADBE close, CAG close, ITB and HII stop raises), and five dead-order
  cleanups (TBF, /MBTZ6, two resolved Fed contracts).
- **Shape of the day, stated plainly rather than apologised for:** this is mostly a
  risk-reduction report. That is what the material supported. The earnings calendar is empty
  until January, the one major reporter beat and was sold, and the book came in carrying 14 open
  positions of which three had stops that controlled nothing and three had orders resting on
  instruments that were expired, resolved, or the inverse of another position. Cleaning that up
  is worth more than a manufactured new entry, and config/strategy.md explicitly prefers fewer
  honest ideas to padding.
- **Coverage gaps — what I could not check:**
  - **Daily price history, for everything, all morning.** No ATR, no moving averages from the
    CLI, no relative strength, no options-implied move. I substituted published 50/200-day
    moving averages and 52-week ranges fetched from stockanalysis.com, which is a real source
    with a URL but is *not* ATR. **Every stop in this report is anchored to a fetched price
    level and none is ATR-verified.** Phase 2b must recompute and is expected to flag some.
  - No intraday ideas, because precise intraday levels are exactly what the history outage
    removed, and because today is quarterly expiry.
  - No new long-term accumulation idea. The lane that needs no ATR is the one I had least time
    for after position management; it is the clearest thing for tomorrow to pick up.
  - The strongest view I could not express: **short semiconductors into the exhaustion signature**
    (SMH +8.33%, biggest two-day chip gain since November 2002, marquee earnings sold). No levels,
    so no trade. Recorded at 06:22.
  - Did not read the December FOMC statement or press conference, which is why I declined to take
    the other side of the 82%-priced January hike.
- **Sources that failed:** `market_data.py history` (all five providers — nasdaq ReadTimeout
  x3 attempts, yahoo HTTP 429, stooq now behind a JS proof-of-work challenge, twelvedata and
  alphavantage keyless); `market_data.py macro` market block (every index, VIX, DXY, gold, WTI);
  `market_data.py relstrength` and `implied` (depend on history/options; options returned 401);
  `market_data.py short MU` (nasdaq ReadTimeout); `market_data.py events` (returned 0 markets for
  every economic keyword and None for every price — a real code bug, diagnosed at 06:10).
  Worked: finnhub quotes, finnhub earnings calendar, finnhub insiders, finnhub analyst trend,
  FRED, CoinGecko, SEC EDGAR filings, Kalshi v2 queried directly, WebSearch, WebFetch.
- **One code change worth making outside this run** (not patched mid-run, per the phase contract):
  `market_data.py events` reads `yes_bid`/`yes_ask`/`last_price`/`volume`, but Kalshi v2 now
  returns `yes_bid_dollars`/`yes_ask_dollars`/`last_price_dollars`/`volume_fp`/`open_interest_fp`,
  and the function fetches only the first 200 open markets unsorted instead of passing
  `series_ticker`. Together those make the entire event-contract lane invisible — the single
  most under-served lane in this report — and both are small fixes.

## [06:33 ET] PREMARKET RE-CHECK — three action prices were stale, and one finding changed a thesis
Went back and re-verified the prices my instructions actually quote, because an action priced at
yesterday's close is an action priced wrongly. All three re-captured.
- **KMX 57.77 premarket (+2.63%) at 04:47 ET**, on top of the +13.90% close at 56.29 — which two
  independent sources now agree on (finnhub and stockanalysis.com), resolving the 6%/12%/17%
  spread in yesterday's reporting. Day range 51.11-58.30, 52-week range 35.17-65.28. The position
  is now ~+13.8% and the 59.50 target is **3.0% away**, so forward R:R falls to **0.35:1** — the
  take-profit call got stronger overnight, not weaker. Action restated as a sell limit at 59.50
  with the stop raised to 52.85 behind it. — source: https://stockanalysis.com/stocks/kmx/
- **CAG 13.10 premarket (+0.92%)**, 52-week range **12.53-20.32**, yield 5.39%. The 52-week low
  is only 3.5% below the price, which is the point. Exit price restated at ~13.10, -9.0%.
  — source: https://stockanalysis.com/stocks/cag/
- **ADBE 203.15 premarket (+0.35%) at 06:24 ET**, 52-week range **190.12-359.67** — 44% below the
  high, only 6.8% above the low. **And this surfaced something that changes the reasoning:
  at the 28.00-28.20 FY27 EPS guide, ADBE is on roughly 7.2x forward earnings.** That is not an
  expensive stock and my first pass implied it was. Stating the correction plainly: the case for
  closing ADBE is **not** valuation.
  It is that the position has no mechanism — the thesis it was opened on was disproven by the
  company on 12/09, the 331.10 target was never defensible, and there is no stop, so nothing
  will ever tell its holder they are wrong. A 7.2x multiple on ~3% ARR growth is a value case
  that deserves deliberate research and purposeful sizing; it is not a reason to keep a position
  you already hold for different and now-dead reasons. Close and re-underwrite separately if the
  deep-value argument persuades. The 150 bear case is now defended explicitly rather than
  asserted: ~5.4x the guide, 21% below the 52-week low, the multiple a market assigns a franchise
  it thinks is being displaced rather than merely slowed. Conviction raised 4 -> 5, since the
  valuation anchor is a genuine fifth independent kind of confirmation.
  — source: https://stockanalysis.com/stocks/adbe/
  **This is the finding in today's report I am least certain of and the red team should press it.**

## [06:34 ET] FINAL COUNT — supersedes the 06:32 RESEARCH COMPLETE block
- **candidates.jsonl: 16 lines, 10 distinct symbols.** The RESEARCH COMPLETE block above was
  written at 13 lines; KMX, ADBE and CAG were each re-captured afterwards with verified premarket
  prices, and MU and TBF earlier. Synthesis takes the **last** entry per symbol, so the live set is:
  `KMX`, `ADBE`, `CAG`, `TBF`, `ITB`, `MU`, `HII`, `/MBTZ6`, `KXFEDDECISION-26DEC-H0`,
  `KXFEDDECISION-26DEC-H26`. Every one carries all required fields, an `evidence` array and at
  least one source; verified by re-reading the file rather than by assuming.
- Evidence depth per idea (distinct kinds / sources): MU 6/7, ADBE 5/6, KMX 4/5, CAG 4/5, ITB 4/4,
  TBF 3/3, /MBTZ6 3/3, the two Fed contracts 2/3 each, **HII 2/1**.
- **HII is the thinnest entry in the file and is flagged as such**: all of its evidence comes from
  a single fetched page, which is why it is scored 3 and why it is a stop adjustment rather than
  a reason to add. I have not padded it with extra URLs describing the same two facts.
- Research ran **06:01-06:34 ET, about 33 minutes against a 60-minute budget**, and stopped because
  the work was finished, not because it was cut off. **This phase was not truncated.** The first
  candidate was captured at 06:09, eleven minutes ahead of the minute-20 deadline, and nothing was
  held back to be written "in a moment" — every finding above was appended as it was made.
- What the report is today, in one line for `data_quality_notes`: **a risk-reduction report.**
  Six of ten calls reduce the book, three manage winners, one is a new idea that is explicitly
  conditioned on a level it has not reached. No equity entry is recommended at today's open, and
  that is a conclusion, not a gap — daily price history was unavailable from every provider all
  morning, so no honest ATR-verified stop could be set for a fresh position, and today is
  quarterly expiry.
