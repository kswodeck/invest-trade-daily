# Research log — 2026-12-01

## [06:03 ET] MACRO — rates, crypto, data quality
- FRED 10y 4.94% (2026-11-27), 2y 4.69%, 10y-2y curve +0.19 (prev +0.25, flattening) — source: https://fred.stlouisfed.org/series/DGS10
- Fed funds effective 3.88% (2026-11-27) — source: https://fred.stlouisfed.org/series/DFF
- Unemployment 4.1% (Oct 2026, prev 4.2%) — source: https://fred.stlouisfed.org/series/UNRATE
- CPIAUCSL 337.476 (Oct 2026) vs 336.298 prior — source: https://fred.stlouisfed.org/series/CPIAUCSL
- TLT proxy quote 81.51 (+0.30%) via finnhub
- CRYPTO: BTC $61,256 (+2.7% 24h), ETH $1,710.64 (+2.79%), SOL $73.64 (+2.74%) — source: https://www.coingecko.com
  - NOTE: BTC at 61.2k is far below the 74,075 short entry published 2026-11-09 on /MBTZ6. Crypto has de-rated hard; a fresh short here is chasing.
- DATA QUALITY: Yahoo Finance returning HTTP 429 for ^GSPC/^NDX/^DJI/^RUT/^VIX/DX-Y/ES=F/NQ=F/GC=F/CL=F. No index or VIX level this run. Finnhub refuses CFD indices without subscription. Must set levels from finnhub single-name quotes + history where available.

## [06:08 ET] CALENDAR — dated earnings catalysts inside 10 sessions (finnhub, fetched)
Source: https://finnhub.io/api/v1/calendar/earnings (via scripts/market_data.py earnings --days 12)
- Dec 1 amc: MRVL, NTAP, OKTA, CRWD; bmo CPRT, NIO; PVH
- Dec 2 amc: CRM, SNOW, AEO, FIVE, COO; bmo SIG, DCI, CBRL, VFS; ZS
- Dec 3 bmo: KR (rev est 35.6B), DG (11.5B), HRL (3.17B), SAIC, BF.B, HOV; amc ULTA, VEEV, DOCU; M
- Dec 7 amc: TOL; ASO, CAL, MOMO
- Dec 8 amc: SNPS; AZO, CASY, UNFI, CNM, WOOF, GIII
- Dec 9 amc: AVGO (35.6B), ADBE, **LULU (2.36B)**; CHWY, CPB, THO, RH, KFY
- Dec 10: COST, JBL, CIEN, BIRK
KEY: LULU (open position) reports Dec 9 amc. Staples read-through cluster Dec 3 (KR/HRL) and Dec 9 (CPB) bears on open KHC/CAG.

## [06:08 ET] TAPE — Nov 30 was a sharp risk-off day in staples and discretionary
Closes 2026-11-30 (nasdaq history via market_data.py) vs 2026-11-27:
- DKS 164.41 -> 150.55 (-8.4%), ATR14 10.71 (7.1%)
- LULU 108.01 -> 101.06 (-6.4%) on 4.13M shares vs 1.38M Fri; ATR14 4.68 (4.6%); SMA50 102.24, SMA20 107.28, SMA200 126.26
- KHC 26.49 -> 25.35 (-4.3%) on 21.95M vs 8.5M; ATR14 0.75
- CAG 15.52 -> 14.79 (-4.7%) on 15.48M vs 3.88M; ATR14 0.54
NOTE: prior_context "Last" column was stale (pre-Nov-30). All levels below use Nov 30 closes.

## [06:12 ET] MACRO — REGIME: THE FED IS HIKING. This reframes the whole book.
Kalshi market prices, fetched 2026-12-01 ~11:10Z (prices in cents = implied probability).
Source: https://api.elections.kalshi.com/trade-api/v2/markets/KXFEDDECISION-26DEC-H25
- **Dec 9 2026 FOMC (resolves 2026-12-09 13:59 ET): HIKE 25bp = 94c bid / 95c ask**, last 94. OI 3.82M, 24h vol 228k.
- Fed maintains rate = 2/3c (prev 4c). Cut 25bp = 0/1c. Hike >25bp = 3/4c (OI 5.24M).
- KXFED-26DEC-T4.00 "target above 4.00%" = 97/98c; T4.25 "above 4.25%" = 3/4c.
  => market is pricing the funds target moving to exactly 4.00-4.25% on Dec 9.
- **Jan 27 2027 FOMC: Hike 25bp = 54/55c, maintain = 41/43c**, cut 25bp = 2/3c. (Lower OI: 131k/92k.)
- Mar 17 2027: Hike 25bp = 52/56c, maintain = 40/41c.
- Context from FRED: fed funds effective 3.88%, 2y 4.69%, 10y 4.94%. The 2y sits ~56bp ABOVE the
  post-December effective rate (~4.13%), i.e. the rates market prices more than one further hike.

## [06:13 ET] MACRO — inflation is the reason, and there is a dated print
Source: https://api.elections.kalshi.com/trade-api/v2/markets/KXCPIYOY-26NOV-T3.6
- **November CPI releases 2026-12-10 08:30 ET** (Kalshi close 13:29Z).
- Implied YoY distribution: >3.4% = 97c, >3.6% = 68/71c (last 69, prev 72), >3.8% = 3/4c, >3.9% = 0/1c.
  => consensus Nov CPI YoY ~3.7%; P(3.5-3.6%) ~28%, P(3.7%) ~66%, P(>=3.8%) ~3%.
- Kalshi lists KXCPIYOY strikes up to 5.0% for Dec — the strike ladder itself says this is a
  high-inflation regime, not a 2% one.
- FRED: unemployment 4.1% Oct (prev 4.2%, i.e. FALLING). Hot inflation + falling unemployment
  = the Fed has cover to keep hiking. That is the single most important fact in this report.

## [06:13 ET] IMPLICATIONS for the existing 17-position book
The book is long bond proxies and defensives, which is the wrong side of a hiking Fed:
- TLT (long, 5x published) and XLU (long) are direct duration/rate-sensitive longs.
- PFE, VZ, KHC, CAG, XLV, ABT, CVS are bond-proxy defensives.
- IWM SHORT is the one position squarely ON the right side: small caps carry floating-rate debt
  and are the most rate-sensitive equity cohort.

## [06:17 ET] REJECTED — XHB/ITB short into Dec 9 FOMC — shorting relative strength
Thesis was: builders rallied 8% off the Nov 20 low into a 94%-priced hike; short the failure at the
200-day. Falsified on the positioning check before capture:
- XHB vs SPY: +6.2% (1m), +4.39% (3m), +2.92% (6m) — "outperforming SPY on 1m/3m/6m"
  source: scripts/market_data.py relstrength XHB --peer SPY (computed from nasdaq history)
