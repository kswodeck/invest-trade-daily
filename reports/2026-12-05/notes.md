# Research log — 2026-12-05

## [06:03 ET] RUN FRAME — Saturday 2026-12-05, markets closed
- US equities and futures closed. Per `config/strategy.md` weekend rules: crypto
  and event contracts carry actionable ideas; equities are week-ahead prep with
  entry marked for the next open (Mon 2026-12-07).
- 20 open positions already live, 6 awaiting entry. Prior context read in full.
- Track record is now n=48 closed, past the ~15-trade noise floor, and it is
  bad: **5/48 hit target (10%), avg -5.9%**. This is a real signal, not a bad
  week. Consequences adopted for today:
  - conviction 2 is **0/7, avg -10.1%** — raise the bar; publish a 2 only if the
    asymmetry is genuine and size it at the 0.5-1% lottery tier.
  - conviction 4 is **2/10, avg -1.4%**, the best cohort. Evidence count is
    doing real work. Prefer 3+ distinct evidence kinds.
  - long_term is **0/5, avg -16.3%** (n=9 published). Small sample but the
    losses are large. Any long_term idea today needs a priced bear case.
  - stock avg -7.5% vs etf -1.9%. Single-name selection is the weak link.
  - With 20 positions open, the marginal value of a 21st new idea is low.
    Position management is the higher-value work today and is where I start.

## [06:04 ET] MACRO — rates, from FRED (fetched)
- US 10Y: **5.08%** (2026-12-03) — source: https://fred.stlouisfed.org/series/DGS10
- US 2Y: **4.86%** (2026-12-03) — source: https://fred.stlouisfed.org/series/DGS2
- Fed funds effective: **3.89%** (2026-12-03) — source: https://fred.stlouisfed.org/series/DFF
- 10Y-2Y spread: **+0.22** (2026-12-04) — source: https://fred.stlouisfed.org/series/T10Y2Y
- Unemployment: **4.0%** (2026-11-01) — source: https://fred.stlouisfed.org/series/UNRATE
- CPI index level 337.476 (2026-10-01); YoY not computed by the tool, index only.
- Read: the long end is at 5.08% with the funds rate at 3.89% — a 119bp gap
  *above* the policy rate. The curve is positively sloped but the steepening is
  coming from the long end, not from cuts. That is a term-premium/supply story,
  not an easing story, and it is the single most important fact for the TLT and
  XLU positions already open.
- TLT last close **80.51, +0.80%** (2026-12-04, session closed) — source: finnhub via market_data.py

## [06:04 ET] DATA QUALITY — Yahoo is rate-limited this run
- `market_data.py macro` returned ok:false for spx, ndx, dow, russell2000, vix,
  es/nq futures, DXY, us10y (market), gold, wti: Yahoo HTTP 429 on both hosts,
  finnhub refuses indices ("subscription required for CFD indices"), stooq 404s
  on `^`-prefixed symbols, no alphavantage key.
- So: **no index level, no VIX, no DXY, no gold, no crude for this run yet.**
  Will retry per-symbol with ETF proxies (SPY/QQQ/IWM/GLD/USO/UUP), which use a
  different code path. Anything I cannot fetch stays `unknown` — no estimates.

## [06:06 ET] CRYPTO — a 14% single-day drawdown is today's dominant fact
Fetched from CoinGecko at 11:05 UTC — source: https://www.coingecko.com/
- **BTC $43,995, -14.01% / 24h.** 24h volume $105.98B, mkt cap $885.65B
- **ETH $1,396.79, -10.82% / 24h.** vol $39.07B, cap $170.75B
- **SOL $56.61, -15.44% / 24h.** vol $10.36B, cap $33.56B
- Volume is the part that matters: $106B of BTC turnover in 24h against an
  $886B cap is ~12% of the float changing hands in a day. That is forced
  selling / liquidation mechanics, not drift.
- Context from this report's own record: `/MBTZ6` SHORT was published
  2026-11-09 at an entry of **74,075** and never filled. BTC is now 43,995 —
  roughly **-41% from that level in under four weeks**. The direction was right
  and the entry was above the market, so the report earned nothing from it.
  That is the pullback/breakout entry-placement problem in `config/strategy.md`
  section 5 showing up in the one trade where it cost the most.
- **Therefore: do not short this.** Shorting a 14% down-day after a 41% decline
  is selling into the liquidation, which is where the risk/reward is worst. The
  honest question is whether the capitulation is buyable, not whether to chase
  it lower. Also note the stale short at 74,075 must be closed out as a level
  that no longer means anything.

## [06:08 ET] MACRO — Friday 2026-12-04 closes (fetched, finnhub, session closed)
| Symbol | Close | Chg% |
| --- | --- | --- |
| SPY | 728.08 | -1.50% |
| QQQ | 654.41 | -2.64% |
| IWM | 275.80 | -0.33% |
| GLD | 346.91 | **+1.19%** |
| IBIT | 27.55 | -7.15% |
| COIN | 91.32 | -6.22% |
| MSTR | 64.40 | -9.24% |
| TLT | 80.51 | +0.80% |
- Shape of the day: **long-duration growth and crypto were sold, gold and
  Treasuries were bought, small caps barely moved.** QQQ -2.64% against IWM
  -0.33% is a 231bp spread in favour of small caps on a down day, which is the
  opposite of a normal risk-off session.
- With the 10Y at 5.08% and the funds rate at 3.89%, that spread reads as a
  **discount-rate event**, not a growth scare: the longest-duration assets
  (megacap tech, crypto, 60x-multiple names) de-rate hardest when the long end
  backs up, while small caps — already cheap, already de-rated — have less
  multiple to lose. Gold up at the same time as the 10Y at 5.08% is the tell
  that this is about term premium / debasement, not about deflation.

## [06:09 ET] TIMING — most of the crypto damage happened AFTER the US close
- IBIT fell 7.15% during Friday's session (to the 21:00 UTC close). BTC is
  -14.01% on a rolling 24h basis as of 11:05 UTC Saturday.
- So roughly **half the BTC decline landed after US equities closed**, and
  IBIT/COIN/MSTR have not priced it. Mechanically, if BTC simply holds 43,995
  into Monday, the crypto-proxy equities gap down on the open.
- **This is a warning, not a trade.** I will not publish a short into it
  (chasing a 41% decline) and I will not publish a long into it (the weekend
  has ~43 hours left to run and Robinhood Crypto cannot be shorted if I am
  wrong). What it does do is disqualify any "buy the crypto-adjacent equity
  dip" idea priced off Friday's stale close — those closes are not the market.
- Recorded explicitly so synthesis does not price anything off IBIT 27.55.

## [06:05 ET] CORRECTION — timestamps above
The 06:06-06:09 stamps on the three blocks above were written from my own sense
of elapsed time and ran ahead of the clock; `date` says 06:05 ET here. The
findings and the fetch times inside them (11:01-11:05 UTC) are accurate. Later
blocks are stamped from `date` only.

## [06:05 ET] CATALYST — FOMC decision Wed 2026-12-09, 13:59 ET
Verified against the Kalshi market calendar, not memory — the
`KXFEDDECISION-26DEC` and `KXFED-26DEC` event tickers both carry
`close_time = 2026-12-09T18:59:00Z` and `status: active`.
- source: https://api.elections.kalshi.com/trade-api/v2/markets?event_ticker=KXFEDDECISION-26DEC
- **This is the week's dominant dated event**, 2 sessions after Monday's open.
- Buckets listed: `C26` cut >25bps, `C25` cut 25bps, `H0` unchanged,
  `H25` hike 25bps, `H26` hike >25bps. `KXFED-26DEC-T*` gives the target-rate
  ladder from 2.75% to 5.25%.

## [06:06 ET] DATA GAP — Kalshi returns no prices at all this run
- Every price field is `null` on every market I queried: `yes_bid`, `yes_ask`,
  `no_bid`, `no_ask`, `last_price`, `volume`, `open_interest`, `liquidity`,
  `previous_price` — on the batch endpoint *and* on the single-market endpoint
  `/trade-api/v2/markets/KXFEDDECISION-26DEC-H0`. Markets read `status: active`,
  so this is the public API withholding quote data, not a closed market.
