# Research log — 2026-12-20

## [06:01 ET] SETUP
- Sunday 2026-12-20. US cash equities and CME futures closed (futures reopen 18:00 ET Sun).
- Weekend behavior per config/strategy.md: crypto + event contracts carry actionable load;
  equities are week-ahead prep with entry marked for next open (Mon 2026-12-21).
- Prior context read. Key facts I am holding onto:
  - 13 open positions, 7 awaiting entry. No re-pitching as new ideas.
  - Track record 6/60 target (10%), avg -5.5% on 60 CLOSED trades. That is NOT a noise-sized
    sample. Long single-name equity swing is the losing lane: stock 3/44 (7%), avg -6.7%.
    ETF 3/16 (19%), avg -2.1% is the least-bad. Conviction 2 is 0/8, avg -9.4%.
  - Five stop-outs in the last 10 days (LEN, DKS, LULU, AAPL, UNP), three of them conviction 4.
  - Last three reports (12-17, 12-18, 12-19) were management/risk-reduction with ~zero new entries.
- IMPLICATION FOR TODAY'S BAR: the empirical read is that this report's new long equity swing
  ideas lose money. I will raise the bar on that lane specifically rather than padding it, and
  push effort into (a) managing the 13 open positions, (b) event contracts and crypto where the
  weekend is actually live, (c) long_term with a defended valuation.

## [06:04 ET] MACRO — rates, crypto, regime (source: scripts/market_data.py macro, asof 2026-12-20T11:01Z)
- US10Y **4.99%** (2026-12-17), prev 4.90 — source: FRED DGS10. Long end pushing toward 5%.
- US2Y **4.81%** (2026-12-17), prev 4.71 — FRED DGS2. Both ends up ~9-10bp, a parallel shift up.
- 10y-2y **+0.17** (2026-12-18), prev +0.18 — FRED T10Y2Y. Barely positive; not re-inverting but flat.
- Fed funds effective **4.14%** — FRED DFF. So 2Y at 4.81 is pricing *tightening*, not cuts.
- Unemployment **4.0%** (Nov), prev 4.1 — FRED UNRATE. Labor market firming.
- CPIAUCSL **337.196** (Nov) vs 337.476 (Oct) — index FELL m/m. Headline deflation print on the month.
- TLT **80.34** close 2026-12-18 (finnhub, session closed, age 2282min).
- Crypto (coingecko, live 24/7):
  - BTC **$46,360**, -1.66% 24h, mcap $933B
  - ETH **$1,546.65**, -1.39% 24h, mcap $189B
  - SOL **$59.62**, -0.60% 24h
- REGIME READ: a 10Y at 4.99% with effective funds at 4.14% and a 2Y at 4.81% is a market pricing
  no cuts and possibly a hike, against a 4.0% unemployment rate and a negative m/m CPI print. That
  combination — firm labor, soft monthly inflation, yields rising anyway — points at a term-premium
  / supply story rather than an inflation-expectations story. It is bad for long duration (TLT long
  is the open position most exposed) and bad for long-duration equity.
- Crypto at BTC 46k is a different world from the 74k where /MBTZ6 SHORT was published 2026-11-09.
  That is a ~37% decline. The short idea was right and never filled, which needs saying.

## [06:04 ET] DATA GAP — Yahoo Finance returning HTTP 429 on every index symbol
- Failed: ^GSPC, ^NDX, ^DJI, ^RUT, ^VIX, ES=F, NQ=F, DX-Y.NYB, ^TNX, GC=F, CL=F.
- finnhub refuses indices ("Market data subscription required for CFD indices"), stooq 404s on
  caret symbols, no alphavantage key. So: **no SPX / VIX / DXY / gold / crude level today.**
- finnhub DOES serve US-listed ETFs and stocks (TLT came back). Workaround: use ETF proxies
  (SPY, QQQ, IWM, UUP, GLD, USO) instead of the indices. Doing that next.

## [06:06 ET] TAPE — Friday 2026-12-18 close (finnhub, all asof 2026-12-18T21:00Z, session closed)
- SPY **727.39** +1.15% | QQQ **677.90** +1.57% | IWM **266.81** +0.71%
- UUP **30.49** +0.49% | GLD **333.99** -1.53% | USO **136.62** +0.44% | TLT **80.34** -0.30%
- Friday was risk-ON in equities with gold down, dollar up, duration down. That is the
  "no landing, no cuts" combination: growth fine, discount rate higher, no haven bid.
- Note the internal split: QQQ +1.57% > SPY +1.15% > IWM +0.71%. Large-cap growth led, small
  caps lagged on an up day. Relevant to the open IWM short (entry 270.5, last 266.81).
- At 6am ET Sunday the freshest honest equity price IS the Friday close. Not stale — closed.

## [06:03 ET] MACRO — THE BIG ONE: the market is pricing a Fed HIKE on 2027-01-27
Source: Kalshi API, fetched direct 2026-12-20 ~11:10Z.
https://api.elections.kalshi.com/trade-api/v2/markets/KXFEDDECISION-27JAN-H25
Per-meeting distribution (yes_bid/yes_ask in cents, OI in $):

| Meeting | Hike >25 | **Hike 25** | Maintain | Cut 25 | Cut >25 |
| --- | --- | --- | --- | --- | --- |
| 2027-01-27 | 1/2 | **84/85** (OI $946k, vol $1.66M) | 16/17 | 0/1 | 0/1 |
| 2027-03-17 | 0/1 | **60/61** | 35/36 | 4/5 | 1/2 |
| 2027-04-28 | 0/2 | **24/25** | 64/65 | 9/10 | 1/2 |

- **An 85% implied probability of a 25bp hike five weeks out, on $946k of open interest.** This is
  not a thin market making a noise print — Jan H25 has traded $1.66M.
- It corroborates the curve independently: 2Y 4.81% against 4.14% effective funds is 67bp of
  tightening priced, and the per-meeting ladder says ~1.45 hikes by March, ~1.7 by April.
- So the regime is **a hiking Fed into 4.0% unemployment**, with a negative m/m CPI print that the
  market is evidently ignoring. The driver is not inflation expectations; it is a firming labor
  market plus a 10Y at 4.99% that looks like term premium.