- XHB 102.75, SMA20 102.16, SMA50 98.95, SMA200 103.96, ATR14 2.81 (2.73%)
- ITB 96.26 is ABOVE its SMA200 (94.90) — not a downtrend at all.
Conclusion: the group is leadership, already de-rated (LEN -33.7% off its high), and the hike is
telegraphed. Shorting an outperformer on a macro overlay is the mistake, not the trade.

## [06:17 ET] MACRO — the broad tape is already in a drawdown
From the same relstrength call: **SPY -4.74% (1m), -4.45% (3m), -3.38% (6m)**. So the hiking
regime is not a surprise waiting to happen; equities have been de-rating for six months.
That matters: "short everything because the Fed hikes" is a trade the tape has already made.

## [06:18 ET] LEVELS — GLD: the de-rate already happened
GLD 332.15, ATR14 8.69 (2.62%), SMA20 351.15, SMA50 368.38, SMA200 402.59, 200d high 492.15,
low 313.96 — **-32.5% off the high**. Prior GLD SELL @ 406.77 (published 2026-10-25) never filled;
directionally right, entry unreachable. A fresh short at 332 after a 32% decline and a bounce off
313.96 is chasing a crowded move. NOT capturing. Logged so synthesis does not re-litigate it.

## [06:11 ET] MACRO — sector relative strength: there is exactly one thing happening
scripts/market_data.py relstrength <SYM> --peer SPY (computed from nasdaq history), fetched 06:10 ET.
Columns: vs SPY 1m / 3m / 6m, then absolute 1m / 6m.
- XLC  +12.69 / +2.48  / -2.11  | abs  +7.95 / -5.49
- XLY   +8.26 / +7.62  / +5.16  | abs  +3.52 / +1.78
- XLP   +8.18 / +11.78 / +14.57 | abs  +3.44 / +11.19
- XLRE  +6.20 / +3.50  / +4.35  | abs  +1.46 / +0.97
- XLU   +5.71 / +7.60  / +4.45  | abs  +0.97 / +1.07
- XLF   +4.62 / +2.99  / +13.96 | abs  -0.12 / +10.58
- XLV   +4.34 / +11.93 / +27.37 | abs  -0.40 / +23.99
- XLB   +3.43 / +2.84  / +5.19  | abs  -1.31 / +1.81
- XLI   +2.87 / -0.22  / +0.22  | abs  -1.87 / -3.16
- XLE   -4.71 / +1.73  / +11.97 | abs  -9.45 / +8.59
- XLK   -9.51 / -8.77  / -13.94 | abs -14.25 / -17.32
READ: ten of eleven sectors beat SPY because XLK's weight *is* SPY's drawdown. The regime is a
tech/long-duration-equity unwind (XLK -17.3% over six months) plus a hiking Fed, with staples,
healthcare, discretionary and financials absorbing the money. XLE is the only other sector losing
to SPY over 1m (-9.45% absolute), so energy has rolled over recently despite +8.6% over 6m.

## [06:20 ET] NEWS — Black Friday 2026 was strong in nominal terms; the Nov 30 consumer selloff was NOT a demand print
- Mastercard SpendingPulse: US Black Friday retail sales ex-auto/gas **+5.8% YoY**; e-commerce +13.4%,
  in-store +3.8% (best in-store Black Friday since 2022); electronics/software +7.9%.
  source: https://www.mastercard.com/us/en/news-and-trends/press/2026/november/black-friday-2026-retail-sales.html
- Adobe: record **$13.1B online, +11.1% YoY**. Salesforce: $82.7B globally, +5%.
  source: https://stockanalysis.com/news/black-friday-spending-rises-2026/
- PassBy: ~930M US store visits, **-2.2%** foot traffic — spend per visit up, traffic down.
- Caveat that matters: Mastercard attributes 2.8 of its forecast 5.5pt holiday growth to **price**,
  against 3.8% CPI. Real unit growth is roughly flat; nominal revenue growth is not.
- Cyber Monday (Nov 30) Adobe partial: $8.7B through 17:00 ET, +8.7% YoY; full-day forecast
  $15.2-15.7B. source: https://us.fashionnetwork.com/news/Cyber-monday-sales-reach-up-to-15-6-billion-in-us-despite-inflation-woes-buoyed-by-new-gadgets,1889526.html

## [06:20 ET] TAPE — what Nov 30 actually was: consumer sold, AI hardware bought
Closes Nov 27 -> Nov 30 (nasdaq history):
- SOLD: DKS -8.4%, LULU -6.4%, ASO -5.5%, CAG -4.7%, KHC -4.3%, LEN -4.4%, CASY -4.0%, CAL -4.0%,
  AZO -3.9%, KR -3.3%, TOL -3.0%, ITB -2.5%, CHWY -2.1%, XHB -1.7%, COST -1.6%, XLU -0.4%
- BOUGHT: CIEN +7.7%, AVGO +3.8%, MRVL +3.1%, SNPS +1.7%, XLK +1.1%, XLE +0.9%, ULTA +1.1%, TLT +0.3%
- ADBE -3.6% is the exception on the tech side.
READ: with Black Friday data **good**, a 3-8% single-day markdown across the entire consumer complex
is not a demand print. It is the unwind of the crowded six-month long (staples/healthcare/retail,
XLP +14.6% and XLV +27.4% vs SPY over 6m) to fund the wrecked AI complex (XLK -17.3%, MRVL -56%,
CIEN -57%, AVGO -34%). That is a direct risk to this book, which is long nine defensives.

## [06:20 ET] LEVELS — the AI complex is too volatile for this framework before a print
- XLK  161.85 | ATR14 7.29 = **4.51%/day** | SMA20 165.57 SMA50 181.77 SMA200 171.74 | -20.4% off 203.25
- AVGO 324.30 | ATR14 21.61 = **6.66%/day** | SMA50 339.19 SMA200 367.12 | -34.5% off 495.00 | earns Dec 9 amc
- MRVL 144.93 | ATR14 14.51 = **10.01%/day** | SMA50 211.02 SMA200 190.04 | -56.1% off 329.88 | earns Dec 1 amc (TODAY)
- CIEN 276.41 | ATR14 24.72 = **8.94%/day** | SMA50 327.13 SMA200 405.70 | -56.6% off 637.51 | earns Dec 10 bmo
- ADBE 226.43 | ATR14 8.44 = 3.73%/day | SMA50 241.23 SMA200 245.52 | -23.1% off 294.53 | earns Dec 9 amc
- SNPS 427.39 | ATR14 19.55 = 4.57%/day | SMA50 452.46 SMA200 440.57 | -20.8% off 539.48 | earns Dec 8 amc
REJECTED as a class, pre-print: a 2.0 ATR swing stop on MRVL is 20% wide and the 2.0 R:R target is
then 40% away. On AVGO it is 13% and 27%. Those are not trades, they are coin flips with a stop
attached. Any AI-complex idea must be taken AFTER the print, or not at all.