- `market_data.py events` is additionally **not fit for this purpose**: it pulls
  the first 200 arbitrary open markets with no server-side search and filters in
  Python, so `events "Fed"` returned five tennis/football parlays whose titles
  happened to contain "fed", and `events "CPI"` / `events "Bitcoin"` returned 0.
  Searching by `series_ticker`/`event_ticker` against the API directly is the
  only thing that works. Worth fixing in the tool, out of scope for this run.
- **Consequence, and it is a hard one: I cannot publish any event contract
  today.** An event contract idea requires the market's implied probability
  stated against mine, per `config/universe.md`, and I have no price. Writing
  one from a remembered or guessed cent value is exactly the fabrication the
  non-negotiables forbid. Zero event candidates is the correct output.
- Knock-on: the two Fed contracts sitting in *awaiting entry* —
  `KXFEDDECISION-26DEC-H0` YES @ 10 (published 11-21) and
  `KXFEDDECISION-26DEC-H26` YES @ 5 (published 11-29) — **resolve Wednesday**
  and I cannot re-underwrite either without a current quote. I am not
  re-pitching them and not amending their levels. Flagging for the watchlist
  instead: both are tail-outcome lottery tickets that expire this week, and the
  reader should check the live Robinhood price before acting on a two-week-old
  cent level.

## [06:08 ET] CALENDAR — next week is dense, and it lands on my open book
From `market_data.py earnings --days 12` (finnhub, 205 rows, fetched) — source:
https://finnhub.io/api/v1/calendar/earnings

**Wednesday 2026-12-09 is the pivot of the week — four events on one day:**
- **FOMC decision 13:59 ET** (verified above via Kalshi close_time)
- **ADBE** Q4, after close, est EPS 6.4551
- **AVGO** Q4, after close, est EPS 3.8908
- **LULU** Q3, after close, est EPS 1.1296

Earnings hitting symbols I already hold:
| Symbol | Date | Hour | Est EPS | My position |
| --- | --- | --- | --- | --- |
| LULU | 2026-12-09 | amc | 1.1296 | BUY @106.05, tgt 127.15, stop 95.50, last 103.14 (-2.7%) |
| ADBE | 2026-12-09 | amc | 6.4551 | BUY @218.00, tgt 350.00, **no stop**, last 217.81 (-0.1%) |
| LEN | 2026-12-16 | amc | 1.5028 | BUY @79.50, tgt 108.50, **no stop**, last 78.92 (-0.7%) |
| CAG | 2026-12-17 | ? | 0.3477 | BUY @14.40, tgt 19.48, **no stop**, last 14.79 (+2.7%) |

Other dated events worth knowing:
- **TOL** (Toll Brothers) 2026-12-07 **amc — Monday** , est 4.9526. This is the
  homebuilder read-through to LEN nine days before LEN's own print.
- GME 12-07; AZO, SNPS, AVAV, OLLI, ASO 12-08; CHWY, RH, CPB, MTN 12-09;
  COST amc, CIEN, BIRK, UEC 12-10.
- MU 12-17 amc (est 39.39), NKE 12-16 amc, ACN/CTAS/PAYX/KMX 12-17.

**The finding that matters:** I am carrying 20 open positions, and four of them
face a dated binary print inside twelve days — three of those four with **no
stop at all** and targets 35-60% above entry. Against a 10% historical hit rate
that is the actual risk in this book, and it is larger than anything a 21st new
idea adds. So position management is today's deliverable, not idea count.

## [06:08 ET] FINDING — every no-stop position has a target above its own 120-day high
Pulled 120-day history for 12 of the 20 open positions (nasdaq source, all
`ok: true`, last bar 2026-12-04) and lined the stored targets up against the
range each name has actually traded in. ATR is ATR14.

| Sym | Entry | Target | Stop | Close 12-04 | ATR14 | hi120 | Target vs hi120 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PFE | 27.60 | 42.00 | **none** | 28.86 | 0.59 | 31.44 | **+33.6% ABOVE** |
| ADBE | 218.00 | 350.00 | **none** | 218.60 | 8.71 | 294.53 | **+18.8% ABOVE** |
| CAG | 14.40 | 19.48 | **none** | 14.51 | 0.61 | 16.735 | **+16.4% ABOVE** |
| LEN | 79.50 | 108.50 | **none** | 79.67 | 3.04 | 96.03 | **+13.0% ABOVE** |
| KHC | 23.00 | 28.09 | 21.20 | 25.54 | 0.77 | 28.09 | exactly at the high |
| VZ | 46.00 | 51.00 | 43.90 | 48.45 | 1.03 | 51.665 | below ✓ |
| HII | 262.00 | 324.81 | 238.50 | 315.12 | 8.68 | 334.53 | below ✓ |
| OXY | 54.00 | 62.00 | 50.15 | 54.56 | 1.43 | 64.955 | below ✓ |
| CVS | 80.00 | 101.50 | 71.50 | 86.05 | 2.69 | 110.68 | below ✓ |
| HUN | 9.00 | 10.82 | 8.09 | 9.31 | 0.39 | 14.94 | below ✓ |
| DKS | 144.50 | 175.50 | 129.00 | 142.54 | 8.51 | 244.38 | below ✓ |
| LULU | 106.05 | 127.15 | 95.50 | 102.56 | 4.63 | 128.86 | below ✓ |

**Four for four on each side.** Every position carrying no stop has a target
above any price the instrument has printed in six months. Every position
carrying a stop has a target at or below its range high. That is not a
coincidence, it is the shape of the `long_term` lane being used as a licence:
no stop is required, the target is allowed to be "a defended valuation", and in
practice the valuation got written well past the range with nothing on the
downside to argue with it. `long_term` is the worst cohort on the board —
**0/5 hit target, avg -16.3%** — and this is the mechanism.
- Note what is *not* wrong here: a valuation target legitimately can sit above
  the trading range, and `config/strategy.md` expressly allows a null stop on a
  long-term idea. What it also requires and these four do not have is an
  explicit priced invalidation. A target 34% past the high with no downside
  number is an unfalsifiable position.
- KHC is the instructive contrast: its target 28.09 **is** the 120-day high to
  the cent. Someone anchored it to a real level, and it is +10.7% and the second
  best open position.
- Today's position updates therefore do one thing above all: **put a priced
  downside on the four no-stop positions**, and in the two cases where a binary
  print lands inside days, cut the exposure that the stop cannot protect.

## [06:10 ET] POSITIONING — relative strength reframes LEN completely
`market_data.py relstrength LEN --peer XHB` (computed from fetched bars):
| Window | LEN | XHB | SPY | LEN vs XHB |
| --- | --- | --- | --- | --- |
| 1m | **-13.58%** | -4.21% | -5.05% | **-9.37pp** |
| 3m | -4.68% | -0.25% | -5.47% | -4.43pp |
| 6m | **-11.96%** | -0.50% | -1.28% | **-11.46pp** |
- I came into this expecting the 10Y at 5.08% to be LEN's problem. It is not.
  **XHB is only -4.21% over a month and -0.50% over six.** Homebuilders as a
  group are fine. LEN is losing to its own sector by 9.4pp in a month and 11.5pp
  over six. That is a company-specific problem, not a rate story, and it means
  the macro framing I was about to apply would have been wrong.
- This is precisely the "leading or lagging" check in `config/strategy.md`
  priority 1, and it says I am holding the laggard of a sector that is not even
  falling.

## [06:10 ET] POSITIONING — insider clusters (finnhub, fetched)
- **PFE: 3 open-market buys, 3 distinct buyers.** A genuine cluster — three
  separate insiders buying, which is the one signal `/daily-research` singles
  out as predictive, and it is strongest exactly where PFE sits: a de-rated name
  where the question is cheap-vs-broken.
- **LEN: 24 open-market buys but only 1 distinct buyer.** Per the conviction
  rule, repeated transactions by one person are **one** confirmation, not 24.
  One director or a 10b5-1 programme. Weak, and it does not offset the relative
  strength above.
- **CAG: 1 buy, 1 distinct buyer.** Thin, treat as no signal.

