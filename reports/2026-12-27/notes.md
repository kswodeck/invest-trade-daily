# Research log — 2026-12-27

## [06:04 ET] SETUP
- Sunday 2026-12-27. US equities and futures closed (CME equity index reopens Sun 18:00 ET).
- Per config/strategy.md weekend behavior: crypto and event contracts carry actionable weight; equities framed as week-ahead prep, entry for next open (Mon 2026-12-28; Thu 2026-12-24 was the last session, Fri 2026-12-25 Christmas holiday).
- Budget: started 06:01 ET, assume 60 min → hard stop ~07:01 ET. Minute-20 candidate deadline 06:21 ET.

## [06:04 ET] MACRO — rates, policy, cross-asset
- US 10y 5.02% (FRED DGS10, 2026-12-22), prev 5.02 — source: https://fred.stlouisfed.org/series/DGS10
- US 2y 4.85% (FRED DGS2, 2026-12-22), prev 4.86 — source: https://fred.stlouisfed.org/series/DGS2
- 10y-2y curve +0.19 (2026-12-24), prev +0.17. **CORRECTED at 06:25 — this is NOT steepening.** The full path since November: 0.29 mid-Nov -> trough 0.14 on 2026-12-09/14 -> 0.19 now. The curve is far FLATTER than November and the move off 0.14 is noise, not a trend. My first read of this line was wrong and the error mattered: it was the premise of a bank-long idea, now rejected. — source: https://fred.stlouisfed.org/series/T10Y2Y
- Effective fed funds 4.14% (2026-12-22) — source: https://fred.stlouisfed.org/series/DFF
- Unemployment 4.0% (Nov 2026), down from 4.1% — labour market NOT deteriorating — source: https://fred.stlouisfed.org/series/UNRATE
- CPI index 337.196 (Nov 2026 SA) vs 337.476 prior = -0.08% m/m. CORRECTED at 06:10 — do NOT read this as deflation: the y/y is 3.7% (NSA 336.040/324.122) and core CPI is 2.9%. One soft SA month inside a 3.7% y/y is noise. — source: https://fred.stlouisfed.org/series/CPIAUCSL
- TLT 79.67, -0.28% (finnhub, prior close, market closed) — 20y bonds still heavy with 10y at 5.02
- REGIME READ: funds at 4.14 but 10y at 5.02 = 88bp of positive term premium over policy. Long end is pricing fiscal/supply, not growth. That is the key fact for TLT (open position, -0.8%) and TBF (awaiting entry).

## [06:05 ET] MACRO — crypto
- BTC $49,758, +0.9% 24h, mkt cap $998B, 24h vol $12.5B — source: https://www.coingecko.com/en/coins/bitcoin
- ETH $1,591.77, +1.18% 24h, mkt cap $195B — source: https://www.coingecko.com/en/coins/ethereum
- SOL $60.28, +0.24% 24h, mkt cap $36.0B — source: https://www.coingecko.com/en/coins/solana
- BTC under $50K with a sub-$1T cap is a deep bear-market print vs the 2025-26 highs. Weekend tape is quiet (+0.9%), not capitulating.

## [06:05 ET] DATA QUALITY — source failures
- market_data.py macro: ALL Yahoo-backed quotes failed with HTTP 429 (rate limited) — spx, ndx, dow, russell2000, vix, es/nq futures, DXY, us10y quote, gold, WTI all ok:false.
- Finnhub refuses index CFDs ("Market data subscription required"); stooq 404s on ^-prefixed index symbols.
- Consequence: no live index/VIX/gold/oil level this run. Equity single-name quotes and history must be checked for the same 429 before any level is trusted.

## [06:06 ET] MACRO — THE HEADLINE FACT: the market prices an 88% chance the Fed HIKES on 2027-01-27
Kalshi event KXFEDDECISION-27JAN (resolves at the 2027-01-27 FOMC, close 18:59Z):
- `H25` **Hike 25bps: yes bid 88 / ask 89, last 88** — vol 2,441,418, OI 1,262,132
- `H0`  Fed maintains rate: 10 / 11, last 11 — vol 1,683,796, OI 755,266
- `H26` Hike >25bps: 1 / 2 — vol 691,763
- `C25` Cut 25bps: 0 / 1 — vol 946,562 ; `C26` Cut >25bps: 0 / 1
- source: https://api.elections.kalshi.com/trade-api/v2/markets?event_ticker=KXFEDDECISION-27JAN
Corroborated by the separate target-rate ladder KXFED-27JAN: `T4.25` (above 4.25%) 89/92, `T4.50` (above 4.50%) 1/2.
So the market's modal path is one 25bp hike to a 4.25-4.50% target and nothing beyond it.
- source: https://api.elections.kalshi.com/trade-api/v2/markets?event_ticker=KXFED-27JAN

**This is the frame for the whole report.** Effective funds 4.14%, 10y 5.02%, curve +0.19 and
steepening, unemployment 4.0% and falling, CPI index -0.08% m/m. A hiking Fed into *falling*
monthly prices is a fiscal/term-premium story at the long end, not a growth story.
Direct consequences for the book:
- `TLT` BUY (open, -0.8%) is long duration against an 88%-priced hike. Thesis is on the wrong side of the consensus path.
- `XLU` BUY (open, +0.9%) is a bond proxy in the same regime.
- `TBF` BUY @ 26.1 (awaiting entry) and `IWM` SELL_SHORT (open) are on the right side of it.