## [06:26 ET] DATA QUALITY — two sources are down this run
- `market_data.py implied <SYM>` fails: Yahoo options returns HTTP 401 Unauthorized. **No
  options-implied move for any idea today**, so no idea can be checked against what the straddle
  prices. Stated here so synthesis reports it rather than implying the check was made.
- `market_data.py short <SYM>` fails: api.nasdaq.com read timeout (20s) on LULU and AZO, retried.
  **No short interest or days-to-cover for any name today.**
- `macro` index/VIX/futures legs fail: Yahoo HTTP 429, finnhub refuses CFD indices. No SPX, NDX,
  RUT, VIX, DXY, ES, NQ, GC or CL level this run. Sector and single-name data (nasdaq, finnhub,
  coingecko, FRED, Kalshi, SEC) all work.
- Consequence: no index-futures idea (/MES, /MNQ, /M2K) is possible today — I will not state a
  futures level I could not fetch.

## [06:27 ET] POSITION UPDATE — LULU — opened 2026-11-25 @ 106.05, now 101.06 (-4.7%)
- decision: **HOLD to existing levels, do NOT add, do not amend.** No candidate captured.
- Q3 earnings **Dec 9 amc** (eps est 1.126, rev est 2.36B) — fetched calendar.
- Price 101.06 broke the SMA50 (102.24) and closed at the session low on 4.13M shares vs 1.38M
  Friday. Support shelf 101.00 / 101.55 / 102.20 (Nov 30 / Nov 23 / Nov 20 lows). SMA200 126.26 —
  which is where the published 127.15 target sits, so the target is a real level, not a round number.
- Positioning cuts both ways and is NOT counted as confirmation: analysts 4.8% bullish
  (1 strong buy, 1 buy, 31 hold, 6 sell, 3 strong sell), revision direction **deteriorating**
  (strong_sell 2 -> 3 during November). Against that, exactly one insider transaction in six months
  and it is a buy: director Charles V Bergh, 4,275 sh @ $117.05 ($500k) on 2026-06-15, and zero sells.
  Surprise record +12.5%, -1.5%, +2.8%.
- why no amendment: at the published levels (entry 106.05, stop 95.50, target 127.15) R:R is exactly
  2.00 and the stop is 2.26 ATR, so it still passes — but from 101.06 the target is +25.8% away and
  the stop -5.5%, and I cannot honestly claim the >33.3% target-before-stop probability that a 2.0
  ratio needs. Lowering the target to something reachable puts R:R under the 2.0 floor; keeping it
  fails expectancy. An idea that only passes from an entry the market has left behind is not a
  position to add to. It is also LULU's 5th publication in 10 sessions, which is the anchoring flag.
- unhedgeable risk to state plainly: ATR14 is 4.63%/day and the 95.50 stop is 5.5% below the market.
  A Dec 9 earnings gap will trade through it. The loss is bounded by position size, not by the stop.

## [06:24 ET] LEVELS — the floors are doing real screening work today
With a 2.0 ATR minimum stop and a 2.0 R:R floor, a publishable swing needs ~4 ATR of room to the
target. For a 4-5%/day ATR name that is a 16-20% move, which is why several good-looking setups are
NOT publishable at today's prices. Recording the arithmetic so synthesis does not re-litigate it:
- SIG 113.30 | ATR 5.97 (5.27%) | 2.0 ATR stop = 101.3; 2.0 R:R target = 137.2 vs 200d high 129.26
- M   24.71  | ATR 1.00 (4.06%) | stop 22.55 (below Nov 23 low 22.66); target 29.03 vs 200d high 26.59
- ULTA 649.79| ATR 17.50 (2.69%)| stop 614; target 720 vs 200d high 714.97
- ASO 69.84  | ATR 2.78 (3.98%) | stop 63.90; target 80.70 vs 200d high 74.02
All four need a new 200-day high just to clear the floor. That is the framework refusing ideas that
have already run, and it is right to.

## [06:24 ET] WATCHLIST — M (Macy's) — best positioning read of the day, geometry fails
Macy's is the idea I most wanted to publish and cannot:
- Nov 30: **+1.2% to 24.71 on 14.89M shares against 3.34M on Friday** — bought on 4.5x volume on the
  one day the entire consumer complex was marked down 3-8%. Above SMA20 24.25, SMA50 23.60,
  SMA200 21.98; +48.1% off the 200d low, -7.1% off the 26.585 high.
- Black Friday read-through is direct: in-store spending +3.8% and its best Black Friday since 2022,
  with apparel and jewelry specifically called out as rising.
  source: https://fashionunited.com/news/business/black-friday-2026-apparel-and-jewelry-sales-rise-as-shoppers-return-to-stores/2026113075997
- Analysts 42.1% bullish and **improving** (+2.1pt, a hold moved to a buy in November), and the
  surprise record is four straight beats: +5.9%, +392%, +6.7%, and the December quarter a year ago
  came in at 0.09 against a -0.14 estimate. That is the opposite of AZO's record.
- Q3 earnings **Dec 3 bmo**.
- Why not published: ATR14 1.0044 (4.06%/day). A 2.0 ATR stop is 22.55, below the Nov 23 low of
  22.66; the 2.0 R:R floor then puts the target at 29.03, which is 9.2% ABOVE the 200-day high. I
  have no valuation case for 29 and will not write the target down to fit. Trigger: a close above
  26.59 after the Dec 3 print, which would make a 29 target a measured breakout rather than a wish.
- Insiders: 0 open-market buys, 2 sells ($667k) in six months. Not a negative, just absent.

## [06:32 ET] CRYPTO — BTC is in a severe downtrend, and the event market kills the short anyway
Spot (coingecko, fetched): BTC $61,257 (+2.6% 24h), ETH $1,711.04 (+2.84%), SOL $73.65 (+2.9%),
DOGE $0.059312, ADA $0.151704, LINK $9.30, AVAX $6.65.
source: https://www.coingecko.com
No OHLCV source for BTC-USD or ETH-USD (nasdaq returns no rows), so levels come from **IBIT** as the
BTC proxy: 32.92, ATR14 1.6943 = **5.15%/day**, SMA20 38.49, SMA50 43.55, 90d high 49.39, 90d low
32.35 — **-33.4% off the high and sitting 0.6% above the 90-day low**, with the 20-day 17% overhead.