- THIS IS THE FRAME FOR EVERY OTHER IDEA TODAY. What it implies, with direction:
  - LONG DOLLAR is the cleanest expression. (UUP already open, +0.6%.)
  - LONG DURATION IS FIGHTING THE TAPE. The open TLT long (entry 80.3, last 80.34, 10Y at 4.99%)
    is on the wrong side of an 85% hike. Must address in a position update.
  - Rate-sensitives — utilities, housing, unprofitable growth — stay pressured. Supports the open
    ITB short (+9.8%) and the awaiting-entry ARKK short. Argues AGAINST the awaiting-entry XLU buy.
  - Gold -1.53% Friday fits rising real rates.
- WHAT I AM NOT DOING: buying Jan H25 at 85c. 15c of upside against 85c of risk is a 0.18:1 payoff,
  and I have no edge saying the Fed hikes — the market already says it louder than I can.

## [06:04 ET] DATA GAP — `market_data.py events` returns 0 markets for every query, two causes
1. **Field rename.** Kalshi now returns `last_price_dollars`, `no_bid_dollars`, `volume_fp`,
   `open_interest_fp`. `scripts/market_data.py:770-784` reads `yes_bid`, `last_price`, `volume`,
   `open_interest`, which are all absent, so every market comes back priced `None`.
2. **Server-side filter missing.** `events()` pulls the first 200 open markets with no
   `series_ticker` and filters client-side; Kalshi lists thousands, so the needle is never in the
   haystack. `events "Fed"`, `"CPI"`, `"bitcoin"`, `"inflation"`, `"recession"`, `"S&P"` all
   returned count 0 on a day when KXFEDDECISION is trading $1.6M.
- This is almost certainly why 6 event ideas are tracked and 0 have ever closed. Worth a fix +
  test outside the research window; I am working around it with direct API calls today and every
  event price below is sourced to the per-market endpoint.
- (Timestamp note: my first four headings were written ahead of the real clock. Verified against
  `TZ=America/New_York date` at 06:04 ET. Headings from here carry true times.)

## [06:09 ET] DATA GAP — CRITICAL: no equity/ETF price history available at all today
`market_data.py history` fails for every equity and ETF symbol tried (TLT, SPY). All five sources:
- `nasdaq` — ReadTimeout on api.nasdaq.com, both the stocks and etf endpoints, repeatedly
- `yahoo` — HTTP 429 Too Many Requests on query1 AND query2, every symbol, every range
- `stooq` — now behind a JS proof-of-work browser challenge (fetched the raw page to confirm:
  returns a `crypto.subtle.digest` SHA-256 miner, not CSV)
- `twelvedata` / `alphavantage` — no API key configured
**Consequence, stated plainly: I cannot compute ATR, moving averages, or real swing high/low for
any stock or ETF today.** That is the input the stop floor is built on
(`MIN_STOP_ATR`, 2.0 ATR swing). An equity swing idea published today would have a stop set from
nothing, which is exactly the reverse-engineered-level failure the strategy doc exists to stop.
- So: **no new equity or ETF entries with invented levels.** Equity work today is (a) position
  management against the published levels, which are real numbers already on the record, and
  (b) week-ahead watchlist framing with no fabricated levels.
- What DOES work: finnhub quotes (last/open/high/low/prev_close per symbol — one day, not a
  series), CoinGecko crypto history, FRED, and the Kalshi per-market endpoint.
- So the actionable new ideas today are where the data actually is: crypto and event contracts.
  That is also where the weekend is live. Convenient, but it is the reason, not an excuse.

## [06:11 ET] CRYPTO — BTC is in a 52% bear market with vol exploding
Source: CoinGecko /coins/bitcoin/market_chart, 365 daily closes, fetched 2026-12-20.
- Last **$46,354** (chart) / **$46,360** (simple quote), -1.66% 24h
- 1-year peak **$96,899**; now **-52.2% from peak**. 1-year low **$43,042** — we are 7.7% above it.
- Realized annualized vol: **49.2% (1y), 57.2% (90d), 84.1% (30d)**. Vol is tripling into the lows.
- Trajectory: ~88k a year ago, 92.6k, 66.4k, 70.5k, 73.8k, 76.8k, 62.9k, 64.8k, 64.5k, 76.1k,
  81.5k, 65.3k, 44.3k. The decline is recent and accelerating.
- ETH **$1,546.65** (-1.39%), SOL **$59.62** (-0.60%).
- Reads with the Fed frame: a hiking Fed and a 4.99% 10Y is the tightest liquidity backdrop crypto
  has faced in this cycle. Directionally bearish. But see the rejection below before acting on it.

## [06:15 ET] POSITION UPDATE — TLT — opened 2026-11-04 @ 80.30, last 80.34, +0.1% after 37 days
- decision: **CLOSE at Monday 2026-12-21 open.** Captured via add_candidate.py, size 0.
- why: read the original 2026-11-04 thesis in `reports/2026-11-04/report.json`. It rests on three
  explicit numbers, and all three have reversed:

  | Premise (2026-11-04) | Then | Now (2026-12-17/18) | Verdict |
  | --- | --- | --- | --- |
  | 10Y term premium to compress | 4.91% | **4.99%** | widened |
  | Labour market softening (the whole point) | U3 4.2%, up from 4.1% | **4.0%** | firmed - negated |
  | Fed easing into it | eff. funds 3.88% | **4.14%** | tightened 26bp |

- Plus the new fact: Kalshi prices the 2027-01-27 FOMC at **85% for a 25bp hike** ($946k OI).
- The original author's own key_risk named this: "If the premium is about the stock rather than the
  flow of new legislation, this trade has no edge at all." The tape answered it.
- Exit is nearly free at +0.1%. That is what makes it a decision rather than a loss to sit on.
- Counter-argument checked, not asserted away: the bull flattener. Fails on arithmetic — 2Y +10bp
  vs 10Y +9bp is a parallel shift, and T10Y2Y 0.18 -> 0.17 is noise. Logged in the candidate.
- win_probability 0.22 against a 0.299 breakeven is a DELIBERATE negative expectancy. That is the
  argument for closing, not an oversight. Red team: please read the flag as intended.

## [06:13 ET] UNBLOCKED — Kalshi prices ARE available; yesterday's "entire feed returns nulls" has a cause
Read `reports/2026-12-19/report.json` data_quality_notes. Yesterday concluded: "The entire Kalshi
quote feed returns nulls — 0 of 100 open markets sampled carried any bid, ask or last price, and
all 45 open KXFEDDECISION markets return null across the board — so no event contract can state an
implied probability." That was a correct observation of a real symptom and the wrong diagnosis.
**The feed is fine. Kalshi renamed the fields.** The per-market endpoint now returns:
  `yes_bid_dollars`, `yes_ask_dollars`, `last_price_dollars`, `no_bid_dollars`, `no_ask_dollars`,
  `volume_fp`, `open_interest_fp`