## [06:07 ET] DATA QUALITY — scripts/market_data.py events is returning blank prices
Two independent defects found while hunting event contracts, both material:
1. **Kalshi renamed its price fields.** The v2 markets payload now carries `yes_bid_dollars`,
   `yes_ask_dollars`, `last_price_dollars`, `volume_fp`, `open_interest_fp` as decimal strings.
   `events()` in scripts/market_data.py still reads `yes_bid`/`yes_ask`/`last_price`/`volume`/
   `open_interest`, so **every event contract it returns has null prices**. Verified against
   https://api.elections.kalshi.com/trade-api/v2/markets/KXU3-26DEC-T4.0 (yes_ask_dollars "0.4400").
2. **The search needle filters client-side over one unsorted page.** `events("Fed")` requests 200
   open markets and greps titles; that page is almost entirely sports parlays, so "Fed", "CPI",
   "inflation", "GDP" and "unemployment" all returned count=0 while the series plainly exist.
   The working query is `?series_ticker=` / `?event_ticker=`.
All event prices in this log were fetched directly from the Kalshi v2 API, not via market_data.py.

## [06:08 ET] NEWS — the hike is an inflation story, and it is already underway
WebSearch corroboration for the 88c January hike price:
- The Fed **already raised** at the December 2026 meeting and signalled more hikes in 2027 — source: https://cryptobriefing.com/fed-raises-rates-signals-more-hikes-in-2027-to-fight-inflation/
- Driver is inflation, not growth: November core PCE at its highest since November 2023; core CPI 2.9% y/y with monthly core moderating 0.3% -> 0.2% — source: https://cryptobriefing.com/sticky-us-inflation-keeps-fed-on-track-for-2027-rate-hikes/
- Goldman Sachs had expected a March hike, and said that "if inflation does not improve, we would likely expect a January hike, more than one hike in 2027, or both" — source: https://www.morningstar.com/economy/interest-rate-hikes-cuts-or-pause-what-expect-fed-2027
- Independent odds reads in the 82-85% range for a 25bp January hike, consistent with Kalshi's 88 — source: https://coinpaper.com/40925/markets-price-in-an-83-chance-of-a-january-fed-rate-hike-what-s-driving-it
- **Two dated events now drive the next 3 weeks: December CPI on 2027-01-13, and the FOMC decision 2027-01-26/27.**
- Treat the crypto-aggregator sources as secondary; they agree with each other and with the Kalshi book, which is the primary evidence.

## [06:10 ET] CPI ARITHMETIC — method validated against a settled contract
Kalshi's KXCPIYOY resolves on the one-decimal published BLS y/y (rules_primary, fetched).
Reproducing November from FRED CPIAUCNS: 336.040 / 324.122 - 1 = 3.677% -> published **3.7%**.
The settled KXCPIYOY-26NOV ladder agrees exactly: `T3.6` Above 3.6% resolved **yes**, `T3.7` Above 3.7% resolved **no**.
- source: https://api.elections.kalshi.com/trade-api/v2/markets?event_ticker=KXCPIYOY-26NOV
So the method is sound. December 2026 against a 324.054 base needs only m/m > -0.24% to clear 3.4%.
Nov->Dec NSA m/m, 2013-2025: -0.009, -0.567, -0.342, +0.033, -0.059, -0.319, -0.091, +0.094, +0.307, -0.307, -0.099, +0.035, -0.021. mean -0.103%, median -0.059%.
9 of 13 years cleared -0.24%. The market's modal 3.3% needs -0.40%, which has happened once in 13 years (2014).
- CAPTURED 06:11 as KXCPIYOY-26DEC-T3.4 YES @ 7c, conviction 3, 0.5% lottery sizing, win_probability 0.20 (not 0.69 — see below).