Kalshi KXBTCY-27JAN0100 — BTC price at 2027-01-01, 30 days out, OI 400k-580k per bucket:
- 70,000-74,999 = 8.5c | 65,000-69,999 = 16.6c | **60,000-64,999 = 23.6c** | 55,000-59,999 = 19.6c
- 50,000-54,999 = 11.0c | 45,000-49,999 = 7.0c | 40,000-44,999 = 2.2c | 35,000-39,999 = 1.2c
=> implied P(below 60,000) ~42%, P(in 60-65k) ~24%, P(above 65,000) ~27%.

## [06:33 ET] REJECTED — short /MBTF7 (micro bitcoin, Jan 2027) — the event market falsifies the target
- Short 61,250. Futures swing stop floor is 2.5 ATR = 7,888, so stop 69,140. The 2.0 R:R floor then
  puts the target at **45,474**.
- Kalshi prices BTC in 40,000-44,999 at 2.2c and 35,000-39,999 at 1.2c, so P(BTC <= ~45,500 by
  Jan 1) is roughly 6%, against the 33.3% target-before-stop rate a 2.0 ratio needs to break even.
- I would be asserting a ~27-point edge over a market with half a million contracts of open
  interest per bucket, on the strength of "the trend is down", which that market can see too.
  Not captured. This is the check `market_data.py implied` would have done if Yahoo options worked.

## [06:34 ET] POSITION UPDATE — /MBTZ6 SHORT @ 74,075 (published 2026-11-09, never filled)
- decision: **withdraw. Do not carry this entry forward.** Not re-captured.
- why: two independent reasons. (1) Kalshi prices only ~8.5c that BTC is even in the 70,000-74,999
  band at year end and ~27c above 65,000, so a limit short at 74,075 has roughly a 1-in-10 chance of
  ever being touched. (2) /MBTZ6 is the **December** contract and expires this month, so an unfilled
  December entry cannot become a position worth holding. Directionally the call was right — BTC went
  from 74,075 to 61,257, -17.3% — and the entry was simply unreachable. That is the pullback-entry
  failure mode from config/strategy.md in its mirror image: a short entry set above the market only
  fills if the trade first goes against you.

## [06:34 ET] REJECTED — Fed and CPI event contracts — no stateable probability disagreement
Hunted actively, found no edge worth publishing. Recording the prices so the work is visible:
- KXFEDDECISION-26DEC-H25 (25bp hike Dec 9) 94/95c — nothing to add at 94c, and NO on H0 at 97/98c
  returns 2-3% for full event risk.
- KXFEDDECISION-26DEC-H26 (hike >25bp) 3/4c, R:R 24:1 with a 4% breakeven. Waller floated a 50bp
  December move on 2026-11-10 and the market settled back to 3-4c; the Nov CPI prints Dec 10, AFTER
  the Dec 9 decision, so the Fed will not have it. I have no information the market lacks.
  source: https://www.cnbc.com/2026/11/10/fed-governor-waller-sees-december-hike-likely.html
- KXFEDDECISION-27JAN-H25 54/55c. Genuinely the uncertain meeting, and the 2y at 4.69% does argue
  for a peak above 4.25%. But buying YES at 55c is +45/-55 = 0.82:1, which fails the 2.0 floor
  regardless of the edge, and March H25 at 52/56c shows the market spreading the same hikes over
  Jan/Mar rather than underpricing January.
- KXCPIYOY-26NOV-T3.6 (Nov CPI YoY above 3.6%) 68/71c. I have no independent CPI forecast; buying
  this is paying for consensus.
NOTE: prior context carries KXFEDDECISION-26DEC-H0 YES @ 10 and 26DEC-H26 YES @ 5 as awaiting entry.
H0 is the "Fed maintains rate" leg, now 2/3c against a 94c hike — that leg is very likely to expire
worthless on Dec 9. H26 at 3/4c is still live but I am not re-pitching it for the reason above.

## [06:36 ET] POSITION UPDATE — all 17 open positions, reviewed against Nov 30 closes
Prices are **Nov 30 closes** (finnhub, pre-session 2026-12-01 — at 06:00 ET the freshest honest
equity price is the prior close). prior_context's "Last" column was stale; several of these moved
3-8% on Nov 30 and the table below supersedes it.

| Symbol | Entry | Nov 30 | vs entry | Target | Stop | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| PFE  | 27.60  | 28.59  | +3.6%  | 42.00  | none  | hold |
| KHC  | 23.00  | 25.35  | +10.2% | 28.09  | 21.20 | hold |
| OXY  | 54.00  | 55.13  | +2.1%  | 62.00  | 50.15 | hold |
| HII  | 262.00 | 304.39 | +16.2% | 324.81 | 238.50| hold, flagged below |
| UNP  | 288.60 | 299.06 | +3.6%  | 315.99 | 277.40| hold |
| ABT  | 103.00 | 106.23 | +3.1%  | 117.34 | 96.80 | hold |
| RTX  | 199.00 | 199.02 | +0.0%  | 226.50 | 186.00| hold |
| XLU  | 43.30  | 43.56  | +0.6%  | 46.60  | 41.80 | hold |
| TLT  | 80.30  | 81.51  | +1.5%  | 84.30  | 78.60 | **AMENDED — captured** |
| CVS  | 80.00  | 82.55  | +3.2%  | 101.50 | 71.50 | hold |
| XLV  | 184.00 | 183.30 | -0.4%  | 201.00 | 176.00| hold |
| HUN  | 9.00   | 9.33   | +3.7%  | 10.82  | 8.09  | hold |
| DKS  | 144.50 | 150.55 | +4.2%  | 175.50 | 129.00| hold |
| CAG  | 14.40  | 14.79  | +2.7%  | 19.48  | none  | hold |
| IWM  | 270.50 | 273.60 | -1.1% (short) | 238.69 | 284.50 | hold, thesis strengthened |
| VZ   | 46.00  | 47.25  | +2.7%  | 51.00  | 43.90 | hold |
| LULU | 106.05 | 101.06 | -4.7%  | 127.15 | 95.50 | hold, see 06:27 block |

Nothing above is re-captured except TLT, because "hold, unchanged" is not new information and
re-publishing it is the anchoring behaviour prior_context warns about. Specifics worth recording:

- **HII** is +16.2% and only 6.7% below its 324.81 target with a stop still 21.6% below the market
  at 238.50. Ordinary management says trail that stop up. I am deliberately **not** capturing the
  amendment: HII has been published 3x in 10 sessions, and walking a stop in on a winner is exactly
  the move that lifted KRE from 2.19:1 to 4.07:1 while making the trade worse. The honest note is
  that the risk on this position is no longer what the published stop implies, and the reader should
  manage it; it is not a number I should rewrite to flatter the ratio.