`scripts/market_data.py:770-784` reads the OLD names (`yes_bid`, `yes_ask`, `last_price`, `volume`,
`open_interest`), which no longer exist, so every field comes back `None` — on markets that are in
fact trading millions of dollars. The LIST endpoint (`/markets?series_ticker=...`) returns the new
names as null too; only `/markets/{ticker}` carries them populated, so the fix needs the per-market
call as well as the rename.
- Consequence: **event contracts are publishable today for the first time in a while.** That is the
  one asset class that is weekend-live, has a defined payoff, and that this report has 6 ideas
  tracked in and 0 ever closed. Prices below all come from `/markets/{ticker}`.
- A fix to `market_data.py events()` plus a test belongs outside this window. Flagging for
  synthesis to put in data_quality_notes as a REPO BUG, not a data outage.

## [06:14 ET] LEDGER + CALENDAR FACTS from reports/2026-12-19 (read, not assumed)
- **The Fed already hiked in the week of 2026-12-12 and projected two more.** That is why effective
  funds is 4.14% vs the 3.88% in the November TLT thesis. Yesterday read January hike odds at ~67%;
  **Kalshi is now 85%.** The odds have risen 18 points in a day. That is the day's macro news.
- `XLU` and `OXY` in my prior_context "awaiting entry" list are **ledger artifacts, already voided
  twice** (2026-12-12 closes that the tracker re-read as new pending buys). Yesterday published
  both as size-0 housekeeping. I am NOT re-pitching or re-litigating them; noting only so synthesis
  does not treat them as live orders. Same for `/MBTZ6`, cancelled twice and expiring 2026-12-24.
- Yesterday's method worth reusing: **CoinGecko hourly bars aggregated to daily give a real crypto
  ATR** — the one ATR available while equity history is down. Yesterday a fresh BTC short reached
  only 1.93:1 against the 2.0 floor once the 2.5-ATR futures stop was respected, and was rejected
  rather than fitted. BTC was 47,114 then and is 46,360 now; re-checking that arithmetic, not
  assuming it flipped.

## [06:16 ET] LEVELS — crypto ATR, the only real ATR available today
Source: CoinGecko /market_chart?days=90, hourly obs aggregated to 91 daily OHLC bars.
- **BTC** last 46,384.56 | ATR14 **2,097.97 (4.52%)** | ATR30 2,668.75 (5.75%)
  - 2.5 x ATR14 = **5,244.93** — the minimum stop distance for a crypto/futures swing
  - 90d high 87,158.43 (2026-09-23), 90d low **41,334.39 (2026-12-05)**
  - last 12 closes: 50366 46951 46766 48035 47805 45259 45030 43868 45678 45693 47129 46385
  - Read: this is a BASE, not a waterfall. Bottomed 41,334 on 12-05, bounced to 50,366, retested
    43,868, now 46,385. Two weeks of chop in a 41.3k-50.4k range. Not a trending tape.
- **ETH** last 1,546.20 | ATR14 **70.87 (4.58%)** | ATR30 79.39 (5.13%) | 2.5 x ATR14 = 177.17
  - 90d high 2,782.33 (2026-09-21), 90d low **1,280.62 (2026-12-05)** — same day as BTC's low
  - last 12 closes: 1510 1449 1445 1469 1473 1374 1402 1354 1472 1519 1561 1546
  - Read: ETH has recovered 20.7% off the 12-05 low and is making higher lows (1310, 1359, 1421,
    1515, 1544). Relatively stronger than BTC, which is still mid-range.

## [06:24 ET] MACRO — CORRECTION to my own 06:03 read. Inflation is HOT, not soft.
Source: FRED API, CPIAUCSL and CPILFESL, 30 observations each, fetched 2026-12-20.
I earlier called the November -0.08% m/m print "headline deflation on the month" and framed the
hike as happening DESPITE soft inflation. Reading one month in isolation was wrong. The series:

| Month | Headline index | m/m | **YoY** | Core YoY |
| --- | --- | --- | --- | --- |
| 2026-01 | 326.588 | +0.17 | 2.39% | |
| 2026-03 | 330.293 | +0.87 | 3.29% | |
| 2026-05 | 333.979 | +0.47 | **4.17%** | 2.82% |
| 2026-07 | 332.813 | +0.07 | 3.30% | 2.47% |
| 2026-09 | 336.298 | +0.65 | 3.72% | 2.57% |
| 2026-10 | 337.476 | +0.35 | n/a (2025-10 missing) | |
| 2026-11 | 337.196 | **-0.08** | **3.73%** | **2.93%** |

- **Headline CPI YoY is 3.73% and core is 2.93% and ACCELERATING** (core: 2.45 Aug, 2.57 Sep,
  2.93 Nov). Headline has run from 2.39% in January to 3.73% in November.
- So the hiking Fed is not a puzzle at all: inflation re-accelerated roughly 130bp through 2026,
  core turned up, and unemployment fell to 4.0%. A hike is the obvious response. The single
  negative m/m month is noise against a core that accelerated in that same month.
- **This STRENGTHENS the TLT close and weakens my own counter-argument for it.** The bull-flattener
  case rested partly on "the Fed is choking growth with inflation already falling". Inflation is
  not falling. I will re-capture TLT with the corrected counter-argument.
- Note the 2025-10 observation is absent from CPIAUCSL in this pull, so 2026-10 YoY is not
  computable. 2026-11 YoY against 2025-11 (325.063) is clean.

## [06:20 ET] EVENT MARKET — CPI YoY, Dec-2026 print, releases 2027-01-13 13:29Z. ANALYSED, NOT TRADED.
Market: KXECONSTATCPIYOY-27JAN13-E*, 21 "Exactly X%" buckets. Prices (yes_bid/yes_ask, cents):
  3.1%: 1/2 | **3.2%: 14/16** | **3.3%: 36/38** | **3.4%: 33/36** | 3.5%: 7/9 | 3.6%: 1/3 | 3.7%: 0/1
  OI $2.2k-$6.3k per leg; the 3.5% leg has traded $11.9k. Thin but not a ghost market.
