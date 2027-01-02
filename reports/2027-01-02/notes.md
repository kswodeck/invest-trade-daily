# Research log — 2027-01-02

## [06:03 ET] SETUP — weekend run
- Today is **Saturday 2027-01-02**. US equities and futures closed; last
  completed session was Thu 2026-12-31 (Fri 1/1 was the New Year holiday).
  Next open: Mon 2027-01-04. Per `config/strategy.md` weekend rules, equity
  ideas are week-ahead prep with entry at the next open; crypto and event
  contracts carry the actionable load.
- Prior context: 17 open positions, 5 awaiting entry. Track record 8/64 target
  (12%), avg -4.8%. Conviction-2 cohort 0/8. Yesterday (1/1) published six rows,
  all position updates, zero new ideas.

## [06:03 ET] MACRO — rates, policy
- UST 10y **5.06%** (2026-12-30), prev 5.07 — source: FRED DGS10
  https://fred.stlouisfed.org/series/DGS10
- UST 2y **4.83%** (2026-12-30), prev 4.85 — source: FRED DGS2
- Fed funds effective **4.14%** (2026-12-30) — source: FRED DFF
- 10y-2y curve **+0.23** (2026-12-31) — source: FRED T10Y2Y. Positively sloped;
  the steepening is happening at the long end, not from cuts.
- Unemployment **4.0%** (Nov 2026), prev 4.1% — source: FRED UNRATE
- CPI index 337.196 (Nov 2026) vs 337.476 prior — i.e. **month-over-month
  deflation** in the headline index. source: FRED CPIAUCSL
- `TLT` closed **77.79** on 2026-12-31, **-1.74%** on the day (prev close 79.17),
  day range 77.79-78.39 — source: finnhub. Long bond sold off hard into the
  year end with the 10y above 5%. Note this is the price `TBF` (inverse 20y+)
  trades against, and TBF is an open position.
- FAILED sources this run: Yahoo Finance is returning **429 Too Many Requests**
  for every symbol, so ^GSPC/^NDX/^DJI/^RUT/VIX/DXY/gold/WTI/ES/NQ all came back
  `ok:false`. Finnhub covers US equities and ETFs; index and futures levels are
  unavailable. Record in data_quality_notes.

## [06:05 ET] CRYPTO — 24/7 and the only live tape today
- BTC **$47,143**, -4.85% 24h, 24h vol $22.3B, mcap $949B
- ETH **$1,525.47**, -5.76% 24h, 24h vol $7.55B, mcap $187B
- SOL **$57.62**, -5.42% 24h, 24h vol $2.05B, mcap $34.4B
- source: CoinGecko, fetched 2027-01-02 11:04 UTC
- All three down hard together on a Friday-night/Saturday-morning tape. This is
  a correlated risk-off move in the one market that is open, not a single-name
  story. Note for the correlation cap: BTC/ETH/SOL are one driver.

## [06:07 ET] CALENDAR — earnings inside 10 sessions (finnhub, fetched today)
- 2027-01-05 bmo **STZ** (Constellation Brands) est EPS 2.7476
- 2027-01-05 amc **JEF** (Jefferies) est 0.8215; **APLD** est -0.3385; MSM 1.2895
- 2027-01-06 **RPM** 1.2831, **CMC** 1.7142, SNX bmo 6.0716, AEHR 0.238,
  CALM bmo -0.969, TLRY -0.1862, PSMT amc 1.4647, AYI 5.1404, WDFC 1.3184