- **IWM short** is the only position squarely on the right side of a hiking Fed — small caps carry
  the most floating-rate debt. 273.60 vs SMA20 273.59, SMA50 276.72, SMA200 279.70, so the downtrend
  alignment is intact; stop 284.50 is 2.42 ATR (ATR14 5.78) and R:R 2.27. Target 238.69 is the
  200-day low. Held without amendment — the 94% Dec 9 hike confirms the thesis but is not new
  information since Nov 18, and IWM has already been published 4x in 10 sessions.
- **XLU, XLV, KHC, CAG, PFE, VZ, ABT, CVS** are eight defensives. XLP is +14.6% and XLV +27.4% vs
  SPY over six months — this is the crowded trade that got marked down 3-5% on Nov 30. The book's
  single largest risk is not any one thesis, it is that these nine ideas are one idea.
- **XLU** carries a specific new headwind: a 25bp hike Dec 9 at 94% and 55% again in January is a
  direct discount-rate problem for a utility, and XLU sits at 43.56 against a 46.60 target.
- **CAG and PFE carry no stop.** CAG at 14.79 against a 19.48 target is a +32% claim with no
  downside level stated; PFE at 28.59 against 42.00 is +47%. Both need an explicit invalidation
  condition if they are to stay in the book, and neither has one on file.

## [06:38 ET] POSITION UPDATE — the 6 awaiting-entry levels
- **GLD SELL @ 406.77** (published 2026-10-25): **withdraw.** GLD closed 332.15 — the short entry is
  22.5% ABOVE the market, and gold is below its 20-, 50- and 200-day (351.15 / 368.38 / 402.59) and
  -32.5% off its 492.15 high. The entry cannot be reached without the thesis first being wrong.
- **/MBTZ6 SHORT @ 74,075**: **withdraw** — see the 06:34 block.
- **KXFEDDECISION-26DEC-H0 YES @ 10**: **withdraw.** This is the "Fed maintains rate" leg, now
  2/3c against a 94c hike, resolving Dec 9. Paying 10c for a 3c outcome is a 3x overpay and the
  overwhelming likelihood is that it expires worthless in eight days.
- **KXFEDDECISION-26DEC-H26 YES @ 5**: market is 3/4c, so the 5c entry is still fillable. Not
  re-pitched — I found no edge at 3-4c (see 06:34) and will not re-assert one.
- **LEN BUY @ 79.5** (published 2026-11-13): **level unchanged, nothing to add.** LEN closed 82.28,
  so the entry is 3.4% below the market and unfilled. Supporting it: XHB is +6.2% vs SPY over 1m and
  ITB trades above its 200-day, so builders are leadership, not a falling knife — which is why I
  rejected shorting them this morning. Against it: a 94%-priced hike Dec 9 and a 4.94% 10-year, and
  LEN fell 4.4% on Nov 30. A pullback entry 3.4% under the market in a group that is outperforming
  is the fill-rate problem config/strategy.md names; it fills only on a bad day.
- **AAPL BUY @ 358.5** (published 2026-11-29): **level unchanged.** AAPL closed 354.00 (-1.27% on
  Nov 30), so this entry sits 1.3% ABOVE the market and would fill on any strength. No new
  information in 48 hours and no catalyst inside the horizon that I fetched, so nothing to amend.
- For reference, yesterday's two new names: DG 137.97 (-0.63%, earnings Dec 3 bmo) and
  GIII 31.22 (-1.42%, earnings Dec 8) — both catalysts confirmed on today's fetched calendar.

## [06:40 ET] POSITIONING — insider screen across every name with a catalyst in the next 10 sessions
`market_data.py insiders <SYM>`, 6-month window, Code P open-market purchases only.
source: https://finnhub.io/api/v1/stock/insider-transactions

| Symbol | Buys | Distinct buyers | Buy $ | Sells | Sell $ |
| --- | --- | --- | --- | --- | --- |
| **COO**  | **5** | **3** | **1,880,109** | **0** | **0** |
| RH   | 3 | 1 | 1,832,322 | 16 | 21,989,050 |
| HRL  | 1 | 1 | 201,000   | 1  | 495,158 |
| FIVE | 1 | 1 | 93,309    | 19 | 5,646,019 |
| CPB  | 3 | 1 | 6,435     | 0  | 0 |
| LULU | 1 | 1 | 500,384   | 0  | 0 |
| AZO  | 1 | 1 | 492,855   | 20 | 27,416,494 |
| CAL  | 0 | 0 | 0 | 0 | 0 |
| KR, SIG, DCI, VEEV, ULTA, TOL, ASO, COST, M, CASY | 0 | 0 | 0 | 2-28 | — |

**COO is the only clean cluster in the entire list** — three separate insiders, five purchases, not one
sale anywhere in six months. That is why it is captured. RH looks similar on the buy side but one
buyer against 16 sales for $22M is net selling, not a cluster.
Also flagged: **BIRK insiders sold $1,106,598,334** across 3 transactions — a sponsor-scale
distribution, and a sufficient reason not to buy Birkenstock into its Dec 10 print.
CPB's three "buys" total $6,435 (300 shares) — a token, not a signal, and I am not counting it.

## [06:41 ET] REJECTED — the rest of the Dec 2-10 earnings wall, one line each
- **KR** (Dec 3 bmo) — geometry works, but the surprise record is -0.12%, -3.64%, +3.52%, -1.3%:
  Kroger misses more often than it beats. Improving revisions (+6.0pt) do not outweigh that.
- **CHWY** (Dec 9) — revisions **deteriorating** -5.9pt (strong buys 12->10); surprises +9.3%,
  -13.8%, -1.2%, +0.4%. No insider buying. De-rated 31.8% but nothing confirming.
- **CPB** (Dec 9) — geometry works cleanly (target 28.26 under the 29.99 high) and it is above all
  three moving averages, but **0.0% of analysts are bullish** (0 buy, 16 hold, 10 sell, 2 strong
  sell) and deteriorating. It would also be a third packaged-food bet alongside open KHC and CAG,
  which is the correlation cap.
- **VEEV** (Dec 3 amc) — 12 insider sales, no buys, revisions flat, and price is 9% below its own
  20-day in the middle of a software unwind. Buying it is fighting the one trend I measured.
- **COST** (Dec 10) — **three consecutive misses** (-0.84%, -1.90%, -1.54%) and fading from its
  Nov 16 high of 1113.74 in a pattern of lower highs. No.
- **SAIC** (Dec 3) / **ASO** (Dec 7) / **SIG** (Dec 2) / **ULTA** (Dec 3) — all four need a new
  200-day high to clear the R:R floor from a 2 ATR stop. See the 06:24 block.
