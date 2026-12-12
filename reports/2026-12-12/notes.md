# Research log — 2026-12-12

## [06:03 ET] SETUP — weekend run, Saturday 2026-12-12
- US equities and futures CLOSED. Per config/strategy.md weekend behavior: shift
  toward crypto and event contracts for actionable ideas; equities are
  week-ahead preparation with entry for the next open (Mon 2026-12-14).
- Freshest honest equity price today = Thursday/Friday close. Not stale, closed.

## [06:04 ET] MACRO — rates, curve, policy
- US 10Y 4.93% (FRED, 2026-12-10) — source: https://fred.stlouisfed.org/series/DGS10
- US 2Y 4.78% (FRED, 2026-12-10) — source: https://fred.stlouisfed.org/series/DGS2
- Fed funds effective 4.14% (2026-12-10) — source: https://fred.stlouisfed.org/series/DFF
- 10Y-2Y spread +0.14 (2026-12-11) — source: https://fred.stlouisfed.org/series/T10Y2Y
- Unemployment 4.0% (Nov 2026) — source: https://fred.stlouisfed.org/series/UNRATE
- READ: 10Y at 4.93% sits 79bp ABOVE effective fed funds with a barely positive
  curve. Long end is pricing term premium / fiscal supply, not growth. This is
  the opposite of the "cuts rescue duration" setup. Relevant to open TLT long.
- TLT (bonds_20y proxy) 81.78, +0.28% — session closed, asof 2026-12-11T21:00Z