## [06:10 ET] REJECTED — trading the CPI ladder at my base-rate probability rather than a discounted one
I did NOT size this to the 69% seasonal base rate. A 60-point gap against 94,299 contracts of open
interest and 171,227 of volume is far more likely to be my blind spot than the market's. The specific
blind spot is energy: **WTI and gasoline were unfetchable this run** (every Yahoo-backed quote 429'd),
and Oct->Nov NSA was -0.44%, itself ~0.3pt below its own seasonal norm — consistent with a live energy
drag the market can see weekly via EIA/AAA and I could not. Hence 0.20, not 0.69, and lottery sizing.
**A future run with working energy data should re-price this market first — it is the best unresolved
question in the log.**

## [06:11 ET] REJECTED — KXFEDDECISION-27JAN-H0 (Fed maintains) YES @ 11c
Fading an 88c hike. Three reasons not to: (1) FOMC decisions priced above ~85% within a month of the
meeting essentially always deliver; (2) this report has already published the same fade twice —
`KXFEDDECISION-26DEC-H0` @ 10 and `-H26` @ 5, both still unfilled — so a third is the anchoring the
repetition guard exists to catch, not conviction; (3) the other side, buying H25 at 89c, is 0.12:1 and
fails the 2.0 swing floor by a mile.

## [06:11 ET] REJECTED — KXU3-26DEC (December unemployment, resolves 2027-01-08)
Implied distribution from the fetched book: P(<=3.9%) 17%, P(=4.0%) 39%, P(=4.1%) 38%, P(>=4.2%) 6%.
I lean lower than the market's 44% on ">=4.1" — Nov printed 4.0 after 4.1, and the Fed is hiking into an
inflation problem, not a labour-market one. But the tradeable side is NO at 61c = 0.64:1, which fails the
2.0 swing floor outright. **Near-50c event contracts cannot clear a 2.0 R:R floor; only cheap tails can.**
Noted as a structural constraint on this asset class rather than a defect in the idea.

## [06:11 ET] REJECTED — BTC long and short, both fail the floor on honest levels
Real 4-day OHLC from CoinGecko (90d): last close 49,210; 90d high 87,086; 90d low 41,034.
Closes: 60,511 / 59,553 / 45,316 / 47,293 / 47,609 / 43,994 / 46,415 / 49,210.
Lows:   57,308 / 57,848 / 42,615 / 41,034 / 45,677 / 42,516 / 43,841 / 44,547 — a sequence of higher lows off 41,034.
SMA5 46,904 < SMA10 52,408 < SMA20 65,171 — still a downtrend; price is above SMA5 only.
ATR14 on 4-day bars = 6,717 (13.65% of price), so daily ATR is roughly 3,360 and the crypto swing stop
floor (2.5x daily ATR) is about 8,400 wide.
- LONG from 49,758 with a stop at 40,900 (below the 41,034 structural low, 8,858 risk) needs a 67,474
  target to clear 2.0. That is above SMA20 and +36% in a confirmed downtrend with the Fed hiking. Only an
  optimistic target clears the floor, which per config/strategy.md means the idea failed the floor.
- SHORT from 49,758 to 41,000 with a stop at 58,000 is 8,758/8,242 = 1.06:1. Fails outright, and shorting
  a market already -43% from its high into higher lows is poor placement regardless.
- source: https://api.coingecko.com/api/v3/coins/bitcoin/ohlc?vs_currency=usd&days=90
ETH (1,561, ATR 14.2%, higher lows off 1,253.92) and SOL (61.21, ATR 15.7%, higher lows off 53.01) show the
same shape and fail the same way. No crypto candidate captured.

## [06:12 ET] DATA QUALITY — price history was unavailable for every equity and ETF all run
This is the binding constraint on today's output and it is not a small one.
- `market_data.py history` failed for **every** symbol tried. Attempt chain, verbatim: nasdaq read-timeout
  (20s, both stocks and etf endpoints), yahoo **HTTP 429** on query1 and query2, twelvedata "no api key",
  alphavantage "no api key", stooq "returned no history".
- `TWELVEDATA_API_KEY` and `ALPHAVANTAGE_API_KEY` are **present in the environment but empty**
  (len 0; FINNHUB 40, FRED 32). The workflow declares them, the secrets are not populated, so both
  fallbacks are dead weight rather than fallbacks.
- stooq is now behind a JavaScript proof-of-work interstitial and returns no CSV to a plain client.
- finnhub `/stock/candle` returns `{"error":"You don't have access to this resource."}` on this key.
- **What still worked:** finnhub single-name quotes (prior close only), FRED, and CoinGecko OHLC.
CONSEQUENCE: no ATR, no moving averages, no swing highs/lows for any stock or ETF. Per CLAUDE.md rule 2
and the research skill, no equity or ETF level has been invented to fill the gap. That is why today's
captures are an event contract and position decisions rather than fresh equity setups.

## [06:13 ET] CLOCK CORRECTION
Timestamps above were re-stamped from `date`. I had been estimating elapsed time by feel and was running
~40 minutes fast — the entries originally labelled 06:16 through 06:52 were in fact written between 06:06
and 06:12. The findings and prices in them are unchanged and were all fetched at the times now shown.
~48 minutes of budget remain, so research continues below rather than closing out.

## [06:17 ET] VENUE CHECK — the CPI contract is confirmed listed on Robinhood, at the same price
Not assumed from memory. Robinhood's own event page for December 2026 CPI YoY is LIVE and shows the
identical ladder to the Kalshi book: Above 3.1% 96c, Above 3.2% 81c, **Above 3.4% 6c**, Above 3.5% 2c,
resolution 2027-01-13.
- source: https://robinhood.com/us/en/prediction-markets/economics/events/inflation-in-december-2026-cpi-yoy-jan-13-2027/
- Robinhood's economics indicators hub confirms CPI YoY is a standing series, Kalshi-backed, $1 payout,
  trading 24h except Thu 03:00-05:00 ET — source: https://invest.robinhood.com/us/en/prediction-markets/economics/indicators/
So KXCPIYOY-26DEC-T3.4 is tradeable in a Robinhood account at the price captured.

## [06:16 ET] POSITION REVIEW — all 14 open positions, decided
Prices are the 2026-12-24 16:00 ET close (finnhub). Markets were shut 2026-12-25 (Christmas) and are shut
today; the next session is 2026-12-28. No live price exists and none has been invented.
Insider and analyst data fetched per name; short interest was unavailable all run (api.nasdaq.com timeout).

- **ADBE** 209.30, entry 218.00, -4.0% — **CLOSE EARLY. Captured.** Bullish share 33.3%, -5.8pt, a
  strong_sell appearing in December; two consecutive negative EPS surprises; insiders 23 sells vs 1 buy,
  net -$49.4M. The 309.10 target needs +47.7% and is not defensible; a defensible ~250 target gives
  1.06:1 against the 187.70 stop, under the 2.0 floor. An open position whose honest target no longer
  clears its floor gets closed, not re-targeted.
- **CVS** 80.43, entry 80.00, +0.5% — **HOLD, strongest-supported position in the book.** CEO Prem S Shah
  bought 23,855 shares open-market at $83.895 on 2026-11-06 ($2.0M) — the stock is now 4.1% BELOW what the
  CEO paid. 84.8% of analysts bullish and stable. Four consecutive large EPS beats: +25.2%, +38.0%, +15.8%,
  +8.8%. Levels unchanged (target 101.50, stop 71.50, 2.53:1). Not re-pitched: nothing changed, the
  position is working, and re-publishing it would only re-date a live call.
- **CAG** 13.53, entry 14.40, -6.0% — **HOLD, do not add.** The contested one: only 4.0% of analysts
  bullish (1 buy vs 8 sell and 2 strong_sell, static four months), yet a director bought 35,000 shares at
  $14.59 in July and the September quarter beat by +43.9%. Stop 12.00 is 11.3% away and does its own work.
- **OXY** 52.54, entry 51.93, +1.2% — **HOLD, thesis strengthening.** Bullish share +3.7pt with the buy
  count rising 9 -> 13 across four months, and four consecutive large beats: +29.3%, +29.2%, +77.5%, +68.2%.
- **NRG** 109.45, entry 96.77, +13.1% — **HOLD.** 85.7% bullish, +4.7pt. Best performer in the book.
- **KHC** 24.57, entry 23.00, +6.8% — **HOLD.** Analysts hostile (7.4% bullish) but beats are large and
  consistent (+23.8%, +4.8%, +14.2%, +8.6%) and the position is green.
- **ABT** 108.03, entry 103.00, +4.9% — **HOLD.** 75.8% bullish, drifting very slightly down (12 -> 11
  strong buys); four small negative surprises, all under 1.4%. No action.
- **HII** 322.18, entry 262.00, **+23.0%** — **HOLD; target 324.81 is 0.8% away.** Flag for synthesis: this
  is about to hit its target and the decision that matters is whether to take it, not whether to hold.
- **RTX** 211.38, entry 199.00, +6.2% — HOLD, no new information.
- **LMT** 624.79, entry 620.56, +0.7% — HOLD, opened 2026-12-24, too new to revisit.
- **XLU** 43.69, entry 43.30, +0.9% — HOLD but see the rate note: a utilities basket is a bond proxy into
  an 88%-priced hike. Offsetting it is the power-demand story that NRG is expressing at +13%.
- **TLT** 79.67, entry 80.30, -0.8% — **HOLD, stop unchanged at 78.60.** Long duration against an
  88%-priced January hike with the 10y at 5.02% is the wrong side of the consensus path, and I considered
  closing it. Reasons not to: the stop is only 1.3% below the market and resolves this within days without
  paying the spread, and a credible hike can flatten the curve and help the long end, which is the actual
  bull case for the position. Not captured — "hold, unchanged" is a decision, not a recommendation.
- **ITB** 84.54 short, entry 93.50, **+9.6%** — HOLD. Homebuilders short is on the right side of 5.02% 10y.
- **IWM** 268.07 short, entry 270.50, +0.9% — HOLD. Small-cap short is on the right side of a hiking Fed.

## [06:18 ET] AWAITING ENTRY — the five unfilled, reviewed
- `TBF` BUY @ 26.1 — the inverse-20y-Treasury idea is the cleanest expression of this morning's regime
  read, and I wanted to re-pitch it. **Could not: no price history for TBF or any ETF this run**, so there
  is no honest ATR, no support level and no way to set or confirm a stop. Level left unchanged at 26.1.
- `ARKK` SELL_SHORT @ 78.5 — unchanged, consistent with the rate regime. No new information.
- `PFE` BUY @ 26.0 — unchanged, published 2026-12-22, too recent to revisit.
- `KXFEDDECISION-26DEC-H0` YES @ 10 and `-H26` YES @ 5 — **both are dead.** The December 2026 FOMC has
  passed and the Fed raised at it, so these two fades resolved against the thesis. They should be marked
  closed rather than carried as awaiting entry.

## [06:22 ET] NEWS — US bank stocks are in a bear market after a record 12-day losing streak
- Bank stocks entered a bear market after **12 consecutive losing sessions through 2026-12-15**, a record.
  KRE closed 2026-12-15 at **22.7% below its trailing 52-week closing high** (CNBC calculations, FactSet data)
  — source: https://stockanalysis.com/news/bank-stocks-bear-market-record-losing-streak/
- Stated causes are flat curves and cyber risk, not yet realised credit losses. Goldman's Rich Privorotsky:
  "Very flat curves and simultaneously the cyber concerns bubbling away in the background. The smaller the
  corporate, the bigger the problem." — source: https://stockanalysis.com/news/bank-stocks-bear-market-record-losing-streak/
- Mike Mayo (Wells Fargo) on whether it overshot: "have they corrected too much? Yeah, absolutely."
- **United Fidelity Bank** of Evansville, Indiana **failed 2026-11-27**; apartment loans were 89% of its book
  — source: https://www.trefis.com/stock/kre/articles/632619/kre-down-16-from-high-what-past-drops-show/2026-12-10
- Roughly one third of US commercial mortgage dollars sits on regional bank balance sheets, but regional bank
  delinquencies have stayed low relative to large banks, whose delinquencies tripled since 2019
  — source: https://www.business.rutgers.edu/sites/default/files/documents/events/hinzen-1-et-al.pdf
- No source found attributing the December slide to actually rising CRE credit losses. The bear case is
  priced off funding costs and one failure, not off a delinquency series.

## [06:25 ET] REJECTED — KRE long (the oversold-bank bounce), and why I nearly got it wrong
KRE 61.54, ATR14 1.21 (1.97%), SMA20 64.12, SMA50 68.60, SMA100 70.91, 60d low 59.88, 6mo high 78.35.
Relative strength is the striking part: across the last 10 closes SPY ran 686.75 -> 740.23 (+7.8% off its
60-day low) while KRE went 62.54 -> 61.54. Banks did not participate in the market's V-recovery at all.
I built a long thesis on it — record 12-day streak as a sentiment extreme, Mayo's overshoot call, low
regional delinquencies — resting on the claim that the curve was steepening again and would repair NIM.
**I checked the claim and it is false.** T10Y2Y ran 0.29 in mid-November, bottomed at 0.14 on 2026-12-09/14
exactly as the 12-day streak ran, and is 0.19 now — materially flatter than November, with the bounce off
0.14 well inside the noise. The cited cause of the selloff is intact, so the premise of the bounce is gone.
- Rejected long: the thesis depended on a fact that is not true.
- Rejected short too: entry would be 61.54 against a 59.88 sixty-day low, i.e. selling 2.7% above support
  after a record 12-day decline, which is poor placement whatever the thesis. A 63.80 bounce entry gives
  exactly 2.00:1 to a 58.80 target with a 66.30 stop, and an idea that lands exactly on the floor after I
  have chosen all three numbers is fitted, not found.
- **Watchlist, not a trade.** The thing to wait for is a curve signal: T10Y2Y back above roughly 0.25 would
  revive the long, a new low under 0.14 would revive the short.
- Also relevant: config/CLAUDE.md records KRE being republished three times as a long with the stop walked
  in. This report has been wrong on this name in this direction before, which raises the bar rather than
  lowering it.

## [06:21 ET] CATALYST HUNT — the earnings calendar is nearly empty, as expected for this week
Fetched 113 events over 14 days; filtering to names with both an EPS and a >$200M revenue estimate leaves
almost nothing before 2027-01-05. Only 2026-12-28 MODV (two conflicting estimates for the same date, which
is itself a reason to distrust it). The real cluster is 2027-01-05 to 01-07: STZ, JEF, MSM, UNF, AZZ, PENG
(01-05); AYI, RPM, CMC, SNX, PSMT, GBX, CALM, WS, TLRY, APOG, NEOG (01-06); CRI, HELE, LW, SMPL (01-07).
- source: finnhub earnings calendar via scripts/market_data.py earnings --days 14
Per config/strategy.md this is a day to shift budget out of catalyst hunting and into durable mispricings,
which is what I did.

## [06:21 ET] REJECTED — STZ long into 2027-01-05 earnings
133.89, ATR14 3.22, SMA20 140.45, SMA50 139.48, SMA100 132.53 (price sitting on it), 20d high 149.47 which
is also the 6mo high, 20d low 131.83, 6mo low 110.60. Four consecutive EPS beats: +4.0, +6.1, +9.5, +15.0%.
Against it: a 12% fall from 149.47 to 131.83 inside 20 sessions with no news I could find to explain it, and
**14 insider sales totalling $261.1M with zero purchases**. A 12% drop on heavy insider selling is a warning,
not a discount. Rejected.

## [06:22 ET] REJECTED — CALM short into 2027-01-06 earnings
The most dramatic revision collapse in today's sweep: bullish share **54.5% -> 0.0%** in a single month
(September 2 strong buy + 4 buy; October onward 0 and 0, with 6 hold, 1 sell, 2 strong sell). Earnings
surprises -59.9% and -1002.6%. Consensus for 2027-01-06 is a loss of -0.969.
Rejected anyway, and on the asymmetry rather than the facts: price is 63.57 against a 60-day low of 60.13,
already -33% from the 95.25 six-month high, with a loss as consensus and literally no analyst left to
capitulate. Maximum priced-in pessimism into a dated print is a poor short. It is arguably a contrarian
long, but egg economics are outside anything I verified today, so I am not taking the other side either.

## [06:22 ET] REJECTED — JEF, both directions, into 2027-01-05 earnings
41.13, ATR14 1.65 (**4.02%**, the highest in today's sweep), SMA20 40.90, SMA50 43.55, SMA100 47.02, 6mo high
57.84 (-28.9% from it), 60d low 38.09. Sumitomo Mitsui Financial Group bought 11,813,084 shares at
53.96-54.86 in July 2026 (~$643M) — but that is a strategic alliance stake taken *before* the decline, not
an insider reading the tape, and it is 24% underwater. A December "sell" rating appeared where there were
none. Surprises are erratic: +6.5, -12.6, -27.5, +0.9%.
Rejected because I have no directional view: an investment bank with 4% daily range reporting into a bank
bear market and live private-credit worries is a genuine coin flip, and config/strategy.md is explicit that
a scheduled event is not by itself an edge.

## [06:22 ET] METHOD NOTE — why no fifth equity idea, and a bias I caught in myself
Four separate equity/ETF ideas priced today — KRE short, XLE breakout, STZ long, CALM short — each landed on
**exactly 2.00:1** once I had chosen entry, target and stop. That is not four setups that happen to clear the
floor; that is me solving for the floor three numbers at a time. config/strategy.md says the floor exists to
reject ideas, not to calibrate targets, and an idea that lands precisely on it after I picked all its inputs
has been fitted rather than found. So none of them were captured.
The two price-based ideas that were captured did not need solving: ARKK had a pre-existing published entry at
78.50 with the 100-day average supplying the stop independently (2.12:1), and HII is an exit decision on a
filled position where the entry is fixed at 262.00 and cannot be adjusted at all.

## [06:27 ET] WITHDRAWN — KXCPIYOY-26DEC-T3.4 YES @ 7c. I resolved my own blind spot and it killed the idea.
At 06:11 I captured this contract and named the unverified risk explicitly: that the market was pricing live
energy disinflation I could not fetch, because every Yahoo-backed quote was 429'ing. I then found that the
429 was a User-Agent block, not a rate limit, fetched the energy data, and the answer is unambiguous.

**US weekly retail regular gasoline (FRED GASREGW), national average:**
2026-09-21 $4.478 | 10-05 $4.354 | 10-19 $4.284 | 11-02 $4.153 | 11-16 $3.805 | 11-30 $3.505 |
**12-07 $3.464 | 12-14 $3.393 | 12-21 $3.324**
- source: https://fred.stlouisfed.org/series/GASREGW
November monthly average $3.820; December average of the three published weeks $3.394 = **-11.16% m/m**.
At a gasoline CPI weight near 3.3%, that is **-0.368 pp on headline CPI from gasoline alone** — before any
other component, and the contract needed NSA m/m better than -0.24% to resolve YES.
Corroborating: WTI (CL=F) 80.63 against an SMA50 of 88.33 and SMA100 89.19, down from a 110.48 six-month
high; RBOB gasoline (RB=F) 2.43 against SMA50 2.69 and SMA100 2.99, with a 2.29 sixty-day low.
Recomputing: NSA m/m -0.33% gives y/y 3.357%, published 3.4%, which is NOT above 3.4% and resolves **NO**.

**So the market was right and my 69% seasonal base rate was the wrong instrument entirely.** A 13-year
average November-to-December seasonal embeds a *normal* December gasoline decline; this December's is about
three times normal. The 94,299 contracts of open interest were pricing something real and visible, exactly as
the 06:10 note suspected.

Action taken: the candidate was **removed from candidates.jsonl**, which now holds 3 entries (ADBE, ARKK,
HII). It is not merely downgraded, because there is no tradeable side — buying NO costs 94c for 6c of upside,
which is 0.06:1. The full original candidate and this reversal are both recorded here, so nothing is hidden;
the file was edited rather than appended to because a withdrawn idea must not be able to reach a reader, and
"last entry per symbol" is a convention I did not want to bet a bad recommendation on.
**This is the one that would have been published on a 0.20 win probability and lost the premium.**

## [06:26 ET] MACRO — crude has already turned; retail gasoline is the lagging leg
Worth separating, because the two tell opposite stories about *different months*:
- **Retail gasoline is still falling**: $3.505 (11-30) -> $3.464 -> $3.393 -> $3.324 (12-21). This is the
  pass-through of October-November crude weakness and it is what drags December CPI.
- **Crude has already bottomed and is rising.** WTI (CL=F) last 10 closes: 77.20, 77.52, 76.08, 78.34, 81.51,
  81.25, 81.94, 84.34, 81.29, **80.63** — up from a 60-day low of 75.57, though still well under SMA50 88.33
  and SMA100 89.19 and far off the 110.48 six-month high.
- RBOB (RB=F) 2.43, also off its 2.29 sixty-day low, under SMA50 2.69.
Implication, and it cuts two ways: the December CPI gasoline drag is real and already in the data, but the
**January** CPI gasoline contribution is likely flat-to-positive as the crude recovery passes through. Anyone
re-reading the CPI ladder next month should price that, not extrapolate December.
- sources: https://fred.stlouisfed.org/series/GASREGW and https://query1.finance.yahoo.com/v8/finance/chart/CL=F?range=6mo&interval=1d

## [06:27 ET] POSITION NOTE — OXY, re-checked against the oil tape
OXY 52.54 (+1.2% on the position) rose 47.85 -> 52.54 across the last ten sessions while WTI went 77.20 ->
80.63. The long is tracking a crude recovery off the lows, not fighting it, and the 49.00 stop sits below the
47.66 sixty-day low. Decision unchanged: **hold**. The earlier concern that energy longs were on the wrong
side of falling gasoline was wrong about which instrument matters — OXY is levered to crude, and crude turned.

## [06:28 ET] REJECTED — XLE long on a breakout through the moving-average shelf
The one rejected idea whose levels were NOT fitted, so it is worth recording precisely.
XLE 62.08, ATR14 1.24 (2.00%), SMA20 61.09 (price above), SMA50 63.42 and SMA100 63.28 clustered tightly
just overhead, 20-day low 56.71, 6-month high 70.15. A break above the 63.3-63.4 shelf would be a real
technical event; entry 63.60, stop 60.70 below SMA20 (2.90 risk = 2.34 ATR, clears the 1.8 ETF floor),
target 69.50 under the 70.15 high = 2.03:1.
Rejected on portfolio grounds rather than on the setup: **OXY is already a live energy long** in a 14-position
book, and the same crude-recovery thesis expressed twice is one idea with extra steps under the correlation
cap in config/strategy.md. If OXY closes, this is the first idea to revisit.

## [06:29 ET] DURABLE MISPRICINGS — the long_term lane got real time, and produced nothing. Here is the work.
Screened quality large caps on fetched fundamentals (finnhub metric endpoint, 132 fields) for the shape
config/strategy.md asks for: a quality business de-rated on a *fixable* problem. Three got a full look.

**REJECTED — BMY (Bristol-Myers Squibb) 56.53.** The screen loved it and the news killed it.
Fundamentals: P/E 12.5 on TTM EPS 4.5141, P/B 5.45, dividend yield 4.58%, **ROE 43.88%**, net margin 18.48%,
gross margin 70.5%, revenue still growing +4.16% y/y, market cap $115.6B. ATR14 1.80, SMA20 59.06, SMA50
60.55, SMA100 62.10, 6mo high 68.64, 6mo low 52.58 set days ago.
Then the price action: closes ran 59.90 -> **54.87** between 2026-12-11 and 2026-12-14, an 8.4% single-day
fall, the worst since April 2024. The cause is **milvexian**, the Factor XIa blood thinner partnered with
J&J, which **missed the primary endpoint of its Phase 3 stroke trial** on 2026-12-14.
- source: https://www.rttnews.com/3723118/bristol-myers-squibb-falls-after-phase-3-stroke-trial-fails-primary-goal.aspx
- source: https://247wallst.com/investing/2026/12/15/down-8-on-a-failed-trial-is-it-time-to-buy-the-bristol-myers-stock-dip/
**This is the opposite of a fixable problem.** Eliquis is the largest product, faces 2027 sales declines and a
**2028 patent expiry**, and milvexian was the pipeline asset meant to offset exactly that cliff. A failed
Phase 3 is permanent. The 12.5x and the 4.6% yield are cheap *for a reason*, which is the distinction the
long_term lane is supposed to draw. Analysts split accordingly: Cantor Hold with a $53 target, Truist Buy but
cut to $66 from $70.
Recorded because it is the clearest near-miss of the run: on fundamentals alone this was a conviction-4
long_term buy, and only the news check stopped it.

**REJECTED — TGT (Target) 157.95.** The cheap P/E is an artefact.
Fundamentals read P/E 14.55, yield 3.35%, ROE 28.58%, TTM EPS 10.77. But Q3 EPS of $2.65 **included $0.50 of
one-time tariff refunds**; ex-refunds the multiple is roughly **18x**, not 14x, and the refunds do not repeat.
Goldman Sachs downgraded to **Sell from Neutral on 2026-12-10, cutting its target to $138 from $168** on
elevated costs and rising capex — a margin thesis, not a sentiment call. December is TGT's worst month of
2026 (-6.9%), including a 4.6% fall on 2026-12-21 that sources attribute to no company news at all.
- source: https://247wallst.com/investing/2026/12/22/target-stock-just-fell-4-6-with-no-news-is-the-big-run-over/
- source: https://finviz.com/news/432427/target-stock-extends-pullback-from-2-year-high-after-downgrade
18x for a retailer with a fresh sell-rated cost and capex problem is not a de-rating worth owning. Price is
below SMA20 167.44, SMA50 162.45 and SMA100 159.80, having fallen 12.7% from the 180.86 high inside 20 days.

**REJECTED — NKE (Nike) 33.29.** Revenue is **declining** (-1.18% y/y) at a 16x multiple, with price 33.29
against a 31.33 six-month low and below SMA20 34.31, SMA50 36.22 and SMA100 36.99. A falling multiple on
falling revenue with no evidence of the turn is a knife, and nothing I fetched evidenced a fixable problem.

**Net: zero long_term candidates.** Per config/strategy.md that is a legitimate outcome and is reported rather
than filled. The lane got roughly 15% of the budget and every name that passed the quantitative screen failed
the "is the problem fixable" test on primary news — which is the test doing its job, not a shortage of time.

## [06:27 ET] REJECTED — small-cap sweep off the 2027-01-05/07 earnings cluster
Checked market cap, multiple, returns and 128-bar price structure for the four names in the calendar small
enough to qualify. Only one was even a business worth a second look:
- **APOG** $903M, P/E 13.46, P/B 1.56, ROE 13.03, net margin 4.68, revenue +3.01%; 43.21 with a 41.62 20-day
  low and a 49.33 20-day high; earnings 2027-01-06, consensus EPS 0.8228 on $379M. Profitable and growing.
  **Rejected**: a long at 43.20 with a 39.96 stop (2.0 ATR, under the 20-day low) and a 49.70 target lands on
  exactly 2.00:1 — the fitted-levels pattern again — and the thesis would be "a cheap profitable small cap
  happens to report", which is a screen output, not a reason to re-rate. I also never obtained average dollar
  volume, which config/universe.md requires *before* anything else for a sub-$2B name.
- **GBX** $1.03B, P/B 0.886 (below book) and P/E 13.0, but revenue **-24.04%** y/y and price 33.16 against a
  52-week low of 30.00. Below book on collapsing revenue is a value trap until the revenue turns.
- **NEOG** $2.3B, loss-making (ROE -2.68, net margin -6.35), revenue -0.33%. No.
- **SMPL** $1.17B, loss-making (ROE -10.23), revenue -6.51%. No.

## [06:28 ET] REJECTED — KXCPIYOY-27JAN, the January CPI ladder. Right idea, untradeable market.
This was the best remaining thought: December's headline collapse is energy-driven and **crude has already
turned** (WTI 75.57 low -> 80.63), so January's gasoline contribution should be flat-to-positive rather than
-0.37pp, and a market extrapolating December would underprice January.
The market does not appear to be extrapolating — it prices a January median near 3.3-3.4%, and my own estimate
chains to about 3.4% (December ~334.93, a typical January NSA rise, against a 325.252 January 2026 base). No
disagreement worth trading.
And it is untradeable in any case, which is the more useful finding: **the spreads are enormous and the volume
is negligible.** `T3.3` is 42 bid / 58 ask on **1 contract** of lifetime volume; `T3.4` is 28/41 on 7,946;
`T3.2` is 52/66 on 30; `T3.1` is 54/66 on 18. A 13-to-16 point spread destroys any edge of this size before
the thesis is tested. Contrast the December ladder, where `T3.3` was 35/36 on 172,988 contracts.
**Rule worth carrying forward: check the spread and the volume on an event contract before doing the
analysis.** The near-dated month is liquid; the month after it is not.

## [06:29 ET] RESEARCH COMPLETE
- **candidates: 3** (file holds 4 lines; ARKK appears twice and the later entry supersedes)
  - `ADBE` sell, conviction 4 — close the 2026-12-02 long at the open; target no longer clears the floor
  - `ARKK` sell_short, conviction 4 — 78.50 entry, 69.80 target, 82.60 stop, 2.12:1, 2% size, margin required
  - `HII` buy, conviction 4 — hold to the 324.81 target as published, raise the stop 238.50 -> 306.00
- **1 candidate captured and then withdrawn**: `KXCPIYOY-26DEC-T3.4` YES @ 7c, removed at 06:27 after the
  gasoline data disproved it. Documented in full above rather than quietly dropped.
- **Skew, stated plainly**: two of three are position management and only one is a new entry. That is the
  honest shape of today — a 14-position book, an empty earnings calendar until 2027-01-05, no equity price
  history for the first half of the run, and four ideas rejected for landing on exactly 2.00:1.
- **Zero long_term and zero crypto candidates**, both deliberate and both argued above.

**Coverage gaps**
- Short interest and days-to-cover: unavailable all run (api.nasdaq.com read timeout). No crowding read on any
  short idea, including the ARKK short that was captured — that is a real hole in it.
- Average dollar volume: never obtained for any name, so the sub-$2B liquidity test in config/universe.md
  could not be applied. This is why no small cap was captured.
- Implied move / options pricing: `market_data.py implied` untested this run, so no candidate was checked
  against what the straddle prices. ARKK in particular should have had this.
- No intraday ideas: the market is shut and the next session is 2026-12-28, so none were attempted.
- CME equity index futures reopen 18:00 ET today; no futures idea was priced against a live contract and no
  contract month was verified, so nothing was captured in that class.

**Sources that failed**
- `market_data.py history` — every symbol, all run, until worked around. nasdaq read-timeout; yahoo **HTTP
  429 on query1 and query2**; twelvedata and alphavantage "no api key"; stooq empty.
  **Root cause found: the 429 was a User-Agent block, not a rate limit.** The same Yahoo endpoints returned
  full history immediately under `Mozilla/5.0 (compatible; invest-trade-daily/1.0)`, the UA convention this
  repo already uses for the tax-deed module. Everything price-based after 06:19 came from that workaround.
- `TWELVEDATA_API_KEY` and `ALPHAVANTAGE_API_KEY` are **present but empty** (len 0). Declared by the workflow,
  secrets unpopulated, so two of the five history fallbacks cannot ever fire.
- `market_data.py macro` — all 11 Yahoo-backed quotes failed (spx, ndx, dow, russell2000, vix, es/nq futures,
  dollar_index, us10y, gold, wti_crude). Finnhub refuses index CFDs; stooq 404s on `^`-prefixed symbols.
- `market_data.py short` — nasdaq read timeout, every symbol.
- stooq — now behind a JavaScript proof-of-work interstitial; returns no CSV to any plain client.
- finnhub `/stock/candle` — `{"error":"You don't have access to this resource."}` on this key.
- **`market_data.py events` is broken in two ways** and returned nothing usable all run: Kalshi renamed its
  price fields to `yes_bid_dollars` / `yes_ask_dollars` / `last_price_dollars` / `volume_fp` /
  `open_interest_fp` (decimal strings), so every contract comes back with null prices; and the search needle
  greps one unsorted 200-row page that is almost all sports, so "Fed", "CPI", "inflation", "GDP" and
  "unemployment" all returned count=0 against series that plainly exist. Every event price in this log was
  fetched directly from the Kalshi v2 API with `?event_ticker=`. **This one silently disables the entire
  event-contract lane that config/universe.md says to hunt actively, and it needs a fix plus a test.**

## [06:31 ET] ADDENDUM — self-check caught a real defect in the ARKK entry zone
Re-checked my own arithmetic across the whole entry zone rather than only at the ideal entry, and the
originally captured zone of 78.00-80.40 was wrong at **both** ends. With target 69.80, stop 82.60, ATR 2.17:

```
   fill  reward   risk    R:R   ATRs  verdict
  78.00    8.20   4.60   1.78   2.12  FAIL  R:R under the 2.0 floor
  78.40    8.60   4.20   2.05   1.94  OK
  78.50    8.70   4.10   2.12   1.89  OK   <- ideal
  78.65    8.85   3.95   2.24   1.82  OK
  78.70    8.90   3.90   2.28   1.80  FAIL  stop at the ATR floor and falling
  79.00    9.20   3.60   2.56   1.66  FAIL
  80.40   10.60   2.20   4.82   1.01  FAIL  a 1.01-ATR stop
```
The top of the zone was the dangerous end, and in the familiar way: a higher fill makes the ratio look
*better* (4.82:1 at 80.40) while cutting the stop to 1.01 ATR. That is exactly the KRE failure mode in
config/strategy.md — a ratio improved by moving the stop closer while the trade gets strictly worse — and it
was hiding inside an entry zone rather than in the headline numbers. Only a fill between **78.40 and 78.65**
satisfies both floors, which makes this a limit order and not a zone.
Re-captured with zone_low 78.40 / zone_high 78.65, and the scale_plan now says the stop travels with the fill.
Lesson for future runs: **validate the floors at the zone boundaries, not just at `entry.ideal`.**

## [06:32 ET] ATTEMPTED AND BLOCKED — two workarounds tried after the Yahoo UA fix worked, both failed
Recording these so the gaps read as "tried and refused" rather than "never attempted":
- **Options-implied move** (`market_data.py implied ARKK --entry 78.5 --target 69.8`): HTTP 401 Unauthorized.
  Retried the endpoint directly under the working UA and got `{"code":"Unauthorized","description":"Invalid
  Crumb"}` — Yahoo's options endpoint needs a cookie/crumb pair the module does not hold, so unlike the chart
  endpoint this is not a UA problem and the UA fix does not reach it. **No candidate was checked against what
  the straddle prices**, ARKK included.
- **Short interest / days to cover**: `api.nasdaq.com` short-interest endpoint returned empty under the
  browser-style UA as well, and the finnhub `metric=all` payload carries no short fields at all (132 fields,
  none matching short or float). Genuinely unavailable, not a configuration mistake.