- **DCI** (Dec 2 bmo) — below all three moving averages and only 5.9% off its 200-day low. A knife.
- **BIRK** (Dec 10) — see the $1.1bn of insider selling above.
- **TOL** (Dec 7) / **RH** (Dec 9) — RH has a 6.82% ATR, which puts a 2.5 R:R target 55% away.
- **HRL** (Dec 3) — geometry works and there is one $201k insider buy, but it is a fourth food name
  behind KHC, CAG and CASY, and one buyer against one seller is not a cluster.

## [06:42 ET] NEWS — DKS (open position): the Nov 24 print is the fact, Nov 30 was the complex
- DKS reported Q3 on **2026-11-24** (the stock gapped 133.67 -> open 148.75, closed 153.17, +14.6%):
  sales up on the Foot Locker acquisition ($2.5B total consideration), non-GAAP diluted EPS $1.94
  against $2.07 a year earlier, and **full-year GAAP EPS guidance raised to $11.40-$12.25**.
  source: https://kalkine.ca/news/retail/dicks-sporting-goods-nysedks-falls-8-as-foot-locker-boosts-revenue-margins-thin-and-full-year-outlook-rises
- At the 150.55 close that is ~12.7x the $11.83 guidance midpoint.
- The Nov 30 markdown was not DKS-specific: Bath & Body Works -8.11% and RH -5.30% the same day.
- decision: **hold, unchanged.** The catalyst has already fired, the guidance went up, and the
  position is +4.2% with the target 16.6% away. Nothing to amend, so nothing re-captured. Recording
  the raised guidance because it is the valuation anchor the position now rests on.

## [06:43 ET] FALSIFICATION — the case against each of the four captured ideas
- **TLT (buy, conv 3)** — I am long duration while the Fed hikes with 94% certainty. If the Dec 10
  CPI prints 3.8%+ rather than the 3.7% consensus, the repricing goes into inflation expectations
  and the 10-year goes through 5%, not into a flattener. It is also the 5th TLT publication in ten
  sessions; the only genuinely new thing is a wider stop, which I have said plainly.
- **AZO (buy, conv 4)** — the company missed this exact fiscal quarter a year ago by 5.5%, insiders
  are net sellers by $26.9M, and the thesis asks me to buy a defensive two days after I argued the
  crowded defensive long was unwinding. Answered on AZO's specifics (no dividend, buyback
  compounder, already -16% off its high) but it is the weakest part of the idea.
- **CASY (buy, conv 4)** — 28 insider sales, $29.87M, zero buys. Long inside a downtrend below a
  747.93 200-day. Four beats have not stopped a 26% de-rate, which means the market is discounting
  something estimate revisions are not seeing — most likely fuel margin, which management does not
  control.
- **COO (buy, conv 4)** — the sell side cut bullish share by 20.1 points in October and the print is
  tomorrow afternoon, 1.5 ATR from the stop. The insider cluster is from September at 53-55, so the
  buyers already have a 12% cushion I do not.
- **Portfolio-level**: AZO and CASY are both "US consumer retailer beats a December print", which is
  two ideas on one driver — inside the 3 cap but worth stating. Across the whole book, nine of the
  17 open positions plus two of today's four are consumer or healthcare defensives, and XLP is
  +14.6% and XLV +27.4% vs SPY over six months. The concentration, not any single thesis, is the
  risk.

## [06:45 ET] POSITIONING — insiders across the whole AI/software complex: no cluster, heavy selling
Ran the same screen over the de-rated tech names, looking for a long_term "buy the de-rate confirmed
by insiders" idea. There is not one. 6-month window, Code P buys only.
source: https://finnhub.io/api/v1/stock/insider-transactions

| Symbol | Buys | Buyers | Buy $ | Sells | Sell $ |
| --- | --- | --- | --- | --- | --- |
| SNOW | 0 | 0 | 0 | **299** | **1,081,710,166** |
| AVGO | 1 | 1 | 373,570 | **68** | **524,028,163** |
| SNPS | 0 | 0 | 0 | 11 | 59,596,152 |
| OKTA | 0 | 0 | 0 | 54 | 48,951,264 |
| NTAP | 0 | 0 | 0 | 34 | 46,195,853 |
| ADBE | 1 | 1 | 1,945,130 | 13 | 31,454,837 |
| CIEN | 0 | 0 | 0 | 35 | 29,022,568 |
| MRVL | 0 | 0 | 0 | 16 | 26,923,836 |
| ZS   | 0 | 0 | 0 | 55 | 14,163,188 |
| JBL  | 1 | 1 | 149,814 | 17 | 1,766,827 |
| CRM  | 1 | 1 | 999,451 | 2 | 1,172,746 |
| CPRT | 0 | 0 | 0 | 2 | 3,049,945 |

**Finding: zero buying clusters in twelve names, and $1.9bn of insider selling.** The one test that
separates "cheap" from "broken" on a de-rated name comes back "not cheap" across the entire complex.
MRVL at -56% and CIEN at -57% have not a single open-market purchase between them. This is the
reason today's report contains no AI-de-rate idea, and it is a finding rather than an omission.

## [06:46 ET] REJECTED — CRM (Dec 2 amc) — a crash I cannot explain
- 193.56, ATR14 8.19 (4.23%), SMA20 206.24, SMA50 224.11. Fell **214.83 -> 180.62 in four sessions
  (Nov 16-20, -16%)**, bounced to 198.21, now 193.56.
- Four consecutive enormous beats: **+78.4%, +23.2%, +23.9%, +12.8%** — and the stock still fell 15%
  from its Nov 4 close of 227.11. Beats are not being paid for.
- Insider: one buy, Kirk David Blair 4,176 sh @ $239.33 (2026-09-18, $999k) — a single buyer now 19%
  underwater, against 2 sells. Not a cluster. Revisions deteriorating (buys 30 -> 26 in October).
- Geometry would work (entry 193.56, stop 176.50 at 2.08 ATR below the Nov 20 low of 179.92, target
  229 at the pre-crash Nov 2-4 shelf of 226-227, R:R 2.08).
- **Rejected anyway: I do not know why it fell 16% in four days, and buying a crash I cannot explain
  the day before a print is not a thesis.** Trigger for the watchlist: find the Nov 16-20 cause.

## [06:47 ET] NO LONG_TERM IDEA TODAY — stated rather than padded
config/strategy.md allocates ~15% to durable mispricings and warns the lane gets crowded out. It got
the time; it produced nothing publishable, for specific reasons:
- The obvious candidates were the AI de-rates (MRVL -56%, CIEN -57%, AVGO -34.5%). The insider screen
  above refuses all of them, and the arithmetic refuses them independently: AVGO at 324.30 on ~15.5
  of forward EPS is 21x, and to reach the 2.5 R:R long_term floor against any bear case I could
  defend I had to keep moving the multiple — which is reverse-engineering the floor, the exact thing
  strategy.md forbids. Worked it twice (entry 324 target 434 bear 232 = 1.20; entry 300 target 434
  bear 232 = 1.97) and stopped.