Resolution is BLS headline YoY, which comes off the **NSA** index (CPIAUCNS), so I priced it there:
- CPIAUCNS 2026-11 = **336.040**, YoY **3.68%**. Base: 2025-12 = **324.054**.
- Dec-2026 YoY as a function of December NSA m/m:

  | Dec m/m | index | YoY |
  | --- | --- | --- |
  | -0.40% | 334.696 | 3.28% |
  | -0.30% | 335.032 | 3.39% |
  | -0.20% | 335.368 | 3.49% |
  | -0.10% | 335.704 | 3.60% |
  | **0.00%** | 336.040 | **3.70%** |
  | +0.10% | 336.376 | 3.80% |

- So the market's 85% of mass on 3.2-3.4% is a forecast of **December NSA m/m between -0.53% and
  -0.24%** — a sharply negative month. December NSA seasonality is roughly FLAT: +0.035% (2024),
  -0.021% (2025). The market is calling for 0.3pp below normal December seasonality.
- My naive extrapolation says 3.6-3.7% and the market prices that at 1-3 cents. That looks like a
  30-to-1 payoff. **I am not taking it, and the reason matters:** the mover of December NSA headline
  is retail gasoline, the market can see weekly gasoline prints that I have not fetched, and 2026
  has already delivered -0.44% (Nov) and -0.35% (Jun) NSA months. A specific, well-funded forecast
  that disagrees with my back-of-envelope on data I did not look at is not an edge — it is me being
  the least-informed participant. `config/universe.md` requires a stated probability disagreement
  with a reason the gap exists. I have the disagreement and no defensible reason. **REJECTED.**
- **But the macro read is the valuable part, and it is a real tension:** the market expects headline
  CPI YoY to fall from 3.68% to about 3.35% in a print landing **2027-01-13, fourteen days before a
  2027-01-27 FOMC it prices 85% to HIKE.** A soft headline arriving two weeks before a near-certain
  hike. It holds together only because core is the Fed's target and core is going the other way
  (2.45% Aug -> 2.57% Sep -> 2.93% Nov) while U3 fell to 4.0%. Headline falling on gasoline does not
  touch either. So the hike thesis survives the soft print — but 2027-01-13 is the date it gets
  tested, and anything positioned for the hike should know that is where the risk sits.

## [06:21 ET] REJECTED — KXJOBLESSCLAIMS-26DEC23 ladder — untradeable size
Priced the full 11-leg ladder (week ending 2026-12-19, resolves 2026-12-23 12:59Z). Implied median
~184-185k: P(>=185k) 45/49, P(>=190k) 28/29, P(>=195k) 13/17, P(>=200k) 2/4. Open interest is $4 to
$1,291 PER LEG and the 215k/220k legs show 0 bid against a 5 ask. There is no size here and no exit;
`config/universe.md`'s floor is about exitability. Not a pricing call — a liquidity rejection.

## [06:21 ET] REJECTED — KXFEDDECISION-27JAN/27MAR — the 85% is information, not a trade
- Jan H25 at 84/85: buying it risks 85c to make 15c, a 0.18:1 payoff, and I have no edge on an
  outcome the market states more confidently than I can. The Fed hiked in December and guided to two
  more; 85% is the guidance, priced.
- Jan H0 ("Fed maintains") at 16/17 is the contrarian side. My honest estimate of a January pause is
  15-20% — straddling the price. No disagreement, so no trade.
- March H25 at 60/61 implies P(March hike | Jan hike) of about 71%, and Jan+Mar together is exactly
  the Fed's own two-more-hikes guidance. Market equals guidance. Nothing to fade.
- This is the correct use of an event market: I read 85% off it and repriced a BOND POSITION with it.

## [06:25 ET] CALENDAR — the next three weeks are an earnings dead zone
Source: `market_data.py earnings --days 21` (finnhub), 144 entries scanned.
- **Not one open position has earnings before 2027-01-13.** The only name in the book or on the
  watch list with a dated print is STZ on 2027-01-05 (bmo, eps est 2.7479) and that is not a
  position. Everything else with an estimate is a micro cap.
- Trading week: Mon 12-21, Tue 12-22, Wed 12-23 (the data dump: Nov new home sales, Q3 GDP third
  estimate, durable goods, personal income, **November PCE**), Thu 12-24 half session to 13:00 ET,
  Fri 12-25 closed. Three and a half sessions.
- Consequence: **no single-name swing idea can carry a company catalyst this week.** The only dated
  events are macro — claims and PCE 12-23, CPI 2027-01-13, FOMC 2027-01-27. Any idea published
  today is a macro-regime idea whether or not it admits it, so the correlation cap bites hard: I
  will not publish more than three things that are all the same bet on the Fed path.

## [06:26 ET] FINDING — HII has been published NINE times and the target was walked DOWN 24.5%
Traced across `reports/*/report.json`:

| Date | Entry | Target | Stop | Size | Conv |
| --- | --- | --- | --- | --- | --- |
| 10-12 | 262 | **430.00** | None | 4 | 5 |
| 10-14 | 258 | 430.00 | None | 4 | 4 |
| 10-22 | 262 | 430.00 | None | 2 | 3 |
| 10-25 | 262 | 430.00 | None | 3 | 3 |
| 10-26 | 262 | 430.00 | None | 0 | 4 |
| 10-30 | 262 | **339.76** | None | 1 | 2 |
| 11-22 | 262 | 339.76 | 238.5 | 3 | 3 |
| 11-28 | 262 | 339.76 | 238.5 | 2 | 3 |
| 11-29 | 262 | **324.81** | 238.5 | 3 | 3 |

- The target fell 430 -> 339.76 -> 324.81, **-24.5%, while the stock ROSE 17.8%**. Conviction drifted
  5 -> 4 -> 3 -> 3 -> 4 -> 2 -> 3 -> 3 -> 3. This is the KRE pathology running in the other
  direction: there the stop was walked IN to lift the ratio, here the target was walked DOWN toward
  the price. Either way the published ratio improves without the trade getting better.
- **So "HII is 5.3% from its target" is an artifact of lowering the target, not of the stock
  reaching the thesis.** The original case was a $57.3bn backlog (4.2 years of revenue), the sole
  builder of US nuclear submarines and carriers, Q2 FY26 beat 37% with shipbuilding margin 6.6% vs
  5.6%, at ~14.6x — and that case said 430, with an explicit plan NOT to scale out before two
  consecutive quarters above 6.5% segment margin.