## [06:05 ET] DATA QUALITY — significant source failures
- Yahoo Finance returning HTTP 429 (Too Many Requests) on BOTH query1 and
  query2 hosts. Finnhub refuses indices ("Market data subscription required for
  CFD indices"). Stooq 404s on ^-prefixed index symbols. No AlphaVantage key.
- FAILED outright: SPX, NDX, DJI, RUT, VIX, /ES, /NQ, DXY, US10Y quote, gold,
  WTI crude. Only bonds_20y resolved.
- Consequence: index levels, VIX and commodity prices are UNKNOWN this run.
  Will not state any of them. Equity single-name quotes/history to be tested
  individually — if Yahoo is throttled across the board, level-setting on
  equities is impaired and that must be reported honestly.

## [06:06 ET] CRYPTO — spot, 24/7 market, this is where today is actionable
- BTC $47,693 +1.94% 24h, 24h vol $24.96B, mcap $959.6B
- ETH $1,462.83 +0.20% 24h, vol $6.97B
- SOL $57.98 +1.22% | XRP $0.7811 +0.17% | DOGE $0.047713 +0.43%
- ADA $0.125386 -0.55% | AVAX $5.83 +3.75% | LINK $7.22 +1.83% | LTC $38.80 +5.32%
- source: https://api.coingecko.com/api/v3/simple/price (CoinGecko)
- READ: deep crypto bear market. BTC under $48K, ETH under $1,500, ADA at 12.5c.
  LTC +5.3% is the standout 24h mover. Broad tape is quietly bid (+0.2% to +5%).

## [06:09 ET] CALENDAR — earnings next 5 sessions (fetched, Finnhub)
- source: https://finnhub.io/api/v1/calendar/earnings (via market_data.py earnings)
- Mon 2026-12-14 AMC: ORCL (eps est 1.93, rev est $21.75B)
- Tue 2026-12-15: GIS (0.948 / $4.76B), HEI amc, NDSN amc (3.53), TTC amc, WOR amc
- Wed 2026-12-16: JBL bmo (4.09 / $11.0B), ABM bmo, **LEN amc (1.503 / $8.93B)**,
  NKE amc (0.380 / $11.22B), MLKN amc, FCEL amc
- Thu 2026-12-17: ACN bmo (3.99 / $19.58B), CTAS bmo, FDS bmo, **KMX bmo (0.465 /
  $6.68B)**, PAYX, **CAG (0.348 / $2.95B)**, MU amc, AVO amc, SCHL amc
- Fri 2026-12-18: CCL bmo (0.221 / $6.46B), DRI bmo (2.283), WGO bmo
- NOTE: MU consensus prints as eps 39.39 / rev $63.82B in the Finnhub feed. That
  is implausible for a quarter and I treat the MU estimate line as BAD DATA, not
  a signal. Not using it. (Flagged for data_quality_notes.)

## [06:10 ET] THREE OPEN POSITIONS HAVE EARNINGS INSIDE 5 SESSIONS
This is the most important thing the calendar produced and it is about risk
already on the book, not new ideas:
- **LEN** (open BUY 2026-11-13, -4.6%) reports Wed 2026-12-16 AMC
- **KMX** (open BUY 2026-12-10, -1.4%) reports Thu 2026-12-17 BMO — 7 days
  after entry, so this position was opened into an earnings print 5 sessions out
- **CAG** (open BUY 2026-11-14, -4.1%, NO STOP) reports Thu 2026-12-17

## [06:11 ET] CONFLICT — the book is long LEN and short ITB simultaneously
- `LEN` BUY opened 2026-11-13 @ 79.50 (homebuilder)
- `ITB` SELL_SHORT opened 2026-12-08 @ 93.50 (US Home Construction ETF)
- LEN is a top-weight ITB holding. These two positions substantially offset:
  being right on ITB-short means being wrong on LEN-long. This is not a hedge
  that was reasoned for, it is two directional calls on the same driver pointing
  opposite ways, taken 25 days apart. One of them should go. Resolving below.

## [06:12 ET] DATA — equity quotes and history DO work; indices do not
- Finnhub serves ETF/single-name quotes fine; Nasdaq serves OHLCV history fine.
- So level-setting on equities is intact. What is unavailable is index levels
  (SPX/NDX/RUT), VIX, DXY, gold, WTI. Using ETF proxies where one exists.
- Fri 2026-12-11 closes: SPY 705.29 +0.25%, QQQ 640.57 +1.26%, IWM 263.25 -0.33%
- READ: QQQ +1.26% against IWM -0.33% on the same day is a wide breadth split —
  megacap tech led, small caps were sold. Supports the existing IWM short.

## [06:22 ET] MACRO — THE REGIME: the Fed is HIKING, and projects two more
This is the single most important fact framing today and it reframes several
open positions. Both events are now in the past — they resolved this week.
- **FOMC 2026-12-09 RAISED the target range 25bp to 4.00-4.25%, vote 12-0
  unanimous.** Second hike of 2026. IORB to 4.15% effective 2026-12-10.
  source: https://federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
  source: https://stockanalysis.com/news/fed-raises-rates-december-2026/
- **Dot plot median fed funds 4.6% at end-2027, up from 4.1% in September —
  implies TWO MORE HIKES in 2027.** Chair Warsh framed it as removing a second
  dose of accommodation.
  source: https://www.centralbanking.com/node/7978186
- **November CPI (released 2026-12-10): headline -0.1% m/m, +3.7% y/y. Core
  +0.2% m/m, core +2.9% y/y and RISING.** The m/m decline was gasoline (-8.6%,
  worth ~-0.35pp); shelter and food still rising.
  source: https://www.bls.gov/news.release/archives/cpi_12102026.pdf
  source: https://stockanalysis.com/news/cpi-inflation-november-2026/
- Next dated macro events: **December CPI 2027-01-13**, **FOMC 2027-01-27**.
  Nothing scheduled inside the next 5 sessions. So next week's tradeable
  catalysts are earnings, not macro.
- READ: a hiking Fed with core inflation rising and a 4.93% 10Y is the opposite
  of the regime most of this book is positioned for. Duration longs (TLT),
  bond-proxy longs (XLU), and rate-sensitive longs are fighting policy. Short
  rates (TBF), long dollar (UUP), and short rate-sensitive equity (ITB, IWM) are
  with it. Crypto faces a liquidity headwind, which the tape confirms.

## [06:23 ET] STALE — the two December Fed event contracts are dead
- `KXFEDDECISION-26DEC-H0` YES @ 10 and `KXFEDDECISION-26DEC-H26` YES @ 5 are
  both listed "awaiting entry". The December meeting resolved 2026-12-09, so
  these contracts no longer exist to be entered. They must not be re-pitched.
  Flagging so synthesis drops them rather than carrying them forward.

## [06:30 ET] MACRO — the mortgage rate is the homebuilder fact (fetched FRED)
I checked this specifically because my first ITB write-up framed the mechanism
as "the long end is not following policy easing" — which is WRONG now that the
Fed is hiking, not easing. Correcting it with the actual series:
- **30Y mortgage (MORTGAGE30US, weekly): 6.71% 2026-09-03 → 7.40% peak
  2026-10-08/10-15 → 7.23% 2026-12-10.** Up ~52bp since early September and
  PINNED in a 7.11-7.28 band for the last six weeks.
  source: https://fred.stlouisfed.org/series/MORTGAGE30US
- 10Y daily: 4.85 (11-25) → 5.06-5.08 (12-01 to 12-03) → 5.01 (12-08) → 4.92
  (12-09, hike day) → 4.93 (12-10). Range-bound 4.85-5.08, no trend.
  source: https://fred.stlouisfed.org/series/DGS10
- 30Y: 5.67 (10-07) → 5.38 (12-08). Lower over the quarter, flat for a month.
- CORRECTED READ: long-end yields are NOT breaking out — they are chopping, and
  they are LOWER than October. So "rates are surging" is not available to me as
  a thesis and I will not claim it. What IS true and sourced: the mortgage rate
  is stuck at 7.23%, 52bp above September, and the policy path that could pull
  it down has just reversed into hikes with two more projected for 2027. That
  is an affordability stalemate, not a rate spike, and it is enough for ITB.

## [06:32 ET] POSITION UPDATE — TLT — opened 2026-11-04 @ 80.30, last 81.78, +1.8%
- decision: **HOLD, entirely unchanged. No new candidate.**
- why: this report called an exit on TLT twice (2026-11-28 and 2026-12-07) and
  both calls were wrong — TLT was 80.51 when the 12-07 exit was published and
  is 81.78 now. It closed Friday ABOVE both its 20-day (80.70) and 50-day
  (80.33) and only 2.18% off its 120-day high. Long bonds rallied straight
  through a 25bp hike, which is a bull flattener: the market is pricing that
  hikes cause a slowdown. The existing structure already passes the floors
  (stop 78.60 = 2.13 ATR from entry; target 84.30 = 2.35 R:R).
- deliberately NOT re-pitching: TLT appears 3x in the last 10 days. A fourth
  publication at an unchanged level is the anchoring the brief warns about, and
  I will not walk the stop up to 80.30 to manufacture a 10:1 ratio — that is
  exactly the KRE failure. Nothing changed that I should act on; so I act not.
- risk acknowledged for the record: a hiking Fed projecting two more hikes is a
  real threat to a duration long. If TLT loses 80.33 the trade is in trouble.

## [06:38 ET] POSITION UPDATE — LEN — opened 2026-11-13 @ 79.50, last 75.91, -4.5%
- decision: **CLOSE at Monday open.** Captured via add_candidate.py.
- why: (1) the book is simultaneously short ITB, which holds LEN as a top
  weight, so the two positions cancel — and the mortgage fact justifying the
  ITB short is the same fact invalidating this long; (2) earnings 2026-12-16
  AMC with the 71.78 stop only 1.38 ATR below the last price (ATR 2.99 = 3.94%
  a day), so holding is a bet on a gap, not on the thesis; (3) the 96.03 target
  is 26.5% above the last price.
- resolves the long-LEN / short-ITB conflict in favour of ITB.

## [06:39 ET] POSITION UPDATE — XLU — opened 2026-11-02 @ 43.30, last 41.81, -3.4%
- decision: **CLOSE at Monday open.** Captured.
- why: closed Friday at 41.81 against its own published stop of 41.80 — one
  cent, inside a single tick on a 0.64 ATR. This is recognising a stop-out, not
  forecasting. Utilities are the purest bond proxy and the Fed just hiked with
  two more projected. Below sma20 43.61 and sma50 42.87.
- NOTE for the record: prior_context listed XLU last at 42.88. The actual
  2026-12-11 close is 41.81. Several "Last" prices in prior_context are stale
  and I used freshly fetched closes throughout instead.

## [06:40 ET] POSITION UPDATE — CAG — opened 2026-11-14 @ 14.40, last 13.68, -5.0%
- decision: **CLOSE at Monday open.** Captured.
- why: it cannot be made to pass this report's own floors. No stop for 28 days
  (the BCC defect). An honest stop below the 12.88 range low is ~12.70 = 1.70
  risk from the fixed 14.40 entry; the best defensible target is the 16.735
  120-day high = 2.34 reward; ratio 1.38 against a 2.0 swing floor. The only
  ways to clear the floor are the fictional 19.48 target (+42%, and 16.4% above
  the 120-day high) or a stop tightened into the noise. Both are manipulations
  this report has already been caught at, so the idea failed the floor.
- earnings 2026-12-17 as well — an unstopped position into a print.

## [06:10 ET] TIMESTAMP CORRECTION
The clock checked via `date` reads 06:10:35 ET. The [06:03]-[06:40] stamps above
were estimated from my own sense of elapsed time and ran ~30 minutes fast; the
findings and the order are right, the times are not. All stamps from here are
read from `date`. Leaving the earlier ones in place rather than rewriting.
Real budget remaining is therefore much larger than I had assumed.

## [06:16 ET] TOOLING BUG — market_data.py events is unusable as written
Two independent defects, both worth fixing outside this run:
1. It fetches `status=open&limit=min(limit*5,200)` with NO server-side search and
   filters client-side. Kalshi returns thousands of open markets and the first
   200 are sports, so `events "Fed"` returned tennis and basketball parlays and
   `events "Bitcoin"` returned zero. The Fed board exists and is deeply liquid.
2. It reads `yes_bid` / `yes_ask` / `last_price` / `volume` / `open_interest`,
   but this API version returns `yes_bid_dollars`, `yes_ask_dollars`,
   `last_price_dollars`, `volume_fp`, `open_interest_fp`. So every price field
   came back None even for the markets it did find.
Worked around by querying https://api.elections.kalshi.com/trade-api/v2/markets
directly with `series_ticker=` and reading the `_dollars` fields.
- Also note: the ticker year prefix is the RESOLUTION year, so
  `KXFEDDECISION-28JAN` is January **2028** (close 2028-01-26), not next month.
  The Jan 2027 meeting is `KXFEDDECISION-27JAN`, close 2027-01-27 — which also
  independently confirms the Fed's stated next-meeting date.

## [06:17 ET] EVENT MARKET — the full 2027 Fed board, fetched
source: https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXFEDDECISION
Yes bid/ask in cents, from the `_dollars` fields, 2026-12-12:
| Meeting | Hike 25 | Maintain | OI (H25) |
| --- | --- | --- | --- |
| 2027-01-27 | **72/73** | 25/26 | 566,650 |
| 2027-03-17 | **60/61** | 35/36 | 56,801 |
| 2027-04-28 | 21/22 | 67/69 | 121,489 |
| 2027-06-09 | 20/24 | 61/62 | 3,335 |
| 2027-07-28 | 4/7 | 80/84 | 14,586 |
| 2027-09-15 | 3/8 | 81/82 | 1,932 |
| 2027-10-27 | 1/2 | 92/93 | 12,505 |
| 2027-12-08 | 2/3 | 92/93 | 17,111 |
- Jan 2027 is the liquid one: 978,904 contracts traded, 566,650 OI, 156,486 in
  24h. Cut is bid 0.00 — a January cut is priced at essentially zero.

## [06:18 ET] REJECTED — KXFEDDECISION 2027 board — no probability disagreement to assert
I went in expecting an edge: the Fed's SEP median of 4.6% for end-2027 against
4.00-4.25% now implies ~+47bp, about two hikes, and I expected the market to be
pricing fewer. It is not. Summing the per-meeting hike probabilities across the
2027 board: 0.73 (Jan) + 0.61 (Mar) + 0.22 (Apr) + 0.22 (Jun) + 0.06 + 0.06 +
0.02 + 0.03 gives roughly **1.9 hikes priced for 2027 against the dots' ~2.0**.
The market is not disagreeing with the Fed about how many; it is only choosing
to front-load them into January and March. That is a timing view, not a
mispricing, and I have no basis to claim the Fed will space them differently.
- Also the per-meeting structure punishes a naive read: a cheap July or
  September hike contract is cheap *correctly*, because a second hike landing at
  any one of several meetings makes each individual slot unlikely even when the
  cumulative total is near certain. Buying one is a bet on timing, not on count.
- Per config/universe.md an event contract needs an explicit stated probability
  disagreement. I do not have one here, so nothing is captured. Recording the
  board above because it is the cleanest read available on the rate path and it
  supports the equity-side positioning.

## [06:22 ET] CRYPTO — what actually happened: a leverage flush on a 2035-dated fear
BTC daily closes, CoinGecko (source: https://api.coingecko.com/api/v3/coins/bitcoin/market_chart):
  12-03 58,890 | 12-04 52,886 | 12-05 45,365 | 12-06 43,042 | 12-07 46,403
  12-08 47,418 | 12-09 47,300 | 12-10 50,425 | 12-11 46,900 | now 47,693
- 45d high 81,274; 45d low 43,042 (close); intraday low **41,034** on 12-05.
- sma20 53,676, sma45 63,682 — price is below both. 90d high was 87,330.
- Avg absolute daily close-to-close move, last 14 sessions: **$2,120 (~4.4%)**.
  CAVEAT: this is a close-to-close proxy, NOT a true-range ATR — CoinGecko's
  /ohlc returns 4-day bars at 90d, so I could not compute a real daily ATR14.
  True range is certainly larger, so any stop I set off this proxy is set wider
  than the proxy implies, which is the conservative direction.

The narrative, in order (this is the part that matters):
- Late Nov: **NSA urged faster post-quantum cryptography adoption**, echoed by
  major AI companies. BTC fell to ~$51K.
  source: https://finance.yahoo.com/markets/crypto/articles/bitcoins-quantum-threat-back-192201917.html
- 12-03: nine Bitcoin Core contributors made post-quantum signature proposals
  their top priority; formal upgrade proposals expected **by end of Jan 2027**.
  source: https://cryptobriefing.com/haseeb-qureshi-bitcoin-post-quantum-cryptography/
- 12-04/06: crash to 41,034. **$3.89B of long liquidations in the week to 12-08,
  8x the prior week.** ETF outflows $1.25B on 12-03/04. Fear & Greed hit **8**
  (extreme fear). Capitulation metrics at levels last seen near the 2021/2022 lows.
  source: https://www.babypips.com/news/headline-bitcoin-price-drop-december-2026-quantum-encryption-liquidations
  source: https://www.mitrade.com/insights/news/live-news/article-3-2306704-20261210
- 12-09: **Google published its resource estimate — 13 quantum computers in
  tandem could crack a Bitcoin key in 21 seconds, by 2035.** The Bitcoin
  Security Consortium noted it is a theoretical resource estimate containing no
  new machine and no experiment, and that nothing changes for Bitcoin today.
  **Crypto stocks rallied and BTC reclaimed $50,000 on that news.**
  source: https://www.cnbc.com/2026/12/09/crypto-market-today.html
  source: https://finance.yahoo.com/news/quantum-computers-could-crack-bitcoin-173321211.html
- Grayscale Research: ~**one third of circulating BTC supply** sits in address
  types exposed to a future quantum attack. This is the real residual overhang.
- Binance launched a Post-Quantum Security Hub; some platforms moved holdings to
  fresh cold-wallet addresses.
  source: https://www.fxstreet.com/cryptocurrencies/news/crypto-exchanges-accelerate-post-quantum-security-plans-as-bitcoin-faces-quantum-fears-202612112012

READ: the trigger was a real but 2035-dated engineering risk, amplified through
$3.89B of forced long liquidation. The market's own verdict on the debunking is
the tell — it rallied to $50K the day the Google paper landed. But it then FAILED
that reclaim, closing 12-11 at 46,900 (-7% from 12-10). So the flush is done and
the fear is overdone on the facts, while the trend and the Fed are still against
a long. That argues for buying the capitulation shelf, not the middle of the range.

## [06:24 ET] STALE — /MBTZ6 short @ 74,075 must be withdrawn, not carried
- Listed "awaiting entry" since 2026-11-09. BTC spot is 47,693, so that entry
  sits **55% above the market** and could only fill on a near-doubling.
- Worse, Z6 is the **December 2026** contract, now at or inside its final days.
  config/universe.md forbids recommending a contract inside its final trading
  week without saying so, and this one should simply be retired.
- Recommend synthesis drop it rather than roll it: the bearish thesis it
  expressed is not the one I would write today at 47,693.

## [06:25 ET] LONG-TERM LANE — the merchant power complex, and why it de-rated
Followed up on the thread I opened when closing XLU: regulated utilities are
bond proxies that a hiking Fed de-rates, but merchant generators sell into
market prices, so the AI-datacenter demand story accrues to them instead. The
whole group has been crushed, which is the opposite of a crowded momentum trade.
Fetched 200-day history (source: https://api.nasdaq.com/api/quote/<SYM>/historical):
| Sym | Last | Off high | sma50 | sma200 | ATR% |
| --- | --- | --- | --- | --- | --- |
| CEG | 225.93 | **-32.3%** (high 333.80) | 261.55 | 274.98 | 5.02 |
| VST | 125.45 | -29.7% (high 178.31) | 137.48 | 148.58 | 4.74 |
| NRG | 96.77 | **-46.7%** (high 181.58) | 97.24 | 125.85 | 5.10 |
| TLN | 360.81 | -19.8% (high 449.84) | 357.77 | 349.04 | 4.77 |
- CEG last 225.93 against a 225.43 range low — it closed the week AT its low.

**The driver is not AI demand cracking.** It is ERCOT power prices and
data-center politics. Vistra CEO Jim Burke has said ERCOT prices near **$30/MWh
are too low to build plants**. CEG is down ~33% despite a 20-year 690MW Amazon
deal and a Google deal, and VST is at a 52-week low despite **record quarterly
EBITDA**; Jefferies raised VST to $166 on 2026-12-08 and kept Buy.
  source: https://247wallst.com/investing/2026/11/27/the-nuclear-stock-ai-investors-loved-is-down-33-this-year-is-constellation-energy-a-buy-now/
  source: https://www.tikr.com/blog/vistra-has-lost-its-spark-in-2026-why-jefferies-still-sees-27-upside
- CEG-specific drag: buybacks of $3.0B over nine months against free cash flow
  of $1.52B — i.e. repurchasing at ~2x FCF, which is balance-sheet funded.

Fetched fundamentals (source: market_data.py analysts, Finnhub):
| Sym | TTM EPS (4 actuals) | P/E | Bullish% | Revision dir |
| --- | --- | --- | --- | --- |
| CEG | 12.65 | 17.9x | 82.8 | improving |
| VST | 7.40 | 17.0x | 89.7 | **deteriorating** |
| NRG | 8.68 | **11.1x** | 85.7 | **improving (+4.7, best)** |
| TLN | **-5.39 (loss)** | n/a | 84.6 | deteriorating |
- CEG surprise record is four straight beats, accelerating: +2.3, +5.7, +10.7,
  **+30.2%** (Q3 act 5.06 vs est 3.89).
- **TLN is the trap of the group**: it is the only one holding above its 200-day
  and it is loss-making, with surprises of -68.5%, -160.8%, -72.0%, -333.0%.
  Price strength and fundamentals point opposite ways. Not touchable.
- **CAUTION I am carrying forward:** IPP reported EPS is dominated by hedge
  mark-to-market, and VST (+112%, -77%, -55%, +11%) and TLN prove it. So every
  P/E above is a noisy base, NRG's 11.1x included — its TTM contains a +39.1%
  Q3 beat and two prior double-digit misses. I will not anchor a valuation on
  these multiples alone.

## [06:26 ET] REJECTED (for today) — CEG long_term — fails its own floor at 225.93
Worked the valuation rather than asserting it. TTM EPS 12.65; a contracted
nuclear generator deserves 20-22x against a 16-18x regulated utility, so 21x
gives a **$265.65** target, +17.6%. Bear case: ERCOT stays near $30/MWh,
datacenter politics bite and the FCF/buyback gap persists — 15x a normalised
$11.00 is **$165**, -27%. That gives reward-to-risk of 39.72/60.93 = **0.65
against a 2.5 long_term floor.** It fails, badly.
- To clear 2.5 against a $165 bear case the entry must be **below ~$194**, which
  is 14% under Friday's close. So this is a watchlist trigger, not a buy today.
- Also against it: relative strength is awful — CEG -17.76% over 1m against XLU
  -4.59% and SPY -7.18%, so it is lagging its own sector by 10.6 points. The
  config warns specifically about buying something falling relative to
  everything around it, and that is what this is.
- Insider check (config requires it on every equity finalist): exactly **one**
  open-market buy in six months — Crandall Roger W, 1,500 shares at $278.62 on
  2026-08-11, $417,931, zero sells. One buyer is not the cluster that counts as
  a signal, and that purchase is 19% underwater. Recording it as neutral, not
  as support; per config its absence would not be a negative either.

## [06:24 ET] POSITION SWEEP — all 19 open positions, fresh closes, stop distance in ATRs
Fetched 120-day history for every open position rather than trusting the "Last"
column in prior_context, which is stale in several places (it had XLU at 42.88
against an actual 41.81, DKS at 130.07 against 133.66, OXY at 52.58 against 50.11).
| Sym | Last | Entry | P/L% | Stop | ATR | Dist to stop | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OXY | 50.11 | 54.00 | -7.2 | 50.15 | 1.34 | **-0.03 ATR (THROUGH IT)** | **CLOSE** |
| DKS | 133.66 | 144.50 | -7.5 | 129.00 | 8.22 | **+0.57 ATR** | **CLOSE** |
| XLU | 41.81 | 43.30 | -3.4 | 41.80 | 0.64 | **+0.02 (1 cent)** | **CLOSE** |
| ADBE | 207.89 | 218.00 | -4.6 | none | 8.77 | **NO STOP** | **CLOSE** |
| CAG | 13.68 | 14.40 | -5.0 | none | 0.58 | **NO STOP** | **CLOSE** |
| LEN | 75.91 | 79.50 | -4.5 | 71.78 | 2.99 | +1.38 ATR | **CLOSE** |
| HII | 308.67 | 262.00 | +17.8 | 238.50 | 7.63 | +9.20 ATR | **HOLD, trail stop to 288** |
| KMX | 51.83 | 50.77 | +2.1 | 46.50 | 1.94 | +2.75 ATR | **HALVE before 12-17 print** |
| ITB | 91.57 | 93.50 | +2.1 | 99.07 | 2.57 | -2.92 ATR | **HOLD short** |
| TLT | 81.78 | 80.30 | +1.8 | 78.60 | 0.80 | +3.99 ATR | HOLD, no change |
| PFE | 27.82 | 27.60 | +0.8 | 26.40 | 0.61 | +2.34 ATR | HOLD |
| KHC | 24.57 | 23.00 | +6.8 | 21.20 | 0.82 | +4.11 ATR | HOLD |
| ABT | 104.10 | 103.00 | +1.1 | 96.80 | 3.01 | +2.42 ATR | HOLD |
| RTX | 206.04 | 199.00 | +3.5 | 186.00 | 3.59 | +5.58 ATR | HOLD |
| CVS | 80.16 | 80.00 | +0.2 | 71.50 | 2.37 | +3.65 ATR | HOLD (weak) |
| XLV | 179.46 | 184.00 | -2.5 | 176.00 | 3.18 | +1.09 ATR | HOLD |
| IWM | 263.25 | 270.50 | +2.7 | 284.50 | 5.02 | -4.24 ATR | HOLD short |
| VZ | 47.93 | 46.00 | +4.2 | 43.85 | 1.05 | +3.87 ATR | HOLD |
| UNP | 286.60 | 288.60 | -0.7 | 275.64 | 6.16 | +1.78 ATR | HOLD |

Notes on the nine plain HOLDs — no candidate captured for any of them, because
nothing changed and re-publishing an unchanged idea is the anchoring the brief
warns about:
- RTX (+3.5%) and VZ (+4.2%) are the healthiest: both above their 20- and
  50-day. KHC +6.8% above its 50-day. These are working; leave them alone.
- CVS is the weakest hold: +0.2% but 27.6% off its high and below both MAs
  (83.11 / 86.72). Watching, not acting - the 71.50 stop is still 3.65 ATR away
  so the position has room to be wrong before it needs a decision.
- XLV's stop looks tight at 1.09 ATR from the current price, but that is only
  because price moved toward it; from the 184.00 entry it was 2.52 ATR, which
  cleared the 1.8 ETF floor at publication. Not a defect. Hold.
- UNP is 6 days old and below both MAs but 1.78 ATR from its stop. Too early.
- IWM short is working and the regime supports it: Friday's QQQ +1.26% against
  IWM -0.33% is a wide breadth split, and small caps are the most rate-sensitive
  equity cohort into a Fed that just hiked with two more projected.

## [06:25 ET] POSITION UPDATE — OXY — opened 2026-09-24 @ 54.00, last 50.11, -7.2%
- decision: **CLOSE at Monday open.** Captured. The position has traded THROUGH
  its own stop (50.11 vs 50.15). This is execution, not forecasting. Below sma20
  54.55 and sma50 58.06, with the 50-day 15.9% above price.

## [06:26 ET] POSITION UPDATE — ADBE — opened 2026-12-02 @ 218.00, last 207.89, -4.6%
- decision: **CLOSE at Monday open.** Captured.
- why: **the catalyst already happened and the thesis failed its own test.** ADBE
  reported Q4 FY2026 on 2026-12-09 after the close: record revenue $6.87B (+11%
  YoY) vs $6.83B consensus, non-GAAP EPS $6.38 vs $6.33, Q1 FY2027 guided
  $7.30-7.35B. It BEAT both lines and the stock is below the entry, 29.4% off
  its high, under its 20-day (223.91) and 50-day (237.02). A double beat that
  sells off says the multiple is the problem, not the quarter. No stop was ever
  set and the 331.10 target is 59.3% above the price. Published 5x in 10 days.
  source: https://www.rttnews.com/3721933/adobe-q4-earnings-edges-yoy-revenue-up-11.aspx
  source: https://finviz.com/news/428037/adobe-to-announce-q4-fy2026-earnings-results-on-dec-9-2026

## [06:27 ET] POSITION UPDATE — DKS — opened 2026-11-13 @ 144.50, last 133.66, -7.5%
- decision: **CLOSE at Monday open.** Captured. Do NOT widen the stop.
- why: this report published an exit on DKS on 2026-11-28 at 164.41 (+13.8%) and
  it was not taken; the stock is 18.7% below that. The 129.00 stop is now 0.57
  ATR away (ATR 8.22 = 6.1% a day), so a gap through it fills well below 129 and
  the stop names the loss rather than bounding it. 44.7% off its range high.

## [06:28 ET] POSITION UPDATE — HII — opened 2026-10-12 @ 262.00, last 308.67, +17.8%
- decision: **HOLD, raise stop 238.50 -> 288.00**, take profit in full at 324.81.
- why: the published stop had drifted to 9.20 ATR below the price, which would
  give back the whole 17.8% gain plus 9% of capital before admitting error. The
  new stop sits below both the 20-day (301.13) and 50-day (290.68) at a 2.71 ATR
  trailing distance and locks in ~9.9%. Target is 2.12 ATR away.
- `risk_reward` deliberately set null: the stop is now ABOVE the entry, so an
  entry-based ratio is meaningless and printing one would show a fake edge.
  This is NOT the KRE failure — that was walking a stop in on an UNFILLED idea
  to inflate its published ratio. This is a filled winner trailed to structure.

## [06:29 ET] REJECTED — UUP — macro-right, structurally marginal, nothing changed
Awaiting entry at 30.30 since 2026-12-11 (yesterday). The macro case is the
best on the board — Fed hiking, two more projected, a 73% January hike priced —
and 30.30 is a breakout entry above the 30.27 range high, which the config
prefers to a pullback. I still rejected it, on the arithmetic:
- ATR14 is 0.1459 (**0.48% a day**). The 1.8 ATR ETF floor allows a stop no
  tighter than 30.04, and a 2.0 reward-to-risk then demands a 30.83 target.
  Both numbers land exactly on their floors, which is the signature of an idea
  reverse-engineered to pass rather than one that passes.
- Widening the stop to something structural (29.78, below the 29.81 20-day) is
  3.56 ATR and honest, but then the target must be 31.34 — 3.5% above the
  120-day high, on an instrument that moves 0.48% a day.
- And the repricing has already happened: the hike was announced 2026-12-09 and
  January is 73% priced, with UUP 0.33% off its high. Nothing changed since
  yesterday's publication, so per the brief the level stands unchanged and
  re-pitching it would be anchoring. Not captured.

## [06:26 ET] DATA GAP — short interest is unavailable this run
`market_data.py short` returned `ok: false` with all fields null for NKE, MU and
CCL. So no crowding read was possible on any equity finalist today. The config
calls short interest out as material in both directions; its absence is a gap,
not a neutral reading, and it should be reported in data_quality_notes.
- `insiders` and `analysts` both worked fine (used on CEG and NRG).

## [06:27 ET] REJECTED — NKE, MU, CCL — next week's prints, no pre-earnings entry
Looked at the three biggest reporters in the next five sessions as potential new
swing ideas, and captured none. Fetched levels:
- **NKE** 34.16, reports 2026-12-16 AMC. 24.2% off its 45.035 high, below sma20
  35.46 and sma50 36.49, range low 31.97, ATR 1.24 (3.63%).
- **MU** 756.75, reports 2026-12-17 AMC. **39.7% off its 1255.00 high**, above
  sma20 698.21 but far below sma50 818.99, range low 548.13, **ATR 65.56 =
  8.66% a day**.
- **CCL** 29.46, reports 2026-12-18 BMO. Only 6.7% off its high and above both
  its 20-day (28.70) and 50-day (28.15) — the one actually in an uptrend, and
  therefore the one with no de-rating to buy.
Why nothing was captured, in order of weight:
1. **It would contradict what I did to the rest of the book today.** I am
   halving KMX and closing CAG specifically for carrying prints on stops a gap
   can clear. Opening a brand-new long two sessions before a print, on names
   with 3.63% and 8.66% daily ATRs, is the same error with a new ticker.
2. **The ratios only clear by construction.** NKE is the tractable one: a
   2.0 ATR stop puts it at 31.68 (fairly, just under the 31.97 range low), and
   2.0 reward-to-risk then requires exactly 39.12. Landing precisely on both
   floors is the signature the config warns about, not a setup.
3. MU at 8.66% ATR needs a 131-point stop — 17% of the price — to clear its
   2.0 ATR floor. That is an honest stop and it makes the position untradeable
   at any sane size into a binary.
4. The record argues for the high bar: single-name stock longs are **2 of 38
   closed at target (5%), averaging -7.2%**, over a sample well past the ~15
   where it stops being noise.
- All three are **watchlist after the print**, not before it. MU in particular
  is worth revisiting: 39.7% off its high with the AI memory cycle intact is a
  real de-rating, but it should be bought on the other side of 2026-12-17 with
  a level set from the post-print range.

## [06:28 ET] CORRELATION CHECK — what the captured set actually bets on
Checked against the 3-ideas-per-driver cap before finishing:
- **Rate-sensitive short:** ITB (captured, hold) + IWM (existing hold). 2 — OK.
- **Risk reduction / de-grossing:** OXY, ADBE, DKS, XLU, CAG, LEN closes. These
  are not a bet, they are the removal of six. Not counted against the cap.
- **Crypto liquidity + quantum-panic reversal:** BTC only. 1.
- **US power / datacenter demand:** NRG only. 1. Note this is deliberately NOT
  the same bet as the XLU long I am closing — XLU is regulated bond proxies that
  a hiking Fed de-rates, NRG is a merchant generator selling into market prices.
  That distinction is the whole reason one is a close and the other a buy, and
  if it is wrong then both calls are wrong together.
- No driver has 3. The report is not secretly one bet.

## [06:30 ET] BTC RE-LEVELLED — caught my own floor violation before publishing
First pass had entry 44,000 / stop 38,700, sized off a $2,120 average absolute
close-to-close daily move. That number is not an ATR: CoinGecko's /ohlc returns
4-DAY bars at 90 days, so I never had a true-range daily series, and a
close-to-close figure always understates true range.
- On a conservative $3,000 true-range estimate, the 2.5 ATR crypto swing floor
  needs 7,500 of stop room. The old pair gave 5,300 — it would likely have
  FAILED `check_stop_distance`.
- Widening the stop at a 44,000 entry gives (58,890-44,000)/7,500 = **1.99**,
  below the 2.0 swing floor. Per config that means the idea failed the floor,
  not that the stop should be tightened back.
- So the ENTRY moved down to the shelf rather than the stop moving in:
  **entry 42,000 (zone 41,000-43,500), stop 34,500, target 58,890.**
  R:R = 16,890/7,500 = **2.25**. Stop = 2.5x the $3,000 estimate. Both floors
  clear on the conservative assumption rather than on the flattering one.
- win_probability 0.36 against a 1/(1+2.25) = 0.308 baseline — 5.2 points of
  claimed edge, which is deliberately modest.
- Consequence to be honest about: the entry now sits 10-14% BELOW the 47,693
  spot, so the idea only fills if BTC falls further first. That is stated in
  key_risk rather than hidden.

## [06:31 ET] RESEARCH COMPLETE
- candidates: **14 rows / 11 distinct symbols** (ITB, NRG and BTC were each
  re-captured after I corrected them; synthesis takes the last entry per symbol)
- SHAPE OF TODAY: this is predominantly a **risk-reduction report**, and that is
  the honest finding rather than a shortage of ideas. The regime changed against
  the book: the FOMC HIKED 25bp to 4.00-4.25% on 2026-12-09 and projected two
  more hikes in 2027, and this report's 19 open positions were largely
  positioned for the opposite. Six closes, two amendments, two new ideas.
  - **CLOSE (6):** OXY (through its stop), XLU (1 cent off its stop), ADBE
    (beat on 12-09 and fell — thesis tested and failed), DKS (0.57 ATR from its
    stop; exit already called at 164.41 and not taken), CAG (28 days unstopped,
    cannot clear its own floor on any honest level set), LEN (conflicts with the
    ITB short and reports 12-16 with a 1.38 ATR stop)
  - **AMEND (2):** HII hold and trail the stop 238.50 -> 288.00 on a +17.8%
    winner; KMX halve before its 12-17 print
  - **HOLD, unchanged, no candidate (11):** ITB short (re-captured with corrected
    evidence), TLT, PFE, KHC, ABT, RTX, CVS, XLV, IWM short, VZ, UNP
  - **NEW (2):** NRG long_term conviction 5 at 6.2x guided 2027 FCFbG per share;
    BTC swing long conviction 4 on the capitulation shelf
- coverage gaps:
  - **Index levels, VIX, DXY, gold and WTI are all UNKNOWN this run.** Yahoo
    returned HTTP 429 on both hosts, Finnhub refuses indices, Stooq 404s on
    ^-symbols, no AlphaVantage key. I used ETF proxies (SPY/QQQ/IWM/TLT) where
    one exists and stated no number I could not fetch.
  - **Short interest unavailable** (`ok: false`, all fields null) for every name
    tried, so no crowding read was made on any equity finalist.
  - No small or micro cap was researched. The lane is explicitly wanted and I
    did not reach it — the 19-position book consumed the time, correctly.
  - MU consensus in the Finnhub calendar prints as eps 39.39 / rev $63.82B,
    which is implausible for a quarter; treated as bad data and not used.
  - No true-range daily ATR available for crypto (4-day bars only); handled by
    estimating conservatively and saying so.
- sources that failed: Yahoo Finance (429, both hosts, all symbols); Finnhub
  indices (subscription); Stooq (404 on ^GSPC/^NDX/^DJI/^RUT); AlphaVantage (no
  key); `market_data.py short` (all symbols); `market_data.py events` (unusable
  — searches only the first 200 open Kalshi markets, which are sports, and reads
  legacy price fields that are now `*_dollars`; worked around by calling Kalshi
  directly).
- two things I rejected that were tempting and are worth the record:
  **KXFEDDECISION** — the 2027 board sums to ~1.9 priced hikes against the dots'
  ~2.0, so there is no probability disagreement to assert, only a timing one.
  **UUP** — the best macro fit on the board, rejected because at 0.48% daily ATR
  both the stop and the target land exactly on their floors.

## [06:33 ET] FINAL COUNT — supersedes the RESEARCH COMPLETE block above
- **18 rows in candidates.jsonl, 11 distinct symbols.** Validated: every row
  carries all 13 required fields, and conviction equals the mechanical count of
  distinct evidence kinds on every one. Zero problems.
- Re-captures (synthesis takes the LAST row per symbol): ITB x2 (corrected the
  "long end not following policy easing" framing, which was wrong once the Fed
  turned out to be hiking), NRG x2 (added the mandatory long_term invalidation
  condition), BTC x2 (re-levelled off a conservative true-range estimate), and
  LEN/XLU/CAG/ADBE x2 each (conviction corrected upward, below).
- **Conviction audit, worth recording because it caught my own error:** I had
  scored four close recommendations BELOW what their evidence lists support —
  LEN, XLU and CAG at 3 against 3 distinct kinds (supported 4), ADBE at 4
  against 4 kinds (supported 5). In ADBE's case I had written the justification
  explicitly as a feeling ("which is why this is conviction 4 rather than
  higher"), which is precisely the anti-pattern the evidence-count rule was
  introduced to kill. The rule is mechanical in both directions: deflating a
  score is as much noise in the by-conviction table as inflating one, and the
  red team only lowers, so an understated score would never have been corrected
  downstream. All four aligned to the supported score; sizing is unaffected
  since all are close instructions at 0%.
- FINAL SET, ranked by conviction:
  | Sym | Horizon | Conv | Action |
  | --- | --- | --- | --- |
  | ADBE | swing | 5 | CLOSE |
  | NRG | long_term | 5 | **NEW** |
  | BTC | swing | 4 | **NEW** |
  | CAG | swing | 4 | CLOSE |
  | ITB | swing | 4 | HOLD short |
  | LEN | swing | 4 | CLOSE |
  | XLU | swing | 4 | CLOSE |
  | DKS | swing | 3 | CLOSE |
  | HII | swing | 3 | AMEND — trail stop to 288 |
  | KMX | swing | 3 | AMEND — halve before 12-17 |
  | OXY | swing | 3 | CLOSE |