- Gold at -32.5% off its high and BTC at -33% in 90 days are both regime repricings I can describe
  but cannot put a defended valuation anchor on.
- The honest note for the record: the long_term lane is 0/5 on target with an average of -16.3%
  across 8 tracked ideas. That is a small sample and mostly noise, but it is not a reason to force a
  ninth on a multiple I made up this morning.

## [06:48 ET] VENUE CHECK
All four captured ideas are plain US exchange-listed instruments inside `Robinhood Stocks`:
TLT (NYSE Arca ETF, already an open position in this book), AZO (NYSE), CASY (Nasdaq), COO (NYSE).
No OTC, no warrants, no foreign ordinaries, no leveraged or inverse products, nothing under $1,
nothing below $50M cap, and the thinnest by liquidity is COO at $175.6M average daily dollar volume
— 350x the $500k floor. No margin required: every one is a long. No options anywhere.
Nothing captured today needs a futures or prediction-market availability check, because I captured
neither — see the 06:33, 06:34 and 06:26 blocks for why.

## [06:49 ET] RESEARCH COMPLETE
- candidates: **4** — TLT (buy, conv 3, amendment to an open position), AZO (buy, conv 4),
  CASY (buy, conv 4), COO (buy, conv 4). All four swing. All four recomputed before capture:
  R:R 2.35 / 2.07 / 2.16 / 2.18 against the 2.0 floor; stops 2.03 / 2.33 / 2.10 / 2.10 ATR against
  the 1.8 (etf) and 2.0 (stock) floors; claimed edge over the 1/(1+R:R) baseline +8.2 / +7.4 / +8.4
  / +10.6 points, all well inside the 20-point ceiling.
- Four is thin and it is deliberate. The two floors together require ~4 ATR of room to the target,
  and at today's prices most of the Dec 2-10 earnings wall has already run too far for that (see
  06:24). I would rather publish four and say so than write six targets down to fit.
- horizon skew: 4 swing, 0 intraday, 0 long_term. Intraday: no 8:30 print today and no index level
  available to trade a gap against. Long_term: see 06:47.
- asset-class skew: 4 equity/ETF, 0 futures, 0 crypto, 0 event. Each refused on a stated reason
  rather than for lack of looking — the Kalshi work in the 06:12, 06:13, 06:32 and 06:34 blocks is
  where most of the macro in this report came from.
- coverage gaps:
  - **No options-implied move for any idea** (Yahoo options HTTP 401). The one substitute I found was
    using the Kalshi BTC distribution to falsify the bitcoin short.
  - **No short interest or days-to-cover for any name** (api.nasdaq.com read timeouts, retried).
  - **No index, VIX, DXY, gold, crude or equity-index futures level** (Yahoo 429; finnhub refuses
    CFD indices). Used IBIT as the BTC proxy and sector ETFs in place of the index.
  - Did not reach: small and micro caps as a class. CAL (Dec 7, $11.65, 5.68% ATR, $5.7M ADV) was
    the only one screened and it has zero insider transactions either way. This report is
    light on the asymmetric small-cap lane that config/universe.md explicitly wants.
  - Did not reach: energy beyond XLE/OXY levels, and financials at all, despite XLF being +13.96%
    vs SPY over six months and a hiking Fed being the obvious driver. No December catalyst found
    there — bank earnings are mid-January.
  - Could not date the Nov jobs report; assumed nothing about it and used no jobs-report catalyst.