- Forward arithmetic from Friday's 308.50 against the STANDING levels: upside to 324.81 is +16.31,
  downside to the 238.50 stop is -70.00. **Forward reward-to-risk 0.23:1.** Against the original 430
  target it is 1.74:1. Neither clears the 2.0 swing floor from here.
- Insiders: `market_data.py insiders HII` — 0 open-market buys, 2 sells totalling $4,487,583 over
  six months, net -$4.49M. The tool's own note says sales are weak evidence alone. Not leaning on it.
- Captured as a TRIM below. What I could NOT resolve in the window: whether Q3 FY26 shipbuilding
  margin held above 6.5%, which is the condition the original scale-out plan turns on. Flagging for
  the red team — if that condition is met, the target cut is the thing to revisit, not the position.

## [06:24 ET] CAPTURED SO FAR — 5 entries, 4 distinct symbols
1. **TLT** — CLOSE at Monday open, size 0, conviction 5 (4 evidence kinds). Thesis premises all
   reversed; re-captured once to carry the corrected inflation read.
2. **UUP** — HOLD at 3%, conviction 4. The same regime trade as the TLT exit, pointed the right way.
3. **HII** — TRIM HALF to 1.5%, conviction 3. Forward R:R 0.23:1 at 308.50 against a target walked
   down 24.5% over nine publications; 430.00 restored as target_2.
4. **ARKK** — RE-AFFIRM unfilled short, 78.00-78.70 unchanged, time stop 2026-12-31 -> 2027-01-29.
   Conviction held at 3, NOT raised with the hike odds, because the relative-strength leg cannot be
   re-measured and Friday's tape contradicts it.

## [06:25 ET] POSITION UPDATE — UUP — hold, and say why it is the keeper
- UUP and TLT are the SAME view with opposite signs, and today's finding resolves which sign. Both
  were opened on the Fed path: TLT on 2026-11-04 expecting easing into a soft labour market, UUP on
  2026-12-11 expecting the opposite. The data since has gone UUP's way on every count.
- Original UUP validation had stop_atr_multiple **3.27** on ATR14 0.1406 — comfortably clear of the
  1.8 ETF floor. Carried forward today, NOT re-measured (no history). Stated in key_risk.
- Not adding. 85% priced leaves little repricing to collect; a hold collects the grind to 31.25.

## [06:25 ET] NOT TOUCHED, deliberately — IWM short, and the reason is the correlation cap
`config/strategy.md` allows no more than 3 ideas on one driver. Live Fed-path exposure after today's
captures is UUP (long dollar) and ARKK (short duration growth) — TLT and HII both REDUCE exposure
rather than create it, so the count is two. An IWM short would make three, at the cap. But it also
has (a) no new information today, (b) no re-measurable ATR, and (c) a tape that cuts both ways:
Friday IWM +0.71% rose, which hurts the short, while lagging QQQ +1.57%, which fits it. Flat at +1.4%
after 31 days. **Leaving the order exactly as it stands.** Not every position needs an instruction,
and manufacturing a fourth Fed bet in a book running 6-of-60 is how the cap gets broken by accident.
- Also untouched and needing nothing today: KHC (+2.1%), ABT (+1.9%), RTX (+1.4%), NRG (+10.7%,
  working, target 127.53 still 19% away), CVS (-1.2%). ITB, VZ, ADBE, XLU, OXY and /MBTZ6 were all
  instructed in the 2026-12-18/19 reports and I am not re-litigating them.

## [06:27 ET] REJECTED — fresh BTC short via /MBT — fails the floor on honest levels, shown with today's numbers
Yesterday rejected this at 1.93:1. Re-ran the arithmetic at today's price rather than taking that on
trust, using the CoinGecko-derived ATR14 of 2,097.97 (BTC 46,385):
- Crypto/futures swing stop floor is **2.5 x ATR14 = 5,244.93**, so the stop cannot sit closer than
  **51,630**. The nearest real level above that is above the 12-08 swing (last 12 closes peak at
  50,366), so a defensible stop is ~51,700. Risk = **5,315**.
- A 2.0:1 reward then demands a target of 46,385 - 10,630 = **35,755**.
- **35,755 is 13.5% BELOW the 90-day low of 41,334.** No level in 90 days of history supports it; it
  is a number chosen to make the ratio work, which is the exact failure `config/strategy.md` names.
- Put the target on a real level instead — the 41,334 low — and the reward is 5,051 against 5,315 of
  risk: **0.95:1**. Less than half the floor.
- So the trade fails from both directions, and it fails for a structural reason rather than a
  marginal one: BTC's ATR is 4.52% of price, so an honest stop is 11.5% wide, and there is no
  support left beneath to target. **REJECTED** — and note it would also be a 3rd/4th bet on the same
  liquidity driver as UUP and ARKK.
- The tape says the same thing: BTC bottomed 41,334 on 2026-12-05, bounced to 50,366, retested
  43,868 and sits 46,385 — a two-week base, not a trend. Shorting mid-range after a 52% decline is
  chasing. ETH is stronger still (higher lows 1310, 1359, 1421, 1515, 1544; +20.7% off its low).
- **No crypto idea today, long or short.** Bearish on the macro, but the macro is not the test — the
  levels are, and they do not clear.

## [06:27 ET] REJECTED — KXBTC25VS100 — real market, no edge once vol uncertainty is honest
KXBTC25VS100-BTC-27DEC31, "BTC reaches $25,000 before $100,000 by 2027-12-31", yes 34/35, last 34,
OI $117,659, vol $327,532. Resolves NO if neither barrier is touched (that asymmetry matters).
Monte Carlo, 60k paths, log-driftless GBM from 46,360 to 2027-12-31, by assumed vol:
  45% -> 16.7% | 49% (1y realized) -> 20.3% | 55% -> 25.8% | 57% (90d) -> 27.4% | 65% -> 33.0% | 84% (30d) -> 44.1%
The market's 34-35 implies about 65% forward vol. Realized is 49% (1y), 57% (90d), 84% (30d) — so
**the model range straddles the market price and the answer is entirely a vol assumption.** That is
parameter uncertainty, not an edge. REJECTED.
- Also priced and rejected: KXETH1300VS1600 (yes 14/25 — an **11-cent spread**, untradeable at any
  fair value; ETH at 1546.20 needs only +3.5% to touch 1600 and -15.9% to touch 1300).