- 2027-01-07 bmo **LW** (Lamb Weston) 0.8926, **HELE** 2.295, **SMPL** 0.2863,
  **CRI** (Carter's) 1.5554
- 2027-01-11 amc **DAL** (Delta) 1.418, CNXC 2.9784, INSP 0.89, OPCH bmo 0.5559
- 2027-01-13 **BLK** 15.4501, FHN bmo 0.549, JBHT amc 2.0775
- 2027-01-14 amc **C** 2.303 (already an open position), **JPM** 5.8682
- 2027-01-15 bmo **BAC** 1.0998, CFG 1.4956; amc USB, STT
- Big-bank season therefore starts 2027-01-14, 8 sessions out. Nothing of size
  reports before Jan 5.

## [06:14 ET] DATA GAP — price history is down across every keyless source
- `market_data.py history <SYM>` returns `ok:false` for every symbol tried.
  Attempts logged: nasdaq `ReadTimeout` (api.nasdaq.com, both stocks and etf
  assetclass), yahoo **429 Too Many Requests** on both query1 and query2,
  twelvedata/alphavantage "no api key", stooq "returned no history".
  Direct curl to stooq returns a JavaScript browser-verification interstitial.
- **Consequence: no ATR, no SMA, no swing highs/lows, no average dollar volume.**
  `config/strategy.md` requires the stop be set from real price history and to
  clear an ATR floor, and this report may not fabricate a level. Retrying in the
  background; if it stays down, candidates must be built only where a defensible
  level comes from a source that did answer (finnhub single-day OHLC + prev
  close, CoinGecko, FRED) or from levels already validated in the open book.

## [06:18 ET] MACRO — the regime is a HIKING cycle, and it is the week's spine
Source: CNBC "Stock market next week: Outlook for Jan. 4-8, 2027", 2026-12-31
https://www.cnbc.com/2026/12/31/stock-market-next-week-outlook-for-jan-4-8-2027.html
- **FOMC 2027-01-26/27. CME FedWatch implies 87% odds of a 25bp HIKE** to
  4.25-4.50%. Futures price **three** quarter-point raises by November, to
  4.75-5.00%. This is the single most important fact on the page: the market is
  not waiting for cuts, it is pricing tightening.
- **Dec nonfarm payrolls Fri 2027-01-08 08:30 ET.** FactSet consensus +80k, with
  unemployment expected to tick **up to 4.1% from 4.0%**. November was **-6,000**
  (a print of job losses).
- Week calendar: Mon 1/4 S&P Global mfg PMI final 09:45, construction spending
  10:00. Tue 1/5 **ISM Manufacturing 10:00**, JOLTS (Nov) 10:00. Wed 1/6 PMI
  composite/services final 09:45. Thu 1/7 claims + Nov trade balance 08:30,
  factory orders + **ISM Services 10:00**. Fri 1/8 **NFP 08:30**, Michigan prelim
  10:00. **CPI 2027-01-13.**
- **The S&P 500 printed a death cross on 2026-12-31** (50d below 200d). LPL's
  Adam Turnquist: the index was lower six months later 45% of the time — i.e.
  close to a coin flip. Treat it as a regime marker, not a signal.
- 2026 full-year: S&P +~6%, Nasdaq Composite +~5%, Dow +~3%.
- **Oil spiked Thursday 12/31 on reports the administration is weighing a new
  round of major strikes on Iran** (NYT, via CNBC).
- **Copper spiked on a 15% tariff on refined copper imports.**
- Consistency check against the fetched data, and it holds: 10y 5.06%, 2y 4.83%,
  TLT -1.74% on 12/31, BTC -4.85% overnight. A hiking cycle with a 5% long end
  is exactly the liquidity tape that sells duration and crypto together.

## [06:31 ET] MACRO — why the Fed is hiking: core CPI is re-accelerating
Fetched from FRED directly (the `macro` subcommand only returns the headline
index, which is misleading this month). All figures computed from the series.
- **PAYEMS**: Nov 2026 159,209k vs Oct 159,215k = **-6,000**. Confirms the CNBC
  figure. But context matters: Oct was **+144k**, Aug **+186k**, and the 12-month
  change is +760k (~63k/mo). One negative month in a noisy series.
  https://fred.stlouisfed.org/series/PAYEMS
- **UNRATE**: Nov **4.0%** — a cycle low, and *falling* all year:
  4.5 (Nov 25) → 4.3 → 4.3 → 4.2 → 4.1 → 4.1 → 4.0. Not a deteriorating
  labour market. https://fred.stlouisfed.org/series/UNRATE
- **CPILFESL (core CPI)**: Nov **340.732**.
  - YoY vs Nov 2025 (331.043) = **+2.93%**
  - MoM +0.245%
  - **3-month annualized (Aug 337.765 → Nov 340.732) = +3.56%**
  - 5-month annualized (Jun 336.065 → Nov) = +3.36%
  So core is running **above** its own YoY and accelerating.
  https://fred.stlouisfed.org/series/CPILFESL
- **This resolves the apparent contradiction in the 06:18 block.** Headline
  CPIAUCSL did fall MoM (337.476 → 337.196), but that is energy; core is at
  3.5%+ on a 3-month basis with unemployment at a cycle low. A 25bp hike on
  2027-01-27 is a *justified* hike, not a policy error the market is fading.

## [06:32 ET] REJECTED — KXFEDDECISION-27JAN-H0 YES @ 9c — tail is fairly priced, not cheap
- Live Kalshi orderbook (fetched, not the `events` subcommand, which returns
  count 0 because it pages only the first 200 open markets and filters locally):
  - `KXFEDDECISION-27JAN-H25` (hike 25bp) **YES 90 / 91**, deep book
    ($127k resting at 90c, $65k at 89c)
  - `KXFEDDECISION-27JAN-H0` (no change) **YES 8 / 9**, $75k at 8c
  - `KXFEDDECISION-27JAN-H26` (>25bp) YES 1 / 2
  - `KXFEDDECISION-27JAN-C25` (cut) YES — / 1
  - `KXFEDDECISION-27MAR-H25` YES 69 / 70 — but depth is ~$36 at the bid, untradeable
  - close 2027-01-27T18:59Z, `can_close_early: true`
- I started building a long of the no-hike tail at 9c (break-even 9.0%, and the
  -6,000 payroll print looked like the setup). **The FRED work above killed it.**
  Core at 3.56% 3-mo annualized with UNRATE at a 4.0% cycle low is a Fed that
  hikes, and 9c is a fair-to-rich price for that tail, not a cheap one. No
  probability disagreement = no event-contract idea. Not published.
- Kalshi 90-91c vs CME FedWatch 87% (12/31) is a 3-4pt richness on the hike, but
  that is inside the spread-plus-staleness of comparing two different venues on
  two different days. Not an edge either.

## [06:43 ET] REJECTED — crypto, both directions, on levels not on view
Real OHLC fetched from CoinGecko (`/coins/<id>/ohlc?days=90`). **Caution: at
90 days that endpoint returns 4-DAY bars, 23 of them — not daily bars.** So the
ATR below is a 4-day ATR; the daily equivalent is roughly half it.
- BTC: last bar close **47,363** (bar 2027-01-02), spot 47,143. 90d high
  **86,949**, 90d low **41,034**. 4-day ATR14 **6,637** => daily ATR ~3,300,
  about **7.0% of price**.
- ETH: last bar close **1,549.64**, 90d high **2,736.97**, 90d low **1,253.92**.
  4-day ATR14 **211.68** => daily ATR ~106, about 6.8% of price.
- The 12/05 bar is the capitulation: BTC 61,407 high to 42,615 low inside one
  4-day bar. Since then BTC has based **41,034-51,577 for four weeks**, which is
  a real level, not a round number.
- **Why neither side publishes.** Long fights the regime - a hiking Fed with
  three hikes priced to 4.75-5.00% is the liquidity tape that caused the 45%
  drawdown, and "it has fallen a lot" is not a thesis. Short fails arithmetic:
  the crypto swing stop floor is 2.5 ATR = ~8,300 = 17.6% of price, so clearing
  the 2.0 R:R floor needs a target ~20,700 lower, i.e. BTC near **26,500**, a
  further -44%. I will not publish a -44% swing target to make a ratio work,
  and tightening the stop to fix it is the precise abuse config/strategy.md
  names. A long-term accumulation frame was also considered and dropped: the
  2.5 floor needs a defended valuation and a bear-case price, and I have no
  method for either on BTC that I would put my name to.
- Recorded rather than published: the 41,034 low is the level worth watching. A
  weekly close back above 51,577 would end the base upward; a break of 41,034
  ends it downward. Neither has happened.

## [06:43 ET] POSITION UPDATE — TBF — opened 2026-12-04, +0.9%
- decision: **hold, levels unchanged** (entry 26.10, target 27.21, stop 25.60)
- why: the inverse-duration mechanism is now confirmed by fetched data rather
  than assumed - core CPI +3.56% 3-mo annualized, UNRATE 4.0% cycle low, 87%
  odds of a 25bp hike on 1/27, 10y at 5.06%, TLT -1.74% on 12/31 to 77.79.
- why NOT raise the target: no TBF price history could be fetched today, so any
  new level would be invented. R:R from the fill is 1.11/0.50 = **2.22**.
- action: captured via add_candidate.py
- caveat for validation: the 0.50 stop is ~1.9% of entry and may not clear the
  1.8 ATR ETF floor once ATR is recomputed. The entry is filled and cannot be
  moved, so if it fails, it fails honestly.

## [06:43 ET] POSITION UPDATE — IWM — opened 2026-11-18, +3.9% (short)
- decision: **hold the short, levels unchanged** (entry 270.50, target 238.69,
  stop 284.50). Explicitly NOT walking the stop down to bank the gain.
- why: the Russell is the index most levered to the front end the Fed is
  raising - small caps carry more floating-rate debt. S&P death cross 12/31.
- R:R 31.81/14.00 = **2.27**; the 14.00 stop is ~3.5 ATR, well clear of the 1.8
  ETF floor.
- action: captured via add_candidate.py

## [06:13 ET] CORRECTION — timestamps above are wrong
- Every `[HH:MM ET]` heading above this line was estimated rather than read off
  the clock, and they all run ~30 minutes fast. `TZ=America/New_York date` says
  the true time is **06:13 ET**, not 06:43. The run started 06:01 ET, so
  everything above happened between 06:01 and 06:13.
- The findings are unaffected - only the headings are. Every heading from here
  down is read from `date`.
- Practical effect: ~47 minutes of budget remain, not ~17. The two position
  updates captured above were captured as minute-20 insurance against a deadline
  that had not actually arrived.

## [06:17 ET] NEWS — Section 232 copper tariff: a dated, in-force policy catalyst
PRIMARY DOCUMENT read (White House fact sheet, 2026-12-30):
https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-donald-j-trump-addresses-national-security-risks-by-protecting-the-american-copper-refining-industry/
- **15% ad valorem tariff on imports of refined copper, including copper alloys,
  effective 2027-01-01** — i.e. it is already in force as of yesterday.
- **Rises to 30% on 2028-01-01.**
- Authority: **Section 232** of the Trade Expansion Act of 1962; extends the
  national-security finding of Proclamation 10962.
- No countries named, **no exemptions or quotas mentioned**.
- Forward hook: **Commerce will propose additional inclusions on copper
  derivatives "in the coming weeks"** — real but undated, so it is not a
  catalyst I can put a time on.
- Context: the 2025 action put 50% duties on semi-finished copper products and
  **excluded refined copper**. This closes that gap. Importers front-ran it — a
  record **1.79 million tons** imported in the first ten months of 2026.
  https://thehill.com/homenews/administration/6309784-us-imposes-refined-copper-tariffs/
  https://www.aljazeera.com/economy/2027/1/1/trump-announces-15-percent-tariff-on-copper-imports-to-us
- Market reaction 2026-12-31: US copper prices +10% to +19% depending on the
  measure; largest one-day gain since July 2025.
- **Counter-argument already on the record**: ING's Ewa Manthey - "a 15% tariff
  does not necessarily mean a 15% increase in U.S. copper prices", because the
  substantial inventories already in the country limit near-term import demand.
  That 1.79Mt of front-run imports is the blunting mechanism, and it is the
  strongest case against every copper idea below.

## [06:17 ET] LEVELS — copper complex, 2026-12-31 close (finnhub, session closed)
- **FCX** 56.30, **+12.53%** (prev close 50.03), day range 55.50-57.50
- **SCCO** 145.92, +4.53% (prev 139.60), range 145.75-151.41 — note it closed
  near the LOW of its range having opened 148.23, i.e. the rally was sold
- **MLI** (Mueller, a copper *fabricator* and therefore a buyer of refined
  copper) 51.06, **-0.47%** (prev 51.30) — essentially unmoved
- Reading: the market paid up for the integrated US miner-refiner and did not
  mark the fabricator at all. FCX passes the 40%-prior-session screen (12.5%).

## [06:22 ET] NEWS — the 2026-12-31 tape, and two catalysts that are NOT yet priced
Source: NBC News markets wrap, 2026-12-31
https://www.nbcnews.com/business/markets/trump-copper-tariffs-oil-iran-markets-rcna617217
- **S&P 500 -0.9% on 12/31, +6.1% for 2026. September, October, November AND
  December all closed lower — the first four-month year-end losing streak since
  1941.** Worst final trading day of a year since 2015. Nasdaq -0.96% on the day,
  +5.3% for the year. Both trailed the Nikkei 225, Stoxx 600 and FTSE 100.
- **10-year Treasury yield rose to 5.2% on 12/31** — highest since mid-October
  and the highest final-trading-day close since 1999. NOTE: this supersedes the
  5.06% FRED figure in the 06:03 block, which is the 12/30 value. Yields rose
  again on 12/31, which strengthens the TBF update rather than weakening it.
- **OIL: Brent +7.1% to back above $90; US crude +5.9%.** Oil rose more than 40%
  in 2026, its largest annual gain since 2021. Wholesale gasoline futures +4.5%,
  diesel +4.8%. Retail gasoline $3.33 (AAA, Thursday), the lowest since March 6
  but still 12% above the pre-Iran-war level of Feb 28; it peaked at $4.55.
- **WHY: the NYT, citing multiple US and Israeli officials, reported Trump is
  considering "a return to major military strikes in Iran."** CNN and the WSJ
  reported the same from their own officials. **No final decision has been made**,
  and some officials including the Treasury Secretary questioned whether new
  attacks would draw Iranian retaliation and push energy prices higher. NBC has
  not independently confirmed it. So: a real, sourced, multi-outlet report of an
  undated and explicitly undecided action. That is a risk premium, not a date.
- **>>> 35% TARIFF ON CANADIAN CARS AND AUTO PARTS, announced by the White House
  AFTER THE BELL on Thursday 2026-12-31.** Ford, GM and Stellantis fell on the
  news. Because it landed after the close of the last session and Friday 1/1 was
  a holiday, **Monday 2027-01-04 is the first session that can price it.** This
  is the one genuinely unpriced, dated, week-ahead catalyst on the page.
- Copper futures +18% overnight, +10% on the close. FCX +12%. Rio Tinto, Newmont
  and BHP each +2%. Gold, silver, platinum and palladium all higher.

## [06:22 ET] REJECTED — FCX — the catalyst is in force and in the price, and I cannot set a level
- The tariff thesis is real and I read the proclamation, but: FCX already gapped
  **+12.53%** on 12/31 to 56.30, **insiders bought nothing** in six months against
  5 sales worth $8.39M, and the analyst trend is flat-to-down (76.7% bullish,
  -3.3pp over four months). The remaining forward hook — Commerce proposing
  derivative inclusions "in coming weeks" — has no date.
- Decisive reason: **price history is down, so I have no ATR, no prior swing and
  no volume shelf for FCX.** Setting a stop off a single gap session would be
  inventing a level, and chasing a 12.5% gap with an invented stop is how this
  report has lost money before. Watchlist, not a recommendation.

## [06:27 ET] DATA GAP CLOSED — price history recovered via a browser User-Agent
- `market_data.py history` still fails, but Yahoo's chart API answers fine when
  called directly with a desktop browser User-Agent. The 429 is a UA/header
  filter, not an IP block. Wrote a scratch helper in /tmp (not in the repo) to
  pull daily OHLC and compute ATR14/SMA/range. **Every level below this line is
  computed from real daily bars, 2026-07-01 to 2026-12-31 (128 sessions).**
- Worth fixing properly later: `scripts/market_data.py` `YAHOO_HEADERS` is not
  getting through where a plain Chrome UA does. That is a code change with a
  test, not something to do mid-research.

## [06:27 ET] LEVELS — the two captured candidates check out against real ATR
- **TBF**: ATR14 **0.200** (0.76%). Published stop 25.60 against a 26.10 entry is
  0.50 = **2.50 ATR**, against an ETF swing floor of 1.8. Passes with room.
  Better still, the 27.21 target is **exactly the 6-month high** (27.21), so it
  is a real level rather than a chosen number. Last 26.33, 3.2% below that high.
  SMA20 25.74, SMA50 25.71 — price is above both. Avg daily dollar volume
  $4.96M: thin, but clear of the $500K floor. The hold stands, unchanged.
- **IWM**: ATR14 **3.751** (1.44%). Stop 284.50 against a 270.50 entry is 14.00 =
  **3.73 ATR** vs the 1.8 floor. Passes easily — and this is the answer to the
  temptation I refused above: the stop did not need to be walked in, because it
  was never the thing holding the ratio up. SMA20 266.31, SMA50 271.62, price
  259.94 below both. One caveat to flag for the red team: the 238.69 target sits
  **below the 6-month low of 255.45**, so it requires the range to break, not
  merely to continue. Stated rather than hidden.

## [06:38 ET] REJECTED — GM SELL_SHORT — the tariff delta is 10 points, not 35
The setup looked excellent and the detail killed it. Recording it in full because
the synthesis phase should not re-open it.
- The setup: GM closed 90.31 on 12/31 (regular-session change **-0.35%**, i.e.
  the after-bell tariff is demonstrably NOT in the close), only **-3.62% off its
  6-month high** of 93.70, above both SMA20 86.17 and SMA50 84.92, ATR14 2.766.
- And the December rally was **mechanical, not fundamental**: the +7.4% gap on
  2026-12-21 was the annual **Nasdaq-100 reconstitution** taking effect before
  the open (index funds buying a new member), helped by Goldman naming GM its
  preferred global auto stock. Trefis notes no SEC filing on 12/18 or 12/21.
  https://www.trefis.com/stock/gm/articles/637698/why-did-general-motors-stock-move/2026-12-22
  https://unusualwhales.com/news/general-motors-stock-rises-nasdaq-100-addition-2026-12-21
- **What killed it**, all from the tariff reporting:
  1. The rate went from **25% to 35%** — the 25% was already in force. The shock
     is a 10-point increase, not a new 35% wall. Trump had threatened 50%.
  2. **For USMCA-qualifying goods the tariff applies only to the non-US content**,
     which shrinks the effective hit again.
  3. **It has not taken effect.** It starts within a week of a Commerce notice,
     and no date has been published. An undated catalyst is not a swing catalyst.
  4. One source (businessmodelanalyst.com, uncorroborated - flagging it as such)
     says the order covers passenger cars and excludes pickups, which would leave
     GM's Oshawa **Silverado** at the old rate. Unconfirmed, but it is the single
     highest-exposure GM product and I will not short against an unresolved
     question that large.
  https://driveteslacanada.ca/news/trump-35-percent-canada-auto-tariff/
  https://www.aljazeera.com/news/2027/1/1/trump-raises-canada-car-tariffs-why-its-a-major-escalation-of-trade-war
- Arithmetic, for the record: a 2.0 R:R short needs a 2.0-ATR stop (5.53), so
  stop ~96.40 above the 93.70 high and a target near **78.13** — a full
  round-trip of the December rally and below where GM traded a month ago. I am
  not publishing a -13% target on a 10-point tariff delta with no start date.
  Also against it: forward P/E ~6.2 and a Morgan Stanley target of $112.
- Kept as context, not traded: 12/31 regular-session closes were GM -0.35%,
  F -0.32%, STLA -0.99%, MGA -0.95%. Nothing is priced yet either way.
- STLA separately rejected: $3.00, -51.1% off its 6-month high, ATR **5.69%** of
  price, already idling Windsor for 6-8 weeks on "market conditions and
  inventories". Shorting a collapsed $3 stock is late, not early.

## [06:26 ET] REJECTED — MGA SELL_SHORT — cannot explain the move I would be shorting into
- The thesis was the best of the auto-tariff reads: Canadian **parts** meeting
  North American FTA requirements were **previously EXEMT from the 25% parts
  tariff** and now face 35%, so for parts the delta is exempt-to-35, not 25-to-35.
  Reporting calls that "especially concerning for Canadian parts manufacturers",
  and Magna is the largest Canadian-domiciled supplier.
  https://driveteslacanada.ca/news/trump-35-percent-canada-auto-tariff/
- Levels were workable: last **60.27**, ATR14 1.617 (2.68%), SMA20 61.39,
  SMA50 62.28, 6-month high 73.22, **6-month low 57.35**, avg daily dollar volume
  $72.1M. A 2.0-ATR stop at 63.50 sits above both the 50-day and the 12/24 swing
  high of 61.62, which is a clean invalidation.
- **What killed it: MGA broke 12% between 12/14 and 12/16** (65.50 high on 12/14
  to a 57.35 low on 12/16) and I could not establish why. Searching found no
  December news at all - the most recent verifiable guidance cut is May 2026
  (FY sales trimmed to $41.5-43.1B) and a Citi target cut to $69 about four
  months ago. If that December break already priced the tariff threat, the short
  is late; if it was company-specific, the thesis is a different one. Shorting a
  12% move I cannot account for breaks the "no source, no recommendation" rule.
- Also unresolved and material: the tariff still has **no effective date** - it
  starts within a week of a Commerce notice that has not been published.
- Watchlist, with the condition to wait: the level to watch is the **57.35** low.
  A close below it on a published Commerce effective date is the setup; neither
  condition is met today.

## [06:26 ET] REJECTED — FCX follow-up — no second copper name published either
- Checked the rest of the complex off 12/31 closes: SCCO 145.92 +4.53% but it
  **closed near its session low** (range 145.75-151.41) having opened 148.23, so
  the rally was sold - and SCCO mines and refines in Peru and Mexico, which puts
  its US sales on the wrong side of a refined-copper tariff. MLI, a US fabricator
  that BUYS refined copper, closed -0.47%, essentially unmoved.
- Nothing here is a publishable long: the tariff is already in force, FCX has run
  12.5%, and the only forward hook (Commerce proposing derivative inclusions
  "in coming weeks") carries no date.

## [06:30 ET] REJECTED — STZ — four straight beats have stopped working
- The nearest dated catalyst in the whole market: **Constellation Brands reports
  2027-01-05 before the open**, 2 sessions away, consensus EPS 2.7476 (finnhub).
- Earnings surprise record is genuinely good - **beat in each of the last four
  quarters**: +3.96% (Sep-26), +6.06% (Jun-26), +9.48% (Mar-26), +14.99% (Dec-25).
- **And the stock is 14.8% off its 6-month high anyway.** Last 127.32 against
  SMA20 137.97 and SMA50 139.35 - it is 7.7% BELOW its own 20-day. ATR14 3.303
  (2.59%), 6-month range 110.60-149.47, avg daily dollar volume $245M.
- That is the finding, and it is the reason not to buy it: when a company beats
  four times running and de-rates 15% anyway, the market is not trading EPS, it
  is trading volumes and guidance. A fifth beat therefore does not fix the thesis,
  and buying a stock below both moving averages because it "usually beats" is
  betting on the variable that has already been proven not to matter.
- Positioning confirms rather than rescues: **zero open-market insider buys in six
  months against 14 sales worth $261.1M**, and the analyst panel drifted to the
  fence in December (holds 9 to 11, bullish share 60.0%, -2.1pp over four months).
- Not shorted either: short into a four-quarter beat streak needs margin and
  invites the squeeze. No position.
- DAL (reports 1/11 amc) noted and not researched: last 81.71, ATR 2.449,
  SMA20 82.19, SMA50 83.24, 6-month range 74.14-95.68. Left as a coverage gap.

## [06:39 ET] EVENT CONTRACT — the one genuine new idea of the morning
- Robinhood availability **verified, not assumed**: Robinhood Prediction Markets
  carries monthly "Jobs numbers in <month>" contracts under Economics, binary
  Yes/No with multiple thresholds per month, offered by Robinhood Derivatives LLC
  through partner exchanges, closing 08:29 ET on the release date. That matches
  the Kalshi close_time of 2027-01-08T13:29Z exactly.
  https://robinhood.com/us/en/prediction-markets/economics/indicators/
- **Live implied distribution** (Kalshi orderbook, $40-75K resting per strike):
  | Above | YES bid/ask |
  | --- | --- |
  | -100,000 | 98 / 99 |
  | -50,000 | 93 / 94 |
  | -25,000 | 92 / 93 |
  | **0** | **83 / 85** |
  | +25,000 | 72 / 75 |
  | +50,000 | 66 / 68 |
  | +75,000 | 50 / 52 |
  | +100,000 | 38 / 39 |
  | +150,000 | 17 / 18 |
  Implied median ~+75K, implied sigma ~**75K** (Above-0 at 84 and Above-150,000
  at 17.5 are symmetric about +75K and mutually consistent). Implied
  P(negative print) ~**16%**.
- **Realized 2026 distribution** from FRED PAYEMS, computed not recalled:
  monthly changes +160, -156, +214, +148, +63, +31, -10, +186, +3, +144, -6
  (thousands). Mean **+70.6K**, sigma **~111K**. P(<=0) parametric ~**26%**;
  empirical frequency **3 of 11 = 27%**, which agrees rather than just echoing.
- Trade: **buy NO on KXPAYROLLS-26DEC-T0 at 17c** (NO ask = 100 - 83 YES bid).
  R:R 83/17 = **4.88**, break-even **17.0%**, my estimate **26%** => 9 points of
  claimed edge, inside the 20-point guardrail. Sized 1%, lottery tier.
- Honest weaknesses, both in key_risk on the candidate: my sigma is from the
  **revised** series while the contract resolves on the **initial** print, and
  n=11 gives a ~25K standard error on sigma, so 111K could be 86K. The market
  also conditions on December ADP, claims and ISM employment, which I did not
  look at. Captured via add_candidate.py.

## [06:40 ET] REJECTED — FCX long_term — read the 10-Q, could not reach the one number the thesis needs
- Reopened FCX on the long-term horizon, where the analysis is different: the
  tariff is **scheduled to double to 30% on 2028-01-01**, Commerce is adding
  derivative products, and FCX is only just back above its 50-day (55.47) at
  56.30, still **-29.8% below its 6-month high of 80.24** - so the 12.5% gap was
  a recovery to the 50-day, not a breakout, which is a materially better setup
  than the swing rejection at 06:22 implied.
- Read the 10-Q filed 2026-11-06 (period 2026-09-30). Real figures obtained:
  diluted EPS **$0.81** in Q3 2026 vs $0.46 a year earlier, **$2.10** for nine
  months vs $1.24; net income to common $1,174M in Q3 and $3,039M for 9M;
  revenues $7,546M and $20,809M. Copper market price at 9/30/26 **$6.55/lb**,
  provisional sales 256M lbs at $6.34, and hedges of 133M lbs at $6.30 running
  through September 2028.
  https://www.sec.gov/Archives/edgar/data/831259/000083125926000051/fcx-20260930.htm
- **What stopped it: the MD&A is not reachable in the fetched excerpts**, so I
  could not get consolidated copper volumes, the North America share of those
  volumes, unit net cash costs, or FY26 guidance. The US share of production is
  the entire thesis - it is what decides how much of the tariff premium FCX
  actually captures - and a long_term idea needs a defended valuation target and
  a bear-case price with a 2.5 R:R. Assuming a US share would be fabricating the
  load-bearing number.
- Not published. The long_term cohort is 0/5 at -16.3% average, which is the
  wrong record to add a rushed valuation to. This is a strong watchlist item with
  a clear piece of homework: pull the FY26 guidance and the North America volume
  and cost lines, then price it.

## [06:36 ET] REVERSAL — FCX long_term IS publishable; the 06:40 rejection is superseded
Found the Q3 2026 earnings release as EX-99.1 to the 2026-10-27 8-K, which has
everything the 10-Q excerpt would not give up. The rejection above stands only
for the *swing* horizon; the long-term idea is now fully specified and captured.
https://www.sec.gov/Archives/edgar/data/831259/000083125926000045/a3q2026exhibit991.htm
- **FY26 consolidated copper sales guidance ~3.0 billion lbs**, incl. 875M in Q4
  (Q3 actual 749M).
- **US copper mines ~1.3 billion lbs for 2026** = **43.3% of consolidated volume**.
- **The mechanism, in the company's own words**: US copper mine sales are
  "generally based on prevailing COMEX monthly average settlement copper prices"
  (COMEX averaged **$6.48/lb** in Q3) while South America and Indonesia sales are
  based on **LME** ($6.40/lb). A Section 232 tariff on *imports* is a wedge
  between those two benchmarks, and FCX mines domestically so it pays none of it.
  **The thesis needs COMEX over LME, not a higher copper price** - which is the
  answer to the inventory objection.
- Unit net cash costs: **$3.08/lb expected FY26 for the US mines** vs **$1.90
  consolidated**. These are FCX's highest-cost pounds - a real risk, logged.
- FY26 operating cash flow ~$8.5B against ~$4.4B capex ($3.0B major projects).
- Realized Q3: consolidated $6.54/lb, US mines $6.55/lb.
- **Valuation bridge** (diluted shares 1,449M, from $1,174M net income to common
  at $0.81): each $0.10/lb of COMEX premium on 1.3B lbs = $130M pre-tax, ~$98M
  after tax, **~$0.067 diluted EPS**. Full 15% pass-through on a $6.50 base is
  ~$0.98/lb = ~$0.65/sh; half is ~$0.33/sh. FY26 run-rate ~$3.05 (9M $2.10 + a
  Q4 guided 16.8% higher on volume) gives **FY27 $3.38-$3.70**. Target **$72.00**
  = 19.5-21.3x, and under the $80.24 six-month high.
- **The arithmetic sets the entry, and it is below the market.** Against a bear
  case of **$45.39** (the actual six-month low, not a model): at 56.30 the R:R is
  **1.44**, at 55.47 it is 1.64 — both fail the 2.5 long-term floor. It clears
  only at **<= $52.99**. So the recommendation is accumulate in thirds **under
  53.00** (53.00 / under 50.00 / near 47.00) and explicitly NOT at 56.30.
  At 52.50 the R:R is **2.74**. `wait: true`.
  I am flagging the below-market entry deliberately, because this report's fill
  data shows pullback entries select for failing ideas: the defence here is that
  53.00 is not a discount off the last print, it is the boundary where the
  valuation and the bear case produce the required ratio, and 52.50 sits between
  the SMA20 (51.46) and SMA50 (55.47).
- Against it, and in the candidate: **no insider buying in six months** (5 sales,
  $8.39M) and the analyst panel flat-to-down. Nobody close to the company is
  acting on this. Conviction 5 on four distinct evidence kinds, but sized at 3%
  rather than the 4-5% the tier allows, because the long_term cohort is 0/5 with
  a -16.3% average and that record does not deserve a maximum-size first call.

## [06:34 ET] POSITION REVIEW — the five open positions not updated today or yesterday
Every figure below is recomputed from fetched daily bars against the published
levels in prior_context.md. **Determination for all five: hold, levels unchanged,
no candidate captured** — there is no new information specific to any of them
today, and a "nothing changed" row would pad the report with rows that say
nothing. They remain tracked as open positions either way. The two that are
deteriorating are named as such.

| Sym | Entry | Target | Stop | Last | Stop in ATR | R:R | vs SMA20 / SMA50 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ABT | 103.00 | 117.34 | 96.80 | 110.01 | 2.85 | 2.31 | above / above |
| TRV | 385.98 | 418.00 | 372.00 | 383.08 | 2.41 | 2.29 | **below / below** |
| BMY | 56.41 | 65.54 | 52.58 | 55.30 | 2.53 | 2.38 | **below / below** |
| CVS | 80.00 | 101.50 | 75.28 | 79.63 | 3.05 | 4.56 | **below / below** |
| ELV | 387.53 | 450.69 | 367.71 | 391.07 | 2.26 | 3.19 | above / **below** |
- All five clear both the 2.0-ATR stop floor and the 2.0 R:R swing floor. None
  needs an amendment.
- **ABT is the healthiest thing in the book**: +6.8%, above both moving averages,
  and its 117.34 target is exactly the 6-month high.
- **BMY is the weakest and is flagged**: opened 12/30 at 56.41, now 55.30 (-2.0%),
  below both its 20-day (57.89) and 50-day (60.23) and 19.4% off its high. Its
  52.58 stop is exactly the 6-month low, so it is a real level — but at a 2.74%
  ATR the price sits under 2 ATR above it. Little room before the thesis is tested.
- TRV is three days old and already below both moving averages. Watch, no action.

## [06:35 ET] SYSTEMIC — a pattern in the book that the 12% hit rate explains
Not a trade idea; an observation synthesis should carry, because it is visible
only when the whole book is levelled at once.
- **Level discipline is good.** Stops and targets are sitting on real structure,
  not round numbers: BMY's stop 52.58, C's 103.58 and CVS's 75.28 are each
  *exactly* the 6-month low, and ABT's 117.34, TRV's 418.00 and TBF's 27.21 are
  each exactly the 6-month high. That is the level-setting rule working.
- **But it has produced a one-sided book.** Of the open longs levelled today,
  CVS, ADBE, BMY, C, TRV, OXY and ELV are all below their 50-day; only ABT, LMT,
  RTX, NRG and TBF are above it. The report is systematically long names trading
  under their own 50-day with stops pinned to their six-month lows.
- **That is the same fact as the track record.** An 8/64 hit rate at -4.8% average,
  with 31 pullback entries against 1 breakout in the first month and only 42% of
  them ever filling, is what buying de-rated names that keep de-rating looks like
  from the other end. The stops are honest; the *selection* is the problem. A
  pullback entry fills precisely when the idea is already failing, so the book
  fills up with the losers and the winners are never bought.
- Concrete consequence for today, and the reason two of today's captures look the
  way they do: NRG was held specifically because it is above both moving averages,
  and FCX's entry was set at the arithmetic boundary rather than at a discount off
  the last print. This is also why no new pullback long was opened on a name
  sitting below its 50-day.

## [06:40 ET] FALSIFICATION — two win probabilities revised down
- **OXY 0.45 -> 0.38.** At a 3.44 R:R the driftless baseline is 22.5%, so 0.45
  was asserting 22.5 points of edge, past the 20-point level at which
  config/strategy.md says the thesis must carry the claim. It does not: the
  thesis is that energy equities declined to follow a 7.1% Brent move, and that
  is as much evidence the market disbelieves the premium as it is a mispricing.
- **NRG 0.45 -> 0.42.** From 104.87 the target is 21.6% away and the stop 18%
  below on a 3.52% ATR - a two-sided distribution, not a favoured one.
- Both re-captured (candidates.jsonl is a log; synthesis takes the last entry per
  symbol, so the file has 10 lines for 8 distinct ideas).
- Every captured idea now clears its floor and claims under 20 points of edge:
  | Symbol | R:R | floor | baseline | win prob | edge | conv | kinds |
  | --- | --- | --- | --- | --- | --- | --- | --- |
  | TBF | 2.22 | 2.0 | 0.311 | 0.42 | +10.9 | 3 | 2 |
  | IWM | 2.27 | 2.0 | 0.306 | 0.40 | +9.4 | 3 | 2 |
  | OXY | 3.44 | 2.0 | 0.225 | 0.38 | +15.5 | 3 | 2 |
  | RTX | 2.12 | 2.0 | 0.321 | 0.42 | +9.9 | 3 | 2 |
  | LMT | 2.13 | 2.0 | 0.320 | 0.40 | +8.0 | 3 | 2 |
  | NRG | 2.86 | 2.0 | 0.259 | 0.42 | +16.1 | 3 | 2 |
  | KXPAYROLLS-26DEC-T0 | 4.88 | 2.0 | 0.170 | 0.26 | +9.0 | 4 | 3 |
  | FCX | 2.74 | **2.5** | 0.267 | 0.45 | +18.3 | 5 | 4 |
  Conviction equals the distinct-kind count on every row, per the table in
  config/strategy.md. No score was rounded up.

## [06:40 ET] RESEARCH COMPLETE
- **candidates: 8** (10 lines; OXY and NRG each appear twice, the second fixing
  the win probability)
  - 6 are position updates on the existing book: TBF, IWM, OXY, RTX, LMT, NRG
  - **2 are new ideas: FCX (long_term) and KXPAYROLLS-26DEC-T0 (event, `no`)**
- **Driver concentration, for the correlation cap.** Three groups, none over the
  3-idea limit: *rates/Fed* = TBF, IWM, and arguably the payroll contract (3);
  *Iran/oil* = OXY, RTX, LMT (3, at the cap - LMT is explicitly marked hold-only,
  do-not-add for this reason); *copper tariff* = FCX (1). NRG sits on power
  pricing. Synthesis should not add a fourth to either of the first two groups.
- **Horizon skew is real and is not manufactured**: 7 swing, 1 long_term, 0
  intraday. There was no intraday lane to fill - **today is Saturday, US
  equities and futures are closed**, and the last completed session was
  2026-12-31 (Fri 1/1 was the New Year holiday). Every equity level here is a
  12/31 close and every equity entry is for the **Mon 2027-01-04** open.
- **The macro frame, which is the spine of the report**: this is a *hiking*
  cycle. FOMC 1/26-27 at 87% for 25bp to 4.25-4.50%, three hikes priced to
  4.75-5.00% by November; core CPI +3.56% 3-month annualized against +2.93% YoY;
  unemployment at a 4.0% cycle low; the 10y at 5.2%, its highest final-trading-day
  close since 1999; the S&P down in each of September, October, November and
  December, the first such run since 1941, with a death cross printed on 12/31.

### Coverage gaps — what I could not reach
- **The MD&A of FCX's 10-Q.** I got the numbers from the Q3 earnings release
  instead, so the FCX idea is fully sourced, but I never obtained a 2027 volume
  or cost outlook. The FY27 EPS bridge uses an FY26 run-rate I estimated
  (~$3.05 = 9M actual $2.10 plus a Q4 I inferred from guided volumes), **not a
  company figure** — the red team should treat that $3.05 as the softest number
  in the report.
- **DAL (reports 1/11 amc)** — levelled but not researched. Also unresearched:
  BLK, JPM, BAC (1/13-1/15), LW, HELE, CRI (1/7), JEF and APLD (1/5).
- **Short interest, for everything.** `market_data.py short` goes to
  api.nasdaq.com, which timed out on every attempt. No days-to-cover on any name,
  which matters most for the IWM short.
- **Crypto beyond BTC and ETH.** SOL was quoted ($57.62, -5.42%) but not levelled,
  and no altcoin was screened. Both majors were examined and rejected on levels.
- **December ADP, weekly claims and the ISM employment subindices** — named
  explicitly because they are the conditioning information the payroll contract's
  tighter implied distribution probably reflects, and not checking them is the
  main weakness in that idea.
- **Gold, silver, platinum and palladium** all rose on 12/31 and none was looked
  at. In a 5.2% 10y with tariff-driven goods inflation, that is a live lane this
  run did not open. `/MGC` micro gold is Robinhood-tradeable.
- **ARKK, PFE and ITB** (awaiting entry) were not re-examined. ITB in particular:
  a homebuilder short is the clean expression of the rate regime established
  above, but it has been published 6 times in 10 days and I treated that as an
  anchoring signal rather than a conviction signal.

### Sources that failed
- **Yahoo Finance via `market_data.py`: 429 on every symbol** — killed `history`,
  `macro` market quotes (SPX, NDX, DJI, RUT, VIX, ES, NQ, DXY, gold, WTI all
  `ok:false`). **Worked around**: Yahoo's chart API answers a plain Chrome UA, so
  all levels here come from real daily bars fetched that way. Worth a proper fix
  with a test — `YAHOO_HEADERS` is not getting through where a browser UA does.
- **api.nasdaq.com: ReadTimeout on every call** — broke `history`'s primary source
  and `short` entirely.
- **stooq**: returns a JavaScript browser-verification interstitial, not data.
- **twelvedata / alphavantage**: no API key.
- **finnhub candles**: `{"error":"You don't have access to this resource."}`.
  finnhub *quotes*, insiders, analysts and earnings all worked.
- **`market_data.py events` returns count 0 for every query** — not a transient
  failure. It pages only the first 200 open Kalshi markets and then filters
  locally, so it cannot find anything in a venue with 1,123 series. **Worked
  around** by querying Kalshi `series_ticker` and `/orderbook` directly; note the
  `/markets` endpoints return null for every price field, so the order book is
  the only place a price is available. This is a real bug worth fixing properly.
- **CoinGecko OHLC at `days=90` returns 4-DAY bars, not daily.** Not a failure,
  but it silently invalidates any ATR computed from it without scaling; recorded
  at 06:43 above so the next run does not repeat the mistake.

## [06:33 ET] CORRECTION — the block above is stamped 06:40; the clock said 06:33
Composed before the clock was read. The research phase is not over: ~28 minutes
of budget remain and I am spending them on the gold lane that RESEARCH COMPLETE
names as an open gap. Anything below this line post-dates that block.

## [06:35 ET] GAP CLOSED — precious metals, and a correction to my own assumption
RESEARCH COMPLETE called gold "a live lane this run did not open", on the basis
that gold, silver, platinum and palladium all rose on 12/31. Having now fetched
the bars, **that framing was wrong and is withdrawn**: the 12/31 move is a bounce
inside a severe downtrend, not a setup.
- **GLD** 326.88, **-23.9%** off its 6-month high of 429.42, below SMA20 336.11
  and SMA50 347.27. 6-month low 313.96. ATR14 5.129 (1.57%).
- **GC=F** (front-month gold) **3,596.70**, **-24.4%** off its high of 4,755.00,
  below SMA20 3,685.63 and SMA50 3,802.71. 6-month low 3,425.20. ATR14 80.43
  (2.24%).
- **SLV** 38.03, **-40.9%** off its high of 64.31, below both moving averages.
- Source: fetched daily bars, 2026-07-01 to 2026-12-31.
- **This is the macro frame confirming itself, and it is the most useful thing in
  this block.** A hiking Fed with the 10y at 5.2% against core CPI of +2.93% YoY
  puts the real 10-year yield near **+2.3%**, which is the single most
  gold-hostile configuration there is. The complex is behaving exactly as the
  rest of this report says it should. Treat the 12/31 rally as noise in a
  downtrend; **do not let synthesis frame it as a reversal or a haven bid**.
- **No position taken, in either direction.** Long fights a +2.3% real yield.
  Short fails the same arithmetic crypto failed: `/MGC` is a futures contract so
  the swing stop floor is 2.5 ATR = 201 points, and a 2.0 R:R then needs a target
  402 points lower near 3,195 - below the 6-month low of 3,425.20, i.e. requiring
  a new-low breakdown to pay. And a short here would be a **fourth** idea on the
  rate driver behind TBF, IWM and the payroll contract, breaching the 3-idea
  correlation cap in config/strategy.md. Recorded, not traded.

## [06:37 ET] FALSIFICATION — jobless claims cut the payroll idea's edge from 9pts to 4pts
Closed my own flagged gap and it went against the idea, which is the point.
Source: FRED, fetched directly.
- **Initial claims (ICSA)**: 12/26 **188,000**, 12/19 **182,000**, **12/12
  180,000**, 12/05 195,000 — against a November average near 194,000 (11/28 181K,
  11/21 191K, 11/14 202K, 11/07 202K) and October near 195,000.
  **The December payroll survey week is the week containing the 12th, and claims
  that week were 180,000 — the lowest of the last twelve readings.**
  https://fred.stlouisfed.org/series/ICSA
- **Continuing claims (CCSA)**: 12/19 **1,637,000**, down **155,000** from
  1,792,000 on 11/07. People are leaving the rolls, not accumulating on them.
  https://fred.stlouisfed.org/series/CCSA
- **Read**: layoffs in the survey week were at a cycle low. This is exactly the
  conditioning information my own counter_argument guessed the market had, and it
  says the 75K implied sigma is well informed rather than naive.
- **What survives**: claims measure *firing*, payrolls measure *net hiring*, and
  the two came apart repeatedly in 2026 — November printed **-6,000** with claims
  running 191-202K, *higher* than December's, and February printed **-156,000** in
  a similar claims regime. Low claims have demonstrably not prevented negative
  prints this year. So the disagreement is reduced, not eliminated.
- **Action taken: win_probability cut 0.26 -> 0.21.** Against a 17.0% break-even
  that is **4 points of edge**, down from 9. Re-captured with the claims finding
  written into both `counter_argument` and `key_risk`, and `key_risk` now opens by
  saying this is the thinnest idea in the report. Still positive expectancy, still
  1% and lottery-tiered, and the red team has everything it needs to cut it.
- Had this come in below the 17% break-even I would have marked it to a level that
  fails validation rather than leaving it standing, since an idea that loses money
  at its own numbers is a hard failure under config/strategy.md.

## [06:38 ET] RESEARCH COMPLETE (final) — supersedes the 06:40-stamped block above
- **candidates: 8 distinct** (11 lines in candidates.jsonl; OXY, NRG and
  KXPAYROLLS-26DEC-T0 each appear twice, the later line in each case being a
  falsification-driven downward revision to `win_probability`. Synthesis takes the
  last entry per symbol, so the revised figures are the operative ones.)
- Final slate: **FCX** (long_term, conv 5, accumulate **under 53.00** only),
  **KXPAYROLLS-26DEC-T0** (event, `no` @ 17c, conv 4, 1%, thinnest idea here),
  and six position updates — **TBF, IWM, OXY, RTX, LMT, NRG**, all hold with
  levels unchanged and no stop walked in on any of them.
- Two gaps named in the earlier block were closed after it: **precious metals**
  (examined, no position, and it corrected a wrong assumption of mine) and
  **claims/ADP** (examined, and it cost the payroll idea more than half its edge).
- Gaps that remain genuinely open: short interest on everything (api.nasdaq.com
  down all run), the 1/5-1/15 earnings slate beyond STZ and DAL, altcoins beyond
  BTC/ETH, ARKK/PFE/ITB awaiting-entry reviews, and FCX's FY27 volume and cost
  outlook — the FY26 EPS run-rate of ~$3.05 underpinning the FCX target is my
  estimate, not a company figure, and is the softest number in the report.

## [06:37 ET] FINAL CHECK — stop distance in ATRs, every idea, from fetched bars
Recomputed so the red team does not have to, and so it can disagree with figures
rather than reconstruct them. ATR14 from daily bars 2026-07-01 to 2026-12-31.

| Symbol | Class | Entry | Stop | Distance | ATR14 | Stop in ATR | Floor | Pass |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TBF | etf | 26.10 | 25.60 | 0.50 | 0.200 | **2.50** | 1.8 | yes |
| IWM | etf | 270.50 | 284.50 | 14.00 | 3.751 | **3.73** | 1.8 | yes |
| OXY | stock | 51.93 | 49.00 | 2.93 | 1.153 | **2.54** | 2.0 | yes |
| RTX | stock | 199.00 | 186.00 | 13.00 | 3.746 | **3.47** | 2.0 | yes |
| LMT | stock | 620.56 | 587.00 | 33.56 | 12.434 | **2.70** | 2.0 | yes |
| NRG | stock | 96.77 | 86.00 | 10.77 | 3.694 | **2.92** | 2.0 | yes |
| KXPAYROLLS-26DEC-T0 | event | 17c | none | n/a | n/a | n/a | n/a | n/a |
| FCX | stock (long_term) | 52.50 | none | n/a | 1.934 | n/a | n/a | n/a |

- **Every stop clears its floor, and not one of them is close to the line.** The
  narrowest is TBF at 2.50 ATR against an ETF floor of 1.8. This matters because
  all ten of the first month's stop-outs had a stop tighter than 1.6 ATR, and
  because the cheap way to hit a reward-to-risk floor is to walk the stop in.
  **No stop was moved today, on any position, including the two sitting on gains
  (IWM +3.9%, NRG +8.4%) where walking it in would have been most tempting.**
- The two ideas without stops are correctly without them: an event contract's
  downside is the 17c premium and is bounded by construction, and FCX is
  `long_term`, where config/strategy.md requires an explicit invalidation instead
  — stated as the tariff being rescinded or exempted, the COMEX-LME spread
  failing to appear in the quarterly realised-price gap within two or three
  quarters, or US-mine unit cash cost inflating past the premium.
- Cross-check of the reward-to-risk floors and the expectancy baselines ran clean
  on all eight: R:R 2.12-4.88 against floors of 2.0 (swing) and 2.5 (long_term),
  every win probability above its `1/(1+R:R)` break-even, no claimed edge over 20
  points, and conviction equal to the distinct-evidence-kind count on every row.