- sources that failed: query1/query2.finance.yahoo.com (429 on indices, 401 on options),
  api.nasdaq.com (timeout on short interest), finnhub CFD indices (subscription), forbes.com and
  fxstreet.com (403 to WebFetch), and `market_data.py events` keyword search (it fetches only the
  first 200 open Kalshi markets and filters client-side, so "Fed" returned fifteen tennis and
  football markets; I queried the Kalshi series endpoints directly instead and read prices from
  the `*_dollars` fields, which the CLI's chosen `yes_bid`/`yes_ask` fields return as null).

## [06:52 ET] ADDENDUM — budget remained after RESEARCH COMPLETE, so I worked the small-cap gap
The 06:49 block named "small and micro caps as a class" as the day's biggest coverage gap. Screened
it properly rather than leaving it. Result: **nothing clears**, and here is the work.

Price/liquidity screen (nasdaq history), every small or mid cap with a catalyst inside 10 sessions:
| Symbol | Last | ATR% | SMA20/50/200 | off high | ADV $ | Earnings |
| --- | --- | --- | --- | --- | --- | --- |
| CBRL | 75.73 | 3.92 | 70.15 / 63.97 / 46.54 | -1.6% | 55.5M | Dec 2 bmo |
| AEO  | 21.95 | 4.36 | 21.37 / 19.24 / 18.09 | -15.7% | 99.7M | Dec 2 amc |
| KFY  | 72.59 | 2.58 | 75.37 / 74.20 / 71.93 | -17.1% | 29.4M | Dec 9 |
| THO  | 75.83 | 3.56 | 78.57 / 72.85 / 77.94 | -35.3% | 64.9M | Dec 9 |
| CAL  | 11.65 | 5.68 | 12.91 / 12.74 / 12.51 | -22.5% | 5.7M  | Dec 7 |
| WOOF | 2.47  | 5.15 | 2.74 / 2.50 / 2.67    | -34.7% | 8.3M  | Dec 8 |
| HOV  | 89.88 | 5.11 | 96.87 / 102.46 / 115.24| -39.5% | 11.3M | Dec 3 bmo |
| HOFT | 13.99 | 5.16 | 14.44 / 13.59 / 13.72 | -22.7% | 0.56M | Dec 10 |
Insider screen on the same list: **WOOF 0 buys / 3 sells, HOV 0/2, KFY 0/4, THO 0/0, HOFT 0/0,
CBRL 0/1, AEO 0/5, CSIQ 0/0, CAL 0/0.** Not one open-market purchase in the entire small-cap list.

- **AEO** (Dec 2 amc) — the only one whose geometry clears without a new high (stop 20.00 at 2.04
  ATR below the SMA20, target 25.85 just under the 26.05 high, R:R 2.0). **Rejected on the print
  record: last quarter missed by -64.0%** (0.08 actual vs 0.2222 est), 4.3% of analysts bullish and
  deteriorating, 0 insider buys. A -64% miss two quarters before the one you are buying is
  disqualifying, whatever the chart says.
- **CBRL** (Dec 2 bmo) — **+187.4% off its 200-day low** and 1.6% from its high. Buying a tripled
  stock the morning before a print needs a 14% further gain just to clear the R:R floor. No.
- **CAL** (Dec 7) — the one genuine small cap by size, and it clears the $500k liquidity floor at
  $5.7M ADV. But it sits below all three moving averages, -22.5% off its high, with **zero insider
  transactions in either direction** — nothing confirming anything. A conviction-2 lottery ticket
  needs one confirmation; this has none, which by config/strategy.md is a conviction 1 and does not
  publish.
- **HOFT** — $562k average daily dollar volume against a $500k floor. Technically eligible,
  practically not exitable at any size worth taking. Rejected on liquidity.
- **HOV** (Dec 3 bmo) and **THO** (Dec 9) are both rate-sensitive discretionary — a homebuilder
  1.8% off its 200-day low and an RV maker -35% off its high — into a 94%-priced hike. Wrong side.
- **KFY** (Dec 9) — geometry clears (stop 68.70, target 80.10 under the 87.51 high). The thesis
  would be that unemployment falling to 4.1% from 4.2% lifts executive search demand. One macro
  datapoint and a chart is a conviction 2 at best and I could not get a second confirmation. Left
  on the watchlist rather than captured.

## [06:54 ET] NEWS — OPEC+ met Nov 29 and deferred 2027 quotas to June; material for open OXY
- The full ministerial meeting took place **2026-11-29** and **did not publish 2027 quotas** — the
  decision moved to the June 6 2027 ministerial, or earlier if conditions permit. The capacity
  assessment was endorsed as the baseline reference, with some members requesting further
  deliberations with the independent consultants to conclude by **end of March 2027**. The dispute
  is over capacity estimates, with Iraq and Kazakhstan seeking higher allocations.
  sources: https://www.intellinews.com/opec-defers-2027-quota-decision-to-june-489342
           https://piqmarkets.com/story/opec-holds-first-quarter-2027-output-targets-fails-to-agree-capacity-quotas
- Caveat worth carrying: sources disagree on the interim position. Some report Q1 2027 targets held
  unchanged, and several attribute that to delegates rather than the official communiqué. I am
  treating "no additional supply agreed for Q1 2027" as the reliable part and the rest as unconfirmed.
- **POSITION UPDATE — OXY, opened 2026-09-24 @ 54.00, Nov 30 close 55.13 (+2.1%): hold, unchanged.**
  The read-through is mildly supportive — the deferral means no new barrels are being added in Q1 and
  the increase decision is six months out — and XLE rose 0.9% on Nov 30 while the consumer complex
  was sold. Not re-captured: a deferral is the absence of a catalyst, not a new one, and the position
  already runs to a 62.00 target with a 50.15 stop. OXY 55.13 sits below both its SMA50 (58.50) and
  SMA200 (57.20), so the position is still inside a downtrend and that has not changed either.

## [06:55 ET] REJECTED — XLE long — a real thesis with no dated catalyst
62.22, ATR14 1.3648 (2.19%), SMA20 62.62, SMA50 64.33, SMA200 59.91, -11.3% off the 70.151 high.
Geometry clears comfortably (stop 59.60 below the 200-day at 1.92 ATR, target 67.80, R:R 2.13).
Rejected because the catalyst has already fired: the OPEC+ deferral was Nov 29 and the +0.9% on
Nov 30 is the market pricing it. The next dated OPEC+ decision is June 6 2027 and the capacity
deliberations end-March 2027, both far outside a swing horizon. Per config/strategy.md a weekly EIA
inventory print is a recurring release, not a catalyst, and I will not dress one up as one.

## [06:56 ET] RESEARCH COMPLETE — final
- candidates: **4**, unchanged after the addendum work: TLT, AZO, CASY, COO.
- Everything in the 06:49 block still stands. The two gaps it named were then worked:
  small caps (06:52, screened, nothing clears) and energy (06:54-06:55, screened, no catalyst).
- The remaining untouched gap is **financials**, and it is a real one: XLF is +13.96% vs SPY over
  six months with a hiking Fed as the obvious driver, and I found no December catalyst because bank
  earnings are mid-January. I also would not have published an XLF long today even with one: a long
  TLT position is a bet on the curve flattening, and a flattening curve is what compresses bank net
  interest margin. Holding both would have been two ideas contradicting each other.
- 32 names screened for insider clusters across three passes; exactly one came back clean (COO).

## CORRECTION — the [HH:MM ET] headings above are estimates and run ahead of the real clock
Research actually ran **06:01 ET to 06:40 ET** by `TZ=America/New_York date`. The bracketed times in
the headings above were written from my own sense of elapsed time and drift up to ~20 minutes fast
by the end — the "06:56 RESEARCH COMPLETE" block was written at 06:35 real. The **order** of the
blocks is correct and nothing was back-dated; only the labels are soft. Synthesis should report the
research window as 06:01-06:40 ET and should not read the headings as timestamps.
Everything else in this file — every price, level, ratio and ATR — is a fetched figure.

## [real 06:38 ET] CATALYST VERIFICATION — two of the four captured dates needed checking, and one failed
The finnhub calendar returned `hour: "?"` for both AZO and CASY, so the time of day was not fetched
for either. I had written 09:00 ET for both, which was an assumption, not a datum. Checked both:
- **AZO — CONFIRMED and better than assumed.** Q1 FY2027 (quarter ended Nov 21 2026) releases
  **before the open on Tuesday Dec 8 2026**, conference call 10:00 ET, timing announced by the
  company on 2026-11-11. source: https://www.earningswhispers.com/article/AZO/2611115649
  The same source carries a material fact that cuts AGAINST my thesis and is now in AZO's
  `key_risk`: management guided Q1 same-store sales to be **relatively flat**, with the gain carried
  by average ticket near the ~5% of Q4 — against the +3.3% domestic comp the FY2026 10-K reported.
  Re-captured AZO with that in key_risk and win_probability cut 0.40 -> 0.38.
- **CASY — NOT CONFIRMED.** No company announcement of FQ2 2027 timing could be found. Third-party
  trackers disagree: finnhub and Unusual Whales say Dec 8, FXEmpire and Trefis say Dec 7, and
  Investing.com says Dec 14. Last year Casey announced timing on 2025-11-18 and the release landed
  **after the close on Dec 9** with the call the following morning.
  source: https://www.businesswire.com/news/home/20251118119425/en/Caseys-Announces-Timing-of-Second-Quarter-Earnings-Release-and-Conference-Call
  Re-captured CASY with `datetime_et: null`, the disagreement written into `catalyst.event`,
  **conviction cut 4 -> 3** (the dated_catalyst is too soft to count as a confirmation, leaving
  positioning and technical_level), **size cut 3% -> 2%** and risk_tier to speculative, and the
  action now tells the reader to check investor.caseys.com before committing.
- COO (Dec 2 **amc**) and the FOMC (Dec 9, Kalshi close 13:59 ET) were both returned with an
  explicit time by the sources I fetched, so neither needed this check.