- KXBTCHIT60K-01JAN27 (yes 4/5): BTC +29.4% in 12 days. One-touch fair value swings 1.2% to 8.9%
  across the same vol range, straddling the price again. REJECTED, same reason.

## [06:28 ET] POSITION UPDATE — CAG — opened 2026-11-14 @ 14.40, last 12.97, -9.9%
- decision: **REDUCE 4% -> 2%** at Monday open, suspend the accumulation plan, do NOT close.
- This position is correctly BUILT (long_term, no stop is right, explicit invalidation, target is a
  defended 11.3x on $1.72 trailing actual EPS). The defect is the DOWNSIDE:
  - bear_case_price was published at 12.40-12.53 across seven prints. **The stock reached it in five
    weeks.** From 12.97 the forward ratio to 19.48 against 12.53 is **14.8:1** — a number that
    flags a broken denominator, not an opportunity.
  - Re-derived off the thesis's own invalidation (a dividend cut costs a yield-owned staple 20-30%):
    **bear case ~10.00 = 5.8x trailing 1.72.** At that number the entry ratio is 5.08/4.40 =
    **1.15:1, failing the 2.5 long_term floor.** It only ever cleared the floor because the downside
    was set 13% below entry instead of at what the invalidation actually costs.
- Invalidation NOT triggered: no 8-K, no dividend cut, latest filings Form 4 2026-12-02 and the
  10-Q of 2026-09-30. That is why this is a reduction and not an exit.
- **The leg that failed on testing:** the thesis rested on sell-side capitulation meaning no
  de-rating left. `market_data.py analysts CAG` shows the recommendation trend FROZEN at
  0/1/14/8/2 for four straight months (Sep, Oct, Nov, Dec), bullish_share 4.0%, change **exactly
  0.0%**, through a ~14% decline. Four months, zero ratings changes. A static consensus is not a
  coiled spring.
- New headwind, connecting to today's finding: levered packaged-food balance sheet + hiking Fed =
  rising refi cost, and staples de-rate as bond proxies with the 10Y at 4.99%. Not the invalidation,
  but a reason not to hold at 4%.
- Insider file is still the best in the book (3 distinct open-market buyers, $1.12M, ZERO sales) and
  it is why this is sized down rather than sold. They bought at 14.31-14.59 and are underwater too.

## [06:30 ET] MACRO — the curve detail that matters most, and I had the wrong yield for TLT
Source: FRED API — DGS30, MORTGAGE30US, T10YIE, fetched 2026-12-20.
- **30-year Treasury 5.38%** (2026-12-17), from 5.24 (12-15) and 5.30 (12-16): **+14bp in two days.**
- Against 2Y +10bp (4.71 -> 4.81) and 10Y +9bp (4.90 -> 4.99) over the same window.
- **So it is not a parallel shift after all — it is a BEAR STEEPENER at the very long end.** The
  30-year is selling off HARDER than both the front end and the belly.
- **TLT holds 20y+ paper, so the 30-year at 5.38% is the correct yield to judge it by, not the
  10-year I used at 06:03.** This is the strongest form of the TLT argument and I had been making a
  weaker one: the exact part of the curve TLT owns is the part being repriced worst. Re-capturing
  TLT with DGS30 as the anchor.
- **10-year breakeven inflation (T10YIE) = 2.14%** (2026-12-18), range 2.07-2.14 over two weeks.
  That is the real surprise: headline CPI is 3.73% and core 2.93%, yet the market prices 10-year
  average inflation at **2.14%** — it fully believes the Fed wins. Implied 10-year REAL yield is
  about 4.99 - 2.14 = **2.85%**, which is historically high.
- **That 2.85% real yield is the best argument AGAINST closing TLT and I am treating it as such**
  rather than burying it: anchored breakevens plus high real yields is the textbook case that long
  paper is cheap. The answer is the steepener above — whatever the real yield says about value, the
  flow is going the other way at the 30-year point, and a cheap bond can get cheaper for as long as
  term premium is the driver. Captured as the counter-argument with that answer.
- 30-year FIXED MORTGAGE 7.15% (2026-12-17), band 7.11-7.40 over ten weeks — flat while the 30-year
  Treasury rose 14bp, i.e. the mortgage spread is COMPRESSING. Notable for housing (ITB short was
  already instructed to cover on 2026-12-19; not re-litigating) but it is a mild positive for
  housing at the margin, so covering that short looks right.

## [06:32 ET] REJECTED — KXMORTGAGERATE 2027 ladder — right analysis, no size, and it fights my own book
Worth recording the STRUCTURE because future runs will meet it: these are **one-touch over 52 weekly
prints**, not end-of-year levels. Rules for T7.50: "If the 30-Yr FRM is above 7.50% in ANY Primary
Mortgage Market Survey release published in 2027" — initially published reading, revisions excluded,
a reading EQUAL to the strike does not qualify, may expire early on a qualifying print.
- FRED MORTGAGE30US is **7.15%** (2026-12-17); ten-week band 7.11-7.40, with **7.40 printed
  2026-10-15**. So T7.50 needs just +35bp at any point in a year, on a rate that was 25bp away ten
  weeks ago. Mortgage spread over the 30-year Treasury is 7.15 - 5.38 = **177bp**, historically
  compressed.
- Fair value: SD of the last 9 weekly PMMS changes is 0.084, so sigma over 52 weeks is about 61bp.
  A +35bp one-touch at zero drift is 2 x N(-0.578) = **~56%**. Market 59/69. Add the positive drift
  my own Fed read implies and fair value goes to 70-80%, so the 59 bid is arguably cheap.
- **REJECTED on liquidity, which is decisive and not a judgement call:** KXMORTGAGERATE-27DEC30-T7.50
  has volume **$31.88** and open interest **$5.00**. The whole 2027 ladder runs OI $1.19 to $749, with
  10-cent-wide spreads (40/50, 24/34, 6/16, 2/12, 1/11). There is no position to take and no exit.
- The liquid cousin is KXMORTGAGERATE-**26DEC**-T7.4 (vol $15,020, OI $7,222) at yes 4/6 — "above
  7.4% in a remaining 2026 release", needing +25bp in the one or two prints left, about 3 sigma. I
  make it 1-2% against 4-6, so buying NO at 96c to make 4c. **Also rejected, and for a reason worth
  naming: that trade is short the view the rest of this report is long.** My whole macro finding is
  that long rates are RISING; selling "mortgage rates go up" contracts for four cents contradicts
  the TLT close, the TBF order and the ARKK short in the same breath. Picking up pennies in front of
  my own thesis.