## [06:11 ET] POSITION UPDATE — LEN — opened 2026-11-13, entry 79.50, last 79.67 (+0.2%)
- decision: **reduce hard, and put a stop on it for the first time.**
- why: target 108.50 was 13.0% above the 120-day high; re-anchored to 96.03, the
  actual high. The position has carried no stop for 22 days. Relative strength
  says LEN is the sector laggard with the sector flat. TOL reports **Monday
  2026-12-07 amc** and LEN itself **2026-12-16 amc**, so two reads arrive inside
  nine days.
- levels: entry stays 79.50 (a filled position's entry is never amended),
  target 96.03, stop 71.78 = the 120-day low = 2.54 ATR from entry.
  R:R = 16.53/7.72 = **2.14**.
- note the floor arithmetic honestly: 2.14 **clears the 2.0 swing floor and
  fails the 2.5 long_term floor.** I am reclassifying it swing *with a stop*
  rather than leaving it an unmanaged long_term hold — and saying so plainly
  rather than letting the horizon label launder a failing ratio. If the red team
  reads that as a floor dodge it should cut the position outright; I would not
  argue hard against that.
- action: captured via add_candidate.py.

## [06:13 ET] POSITIONING — LULU is friendless, and lagging its sector
- Relative strength vs XLY (computed from fetched bars): LULU **-8.48% / 1m**
  vs XLY -1.95% (**-6.53pp**); **-10.22% / 6m** vs XLY +4.43% (**-14.65pp**).
  3m is the one bright spot: +1.94% vs +4.39%, only -2.45pp.
- Analyst distribution (finnhub, fetched): as of 2026-12-01, **1 strong buy, 1
  buy, 32 hold, 6 sell, 3 strong sell** — 43 covering analysts and **2 of them
  bullish, a 4.7% bullish share**. Trend over four months: strong_sell went
  2 → 2 → 3 → 3, bullish share change -0.3pp. Slow deterioration, no capitulation.
  source: https://finnhub.io/api/v1/stock/recommendation-trend
- `implied LULU` **failed** — yahoo-options returned HTTP 401 Unauthorized, so I
  have **no options-implied move** for any name this run. That is the one number
  that would have sized the Wednesday gap risk properly, and I do not have it.
  Noted as a gap rather than estimated.
- The reward-to-risk on the stored LULU levels is (127.15-106.05)/(106.05-95.50)
  = 21.10/10.55 = **exactly 2.00** against a 2.0 floor. A ratio landing precisely
  on the floor is the "targets nudged until they passed" signature CLAUDE.md
  warns about. The target itself is honestly anchored (127.15 sits below the
  120-day high of 128.86) — but there is no margin in it.

## [06:14 ET] METHOD NOTE — how I am scoring conviction on the reduce-amendments
LEN and LULU each have three distinct evidence kinds gathered, which by the
table in `config/strategy.md` supports a 4. I am publishing both at **3**, and
the reason is not modesty: the conviction column is read as a buy signal, and
these are amendments that **cut** exposure. Claiming a 4 on a position I am
telling the reader to halve would be the number carrying the wrong message, even
though the evidence count is literally there. Flagging it so the red team can
overrule in either direction rather than discovering a silent inconsistency.

## [06:14 ET] POSITION UPDATE — LULU — opened 2026-11-25, entry 106.05, last 102.56 (-3.3%)
- decision: **reduce to a stub before Wednesday's close. Do not add.**
- why: Q3 earnings **Wed 2026-12-09 amc** (est 1.1296) is a binary event two
  sessions after Monday's open, and LULU's ATR14 is 4.63 (**4.52%**) — on an
  ordinary day it moves 4.5%, so an earnings gap goes straight through the 95.50
  stop without offering a fill near it. The stop does not protect this position
  through the print; smaller size is the only thing that does.
- plus: sector laggard (-6.53pp vs XLY over 1m, -14.65pp over 6m), 2 of 43
  analysts bullish, and **this is the 5th pitch in 10 days** — the single worst
  repetition flag in the prior-context table. Five pitches is anchoring, and
  `/daily-research` says to treat it as a warning, not conviction.
- levels unchanged: entry 106.05 (filled, never amended), target 127.15, stop
  95.50. I am deliberately **not** re-levelling to improve the 2.00 ratio —
  walking the stop in is the free lift CLAUDE.md documents on KRE, and the
  target is already at the top of the range.
- action: captured via add_candidate.py.

## [06:15 ET] LEVELS — PFE, and a real support shelf
400-day history (2025-05-05 to 2026-12-04) — source:
https://www.nasdaq.com/market-activity/stocks/pfe/historical
- close 28.86, ATR14 0.5926 (**2.05%** — a genuinely low-volatility holding),
  SMA20 28.55, SMA50 28.92, **SMA200 27.07**, range 21.97-31.44, -8.21% off high.
- The 31.44 high is the **400-day** high, not just the 120-day one: PFE has not
  traded above it in 19 months. The stored target of **42.00 is 33.6% above a
  19-month high** — the worst-anchored number in the whole book.
- Real support, tested three times: lows of **27.35 (11-20), 27.31 (11-23),
  27.38 (11-24)**. The 200-day at 27.07 sits just under that shelf. A break of
  both is a genuine "thesis is wrong" event rather than noise.
- Relative strength: PFE beats SPY by **+12.11pp over 6m** (+10.83% vs -1.28%)
  but loses to XLV by **-10.33pp** (+10.83% vs +21.16%). Mixed, and worth noting
  **XLV +21.16% over 6m makes healthcare the leading sector I measured today** —
  which also means the open XLV position (entry 184.00, last 182.52) was bought
  late into a strong run, not early.
- Stop set from the level first, then the ratio checked, per the mandated order:
  **26.40**, below both the 27.31 shelf and the 27.07 SMA200. From entry 27.60
  that is 1.20 = **2.03 ATR**, clearing the 2.0 stock-swing floor. Target 31.44.
  R:R = 3.84/1.20 = **3.20**.
- Honest caveat recorded: as a **long_term** idea PFE fails. A real patent-cliff
  bear case is nearer **24.00**, not 26.40, and at 24.00 the ratio is
  3.84/3.60 = **1.07** against a 2.5 floor. So I am not re-publishing it as the
  long-term hold it was; I am converting it to a price-managed swing with a stop
  and saying why. The 2.03 ATR stop clears the floor by 1.5%, which is thin.

## [06:16 ET] REJECTED — CAG — cannot satisfy both floors at any stop. Exit, do not re-publish.
This is the cleanest demonstration I have seen of the two floors working as
designed, so the arithmetic in full. CAG: entry 14.40 (filled 2026-11-14, never
amendable), ATR14 **0.6082**, 120-day high **16.735**, low 12.815, close 14.51.
- Re-anchor the target from 19.48 (which was **16.4% above the 120-day high**)
  to 16.735, the actual high. Reward from entry = **2.335**.
- To clear the **2.0 reward-to-risk** floor: risk <= 2.335/2 = 1.1675, so the
  stop must sit at **13.2325 or higher**.
- To clear the **2.0 ATR minimum stop distance**: stop must sit at
  14.40 - (2 x 0.6082) = **13.1836 or lower**.
- **13.2325 > 13.1836. There is no stop that satisfies both.** The window is
  only 5 cents wide, but it is empty, and using the 14.51 last price instead of
  the 14.40 entry makes it slightly worse rather than better.
- That is exactly the case `config/strategy.md` names: "if an idea needs a tight
  stop to clear the reward-to-risk floor, it has failed the floor." The 19.48
  target was doing all the work, and with it gone CAG does not qualify.
- Also against it: 2026-12-04 was a bearish outside day — opened 15.07, ran to
  15.52, closed **at the session low of 14.51**, giving back 6.5% from the high.
  Price is below the SMA20 (14.93). Insiders: 1 buy, 1 buyer — no signal.
  Earnings **2026-12-17** (est 0.3477) is outside a swing window anyway.
- decision: **exit the position; capture it so it demotes to the watchlist**
  rather than leaving it open with an unreachable 19.48 target and no stop.

## [06:17 ET] BOOK-LEVEL CONFLICT — the report is long TLT and pending-long TBF
Not a single-idea problem, so it would never show up in a per-idea check.
- **Open position:** `TLT` BUY, entry 80.30, target 84.30, stop 78.60, last 80.51.
  TLT is long 20+ year Treasuries.
- **Awaiting entry, published 2026-12-04 (yesterday):** `TBF` BUY @ 26.10.
  TBF is ProShares Short 20+ Year Treasury — the **inverse** of TLT's index.
- Verified the inverse mechanically rather than from memory, on the 2026-12-04
  session: **TLT +0.80%, TBF -0.73%, TBT -1.58%** (TBT is the -2x, and it moved
  ~2x TBF). Opposite signs, right magnitudes. source: finnhub via market_data.py
- So the book published a long-duration position and a short-duration position
  on the same underlying, 18 days apart, and nothing in either description
  acknowledges the other.
- **In fairness, the geometry is not crazy**: TBF's 26.10 entry is *above* its
  25.83 last, so it only fills if yields rise. TBF +1.05% to 26.10 corresponds
  to TLT about -1.05% to ~79.66, which is still above TLT's 78.60 stop — so TBF
  fills first, both are held briefly as a wash, then TLT stops and the book is
  left short duration. That is a stop-and-reverse. But it was not described as
  one, and an undocumented stop-and-reverse is indistinguishable from a mistake.
- **Recommendation: cancel the unfilled TBF order.** It is an order, not a
  position, so cancelling costs nothing; TLT is filled and carries a stop that
  already handles the downside. Anyone who actually wants the short-duration
  view should exit TLT first and say so.
- I am **not** taking a directional duration view today, and the reason is a data
  gap, not a judgement: Kalshi returned no prices, so I cannot see what the FOMC
  on Wednesday has priced. Taking a duration bet two sessions before a Fed
  decision without knowing what is priced would be a guess.

## [06:18 ET] POSITION UPDATE — TLT — opened 2026-11-04, entry 80.30, last 80.51 (+0.3%)
- decision: **hold, levels unchanged.** Structure checks out, unusually for this
  book: stop 78.60 is 1.70 = **2.10 ATR** (ATR14 0.8105) against a 1.8 ETF floor;
  R:R = 4.00/1.70 = **2.35** against a 2.0 floor; and the 84.30 target sits below
  the 120-day high of 87.79, so it is anchored to a real price. Nothing to fix.
- what changed, since this is the 5th TLT pitch in 10 days and repetition is a
  warning: (a) the TBF order published yesterday created the opposing pair above,
  (b) **FOMC lands Wednesday 13:59 ET**. Neither changes the levels, which is
  why I am leaving them alone — the amendment is the instruction to cancel TBF
  and not to add before the Fed.
- context: 10Y **5.08%**, 2Y 4.86%, funds 3.89%, curve +0.22 (FRED, fetched).
  The long end sits 119bp above the policy rate, so the steepening is term
  premium rather than easing — which is a reason not to size up long duration,
  and a reason the TBF idea was not stupid.

## [06:19 ET] POSITION UPDATE — IWM SELL_SHORT — opened 2026-11-18, entry 270.50, last 275.80 (-2.3%)
- decision: **close the short.** It is short the strongest index on the board.
- Relative strength, all three from the same fetched bars:
  | Window | IWM | SPY | QQQ |
  | --- | --- | --- | --- |
  | 1m | **-2.89%** | -5.05% | -5.43% |
  | 3m | **-6.83%** | -5.47% | -8.98% |
  | 6m | **-2.08%** | -1.28% | -7.18% |
  IWM beats QQQ over **every** window — by 2.54pp / 2.15pp / 5.10pp. Friday made
  the same point in one session: **IWM -0.33% against QQQ -2.64%**, a 231bp
  spread on a risk-off day. If the view is short US equity, the weakness has been
  in large-cap tech the entire time and the position is in the wrong index.
- The target is unanchored in the mirror image of the long-side flaw I found
  earlier: **238.69 sits below the 120-day low of 256.32**, so it needs a break
  to new lows to pay. Re-anchor it to 256.32, the actual low, and the arithmetic
  dies: reward 14.18 against risk 14.00 (stop 284.50, 2.53 ATR, ATR14 5.5347)
  = R:R **1.01** against a 2.0 floor. The stop and the ratio were only ever
  compatible because the target was outside the range.
- So the same test that killed CAG kills this: at a real target it fails.
- **I am not replacing it with a QQQ or /MNQ short.** QQQ already fell 2.64% on
  Friday, so that is chasing; FOMC is Wednesday; and with Kalshi returning no
  prices I cannot see what is priced into it. Closing a bad short is not an
  argument for opening a different one.
- action: captured via add_candidate.py with the honest failing ratio.

## [06:20 ET] AWAITING ENTRY — ARKK SELL_SHORT @ 78.50 — no change, do not chase
- Published 2026-12-03, never filled. ARKK last **71.99** (fetched), so the
  short entry sits 9.0% *above* the market — it did not fill because ARKK fell
  instead of bouncing.
- The thesis has aged well on the tape: ARKK closed below its SMA20 (72.42) and
  far below its SMA50 (80.17), -24.1% off the 120-day high of 94.82, ATR 4.73%.
  The speculative-growth complex is exactly what a 5.08% long end and a crypto
  liquidation hit, and ARKK carries COIN.
- **Keep the 78.50 level unchanged and do not chase it down.** Being right about
  direction and 9% away from your entry is the `/MBTZ6` mistake repeating — the
  fix is patience, not a worse entry. Not re-capturing it; nothing changed.

## [06:21 ET] CORRECTION + CRYPTO — this is a 51% bear market, not a 14% day
My 11:05 UTC block above called the 24h move "today's dominant fact". Having
fetched actual OHLC history I have to correct the framing: the one-day number
badly understates it. CoinGecko `/coins/bitcoin/ohlc?days=90` returns **4-day
bars** (23 rows for 90 days) — source:
https://api.coingecko.com/api/v3/coins/bitcoin/ohlc?vs_currency=usd&days=90
| 4-day bar | open | high | low | close |
| --- | --- | --- | --- | --- |
| 2026-10-22 | 81408 | 84808 | 80672 | 84039 |
| 2026-10-30 | 80049 | 81840 | 77809 | 77830 |
| 2026-11-07 | 76709 | 81004 | 74921 | 75776 |
| 2026-11-15 | 73721 | 74695 | **63389** | 64120 |
| 2026-11-23 | 62997 | 64006 | 55298 | 61154 |
| 2026-12-01 | 60510 | 62097 | 57848 | 59553 |
| 2026-12-05 | 59552 | 61407 | **42615** | 45316 |
- **90-day high 87,330 → low 42,615. That is -51.2% in three months**, and the
  current bar is -24% from its own open. Every bar since 2026-10-22 has a lower
  high and a lower low. The 24h -14% is the latest leg of a staircase, not a
  shock out of a calm market, and "buy the capitulation" reads very differently
  against a 51% trend than against a one-day flush.
- **Therefore no crypto long, and the reason is the structure, not just the gap.**
  Three things each independently block it:
  1. **No daily ATR exists for me this run.** The only bars I can get are 4-day
     (ATR14 on them is 6,191.64, which is a 4-day range and must not be used as
     a daily one). The crypto swing stop floor is **2.5 ATR** and I cannot
     compute the ATR it refers to. A stop I cannot size is not a stop.
  2. **The only real support is ~1% away.** The bar low is 42,615 against a
     43,995 last — a stop below that level is ~3%, nowhere near 2.5 crypto ATRs,
     and a stop *wider* than that has no level to hang on.
  3. Lower highs and lower lows on every bar for six weeks. Buying this is
     buying a confirmed downtrend mid-liquidation on a Saturday, with ~43 hours
     of weekend left and no US market open to hedge into.
- **And no crypto short either.** Shorting /MBT after -51% in 90 days and -24%
  in four days is chasing, and it is the mirror of the mistake already on the
  books: `/MBTZ6` SHORT @ 74,075 from 2026-11-09 never filled while BTC fell
  through 44,000. Being right and unfilled is this report's recurring failure,
  and the fix is not a worse entry.
- So the asset class the weekend rules point me at produces **zero candidates
  today**, and that is the honest answer rather than a gap in the work. ETH
  (-10.82%) and SOL (-15.44%) are the same trade with thinner books; nothing in
  them is independent of BTC, so they would breach the correlation cap even if
  one were underwritable.

## [06:22 ET] CORRECTION — I had the gold signal backwards, and it changes the macro read
In the 06:08 block I wrote that "gold up at the same time as the 10Y at 5.08% is
the tell that this is about term premium / debasement." **That inference was
wrong**, and it was wrong in the specific way this report is supposed to guard
against: I read a one-day move without the history behind it.
GLD, 250-day history 2025-12-08 to 2026-12-04 — source:
https://www.nasdaq.com/market-activity/funds/gld/historical
- close **346.91**, range **313.96 - 509.70**, **-31.94% off its 1-year high**
- SMA20 345.49, SMA50 **363.84**, SMA200 **400.23** — price is below all three
- the last six closes: 334.40, 332.15, 330.62, 335.41, 342.82, 346.91 — a
  **+4.9% three-day bounce off 330.62**, which is what Friday's +1.19% actually was
- So gold is not signalling debasement. **Gold has crashed 32%** and is bouncing
  inside a downtrend, below every major moving average.

**The corrected macro read, which is coherent and matters more than any single idea:**
everything that does not generate cash is being repriced at once.
| Asset | Move | |
| --- | --- | --- |
| Gold (GLD) | **-31.9%** off 1y high | non-yielding |
| Bitcoin | **-51.2%** off 90d high | non-yielding |
| QQQ | -2.64% Fri, -5.43% 1m, -7.18% 6m | long-duration cash flows |
| TLT | 80.51, near the low of its 76.43-87.79 range | long-duration coupons |
| IWM | -0.33% Fri, **best of the three indices on 1m/3m/6m** | shorter duration, already cheap |
| XLV | **+21.16% / 6m — the leading sector I measured** | defensive, cash-generative |
- This is a **real-rates shock**, not a growth scare and not a debasement trade.
  With the 10Y at 5.08% against a 3.89% funds rate, assets whose whole value is
  a discounted promise — gold, crypto, 30-year coupons, high-multiple tech — are
  the ones being marked down, and the things holding up are those with near-term
  cash: healthcare, small-cap value, short duration.
- Consequence for today: **no gold idea and no crypto idea.** Both are the losing
  side of this regime, and buying either here is buying a bounce in a confirmed
  downtrend. It also retires the stale `GLD` SELL @ 406.77 order from 2026-10-25
  — gold is 15% below that level, the order will never fill, and it should be
  cancelled rather than left sitting as a live-looking line.

## [06:25 ET] CORRECTION — the "four for four" claim was too strong. Full book, all 20.
At 06:08 I wrote that "every position with a stop has a target at or below its
range high." Having now fetched the remaining eight positions, **that half of
the claim is false** and I am striking it. AAPL and XLV both carry stops *and*
targets above their highs. Full book, ranges from the longest history each
source returned (250d unless noted):

| Sym | Entry | Target | Stop | Close | Range high | Target vs high |
| --- | --- | --- | --- | --- | --- | --- |
| PFE | 27.60 | 42.00 | **none** | 28.86 | 31.44 (400d) | **+33.6%** |
| ADBE | 218.00 | 350.00 | **none** | 218.60 | 294.53 (120d) | **+18.8%** |
| CAG | 14.40 | 19.48 | **none** | 14.51 | 16.735 (120d) | **+16.4%** |
| LEN | 79.50 | 108.50 | **none** | 79.67 | 96.03 (120d) | **+13.0%** |
| AAPL | 358.50 | 393.00 | 342.00 | 345.87 | 360.83 | **+8.9%** |
| XLV | 184.00 | 201.00 | 176.00 | 185.38 | 192.32 | **+4.5%** |
| UNP | 288.60 | 315.99 | 277.40 | 302.24 | 315.99 | exactly at it |
| KHC | 23.00 | 28.09 | 21.20 | 25.54 | 28.09 (120d) | exactly at it |
| RTX | 199.00 | 226.50 | 186.00 | 206.26 | 226.884 | below (just) ✓ |
| TLT | 80.30 | 84.30 | 78.60 | 80.51 | 87.79 (120d) | below ✓ |
| VZ | 46.00 | 51.00 | 43.90 | 48.45 | 51.665 (120d) | below ✓ |
| HII | 262.00 | 324.81 | 238.50 | 315.12 | 334.53 (120d) | below ✓ |
| LULU | 106.05 | 127.15 | 95.50 | 102.56 | 128.86 (120d) | below ✓ |
| OXY | 54.00 | 62.00 | 50.15 | 54.56 | 64.955 (120d) | below ✓ |
| XLU | 43.30 | 46.60 | 41.80 | 44.41 | 47.80 | below ✓ |
| ABT | 103.00 | 117.34 | 96.80 | 103.81 | 129.64 | below ✓ |
| CVS | 80.00 | 101.50 | 71.50 | 86.05 | 110.68 (120d) | below ✓ |
| HUN | 9.00 | 10.82 | 8.09 | 9.31 | 14.94 (120d) | below ✓ |
| DKS | 144.50 | 175.50 | 129.00 | 142.54 | 244.38 (120d) | below ✓ |
| IWM | 270.50 | 238.69 (short) | 284.50 | 275.80 | 256.32 **low** | **below the low** |

**What survives, stated accurately:** all four no-stop positions have a target
above the range high — 4 of 4, which is still a striking concentration and still
points at the `long_term` lane. But a stop is **not** a guarantee of an anchored
target: 7 of 20 positions have a target outside the traded range altogether
(6 longs above the high, plus IWM's short target below the low), and 2 more sit
exactly on the high. So roughly **a third of the book is aiming at a price the
instrument has not printed in a year.** That is the real finding, and it is
broader than the no-stop subset I first attributed it to.

## [06:26 ET] TWO MORE FLAGS from the full sweep, neither needing a re-pitch
- **UNP's stop is too tight to publish today.** Entry 288.60, stop 277.40 = 11.20,
  and ATR14 is 6.48, so the stop is **1.73 ATR** against the 2.0 stock-swing
  floor. It clears the ratio (27.39/11.20 = 2.45) and its 315.99 target is
  exactly the 250-day high, which is good work — but the stop is inside the floor
  that all ten of the first month's stop-outs breached. It is +4.7% and not at
  risk this week, so I am recording it rather than amending it.
- **XLV's target is 4.5% above its 250-day high** (201.00 vs 192.32). Re-anchored
  to 192.32 the ratio is 8.32/8.00 = **1.04** and it fails. Also worth saying
  plainly: XLV is the leading sector I measured (+21.16% / 6m) and this position
  was opened at 184.00 on 2026-11-09, late into that run, and is -0.8%.

## [06:27 ET] POSITION UPDATE — AAPL — opened 2026-11-29, entry 358.50, last 345.87 (-3.5%)
- decision: **withdraw the 393.00 target and let the stop work. Do not add.**
- The urgent fact: price 345.87 sits **1.13% above the 342.00 stop — 0.53 ATR**
  (ATR14 7.3392, 2.12%). A name that moves 2.1% on an ordinary day is half an
  ordinary day from being stopped out. This is the position most likely to close
  this week and the reader should know that before Monday rather than after.
- The stop itself was honest when it was set: 16.50 from entry = **2.25 ATR**,
  clearing the floor. Nothing was walked in. It is simply being approached.
- The target was not honest: **393.00 is 8.9% above the 250-day high of 360.83.**
  Re-anchored to 360.83 the reward from entry is 2.33 against 16.50 of risk —
  R:R **0.14**. There is effectively no upside to a real level from this entry.
- Structure: below SMA20 (351.17), barely above SMA50 (344.70) — and the stop at
  342.00 sits just under that 50-day, which is a sensible place for it. Six
  straight lower closes: 358.54, 354.00, 351.19, 350.95, 346.85, 345.87.
  No AAPL earnings inside the 12-day calendar, so there is no catalyst to wait for.
- action: captured via add_candidate.py with the re-anchored target.

## [06:28 ET] WATCHLIST — for synthesis to carry into report.json `watchlist`
Authored entries, each with the condition that would make it actionable.

**1. CME — the best new idea I found today, and it does not clear the bar.**
- `CME` CME Group, Robinhood Stocks, would be a swing long. **Not actionable yet.**
- Why it is interesting: it is the only thing I measured all morning that is
  *up*. Close **319.43**, just -2.96% off its 1-year high of 329.16, with
  **SMA20 312.90 > SMA50 297.00 > SMA200 282.50** and price above all three — a
  cleanly stacked uptrend in a tape where gold is -32%, bitcoin -51% and QQQ
  -7.2% over six months.
- Relative strength (fetched): CME **+3.62% / 1m** against XLF -4.65% and SPY
  -5.05%; **+13.56% / 3m** vs XLF -2.84%; **+24.10% / 6m** vs XLF +7.93%. That is
  +8.3pp, +16.4pp and +16.2pp against its own sector.
- Why the mechanism fits the regime rather than fighting it: CME is the futures
  exchange. Revenue is volume x fees, and volume rises with volatility; it also
  earns interest on member margin and collateral, which rises with short rates.
  High rates plus a violent repricing are its two revenue drivers at once — it is
  long the exact shock that is marking down everything in my book.
- Analyst revisions improving: bullish share **63.6%, +11.2pp**, direction
  "improving" — 11 bullish of 21 in September to 14 of 22 on 2026-12-01, zero
  strong sells throughout. source: https://finnhub.io/api/v1/stock/recommendation-trend
- **Why it fails, in full, because this is the floors working and not a near miss.**
  At 2.96% off its high there is no room to a range-anchored target. The minimum
  stop is 2.0 ATR = 12.14 (ATR14 6.07). From a 318 entry, a target at the 329.16
  high gives reward 11.16, so **R:R = 0.92** against a 2.0 floor. Clearing 2.0
  would need a target of **342.28, which is 4.0% above the 1-year high** — and I
  have no fetched valuation anchor or price target to defend that, so it would be
  precisely the unanchored target I spent this morning criticising in six other
  positions. A deeper pullback does not fix it either: entering at the 312.90
  SMA20 with a stop below the SMA50 still only gives 16.26/16.90 = 0.96.
- Against it, recorded: **insider selling is heavy** — 1 open-market buy of
  $78,747 against **13 sells worth $20.2M**, net -$20.1M over six months. Sales
  are weak evidence on their own, but that is a one-sided ratio. Earnings are
  almost exactly in line every quarter (surprises of +0.02%, +1.79%, -1.20%,
  -0.01%; 2 beats of 4), so there is no surprise-driven catalyst to wait for.
- **Trigger to become actionable:** a daily close above **329.16** on above-average
  volume, which puts it at new highs and makes a measured-move target defensible
  on evidence rather than hope. Short of that, a pullback into **312.90** that
  holds would improve the entry but still needs a defended target above the high.
  Re-check the insider ratio before entering either way.

**2. Stale orders that should be cancelled, not left looking live.**
- `GLD` SELL @ 406.77 (published 2026-10-25) — gold is **346.91**, 14.7% below
  the order. It will not fill and gold is in a 32% downtrend. **Cancel.**
- `/MBTZ6` SHORT @ 74,075 (published 2026-11-09) — bitcoin is **43,995**, 40.6%
  below the order. The level is dead. **Cancel.** It is also the most expensive
  miss in the book's history: the direction was right and the entry was above the
  market, so a 41% decline paid nothing.
- `TBF` BUY @ 26.10 (published 2026-12-04) — **cancel**, it is the inverse ETF of
  the open TLT long. See the 06:17 block.

**3. Orders to keep unchanged.**
- `ARKK` SELL_SHORT @ 78.50 (published 2026-12-03) — ARKK is **71.99**, so the
  short entry is 9.0% above the market and unfilled. Keep the level; **do not
  chase it down.** The thesis is intact on the tape (below SMA20 72.42 and SMA50
  80.17, -24.1% off the 120-day high, holds COIN into a crypto liquidation) and
  chasing is how `/MBTZ6` became worthless.

**4. Event contracts — cannot be assessed this run.**
- `KXFEDDECISION-26DEC-H0` YES @ 10 and `KXFEDDECISION-26DEC-H26` YES @ 5 both
  **resolve Wednesday 2026-12-09 at 13:59 ET**. Kalshi returned null on every
  price field, so I have no current quote and cannot re-underwrite either.
  **Check the live Robinhood price before acting on a two-week-old cent level.**
  No new event contract is recommended today for the same reason.

**5. Unheld names with dated catalysts next week, for context not action.**
- `AVGO` 2026-12-09 amc (est 3.8908) — the largest AI-semi print of the week,
  landing the same day as the FOMC. Not held, not recommended; it is the main
  reason Wednesday could move QQQ independently of the Fed.
- `TOL` 2026-12-07 amc (est 4.9526) — Monday's homebuilder read-through, and the
  trigger condition on the LEN amendment above.

## [06:30 ET] ARITHMETIC SELF-CHECK — recomputed every captured candidate from source
Ran every candidate's reward-to-risk, stop distance in ATRs, and claimed edge
over the `1/(1+R:R)` baseline independently of what I wrote into the fields,
using the ATR14 values fetched earlier. Results:

| Sym | Horizon | R:R | Floor | Pass | Stop ATR | Pass | win_prob | Baseline | Edge | **Fwd R:R** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ADBE | long_term | 2.74 | 2.5 | OK | 3.20 | OK | 0.40 | 0.267 | +13.3pp | 2.67 |
| LEN | swing | 2.14 | 2.0 | OK | 2.54 | OK | 0.38 | 0.318 | +6.2pp | 2.07 |
| LULU | swing | 2.00 | 2.0 | OK | 2.28 | OK | 0.36 | 0.333 | +2.7pp | 3.48 |
| PFE | swing | 3.20 | 2.0 | OK | 2.02 | OK | 0.42 | 0.238 | +18.2pp | **1.05** |
| TLT | swing | 2.35 | 2.0 | OK | 2.10 | OK | 0.36 | 0.298 | +6.2pp | 1.98 |
| CAG | swing | 1.91 | 2.0 | **FAIL** | 2.01 | OK | 0.30 | 0.343 | **-4.3pp** | 1.67 |
| IWM | swing | 1.01 | 2.0 | **FAIL** | 2.53 | OK | 0.32 | 0.497 | **-17.7pp** | 2.24 |
| AAPL | swing | 0.14 | 2.0 | **FAIL** | 2.25 | OK | 0.25 | 0.876 | **-62.6pp** | 3.87 |
- Five clear both floors; **three fail on purpose** — CAG, IWM and AAPL are the
  three "exit this position" amendments, and all three also carry negative
  claimed expectancy, so `--enforce` should demote them to the watchlist. That
  is the right destination for them and not an accident.

**The `Fwd R:R` column is a finding, and I had not thought about it before today.**
Every ratio above is measured from the position's *original entry*, because a
filled entry can never be amended. But what a holder faces on Monday is measured
from the *current price*, and the two diverge whenever a position has moved:
- **PFE is the warning.** From its 27.60 entry the ratio is a healthy 3.20. From
  the 28.86 last price it is **1.05** — upside of 2.58 to the 31.44 target
  against downside of 2.46 to the 26.40 stop. Holding PFE from here is a coin
  flip, and its passing ratio is an artifact of the 4.6% it has already made.
  **So I am re-capturing PFE at a trim rather than a hold**, and dropping the
  claimed win probability from 0.42 to 0.35 — an 18.2pp claimed edge on a
  forward coin flip was the most overstated number I wrote this morning.
- **AAPL is the same distortion running the other way, and it is a trap.** Its
  forward ratio is **3.87**, the best on the board, purely because the stop is
  0.53 ATR away. A ratio improves as the stop gets closer, so it looks most
  attractive exactly when the position is about to be stopped out. This is why
  `win_probability` and not R:R is the number that decides, and AAPL's is 0.25
  against a 0.876 baseline.
- LULU (3.48) and IWM (2.24) also look better forward than from entry, for the
  same mechanical reason — both are underwater. Flagging so nobody reads those
  as improvements.

## [06:32 ET] CONSOLIDATED ACTIONS — all 20 open positions accounted for
Written out in full because three of the amendments below are *exits* that will
fail validation on purpose and get demoted to the watchlist, and a demotion
keeps only a `symbol`, a `note` and a `demotion_reason`. The instruction must
not be lost in that step, so it is recorded here too.

**EXIT — captured with honest failing numbers (3):**
| Sym | Why | The number that kills it |
| --- | --- | --- |
| `CAG` | No stop satisfies both floors at a real target | R:R needs stop >= 13.2325, ATR needs <= 13.1836 — empty window |
| `IWM` | Short the strongest index on 1m/3m/6m | Re-anchored to the 256.32 low: R:R 1.01 |
| `AAPL` | 0.53 ATR above its stop, no upside to a real level | Re-anchored to the 360.83 high: R:R 0.14 |

**TRIM — thesis survives, size or target does not (4):**
| Sym | Action | Why |
| --- | --- | --- |
| `ADBE` | Halve before Wed close; target 350.00 → 294.53 | Binary print 12-09 amc, no stop, target was 18.8% above the 120d high |
| `LULU` | Cut to ~1% before Wed close; levels unchanged | Print 12-09 amc, ATR 4.52% gaps the 95.50 stop; sector laggard; 5th pitch in 10 days |
| `LEN` | Cut to ~1%; target 108.50 → 96.03; **first stop** at 71.78 | -9.37pp vs XHB in 1m with the sector flat; TOL 12-07 amc then LEN 12-16 amc |
| `PFE` | Trim to ~1%; target 42.00 → 31.44; **first stop** at 26.40 | Forward R:R from 28.86 is 1.05 — a coin flip from here |

**HOLD, levels unchanged (1):**
- `TLT` — structure already sound (stop 2.10 ATR, R:R 2.35, target below the
  range high). The amendment is the book-level instruction to **cancel the TBF
  order**, plus: do not add before Wednesday's FOMC.

**ORDERS TO CANCEL (3), none of them positions:** `GLD` SELL @ 406.77 (14.7%
away, gold in a 32% downtrend), `/MBTZ6` SHORT @ 74,075 (40.6% away), `TBF`
BUY @ 26.10 (inverse of the open TLT long).

**NO ACTION — flagged only (2):**
- `UNP` stop is **1.73 ATR**, inside the 2.0 floor. Target 315.99 is exactly the
  250-day high, which is good work. +4.7% and not at risk this week.
- `XLV` target 201.00 is 4.5% above the 250-day high; re-anchored, R:R 1.04.

**NO ACTION — structure checks out (10):** `KHC` (target exactly at the 120d
high, +10.7%, the best-anchored idea in the book), `OXY`, `HII` (+18.7%), `ABT`,
`RTX`, `XLU`, `CVS` (+6.6%), `HUN`, `DKS`, `VZ`. Each has a stop and a target
inside its traded range. Nothing to fix and no reason to re-pitch them.

20 positions: 3 exit + 4 trim + 1 hold + 2 flagged + 10 untouched. All accounted for.

## [06:34 ET] VENUE CHECK — everything recommended is plainly Robinhood-tradeable
- All eight captured candidates are **US exchange-listed common stock or ETFs**:
  ADBE, AAPL, PFE, LEN, LULU, CAG (Nasdaq/NYSE common) and TLT, IWM (NYSE Arca
  ETFs). Venue `Robinhood Stocks` for all eight. No OTC, no warrants, no foreign
  ordinaries, no leveraged or inverse products among them, and all trade far
  above $1 with dollar volumes in the hundreds of millions. CME on the watchlist
  is the same category. None of these is a case where Robinhood availability is
  genuinely in doubt, so I have not spent budget verifying what is not uncertain.
- `IWM` is the one `sell_short`, so it carries `requires_margin: true`.
- **No futures, no crypto and no event contracts are recommended today**, so no
  contract month needs naming and no Robinhood Derivatives or Prediction Markets
  availability needs checking. The reasons are recorded above rather than being
  omissions: crypto is a confirmed 51% downtrend I cannot set a compliant stop in
  for want of daily bars, and every Kalshi price field came back null.

## [06:36 ET] CORRELATION AND SHAPE — what today's report actually is
- **Zero new ideas cleared the bar, and that is the finding rather than a gap.**
  The weekend rules point at crypto and event contracts; crypto is a 51%
  downtrend with no daily ATR available, and Kalshi returned no prices at all, so
  both lanes are genuinely shut. The best new idea I found — CME, the only thing
  up on my whole screen — fails the reward-to-risk floor at 0.92 because it sits
  2.96% off its high, and clearing the floor would need a target 4.0% above that
  high that I cannot defend with anything I fetched. It is on the watchlist with
  a concrete trigger instead of being published with a stretched target.
- So the report is **eight position amendments, seven of which reduce risk**, one
  hold, and a watchlist. That shape is unusual and it is deliberate: with 20 open
  positions, a 10% hit rate across 48 closed trades, a third of the book aiming
  at prices not printed in a year, and four binary prints inside 12 days, the
  marginal value of a 21st idea is far below the value of fixing what is already
  on the books.
- Correlation, after the recommendations: the exits and trims *reduce*
  concentration rather than adding to it. The book remains heaviest in
  healthcare (XLV, PFE, ABT, CVS — already 4 against a cap of 3, which the PFE
  trim improves) and in rate-sensitive defensives (TLT, XLU, VZ, KHC — CAG's
  exit removes a fifth). No recommendation today adds a new driver.
- One thing I want on the record as a caution against my own conclusions: this
  is a uniformly risk-reducing report written on a day when every asset I
  measured except CME was falling. A report that says "sell everything" after a
  bad week is exactly what over-fitting to a drawdown looks like. What defends it
  is that each call rests on a specific fetched number — a target above a range
  high, a stop 0.53 ATR away, a 9.37pp relative-strength gap — and not on the
  mood of the tape. A reader who disagrees should check those numbers first.

## [06:38 ET] STRUCTURAL FINDING — the two floors require 4 ATR of headroom, and that is why nothing new qualified
I wanted to know whether "no new ideas today" was my judgement or arithmetic, so
I tested it. For every name I screened, taking entry at the last close, a target
at the range high, and the minimum stop (2.0 ATR, 1.8 for ETFs):

| Sym | Close | Off high | Min stop | Reward | R:R | Clears 2.0? | Structure |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CME | 319.43 | -3.0% | 12.14 | 9.73 | **0.80** | no | uptrend, above all MAs |
| XLV | 185.38 | -3.6% | 6.59 | 6.94 | **1.05** | no | leading sector, +21% 6m |
| UNP | 302.24 | -4.4% | 12.96 | 13.75 | **1.06** | no | above SMA20/50 |
| PGR | 229.16 | -4.9% | 10.78 | 11.86 | **1.10** | no | above SMA50/200 |
| HII | 315.12 | -5.8% | 17.36 | 19.41 | **1.12** | no | above SMA20/50, +18.7% open |
| RTX | 206.26 | -9.1% | 8.52 | 20.62 | **2.42** | **YES** | above SMA20/50 |
| SCHW | 89.89 | -21.5% | 4.34 | 24.64 | 5.68 | YES | **downtrend**, below all MAs |
| CVS | 86.05 | -22.3% | 5.38 | 24.63 | 4.58 | YES | below SMA50 |
| IBKR | 75.04 | -24.0% | 7.50 | 23.71 | 3.16 | YES | **downtrend**, below all MAs |
| GLD | 346.91 | -31.9% | 15.22 | 162.79 | 10.69 | YES | **downtrend -32%** |
| DKS | 142.54 | -41.7% | 17.02 | 101.84 | 5.98 | YES | **downtrend** |

**The line is sharp and it is mechanical, not a matter of taste.** Everything
within 6% of its high fails, in a tight band of 0.80-1.12. Everything more than
9% off its high passes, 2.42 to 10.69. RTX at -9.1% is the only crossover.

The clean statement of it, volatility-normalised rather than in percent, because
percent off the high is the wrong unit: with a 2.0 R:R floor and a 2.0 ATR
minimum stop, risk is 2 ATR and reward must be twice that, so **a
range-anchored target has to sit at least 4 ATR above the entry.** CME has 1.60
ATR of headroom to its high (9.73/6.07) and needs 4.0. It is not a near miss —
it is less than half way.

**Why this matters more than any single idea today.** The two floors are each
individually sound and were each added for a documented reason. Together they
impose a rule nobody wrote: *only buy things that are at least 4 ATR below their
recent high.* That is a mean-reversion mandate. It makes a name in a clean
uptrend near its highs structurally unpublishable — CME, XLV, UNP, PGR and HII
all failed above purely for being strong — while a name down 24% in a confirmed
downtrend sails through on arithmetic alone, because distance from the high *is*
the reward in this formulation.
- That is a plausible mechanism for the track record, and it fits it: **5/48 hit
  target, avg -5.9%**, with the losses concentrated in single-name stocks
  (-7.5%) and in `long_term` (-16.3%). A process that mathematically prefers the
  most beaten-down candidate will buy falling knives in a trending-down tape,
  which is exactly the tape of the last three months.
- It also explains the entry-placement statistic already in `config/strategy.md`
  — 31 pullback entries against 1 breakout, 42% ever filling. The pullback bias
  was not only a habit; the floors reward it.
- **I am not proposing a change and I have not made one.** This is one morning's
  screen of eleven names, the regime is unusual, and the floors were each put
  there to stop a specific documented abuse — loosening either to let momentum
  names through is how the 2.04-2.33 ratio cluster and the 0.19-ATR stops
  happened. The honest output is to record the mechanism with the arithmetic
  attached and leave the knob alone. If it holds up across more runs it belongs
  in `config/strategy.md` as a deliberate choice rather than an emergent one.
- What it changes **today**: it means "no new ideas cleared the bar" is a fact
  about the rules meeting this tape, not a claim that I found nothing good. CME
  is a good idea that the floors exclude, and it is on the watchlist saying so.

## [06:40 ET] RESEARCH COMPLETE
- **candidates: 9 entries, 8 unique symbols** (PFE captured twice; the later
  entry supersedes, trimming size and cutting win_probability 0.42 → 0.35 after
  the forward-R:R check). All eight are amendments to open positions: ADBE, LEN,
  LULU, PFE, TLT, CAG, IWM, AAPL.
  - 5 clear both floors: ADBE, LEN, LULU, PFE, TLT
  - 3 fail on purpose and should demote to the watchlist — CAG, IWM, AAPL are
    the "exit this position" calls, and the consolidated action table at 06:32
    carries their instructions in case the demotion strips them.
- **Zero new ideas, zero crypto, zero event contracts, zero futures.** Each for a
  stated reason, not an omission: Kalshi returned null on every price field so no
  event contract is underwritable; bitcoin is in a 51% downtrend with only 4-day
  bars available, so no compliant crypto stop can be computed; and the best new
  idea found, CME, misses the R:R floor at 0.80 with 1.60 of the 4.0 ATR of
  headroom the floors require.
- **All 20 open positions were examined and are accounted for**: 3 exit, 4 trim,
  1 hold, 2 flagged without amendment (UNP's 1.73 ATR stop, XLV's target 4.5%
  above its high), 10 untouched because their structure checks out.
- **Two corrections made during the run, both left on the record above rather
  than edited away**: I had gold's signal backwards (it is -31.9% off its high
  and bouncing in a downtrend, not confirming debasement), and my "every
  position with a stop has an anchored target" claim was false — AAPL and XLV
  falsify it, and the accurate figure is 7 of 20 positions aiming outside their
  traded range. A third timestamp drift correction is at 06:05.
- **coverage gaps:**
  - No index levels, no VIX, no DXY, no spot gold or crude: Yahoo returned HTTP
    429 on both hosts all run, finnhub refuses indices, stooq 404s on `^` symbols,
    no alphavantage key. ETF proxies (SPY/QQQ/IWM/GLD/TLT) worked and are what
    the macro read is built on.
  - No options-implied move for anything: `implied` returns HTTP 401 from
    yahoo-options. This is the number that would have sized the ADBE, AVGO and
    LULU Wednesday gaps properly, and its absence is why those calls lean on ATR.
  - No event contract prices at all (see above). `market_data.py events` is also
    not fit for purpose — it fetches 200 arbitrary open markets and filters in
    Python, so `events "Fed"` returned tennis parlays and `events "CPI"` returned
    zero. Querying Kalshi by `series_ticker`/`event_ticker` is the only thing
    that works and is worth fixing in the tool.
  - No short interest for CME (`nasdaq` read timeout) and none fetched elsewhere.
  - No daily crypto bars, so no crypto ATR (CoinGecko gives 4-day bars at 90d).
  - Not researched at all: small and micro caps. The book has 20 open positions
    and a correlation problem, so I put the budget into position management; a
    quieter day should hunt that lane, since it is where this report is thinnest.
- **sources that failed:** Yahoo chart API (429, both hosts, all run),
  yahoo-options (401), Kalshi quote fields (null on every market, both
  endpoints), nasdaq short interest for CME (read timeout), finnhub indices
  (subscription required), stooq (404 on index symbols), alphavantage (no key).
- **sources that worked:** FRED (rates, unemployment), finnhub (equity/ETF
  quotes, earnings calendar, insider transactions, recommendation trends),
  nasdaq (daily OHLCV history), CoinGecko (crypto spot and 4-day OHLC),
  Kalshi (market existence and close times only — no prices).

## [06:44 ET] ADDENDUM (post-completion) — I used the remaining budget on the small-cap gap I had just flagged
RESEARCH COMPLETE went in at 06:28 ET with budget left, and the gap I had named
as this report's thinnest lane was small and micro caps. So I hunted it rather
than stopping. Ten names with dated earnings in the next week, screened on
liquidity, structure, and the 4-ATR headroom test from the 06:38 finding:

| Sym | Close | ATR% | ADV $M | Off high | Headroom (ATR) | vs SMA50 / SMA200 |
| --- | --- | --- | --- | --- | --- | --- |
| PL | 11.31 | 8.38 | 78.3 | **-78.2%** | 42.66 | below / below |
| PLAY | 6.00 | 8.78 | 9.6 | **-72.8%** | 30.55 | below / below |
| UEC | 6.08 | 6.90 | 63.6 | **-70.1%** | 33.99 | below / below |
| SFIX | 2.27 | 7.65 | 4.4 | -60.5% | 20.01 | below / below |
| PLAB | 26.33 | 6.43 | 25.8 | -53.0% | 17.51 | below / below |
| THO | 74.34 | 3.62 | 60.9 | -39.5% | 18.04 | **above** / below |
| VRA | 5.28 | 8.99 | 2.6 | -36.8% | 6.49 | below / **above** |
| LOVE | 12.41 | 6.22 | 2.5 | -35.5% | 8.85 | below / below |
| BIRK | 33.28 | 4.50 | 52.3 | -34.4% | 11.64 | below / below |
| MITK | 19.10 | 5.65 | 11.6 | **-9.3%** | **1.81** | **above / above** |

All ten clear the $500K dollar-volume floor, so liquidity is not the binding
constraint. **The result is the 06:38 finding reproducing itself exactly, which
is the most useful thing about it.** Nine of the ten have enormous headroom — up
to 42 ATR — and every one of those nine is below its 50-day average, most below
their 200-day too. The single name in a genuine uptrend, above both averages, is
MITK, and it has **1.81 ATR of headroom against the 4.0 the floors require.**

So the lane offers a choice between nine falling knives that the arithmetic
would wave through and one uptrend the arithmetic forbids. **I am publishing
none of them**, and the reason is specifically that I would be walking into the
trap I had just finished documenting: a 34-ATR "reward" on UEC at -70% off its
high is not an opportunity, it is the distance-from-the-high artefact being read
as upside. Underwriting any of these properly also needs filings I have not
read, and a conviction-2 lottery ticket still requires a real confirmation, not
just a wide stop and a cheap price.
- Two worth watching rather than buying, both failing for CME's reason:
  **MITK** (identity verification, earnings 2026-12-10 amc, the only small-cap
  uptrend I found — needs a pullback or a break to new highs to create headroom)
  and **THO** (RV maker, earnings 2026-12-09, holding above its 50-day while
  basing 39.5% off its high — but a rate-sensitive discretionary durable is the
  wrong thing to own with the 10Y at 5.08%, which is my own macro read arguing
  against it).
- The gap is therefore **closed rather than left open**: the lane was searched,
  not skipped, and it produced nothing for a reason I can state. Next run should
  hunt it with a secular-story filter first and the floors second, since
  screening on the floors alone selects the most broken name on the list.

**Final count unchanged: 9 entries, 8 unique symbols, all amendments to open
positions. No new ideas published today.**