## [06:32 ET] POSITION UPDATE — TBF — pending @ 26.10 since 2026-12-04, unfilled, last 25.79
- decision: **RE-AFFIRM, levels unchanged, time stop extended to 2027-01-29.** Captured.
- It is the direct other side of the TLT close and the reader deserves to be pointed at it rather
  than left holding cash with no expression of the finding.
- The original thesis cited a **10-year at 5.07%**; the 10-year has since FALLEN to 4.99% while the
  **30-year rose to 5.38%**. So the idea is now better than its own thesis described — the edge is
  specifically at the 20y+ point TBF is short, not in the general level of rates.
- Flagged hard in key_risk: 1x inverse daily-reset decay, stop_atr_multiple 1.90 vs the 1.8 floor
  (0.10 of margin, original verdict already "warn", unverifiable today), R:R exactly 2.00 with no
  margin, and claimed edge only 6.7 points over breakeven.
- **CORRELATION — stated plainly for the red team.** UUP + ARKK + TBF are three live expressions of
  one Fed-path view. That is AT the 3-idea cap in `config/strategy.md`, not under it. If January
  brings a pause they lose together. Ranked by directness: **TBF > UUP > ARKK**. ARKK is the one to
  cut if the red team wants only two — its relative-strength leg could not be re-measured and
  Friday's tape (QQQ +1.57% leading, ARKK +2.31%) contradicted it.

## [06:33 ET] DATA GAP — confirmed across SIX providers, including one not in market_data.py
Tested finnhub's candle endpoint directly, since it is the one source whose quotes DO work today:
  `GET https://finnhub.io/api/v1/stock/candle?symbol=SPY&resolution=D` -> **HTTP 403 Forbidden**
  `GET https://finnhub.io/api/v1/quote?symbol=SPY` -> 200, {"c":727.39,"h":728.45,"l":714.69,...}
So finnhub serves single-day quotes on this key but daily candles are a paid tier. Full tally for
equity/ETF daily history on 2026-12-20: nasdaq (ReadTimeout), yahoo (429 both hosts), stooq (JS
proof-of-work challenge), twelvedata (no key), alphavantage (no key), **finnhub candles (403)**.
- This is the third consecutive day of the outage (2026-12-18, 12-19, 12-20) per yesterday's report.
  It is no longer a blip and the fix is a config/credential decision, not a research workaround:
  one paid history source, or a cached daily-bar store the repo writes on every successful run so a
  provider outage degrades to stale bars rather than to nothing.
- One quote endpoint DOES give a single day's true range (h - l = 13.76 for SPY on 12-18), which is
  the seed of an ATR but not an ATR. **A 1-day range must never be substituted for ATR14** — it
  would pass the floor check while measuring nothing, which is worse than the null.

## [06:35 ET] THE OPENING I AM NOT TAKING, and why — for tomorrow's run
A `long_term` idea needs NO stop and NO ATR: `config/strategy.md` permits `stop: null` and measures
the 2.5 floor against `bear_case_price`, a defended valuation rather than a chart level. **So the
history outage does not block the long_term lane at all** — it blocks only intraday and swing. That
is the single most useful thing in these notes for the next run, and it has now been three days
since any run used it.
- I am NOT starting a fresh long_term thesis at minute 33 with eight minutes left. Building one
  properly means fetched filings, trailing actuals, a defended multiple and a bear case anchored to
  a named invalidation. Done in eight minutes it produces exactly the under-anchored idea this
  report keeps losing money on — and today I spent real effort diagnosing CAG, a long_term position
  whose bear case was set 13% below entry instead of at what its invalidation costs. Reproducing
  that error in the same report would be absurd.
- Tomorrow: spend the first 25 minutes there, not the last eight. The empirical record (long_term
  0/5 to target, avg -16.3%, n=7) is a reason to build them BETTER, with the bear case derived from
  the invalidation rather than discounted off the entry — not a reason to skip the lane.

## [06:36 ET] LEDGER AUDIT — found why "event: no closed trades yet (n=6)" has never changed
Audited `state/open_positions.json` (88 rows: 52 stopped, 13 open, 8 not_filled, 7 pending, 6
target_hit, 2 expired). First, a correction to my own check: a CLOSED row's `last_price` is frozen
at its exit and is NOT stale — GLD stopped at 377.91 against 333.99 today is the exit price doing
its job. Only `open`, `pending` and `not_filled` rows should carry live marks. Filtering to those:

**(1) SIX event-contract rows sit in non-terminal status for markets that resolved MONTHS ago.**
| Row | Status | Mark | Reality |
| --- | --- | --- | --- |
| `KXFEDDECISION-26SEP-H25` | not_filled | 31 | Sept 2026 FOMC — resolved |
| `KXFEDDECISION-26SEP-H0` | not_filled | 47 | resolved |
| `KXFEDDECISION-26OCT-H25` | not_filled | 28 | Oct 2026 FOMC — resolved |
| `KXCPIYOY-26SEP-T3.5` | not_filled | None | Sept 2026 CPI — resolved |
| **`KXFEDDECISION-26DEC-H0`** | **pending** | 10 | **Fed HIKED 2026-12-09 -> resolved NO** |
| **`KXFEDDECISION-26DEC-H26`** | **pending** | 5 | hike was 25bp, not >25bp -> **resolved NO** |

- **This is the answer to a standing puzzle in the track record.** `prior_context.md` reports
  "event: no closed trades yet (n=6)" and the number never moves — because all six event rows are
  parked in `not_filled`/`pending` for markets that settled, so nothing ever grades them. The
  asset class is not untested; it is **ungraded**. A grader that only closes rows on target/stop/
  expiry has no path for "the underlying event resolved and the order never filled."
- Worse, the two 26DEC rows were handed to me THIS MORNING in prior_context under "Awaiting entry
  (7)" as if they were live opportunities. They are dead. Capturing both as size-0 voids.

**(2) Crypto marks wildly wrong on non-closed rows** (BTC fetched at 46,360 from CoinGecko):
- `BTC` not_filled, mark **86,382** — off **+86.3%**
- `/MBTZ6` pending, mark **74,305** — off **+60.3%**. Yesterday's report flagged this exact row and
  it is unchanged; the contract also expires **2026-12-24**, this Thursday.
- `/MBTU6` not_filled, mark None — a June 2026 contract, long expired, never terminalised.

**(3) Two stale GLD `not_filled` rows** marked 366.61 and 352.71 against a fetched 333.99 (+9.8%,
+5.6%). Both `sell` direction — bearish gold orders that never filled and were never cancelled.

- Pattern across all three: **`not_filled` and `pending` are terminal states in practice but are not
  treated as terminal by anything.** Rows enter them and never leave. 15 of 88 rows (17%) are parked
  there, six for events that have settled. `refresh_prices.py` evidently does not re-mark them and
  nothing ages them out. That is a repo fix plus a test, not a research workaround — flagging for
  synthesis to carry into data_quality_notes.

## [06:37 ET] RESEARCH COMPLETE
- **candidates: 10 entries, 8 distinct symbols.** Synthesis takes the last entry per symbol; TLT
  appears three times and is the LAST one that counts (it was re-captured twice as the macro read
  sharpened — first for the corrected inflation series, then to re-anchor on the 30-year).

| Symbol | Call | Horizon | Conv | Size | R:R | WP | Kinds |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TLT | **CLOSE** at Mon open | swing | 5 | 0 | 2.35 | 0.22 | 4 |
| TBF | RE-AFFIRM unfilled, time stop -> 01-29 | swing | 4 | 2 | 2.00 | 0.40 | 4 |
| UUP | HOLD | swing | 4 | 3 | 2.07 | 0.52 | 3 |
| CAG | **REDUCE** 4% -> 2%, suspend accumulation | long_term | 4 | 2 | 1.15 | 0.35 | 3 |
| HII | **TRIM HALF** | swing | 3 | 1.5 | 2.67 | 0.78 | 3 |
| ARKK | RE-AFFIRM unfilled, time stop -> 01-29 | swing | 3 | 2.5 | 2.23 | 0.44 | 2 |
| KXFEDDECISION-26DEC-H0 | **VOID** | swing | 5 | 0 | — | — | 3 |
| KXFEDDECISION-26DEC-H26 | **VOID** | swing | 5 | 0 | — | — | 3 |

**ZERO NEW ENTRIES, and it is a conclusion rather than an unfinished job.** The fourth consecutive
such day, so it deserves the specific reason rather than the general one: equity and ETF daily
history failed from all six providers (nasdaq timeout, yahoo 429, stooq JS challenge, twelvedata and
alphavantage keyless, finnhub candles 403), so there is NO ATR for any stock or ETF and no honest
swing stop can be set. Crypto is the one class with a real ATR and its arithmetic fails openly —
a 2.5-ATR BTC stop is 5,245 wide, which forces a 2.0:1 target to 35,755, i.e. 13.5% below the 90-day
low; put the target on the real 41,334 low instead and it is 0.95:1. Event contracts are priceable
for the first time in a while (the field-rename fix below) and five separate markets were priced and
rejected, each for a stated reason, not for a vibe.

**Three things for the red team, flagged deliberately so they are not read as errors:**
1. **TLT wp 0.22 vs a 0.299 breakeven, and CAG wp 0.35 vs 0.465, are NEGATIVE EXPECTANCY ON PURPOSE.**
   Both are risk-reduction calls and the negative expectancy IS the argument. Please do not kill them
   for failing a check they are designed to fail.
2. **CAG's 1.15:1 is below the 2.5 long_term floor by design.** That is the finding: its published
   bear case of 12.53 was reached in five weeks, and re-deriving it from the thesis's own stated
   invalidation (a dividend cut, 20-30% on a yield-owned staple) gives ~10.00, at which the position
   never cleared the floor. Hence reduce, not add.
3. **HII claims conviction 3 against 3 distinct evidence kinds, which the table would score 4.**
   Deliberate under-claim: one of the three is a verified ABSENCE of a catalyst, which I am not
   willing to weight as a confirmation. Do not raise it.

**Correlation, stated rather than discovered:** UUP + TBF + ARKK are three live expressions of ONE
Fed-path view, exactly AT the 3-idea cap. If January pauses they lose together. Directness ranks
TBF > UUP > ARKK; cut ARKK first if the red team wants two.

**Coverage gaps — what I could not check:**
- Whether HII's Q3 FY2026 shipbuilding segment margin held above 6.5%. That is the condition the
  original scale-out plan turns on, and it decides whether the trim is right or whether the
  twice-lowered 324.81 target is the thing that is wrong.
- CAG total debt. Flagged unfixed since the 2026-08-29 publication; leverage is how a packaged-food
  thesis actually breaks and the bear case is weaker for not having it.
- Current ATR for every equity and ETF, so UUP (3.27), ARKK (1.87) and TBF (1.90) all carry
  stop-distance multiples CARRIED FORWARD from their publication dates, not re-measured. ARKK's and
  TBF's sat ~0.1 ATR above the 1.8 floor and may no longer clear it.
- No SPX, VIX, DXY, gold or crude level — finnhub refuses indices, so ETF proxies were used instead.
- Robinhood availability was NOT verified for any event contract, because none was recommended for
  entry; the two captured are cancellations of settled markets. Any future event entry must verify.
- Gasoline/energy prints, which are what would adjudicate the December CPI disagreement. Their
  absence is exactly why that trade was rejected rather than taken.

**Sources that failed:** yahoo (HTTP 429, all symbols, both hosts), api.nasdaq.com (ReadTimeout,
stocks and etf), stooq (JS proof-of-work challenge), finnhub /stock/candle (403), finnhub indices
(subscription required), fredgraph.csv (timeout — the keyed FRED API worked and was used instead),
twelvedata and alphavantage (no key).

**Two REPO BUGS for data_quality_notes, both reproduced today:**
1. `market_data.py events()` returns 0 markets for every query. Kalshi renamed its fields to
   `*_dollars` / `*_fp`, and `events()` reads the old names, so live markets come back priced None;
   it also pulls only the first 200 open markets with no `series_ticker`, so the needle is never in
   the haystack. Yesterday's report concluded from this that "the entire Kalshi quote feed returns
   nulls" — the feed is fine. Fix needs the rename AND the per-market endpoint.
2. `not_filled` and `pending` are terminal in practice but nothing terminalises them. 15 of 88
   ledger rows (17%) are parked there, including six event contracts for markets that settled
   months ago — which is precisely why the track record has read "event: no closed trades yet (n=6)"
   unchanged. The class is ungraded, not untested. Also a BTC mark of 86,382 against a live 46,360
   and a /MBTZ6 mark of 74,305 that yesterday already flagged.
