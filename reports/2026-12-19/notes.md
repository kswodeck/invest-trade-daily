# Research log — 2026-12-19

## [06:04 ET] SETUP — weekend run
- Today is **Saturday 2026-12-19**. US equities and futures (equity index) closed;
  crypto 24/7, Robinhood event contracts open. Per `config/strategy.md` weekend
  rules: equities are week-ahead prep with entries for the **next open (Mon 2026-12-22)**,
  marked `swing`. Crypto and event contracts are the actionable lane.
- Last equity close = Friday 2026-12-18. Any equity price here is that close, not a live quote.

## [06:04 ET] MACRO — rates, policy, regime
- US 10y **4.99%** (2026-12-17), US 2y **4.81%** (2026-12-17), 10y-2y **+0.17** (2026-12-18)
  — source: FRED via scripts/market_data.py macro
- Fed funds effective **4.14%** (2026-12-17) — source: FRED
- Unemployment **4.0%** (Nov 2026) — source: FRED
- CPI index level 337.196 (Nov 2026); YoY not returned as a rate by the feed — source: FRED
- TLT **80.34** close -0.30% (2026-12-18, finnhub)
- READ: 10y at ~5.00% against an effective funds rate of 4.14% is a steep, positive-carry
  curve with the long end doing the tightening. That is a term-premium/supply regime,
  not a growth-scare regime. It matters for the two open rate longs (TLT, TBF-awaiting)
  and for anything duration-sensitive (utilities, homebuilders, REITs).

## [06:04 ET] DATA QUALITY — source failures
- Yahoo Finance returning **429 Too Many Requests** on every index/ETF symbol this run.
  Index quotes (SPX, NDX, DJI, RUT, VIX, DXY, GLD, WTI, /ES, /NQ) all FAILED.
- Finnhub covers single equities/ETFs but refuses indices ("Market data subscription
  required for CFD indices").
- CoinGecko price block returned FAILED on the macro call — retrying separately.
- Consequence: **no VIX, no index level, no gold, no crude this run** unless a
  fallback lands. Index-level regime statements below are inference from rates and
  single names, and are labelled as such.

## [06:10 ET] CRYPTO — structure (source: CoinGecko simple/price + market_chart, fetched 11:05-11:08 UTC)
Spot, 24h change:
- BTC **47,114** +5.66% | 24h vol $28.6B | mcap $948B
- ETH **1,567.82** +8.83% | 24h vol $12.5B | mcap $192B
- SOL **59.98** +8.32% | DOGE **0.050397** +9.77% | XRP **0.797456** +4.66%
- ADA **0.135524** +6.65% | AVAX **6.18** +4.68% | LINK **8.00** +5.45% | LTC **43.37** +7.05%
source: https://api.coingecko.com/api/v3/simple/price

Derived structure (daily closes aggregated from CoinGecko hourly, 120d):
- **BTC** last 47,165 | ATR14 **1,497 (3.17%)** | SMA20 49,291 | SMA50 **60,873**
  90d high 86,597 → 90d low 43,042 (set 2026-12-06). 10d range 43,998–50,425.
  Price is **below** SMA20 and **22.5% below** SMA50. 90d drawdown -45.6% peak-to-trough.
- **ETH** last 1,569.91 | ATR14 **49.80 (3.17%)** | SMA20 1,487 | SMA50 **1,767**
  90d high 2,775 → 90d low 1,328 (2026-12-06). 10d range 1,359–1,570.
  Price is **above** SMA20, below SMA50 by 11.2%. **Today's print is the 10-day high** —
  ETH has broken its two-week range; BTC has not (10d high 50,425 still 7% above spot).
- ETH/BTC = **0.03328**, i.e. ETH leading the bounce.

READ: this is a violent bear-market rally inside a confirmed downtrend, not a new
uptrend. Both majors are below their 50-day. **The single most common way this
report has lost money is buying a bounce in a downtrend** (8% hit rate, avg -5.8%).
Any crypto long today must clear a higher bar than "it is up 8% today", and the
honest default is that a +9% weekend candle with no US cash market open is the
thinnest possible tape to price risk in.

## [06:12 ET] NEWS — what is driving the crypto bounce
- Attributed primarily to a **short squeeze**: ~$460M of liquidations in 24h, most of it
  shorts, on the back of a US equity/semiconductor rebound (NVDA-led).
  source: https://www.bitkub.com/en/blog/why-is-crypto-up-today-tech-stock-rebound-drives-market-iD4dzHIqfCVLA6Tj4BGmTA
- ETH outperformance tied to a sentiment spike (Santiment), not to a flow or a filing.
  source: https://cryptonews.net/news/finance/33918202
- **Crypto Fear & Greed still reads "Extreme Fear"**; commentary frames the move as an
  oversold rebound rather than a trend change.
  source: https://businessupturn.com/usa/money/cryptocurrency/crypto-markets-rally-broadly-on-friday-evening-as-ethereum-leads-gains/
- **US spot bitcoin ETFs: net outflows five consecutive sessions, >$1B cumulative.**
  New capital has not arrived; this bounce is positioning, not allocation.
  source: https://www.analyticsinsight.net/price-analysis/crypto-prices-today-bitcoin-reclaims-us46k-ethereum-leads-rally-as-altcoins-turn-green
- CAUTION ON SOURCES: these outlets disagree on exact levels and some are dated 12-17/12-18.
  Every number I use for levels comes from the CoinGecko fetch above, not from these stories.

## [06:12 ET] REJECTED — crypto spot longs (BTC, ETH, SOL, DOGE) on the bounce
- One line: a short-squeeze bounce into Extreme Fear with five days of ETF outflows,
  price below the 50-day on both majors, is the exact trade that produced this report's
  8% hit rate. No dated catalyst, no flow confirmation, no primary document. Conviction
  would be 1 (a hunch) by the evidence table. **Not captured.**

## [06:16 ET] MACRO — THE REGIME FACT OF THIS RUN: the Fed is HIKING
- **FOMC 2026-12-09 raised the target range 25bp to 4.00%–4.25%**, vote 12-0. IORB to
  4.15%, primary credit 4.25%, effective 2026-12-10.
  source: https://marketchameleon.com/articles/b/2026/12/9/fed-rate-decision-december-8-9-2026-meeting
  source: https://trustampersand.com/fed-rate-hike-december-2026-business-cash-cds/
- Sequence of 2026: **hike in September, hold in October (3.75–4.00%), hike in December.**
  This is the second hike of the year, not a pause in a cutting cycle.
- **Dot plot shows +50bp across 2027, median 2027 at 4.60%** — i.e. two more hikes.
  source: https://journalarta.com/en/2026/12/10/fomc-december-2026-fed-rate-hike-dot-plot/
- Market pricing **~67% odds of a 25bp hike at the January 2027 FOMC**.
- Reconciles with FRED: effective fed funds 4.14% on 12-17 sits inside the new 4.00–4.25% band.

WHY THIS REFRAMES THE WHOLE BOOK: every idea on this page has to be checked against a
tightening central bank, not an easing one. 10y 4.99% / 2y 4.81% / curve +17bp is a
curve being squeezed flat from the front by a Fed that is still going. Specifically:
- The crypto drawdown (-45% in 90d) has a macro cause, which is why "oversold" is not
  by itself a reason to buy it.
- A long-duration bond position (TLT) is a bet the long end has already discounted the
  hikes. That is arguable at 4.99%, but it is a bet *against* the policy direction.
- Dollar strength (UUP) and short small-caps / short homebuilders (IWM, ITB) are the
  positions aligned with the regime — and they are the ones working (+2.1%, +9.1%).
- Rate-sensitive longs bought for yield (XLU awaiting @ 43.3) are fighting it.

## [06:16 ET] CALENDAR — week ahead (holiday-shortened)
source: https://www.schaeffersresearch.com/content/news/2026/12/17/the-week-ahead-inflation-gdp-data-close-out-christmas-week
- **Mon 2026-12-21** — no scheduled US economic releases
- **Tue 2026-12-22** — Conference Board consumer confidence (10:00 ET)
- **Wed 2026-12-23** — the heavy day: Q3 GDP third estimate, durable goods, personal
  income & spending, **November PCE price index** (the Fed's preferred gauge), new home sales
- **Thu 2026-12-24** — jobless claims; **equity market closes early 13:00 ET**
- **Fri 2026-12-25** — **closed, Christmas**
- Fri 2026-12-18 (yesterday) was **quadruple witching** — which is a large part of why
  Friday's tape was violent and why Friday's closing prints are poor level references.
- Implication: there are **three and a half trading sessions** in the coming week and one
  macro event (PCE, Wed). Liquidity thins into the holiday. That argues for fewer, wider,
  more patient ideas and against anything that needs a crowd to show up.

## [06:16 ET] POSITION NOTE — dead event contracts
- `KXFEDDECISION-26DEC-H0` YES @10 (pub 11-21) and `KXFEDDECISION-26DEC-H26` YES @5
  (pub 11-29) are **December FOMC markets and the December FOMC has happened (12-09)**.
  They are awaiting-entry, never filled, and are now unactionable regardless of outcome.
  They should be retired, not re-pitched. Noting so synthesis does not carry them forward.

## [06:06 ET] POSITIONS — marked to Friday 2026-12-18 close (finnhub, session closed)
Prior context was stale by a session; these are the real marks. Friday was quad witching
and the tape was strongly risk-on (HII +3.8%, VZ +3.4%, KMX +7.0%, RTX +2.6%).

| Sym | Side | Entry | Target | Stop | Fri close | % vs entry | distance to target |
| --- | --- | --- | --- | --- | --- | --- | --- |
| KMX | BUY | 50.77 | 59.50 | 46.50 | **60.25** | **+18.7%** | **TARGET EXCEEDED** |
| HII | BUY | 262.00 | 324.81 | 238.50 | 308.50 | +17.7% | +5.3% |
| ITB | SHORT | 93.50 | 82.08 | 99.07 | 84.32 | +9.8% | -2.7% (close to target) |
| VZ  | BUY | 46.00 | 51.00 | 43.85 | 50.11 | +8.9% | +1.8% (close to target) |
| NRG | BUY | 96.77 | 127.53 | 86.00 | 107.15 | +10.7% | +19.0% |
| KHC | BUY | 23.00 | 28.09 | 21.20 | 23.49 | +2.1% | +19.6% |
| ABT | BUY | 103.00 | 117.34 | 96.80 | 104.93 | +1.9% | +11.8% |
| RTX | BUY | 199.00 | 226.50 | 186.00 | 201.70 | +1.4% | +12.3% |
| IWM | SHORT | 270.50 | 238.69 | 284.50 | 266.81 | +1.4% | -10.5% |
| UUP | BUY | 30.30 | 31.25 | 29.84 | 30.49 | +0.6% | +2.5% |
| TLT | BUY | 80.30 | 84.30 | 78.60 | 80.34 | +0.05% | +4.9% |
| CVS | BUY | 80.00 | 101.50 | 71.50 | 79.01 | -1.2% | +28.5% |
| ADBE | BUY | 218.00 | 331.10 | **None** | 205.09 | -5.9% | +61.4% |
| CAG | BUY | 14.40 | 19.48 | **None** | 12.97 | **-9.9%** | +50.2% |

Triage, in order of what actually needs a decision this morning:
1. **KMX — target exceeded on Friday.** Must be closed, not held.
2. **ITB short and VZ long — within 3% of target.** Decide trim/stop-tighten.
3. **CAG and ADBE — losers carrying NO STOP.** Each needs an explicit invalidation
   or an exit; "no stop and down 10%" is not a risk position, it is an absence of one.
4. The rest: hold, no new information yet — check each below before saying so.

## [06:14 ET] DATA QUALITY — daily price history is unavailable for a SECOND day
- `scripts/market_data.py history <sym>` returns `ok:false` for every equity/ETF tried
  (KMX, VZ, ITB, BTC-USD, ETH-USD), across all five providers, on 4 separate attempts
  with backoff: nasdaq ReadTimeout, **yahoo HTTP 429**, stooq now behind a JavaScript
  proof-of-work challenge, twelvedata and alphavantage have no API key.
- This is not new today: `reports/2026-12-18/report.json` carries `atr14: null` for both
  of its ideas, and the 2026-12-18 notes record the same outage at 06:07.
- The one stored ATR I can legitimately reuse: **ITB atr14 = 2.6724 as of 2026-12-16**
  (`reports/2026-12-16/report.json` validation block). Dated, recomputed by phase 2b then.
- **WORKING ALTERNATIVE FOUND — crypto only.** CoinGecko `/coins/{id}/market_chart`
  returns 120 days of hourly prices, from which daily O/H/L/C and a real ATR14 can be
  computed. That is how the BTC/ETH ATR figures above were derived. The 2026-12-18 run
  did not use this and recorded "no ATR" for its bitcoin idea; it is available.
- **CONSEQUENCE, stated plainly: crypto is the only asset class where I can set an
  ATR-verified stop today.** For equities I have fetched Friday closes (finnhub) and
  published prior levels, and nothing else — no moving averages, no swing highs, no ATR.
  Per non-negotiable #2 I will not invent one. Any equity stop below is anchored to a
  fetched price or a previously published level, and the note says which.
- Also unavailable, dependent on history: `relstrength`, `implied`.

## [06:14 ET] FRIDAY'S TAPE (2026-12-18 closes, finnhub) — risk-on into quad witching
- SPY **727.39 +1.15%** | QQQ **677.90 +1.57%** | IWM 266.81 +0.71%
- GLD **333.99 -1.53%** | SLV **38.51 -1.99%** — metals sold while equities rallied
- READ: equities up, precious metals down, dollar firm (UUP +0.49%), long bonds down
  (TLT -0.30%) is a textbook hawkish-growth session: the hike is being read as the economy
  being strong enough to take it, not as a policy error. That is the opposite of the
  "Fed hikes into weakness" tape, and it is what the crypto bounce was riding.

## [06:14 ET] POSITION UPDATE — MU — **ENTRY CONDITION FAILED, IDEA IS VOID**
- Published 2026-12-18 as a conditional buy: enter **only on a CLOSE back above 877.00**,
  the fetched 2026-12-17 session high, with the idea explicitly void below the
  796.44/800.37 50-/200-day cluster.
- **MU closed Friday 2026-12-18 at 806.37, DOWN 6.22%** (finnhub, asof 21:00Z).
- 806.37 is **8.0% below the 877.00 trigger**. The condition resolved and it resolved NO.
  The post-earnings fade did not fail; it continued, on a day the Nasdaq rose 1.57%.
- MU fell 6.2% while QQQ rose 1.6% — a ~7.8pt single-session underperformance against its
  own index on no fresh news I can find. That is the condition doing its job.
- decision: **do not enter. Retire the idea.** It is not a pullback entry to be lowered —
  the 2026-12-18 text ruled that out in advance in writing.
- action: captured via add_candidate.py as a wait/void instruction.

## [06:14 ET] AWAITING-ENTRY ORDERS — marked to Friday close
| Order | Published | Entry | Fri close | Gap | Note |
| --- | --- | --- | --- | --- | --- |
| `/MBTZ6` SHORT | 11-09 | 74,075 | BTC 47,114 | entry 57% above spot | contract in/past final week; was already told to CANCEL 12-18 |
| `KXFEDDECISION-26DEC-H0` YES | 11-21 | 10c | — | — | **December FOMC already happened 12-09; dead** |
| `KXFEDDECISION-26DEC-H26` YES | 11-29 | 5c | — | — | **dead — and the Fed hiked exactly 25bp, so H0 (no change) and H26 (>25bp) would BOTH have resolved NO** |
| `ARKK` SELL_SHORT | 12-03 | 78.50 | 76.70 | entry 2.3% above spot | unfilled; ARKK +2.31% Friday |
| `TBF` BUY | 12-04 | 26.10 | 25.79 | entry 1.2% above spot | unfilled |
| `XLU` BUY | 12-12 | 43.30 | 42.97 | entry 0.8% above spot | unfilled, close to filling |
| `OXY` BUY | 12-12 | 54.00 | 50.14 | **entry 7.7% above spot** | price fell away; a buy limit above market |

## [06:18 ET] BOOK CONFLICT — TLT (open, long) vs TBF (awaiting, long) are opposite bets
- `TLT` = iShares 20+ Year Treasury Bond ETF. `TBF` = ProShares **Short** 20+ Year Treasury.
  TBF is the inverse of TLT on the same underlying. The book is long both: an open TLT
  position (entry 80.30, Fri 80.34) and a resting TBF buy at 26.10 (Fri 25.79).
- Holding a position and its own inverse is not a hedge, it is paying two expense ratios
  to hold nothing, and it guarantees that whichever way the long end moves the report is
  half wrong. One of the two has to go. Neither prior run noticed.
- WHICH ONE GOES, and why — the deciding number: the Fed's own 2027 dot-plot median is
  **4.60%**, and the 10-year is already at **4.99%** (FRED, 12-17). The long end is trading
  39bp *above* the policy rate the committee projects for the end of the hiking path, with
  the curve at +17bp. That is a long end that has already discounted the hikes and some
  term premium on top. TBF's thesis needs the 10y through roughly 5.25%, which requires a
  *new* shock — more inflation or a supply event — not the one already announced.
- decision: **CANCEL the TBF order, keep the TLT position, stop unchanged at 78.60.**
  TBF is unfilled, so cancelling costs nothing and removes the contradiction without
  closing a live position on a term-premium view I cannot adjudicate today (no history,
  no ATR, no term-premium series fetched).
- Honest caveat: this is not a claim that TLT is a good trade. It is +0.05% in 36 days and
  it is a long-duration bet taken against the direction of policy. It keeps its stop; if
  78.60 trades, the view is wrong and the position is gone.
- Dated catalyst for both: **November PCE, Wed 2026-12-23**, the Fed's preferred gauge.

## [06:18 ET] CATALYST HUNT — the equity earnings calendar next week is empty
source: scripts/market_data.py earnings --days 14 (finnhub), 77 entries to 2026-12-31
- Everything reporting 2026-12-21 → 2026-12-24 is a micro cap or a closed-end fund.
  The only names with a revenue estimate above $100M are **EBF** (Ennis, 12-21, $102M est),
  **EPAC** (Enerpac, 12-22, $170M est) and **WS** (Worthington Steel, 12-23, $3.03B est).
  Nothing in the S&P 500 reports in the window.
- **Conclusion: there is no equity earnings catalyst next week.** Combined with one macro
  print (PCE, Wed) and three and a half sessions, the catalyst lane in equities is dry.
- Per `config/strategy.md` ("a day with no earnings and a quiet calendar should shift time
  from catalyst hunting into durable mispricings rather than padding the trade lane with
  weak setups"), the budget moves to position management, the rates/PCE view, and crypto —
  which is also the only class where I have a verified ATR today.

## [06:24 ET] POSITION UPDATE — ADBE — reclassify to long_term, PRIMARY DOC READ
Opened 2026-12-02 at 218.00, no stop, Fri close **205.09 (-5.9%)**, published target 331.10.
The position was held through earnings — Q4 FY26 landed **2026-12-09**, after the entry.

**Read the primary document** — Exhibit 99.1 to the 8-K filed 2026-12-09:
https://www.sec.gov/Archives/edgar/data/796343/000079634326000177/adbeex991q426.htm
- Q4 FY26 revenue **$6.87B** (6,866M); Q4 non-GAAP diluted EPS **$6.38**
- FY26 revenue **$26.64B**; FY26 operating cash flow **$10.45B**
- Ending ARR **$28.10B, +9.5% y/y**
- **FY27 targets: revenue $27.90–28.10B; non-GAAP diluted EPS $28.00–28.20;
  ending ARR to grow approximately 3%; operating cash flow approximately $11B**

Valuation, method shown (profile: mcap $79.82B, 389.2M shares; price 205.09):
- 205.09 / 28.10 (FY27 guided non-GAAP EPS midpoint) = **7.30x forward earnings**
- 79.82B / 11.0B (FY27 guided OCF) = **7.26x operating cash flow**; 7.64x on FY26's actual 10.45B
- That is a 45%-non-GAAP-operating-margin software business at ~7x cash flow. The market is
  pricing terminal decline, and the company is guiding cash flow **up** (10.45 → ~11.0B)
  while ARR growth decelerates.
- Target anchor: **11x FY27 guided EPS = $309.10**. Deliberately below the published 331.10
  (11.8x) — I am lowering the target, not defending it.
- Bear case anchor: **5.5x FY27 guided OCF = $60.5B / 389.2M = $155.45**, call it $155.
  5–6x cash flow is where declining enterprise software trades; 5.5x is the midpoint.
- From an accumulation entry of 192: (309.10-192)/(192-155) = **3.17:1**, clears the 2.5 floor.
  **From Friday's 205.09 it is only 2.07:1 and would NOT clear** — which is exactly why the
  instruction is to accumulate lower rather than to add at the market.

Measured positioning, and it cuts AGAINST the idea — recorded rather than buried:
- `analysts ADBE`: revision_direction **deteriorating**, bullish share **33.3% (-5.8pts** over
  four months), and the first `strong_sell` appeared in the 2026-12-01 period (0 → 1).
  Holds 23, sells 6, against 15 buy/strong-buy.
- Q4 non-GAAP EPS 6.38 vs 6.4551 estimate = **-1.16% surprise, a miss** (finnhub). Some
  press coverage called it a beat; the fetched surprise figure says otherwise and I am using it.
- `insiders ADBE`: **23 sells / $51.3M against 1 open-market buy / $1.95M**, net -$49.4M over
  six months. Four Form 4s filed 12-17 and a Form 144 on 12-15, i.e. selling continued after
  the print. Sales are weak evidence alone, but 23-to-1 is the direction.
- Because these are bearish, they are NOT counted toward conviction. Conviction is 3 distinct
  supporting kinds — primary_document, valuation_anchor, counter_argument_answered — = **4**.
- decision: **convert from a stopless swing to long_term with a named invalidation**, lower the
  target to 309, do not add at 205, accumulate 175–200.

## [06:23 ET] POSITION UPDATE — CAG — **CLOSE IT**, PRIMARY DOC READ
Opened 2026-11-14 at 14.40, **no stop**, Fri close **12.97 (-9.9%)**, published target 19.48 (+50%).

**Read the primary document** — Exhibit 99.1 to the 8-K filed 2026-09-30, Q1 FY27
(quarter ended 2026-08-30):
https://www.sec.gov/Archives/edgar/data/23217/000002321726000052/tmb-ex99d1.htm
- Q1 net sales **$2,595.9M, -1.4% reported, organic -1.1%**; adjusted EPS $0.41, +5.1%
- Q1 free cash flow **$(127.9)M**; Q1 net leverage **3.99x**
- FY27 guidance, reaffirmed: **organic net sales change of (3)% to (1)%** vs FY26,
  adjusted operating margin 10.0–10.5%, **adjusted EPS $1.40–$1.50**, FCF conversion >90%,
  **net leverage ~4.0x at fiscal year end**
- Profile (finnhub): market cap **$6.19B**, 477.41M shares

Valuation, method shown: 12.97 / 1.45 (FY27 guided adj EPS midpoint) = **8.94x**.
- Target anchor: 11x 1.45 = **$15.95**. The published 19.48 is 13.4x and I cannot defend it
  on a business guiding its own top line to shrink.
- Bear case anchor: organic decline persists and margin slips to the low end → EPS ~1.20;
  at 8x = **$9.60**, at 7x = $8.40. Call it **$9.50**.
- R:R from 12.97 = (15.95-12.97)/(12.97-9.50) = 2.98/3.47 = **0.86:1**. Against the published
  19.48 it is still only **1.88:1**. Both are far below the 2.5 long_term floor and there is
  no stop to measure a swing floor against.
- The comparison that settles it: ADBE is 7.30x forward earnings with cash flow guided UP.
  CAG is 8.94x with the top line guided DOWN 1-3% and **4.0x net leverage**. Higher multiple,
  shrinking revenue, levered balance sheet. It is the strictly worse of the two.
- Dividend: halved in July 2026 to $0.70 annualised; the 2026-12-17 declaration of $0.175/qtr
  confirms the new rate. At 12.97 the yield is 5.40%. The Q1 release still shows $0.35 paid in
  the Aug quarter — the last payment at the old rate.
  source: https://www.conagrabrands.com/news-room/news-conagra-brands-announces-quarterly-dividend-payment-prn-122957
- Insider, disclosed because it cuts AGAINST closing: CEO **John P. Brase bought 35,000 shares
  at $14.5895 on 2026-07-17** ($510,632), the only transaction either way in six months
  (finnhub). He is -11% on it.
- Earnings date: secondary sources say 2027-01-06, but **CAG does not appear in the fetched
  finnhub calendar out to 30 days** (which does carry LW 2027-01-04 and STZ 2027-01-05), so I
  am NOT treating it as a verified dated catalyst.
- Correlation note: the book also holds **KHC** (+2.1%, Fri 23.49) — the same packaged-food
  bet. Closing CAG removes the weaker leg of a correlated pair rather than the position itself.
- decision: **CLOSE at Monday's open.** A stopless position, 10% down, in a levered business
  guiding negative organic growth, that cannot clear its reward-to-risk floor at any target I
  can defend.

## [06:23 ET] POSITION UPDATE — CVS — HOLD, the insider buy is above the market
- Entry 80.00 (2026-11-05), stop 71.50, target 101.50, Fri close **79.01 (-1.2%)**.
- `insiders CVS`: **President Prem S. Shah bought 23,855 shares at $83.895 on 2026-11-06**
  = $2,001,315 open-market, zero sells in six months (finnhub). He paid **6.2% above
  Friday's close**, one day after this position was opened.
- decision: **hold, levels unchanged.** It has a stop at 71.50, it is roughly flat, and the
  only new information found is an insider buy above the current price. Nothing to change —
  which is itself the decision, rather than an omission.
- Not captured as a separate recommendation: there is no change to publish. Logged here so
  synthesis can say "held, reviewed, unchanged" rather than leaving it silent.

## [06:28 ET] VENUE CHECK — Robinhood futures, and the right bitcoin contract month
- Robinhood Derivatives lists **Micro Bitcoin futures (MBT)**; a broker review puts initial
  margin at $2,480/contract. Micro Ether (MET) is **not confirmed** by anything I fetched —
  so no /MET idea today.
  source: https://brokerchooser.com/broker-reviews/robinhood-review/micro-futures-fees
  source: https://www.barchart.com/story/news/33121416/hood-unveils-micro-futures-for-btc-sol-xrp-riding-on-crypto-demand
- Robinhood also launched **crypto perpetual futures** (BTC, ETH, SOL, XRP, DOGE, ADA, LINK,
  HYPE; up to 10x on BTC/ETH) via Bitstamp, reportedly to US customers from 2026-12-08.
  Sources conflict on the rollout date, so I am NOT building an idea on perps.
  source: https://www.blockhead.co/2026/09/30/robinhood-brings-leveraged-crypto-perpetual-futures-to-us-customers-launches-ai-trading-agents/
- **CME MBT contract calendar, fetched** — this is the fact that decides the contract month:
  | Contract | Symbol | Expiration |
  | Dec 2026 | MBTZ2026 | **2026-12-24** |
  | Jan 2027 | MBTF2027 | **2027-01-29** |
  | Feb 2027 | MBTG2027 | 2027-02-26 |
  source: https://www.tradingview.com/symbols/CME-MBT1!/contracts/
- So **/MBTZ6 expires this Thursday** — it is inside its final trading week and
  `config/universe.md` forbids recommending it without saying so. Any bitcoin futures idea
  today must be **/MBTF7**, which has 41 days to run.

## [06:30 ET] CRYPTO FLOWS — the earlier "5 days of outflows" claim does NOT survive checking
A second, better search contradicts the first. The defensible picture:
- Week ending **2026-12-04: -$1.80B** net outflow from US spot bitcoin ETFs, IBIT -$1.54B
  source: https://www.tokenpost.com/news/investing/69188
- Week **2026-12-07 to 12-11: +$571M INFLOW** — the first weekly inflow after **six straight
  weeks of outflows**. IBIT +$42.2M, FBTC +$606.1M.
  source: https://www.goodman-macro.com/en/articles/20261214-crypto-flows/
  source: https://www.altcoinbuzz.io/bitcoin-etfs-draw-571m-first-weekly-inflow-in-six-weeks
- **Mon 2026-12-14: -$289M**, outflows resumed; IBIT -$153.9M.
- December 1-11 MTD: **-$804.2M** (Farside-based).
- I could **not** find data for the week of 12-14 to 12-18. The "five consecutive days of
  outflows totalling over $1B" from the first search is **unverified and I am not using it.**
- Honest read: December flows are net negative and six of the last seven weeks were outflows,
  but the streak broke once. This is not flow capitulation.

## [06:30 ET] REJECTED — SHORT /MBTF7 (micro bitcoin futures) — **the two floors are incompatible**
This was the idea I most expected to capture, and the arithmetic refuses it. Recording the
numbers because the refusal is the point.
- Daily closes, last 14 (CoinGecko, computed): 12-06 **43,042** / 12-07 46,403 / 12-08 47,418 /
  12-09 47,300 / 12-10 **50,425** / 12-11 46,900 / 12-12 46,947 / 12-13 47,614 / 12-14 47,577 /
  12-15 45,710 / 12-16 44,252 / 12-17 **43,998** / 12-18 44,774 / 12-19 47,165
- **BTC is not trending down, it is range-bound 43,000–50,425 for two weeks, and the second
  low (43,998) is HIGHER than the first (43,042).** That is the fact that kills the short.
- Attempt 1 — short the range top. Entry 49,300 (SMA20 49,291). Futures swing stop floor is
  **2.5 ATR = 3,743** (ATR14 = 1,497). Stop 53,100 → risk 3,800 = 2.54 ATR ✓. For R:R 2.0 the
  target must be ≤41,500 — **below a level that has held twice**. The target is derived from
  the ratio, not from a level, which is the "targets nudged until they passed" pathology.
- Attempt 2 — wait for the breakdown instead. Entry on a daily close below 43,000, short
  42,800. Stop 46,550 = 2.50 ATR ✓ (back inside the range = thesis wrong — a real level).
  Target from the **measured move**: the 7,425-wide range projects 43,000 − 7,425 = **35,575**.
  R:R = (42,800−35,575)/(46,550−42,800) = 7,225/3,750 = **1.93:1 — fails the 2.0 swing floor.**
- Clearing 2.0 needs risk ≤3,600, i.e. a **2.40 ATR stop, under the 2.5 futures floor.**
  `config/strategy.md`: "If an idea needs a tight stop to clear the reward-to-risk floor, it
  has failed the floor." **It failed the floor. Not captured.**
- Also against it: "Extreme Fear" sentiment is the crowded side, one +$571M inflow week broke a
  six-week outflow streak, and today's move is a **$460M short-liquidation squeeze** — fuel
  spent, not supply arriving. Shorting after a -45% decline into that is late.
- WATCHLIST TERMS, if synthesis wants them: a short only becomes a trend trade on a **daily
  close below 43,000** AND a target anchored to something real below 35,575 — neither exists today.

## [06:30 ET] REJECTED — LONG ETH spot — bounce, not trend; no catalyst, no document
- ETH 1,569.91, ATR14 49.80 (3.17%), SMA20 1,487 (reclaimed), **SMA50 1,767 (11.2% above)**,
  30d high 1,756, 10d range 1,359–1,570. Today's print IS the 10-day high.
- A 2.5-ATR crypto stop is only 124.50 wide → 1,445, which sits **inside** the 10-day range and
  would be taken out by ordinary noise. An honest stop goes below the 10-day low at 1,359
  (4.2 ATR), which then needs a 1,992 target to clear 2.0:1 — **13% above the 30-day high**.
- Evidence available: technical_level + positioning (ETH/BTC 0.03328, ETH leading) = 2 kinds,
  conviction 3. **No dated catalyst, no primary document, no valuation anchor.**
- The thesis reduces to "it is up 8.8% today while below its 50-day." That is this report's
  single most expensive habit (5/59 target hits, avg -5.8%). **Not captured.**
- WATCHLIST TERMS: becomes interesting on a weekly close above the **1,767 50-day** — that
  converts it from a bounce into a trend change. Not before.

## [06:33 ET] THE ARITHMETIC OF HOLDING A WINNER NEAR ITS TARGET
Three positions sit at or near target and the same calculation decides all three. What matters
is not the gain accrued, it is the reward still on offer against the gain that can be given back:
| Sym | Fri close | Target | Reward left | Gain accrued | Stop | Give-back to entry |
| --- | --- | --- | --- | --- | --- | --- |
| KMX | 60.25 | 59.50 | **past it** | +18.7% | 46.50 | 15.7% |
| ITB (short) | 84.32 | 82.08 | **2.66%** | +9.8% | 99.07 (17.5% away) | 10.9% |
| VZ | 50.11 | 51.00 | **1.78%** | +8.9% | 43.85 (12.5% away) | 8.2% |
- ITB: 2.66% of remaining reward against a stop 17.5% away is a **0.15:1** proposition from here.
  Even a protective buy-stop at 88.00 only makes it 2.66% reward against 4.4% risk = 0.6:1.
- VZ: 1.78% reward against 12.5% of stop distance is **0.14:1**.
- Neither is a trade any more; both are a bet that nothing happens over a holiday week.
- Against that: HII (+17.7%, target 5.3% away) and NRG (+10.7%, target 19.0% away) still have
  real distance to run and are NOT in this group. This is not a blanket de-risking.
- Note on *why I am not simply tightening the stops*: moving a stop through the entry on a
  filled position makes the computed risk negative and the published reward-to-risk meaningless,
  and `CLAUDE.md` is explicit that walking a stop in is how this report has previously made a
  ratio look good while making a trade worse. Where the honest answer is "take it", I take it.

## [06:33 ET] POSITION UPDATE — ITB — **COVER THE SHORT**
- Short from 93.50 (2026-12-08), Fri close **84.32 (+9.8%)**, target 82.08, stop 99.07.
- Stored ATR from this repo's own validation run: **atr14 = 2.6724 as of 2026-12-16**
  (`reports/2026-12-16/report.json`). The original stop was 5.57 from entry = **2.08 ATR**,
  which cleared the 1.8 ETF floor. The target now sits **0.84 ATR** below Friday's close.
- Thesis is fully intact — the 10-year is at 4.99%, the Fed hiked on 12-09 and projects two
  more in 2027 — but an intact thesis is not a reason to hold for 2.66%.
- **New home sales print Wed 2026-12-23** is directly on this thesis, and it is the honest
  argument for holding. It is not enough: the print can deliver the last 2.66% or it can
  surprise and hand back the 9.8%, and the position is not being paid for that asymmetry.
- Repetition note: ITB has been published **4× in 10 days**. A fifth publication is only
  defensible because it is an exit, not a re-pitch.
- decision: **cover at Monday 2026-12-22 open.**

## [06:33 ET] POSITION UPDATE — VZ — leave the 51.00 limit, add a time stop
- Long from 46.00 (2026-11-22), Fri close **50.11 (+8.9%, +3.38% on Friday)**, target 51.00,
  stop 43.85. Target is **1.78% away**.
- **I could not find any news explaining Friday's +3.38%.** Searched; the results are all from
  earlier in 2026 (Q4 beat 2026-01-30 at 44.52, Q1 beat 2026-04-27 at 48.10). I am not
  inventing a reason. Treating an unexplained 3.4% single-day move in a telecom as a reason
  to extend the target would be exactly that.
- decision: **leave the 51.00 limit working; if it has not filled by the early close on
  Thu 2026-12-24, sell at market.** Stop stays at 43.85 — I will not publish a tightened
  equity stop today because there is no ATR to justify the distance.

## [06:36 ET] **PHANTOM ORDERS — two live buy orders exist that nobody ever intended**
This is the most consequential finding of the run and it is not a market call.
`prior_context.md` lists `XLU BUY @ 43.3` and `OXY BUY @ 54.0` as awaiting entry, published
2026-12-12. **Both of those publications were CLOSE instructions, not buys.** From the
2026-12-12 report itself:
- XLU: `"AMENDMENT - CLOSE. The position closed Friday at 41.81, one cent above its own 41.80
  stop"`, action `"CLOSE THE POSITION at Monday open, at market"`, entry condition
  `"UNCHANGED AND NOT ACTIONABLE - the 2026-11-02 fill, restated because a filled entry is
  never amended. Do NOT treat 41.81 as a cheaper entry"`.
- OXY: `"AMENDMENT - CLOSE. The position has already traded THROUGH its own stop: last 50.11
  against a published stop of 50.15"`, action `"CLOSE THE POSITION at Monday open, at market"`.

`state/open_positions.json` shows what happened — four rows, two real and two phantom:
| opened | symbol | dir | entry | status | filled |
| 2026-09-24 | OXY | buy | 54.00 | **stopped** | 2026-11-10 |
| 2026-11-02 | XLU | buy | 43.30 | **stopped** | 2026-11-02 |
| **2026-12-12** | **XLU** | **buy** | **43.30** | **pending** | — |
| **2026-12-12** | **OXY** | **buy** | **54.00** | **pending** | — |

MECHANISM, and it is the documented rule working on bad input, not a bug in the rule:
`merge_report` enforces one live position per `(symbol, direction)` and — correctly —
treats a re-publication after a position has CLOSED as a new trade ("Re-trading the same
name is not deduplication"). Both prior rows were already `stopped` on 12-12. So restating
the historical entry inside a close instruction was read as a fresh buy order at that
price, and a new `pending` row was opened. The close instruction created the opposite of
a close.
CONSEQUENCE: the book is carrying a resting buy at **54.00 for OXY, which closed at 50.14 —
7.7% ABOVE the market** — and a resting buy at **43.30 for XLU against 42.97, 0.8% above**.
An OXY buy limit 7.7% above the market is not a limit, it is a market order waiting for
someone to notice.
- decision: **CANCEL BOTH.** Captured as explicit cancel instructions.
- Does this contaminate today's output? Checked: **no.** KMX, CAG, ITB, VZ and ADBE are all
  `open` right now, so merge_report will amend the live row rather than open a new one. The
  trap only springs when the prior row has already closed. MU and TBF are published as
  `wait`/cancel with no fill, which is the same shape as before — synthesis should keep their
  `position_size_pct` at 0 and their entry conditions marked void so nothing reads as an order.

## [06:36 ET] AWAITING ORDER — ARKK short @ 78.50 — KEEP IT
- `state/open_positions.json`: opened 2026-12-03, short 78.50, target 64.00, stop 85.00, pending.
- Fri close **76.70 (+2.31%)**. Entry sits 2.3% above the market, which for a short is selling
  into strength rather than chasing — the correct direction for a limit, and close enough to
  fill, unlike the /MBTZ6 order that sat 57% away for 39 days.
- Regime fit: short long-duration speculative growth with the Fed hiking and projecting +50bp
  across 2027 is aligned, not contrarian. Stop 85.00 is 10.8% above the market.
- decision: **leave the order working, unchanged.** No new information, no amendment. Not
  captured as a recommendation because there is nothing to change — logged so synthesis can
  say it was reviewed.

## [06:35 ET] POSITION REVIEW — the eight held unchanged, and the rule that separates them
Every open position was marked and reviewed. Eight are **held with levels unchanged**, which
is a decision, not an omission — there is nothing to amend, so no recommendation is captured
for them and the stored levels already carry the instruction.

THE RULE I applied to winners, stated so it is a rule and not a mood: close when the
**remaining reward to target is under roughly 3%**, because at that point the reward left is a
rounding error against the gain exposed. Hold when there is materially more than that AND the
evidence is improving. That is why ITB (2.66% left) and VZ (1.78% left) are closed above while
HII (5.3% left) and NRG (19.0% left) are not.

- **HII** — long 262.00, Fri **308.50 (+17.7%, +3.81% Friday)**, target 324.81 (5.3% away),
  stop 238.50. `analysts HII`: revision direction **improving**, bullish share **61.1% (+2.3pts)**,
  3 strong-buy / 8 buy / 7 hold / **zero sells**. Earnings surprises **+23.5% (Q3)** and
  **+37.2% (Q2)** — two consecutive large beats. Insiders: 2 sells, -$4.49M (weak evidence alone).
  decision: **HOLD, unchanged.** Improving revisions and back-to-back 20-40% beats against 5.3%
  of remaining reward is not the ITB situation.
- **NRG** — long 96.77, Fri **107.15 (+10.7%)**, target 127.53 (19.0% away), stop 86.00.
  `analysts NRG`: **improving**, bullish share **85.7% (+4.7pts)**, 6 strong-buy / 12 buy /
  3 hold / **zero sells**; Q3 surprise **+39.1%** (Q2 was -13.1%). Insiders: 2 sells, -$1.76M.
  decision: **HOLD, unchanged.** The most favourably rated name in the book with the most room.
- **KHC** — long 23.00, Fri 23.49 (+2.1%), target 28.09, stop 21.20. No buys, 1 sell in six
  months. decision: **HOLD, unchanged** — and note it is now the book's *only* packaged-food
  position once CAG closes, which removes a correlated pair rather than the exposure.
- **ABT** — long 103.00, Fri 104.93 (+1.9%), target 117.34, stop 96.80. decision: **HOLD.**
- **RTX** — long 199.00, Fri 201.70 (+1.4%, +2.60% Friday), target 226.50, stop 186.00.
  decision: **HOLD.** Note RTX and HII are both defence — a correlated pair, 2 of the 3 allowed.
- **TLT** — long 80.30, Fri 80.34 (+0.05%), target 84.30, stop 78.60. decision: **HOLD, stop
  unchanged**, and the TBF cancellation above is where this decision is argued in full.
- **IWM** — short 270.50, Fri 266.81 (+1.4%), target 238.69, stop 284.50. Short small caps into
  a Fed that hiked on 12-09 and projects +50bp across 2027 is regime-aligned. Target is 10.5%
  away — plenty of room, so the harvest rule does not apply. decision: **HOLD, unchanged.**
- **UUP** — long 30.30, Fri 30.49 (+0.6%), target 31.25, stop 29.84. Long dollar into a hiking
  Fed is the cleanest regime fit in the book. decision: **HOLD, unchanged.**
- **CVS** — reviewed at 06:23 above: **HOLD**, insider bought $2.0M at 83.895, above the market.

**THE GAP I AM NOT HIDING:** every one of these winners carries its original stop, 12-23% below
(or above) the market, so the accrued gains are effectively unguarded. The normal repair is to
trail the stop, and I am **not** publishing one, for two reasons stated plainly: there is no ATR
for any equity today (every daily-history provider is down), so any trailing distance would be a
number I liked rather than one I could defend; and moving a stop to or through the entry on a
filled position makes the computed risk zero or negative and the published reward-to-risk
meaningless. Where the remaining reward was small enough that this mattered, I closed the
position instead. Where it was not, the gain stays unguarded and this note is the disclosure.

## [06:37 ET] KMX — the driver of Friday's +7% found; it STRENGTHENS the exit
Earlier I captured the KMX close at conviction 2 because I could not explain the move. Now I can.
- **Q3 FY2027 results released 2026-12-17** (quarter ended 2026-11-30), not 12-18.
  Revenue **$6.68B, ~3.1% above consensus**; GAAP EPS **$0.58 vs $0.43** a year earlier.
  source: https://finviz.com/news/434526/carmax-reports-third-quarter-fiscal-2027-results
- Comparable-store used unit sales **+13.5% y/y**; 193,935 retail used units, +14.4%.
  source: https://www.goodcarbadcar.net/carmax-q3-fy2027-used-retail-units-up-14-percent-thinner-margin/
- **But the composition is poor**: gross profit per retail unit **fell ~$74 to $2,161**;
  CarMax Auto Finance income **-17.7% to $143.8M**; loan loss allowance **up to 3.15%** of loans
  held for investment. A $0.20 non-cash pension settlement charge drove the GAAP/adjusted gap,
  with ~$28M more expected in Q4. One write-up puts it exactly: volume bought with price, CAF
  weakness, and a comp wall ahead.
  source: https://finviz.com/news/434843/carmax-crushes-estimates-as-price-driven-volume-surge-pays-off-but-caf-weakness-and-a-looming-comp-wall-cap-the-celebration
- Shares were ~47.81 on 2026-12-15, two days before the print, and closed 60.25 on 12-18:
  **+26% in three sessions**.
- READ: the target was not reached by drift, it was reached by a 26% three-day repricing on a
  beat whose margin and credit lines both deteriorated. That is the best possible moment to be
  a seller and the worst to decide to hold for more. **Exit instruction re-captured with this
  evidence; conviction honestly rises from 2 to 4** (dated_catalyst, technical_level,
  counter_argument_answered).

## [06:39 ET] CONVICTION AUDIT — for phase 2b/2c, with a conflict named rather than hidden
Audited all 13 captures against the `config/strategy.md` table (distinct evidence kinds →
score: 1 kind=2, 2=3, 3=4, 4+=5). Counts as captured:

| Symbol | distinct kinds | conviction captured | table-supported |
| KMX | 3 | 4 | 4 ✓ |
| ADBE | 3 | 4 | 4 ✓ |
| CAG | 3 | 4 | 4 ✓ |
| ITB | 3 | 4 | 4 ✓ |
| VZ | 2 | 3 | 3 ✓ |
| MU | 3 | **3** | 4 — understated |
| TBF | 3 | **3** | 4 — understated |
| OXY | 4 | **4** | 5 — understated |
| XLU | 4 | **4** | 5 — understated |
| /MBTZ6 | 4 | **4** | 5 — understated |
| KXFEDDECISION-26DEC-H0 | 4 | 5 | 5 ✓ |
| KXFEDDECISION-26DEC-H26 | 4 | 5 | 5 ✓ |

**The understatements are deliberate and here is the conflict.** The evidence table says the
score is the count of distinct kinds. But the 2026-12-12 red team lowered XLU from 4 to 3 for a
specific, correct reason, quoted from that report: *"the three confirmations counted — price on
its own stop, the FOMC statement, and the datacenter bull case reassigned to a different horizon
— are confirmations of the exit, not of the long the row's `direction` records. merge_report
would write a 4 onto the stored position and re-file a realised loser upward."*

That applies to most of today's report, because most of today's report is exits and cancels
carried on `direction: buy` or `short` rows. Ten of thirteen captures have
`position_size_pct: 0`. A conviction 5 on "cancel this dead order" is arithmetically correct
under the table and would nonetheless write a 5 onto a closed or phantom position and corrupt
the by-conviction performance table — which prior_context already shows is barely readable
(39 of the first 57 ideas scored 3).

**RECOMMENDED RESOLUTION, for the red team to apply or overrule:** on any idea whose
`position_size_pct` is 0 — i.e. every close, cancel, void and retire instruction — cap
conviction at 3, because the evidence confirms the *exit*, not the direction the row records.
Leave ADBE (a real 4, size 4%, evidence supports the long itself) and VZ (3) alone. I have not
rewritten the captures to do this myself because the conviction scale is `config/strategy.md`'s
to set and this is a judgement that belongs to phase 2c, not to research — but it should be
applied, and the two Fed contracts at 5 are the most distorting if it is not.

## [06:39 ET] CORRELATION CHECK — the book after today's instructions
Executing today leaves roughly ten positions plus one resting order. Grouped by driver:
- **Fed tightening / high rates:** UUP long, IWM short, ARKK short (resting) = **3 — at the
  correlation cap.** Nothing further rate-driven may be added, which is a second, independent
  reason the TBF, XLU and OXY orders should go rather than be repriced.
- **Against that same driver:** TLT long — the contrary position, argued in the TBF note.
- **Defence:** HII, RTX = 2 of 3 allowed.
- **Healthcare:** ABT, CVS = 2.
- Singles: KHC (packaged food, once CAG closes), NRG (power), ADBE (software).
- No group breaches the 3-idea cap, and the tightening group is exactly at it.

## [06:41 ET] EVENT CONTRACTS — the lane is closed today, and it is a data outage not a choice
`config/strategy.md` and `config/universe.md` both say event contracts are wanted and should be
hunted actively. I hunted and cannot publish one, for a specific reason:
- `market_data.py events "<topic>"` is close to unusable for finding a series: it fetches the
  first 200 open markets and filters client-side, so a search for "Fed" returned four
  sports/parlay markets whose ticker hashes happen to contain the letters FED, and
  "FEDDECISION" returned zero.
- Queried the Kalshi API directly by series instead. `KXFEDDECISION` lists **45 open markets**
  spanning the January 2027 FOMC (close 2027-01-27) out to January 2028 — so the series the
  report has traded before is live and the right January contract exists
  (`KXFEDDECISION-27JAN-H25`, hike 25bps).
- **But every one of them returns `null` for `yes_bid`, `yes_ask`, `no_bid`, `no_ask`,
  `last_price`, `volume` and `open_interest`**, both in the list endpoint and when fetched
  individually by ticker.
- Widened the check to rule out a series-specific problem: of **100 open Kalshi markets pulled
  at random, 0 carried any bid, ask or last price and 0 had volume above zero.**
  The public quote feed is returning nulls across the board.
- CONSEQUENCE: `universe.md` requires an event-contract idea to state the market's implied
  probability against my own and explain the gap. **With no price there is no implied
  probability, so no event contract can be honestly published today.** This is also why the
  only event rows in today's output are the two retirements.
- Worth noting for a future run: the market pricing **~67% odds of a 25bp hike at the January
  2027 FOMC** is a live, quotable disagreement if the feed returns — the Fed's own dot plot
  implies +50bp across 2027 and `KXFEDDECISION-27JAN-H25` is the instrument. Not actionable
  without a price.

## [06:42 ET] NOTE FOR PHASE 2b — win_probability nulls are deliberate
`win_probability` is set only where a position still has a live path to a target: KMX 0.90
(target already exceeded at Friday's close, so this is near-certain rather than a forecast),
ITB 0.42 against a 2.05:1 baseline of 0.328, and VZ 0.45 against a 2.33:1 baseline of 0.300.
It is **null on every zero-size instruction** — MU, TBF, CAG, OXY, XLU, /MBTZ6 and both Fed
contracts — because there is no position and therefore no probability of reaching a target
before a stop. `check_expectancy` should treat those as not-applicable rather than as failures.
ADBE is long_term and is judged against `bear_case_price` 155.00, not a stop, per the strategy
table; its 3.17:1 is measured from the 192.00 accumulation entry, and the note at 06:24 records
that from Friday's 205.09 it is only 2.07:1 — which is precisely why the instruction forbids
adding at the market.

## [06:42 ET] WHAT THIS REPORT IS TODAY
A **ledger-repair and harvest report**, published on a Saturday with the US cash market closed.
It contains no new entry, and that is a conclusion rather than an unfinished job:
- **Daily price history was unavailable from every provider for the second consecutive day**
  (nasdaq ReadTimeout, yahoo HTTP 429, stooq behind a JavaScript proof-of-work challenge,
  twelvedata and alphavantage keyless), so there is **no ATR for any equity or ETF**, and
  `config/strategy.md` requires a swing stop to clear 2.0 ATR before it can publish. No honest
  new swing entry was possible. I found and used a workaround that does work — CoinGecko
  hourly data aggregated to daily bars gives a real ATR for crypto — and the one asset class
  where a stop could be verified is the one where the idea then **failed the floor on the
  arithmetic** (see the /MBTF7 rejection at 06:30).
- **No equity earnings catalyst exists next week.** Everything reporting 12-21 to 12-24 is a
  micro cap or a closed-end fund; nothing in the S&P 500 reports in the window.
- **The entire Kalshi quote feed returns nulls** (0 of 100 open markets priced), so no event
  contract can state an implied probability, which `universe.md` requires.
- The genuinely valuable work was therefore in the ledger, and it found real money at risk:
  **two phantom buy orders — OXY at 54.00, 7.69% above the market, and XLU at 43.30, 0.77%
  above — both created by publishing CLOSE instructions that restated the original entry on
  positions which had already stopped out.** Neither was intended by any prior report. That is
  the single most consequential item here.
- Three winners are harvested on a stated rule (close under ~3% of remaining reward): KMX past
  target after a +26% three-session earnings repricing of poor composition, ITB covered at
  +9.8%, VZ time-stopped at the 12-24 early close. Five stale orders are retired. One position,
  CAG, is closed as a loser that could not clear its floor at any defensible target. One, ADBE,
  is reclassified from a stopless swing into a long_term holding with a named invalidation, a
  lowered target and an explicit instruction NOT to add at the market.
- The regime fact that frames all of it: **the Fed hiked on 2026-12-09 to 4.00-4.25% and
  projects +50bp more across 2027**. Several things on this book were positioned for the
  opposite, and TBF/TLT were positioned for both at once.

## [06:42 ET] RESEARCH COMPLETE
- **candidates: 13 captures, 12 distinct symbols** (KMX captured twice; the second supersedes
  the first and raises conviction 2 → 4 after the earnings driver was found).
  Ten carry `position_size_pct: 0` — closes, cancels, voids and retirements. Two carry live
  size: ADBE 4% (long_term, accumulate lower, do not add at market) and VZ 2% (work the limit).
- **Coverage gaps:**
  - No new entry in any asset class. Reasoned above; not an omission.
  - **No intraday idea** — precise intraday levels are exactly what the history outage removes,
    and the market is shut anyway.
  - **No new long_term idea beyond the ADBE reclassification.** This is the lane that needs no
    ATR and it is the one real gap: I spent the budget on fourteen open positions and a
    corrupted ledger instead. A fresh de-rated-quality thesis was not started rather than
    started badly.
  - No small/micro-cap work at all — liquidity and dilution checks need price history.
  - No `relstrength` or `implied` figures anywhere (both depend on the dead history feed), so
    nothing in this report is checked against what options already price.
  - Could not explain VZ's +3.38% Friday session, and said so rather than inventing a reason.
  - CAG's 2027-01-06 earnings date is secondary-sourced and absent from the fetched 30-day
    calendar, so it is not relied on.
  - No VIX, no index level, no gold, no crude, no dollar index this run.
- **Sources that failed:** `market_data.py history` — all five providers, four attempts with
  backoff (nasdaq ReadTimeout, yahoo HTTP 429 on query1 and query2, stooq JS challenge,
  twelvedata/alphavantage no key); `market_data.py macro` markets block — 11 of 12 symbols
  (finnhub refuses indices, yahoo 429), only TLT returned; `market_data.py crypto` inside the
  macro call (worked standalone); `market_data.py events` — functional but cannot find a series,
  and the Kalshi feed itself returns null prices for every market; `relstrength` and `implied`
  (depend on history); news.adobe.com (figures live only in a linked PDF — went to the
  SEC-filed Exhibit 99.1 instead, which is the better source anyway);
  robinhood.com futures-availability article (HTTP 404 — verified the contract calendar via
  the CME listing on TradingView instead).
- **Sources that carried the run:** finnhub quotes/profile/insiders/analysts/earnings, FRED,
  SEC EDGAR full-text (Adobe and Conagra exhibit 99.1 both read directly), CoinGecko
  simple/price and market_chart, the Kalshi series endpoint, and this repo's own
  `state/open_positions.json` and prior `reports/` — which is where the phantom orders were found.

## [06:44 ET] REJECTED — MU as a long_term idea — cyclical at peak earnings, bear case undefended
Having voided the MU swing entry this morning, the fair follow-up question is whether Micron is
a long_term holding at 806.37 instead. Checked, and the answer is no — but the figures are worth
keeping because they are striking:
- Profile (finnhub): market cap **$1.033 trillion**, 1,131.42M shares, price 806.37.
- Quarterly EPS actuals: **Q Dec-period 39.93** (est 39.3884, +1.4% surprise), Sep 33.42
  (+2.6%), Jun 25.11 (+17.3%). EPS has risen **59% across two quarters**.
- Annualising the latest quarter: 39.93 × 4 = 159.72 → **5.05x earnings**. On a trailing
  estimate it is roughly 7x.
- `analysts MU`: **91.2% bullish** — 18 strong-buy, 34 buy, 5 hold, **zero sells**. Revision
  direction prints "deteriorating" but only by 0.2pts, so it is effectively flat at a very high level.
- So: 5x earnings, 59% two-quarter EPS growth, near-universal analyst support, and the stock fell
  6.2% on a beat while the Nasdaq rose 1.6%.

**WHY IT IS NOT CAPTURED.** That profile is the textbook signature of a cyclical at a cycle peak:
record earnings, a single-digit multiple, and a falling price are what a memory maker looks like
when the market has decided the next quarter is the top. A low multiple on peak earnings is not
cheap — it is the market pricing the E down, and buying it is the single most reliable way to
lose money in semiconductors. The long_term floor requires a **bear case with a price**, and an
honest one here means mid-cycle earnings power for a DRAM/HBM business, which I cannot defend
without reading the 10-Q and the HBM supply-agreement disclosures. I did not read them.
- For the record, the arithmetic that would have to work: at a $600 bear case (mid-cycle ~$60
  annual EPS at 10x) and a $1,280 target (current $160 run-rate at 8x), reward-to-risk is
  **2.30:1 — below the 2.5 long_term floor**; against yesterday's published 1,255 target it is
  2.18:1. Both numbers rest on a mid-cycle EPS I invented, which is exactly the kind of
  "defended number" that is not defended. **Not captured.**
- WATCHLIST TERMS: worth real work on a future run with the 10-Q in hand — specifically whether
  HBM is contracted far enough forward to break the cycle. That is the question, and it is a
  reading task, not a pricing task, so the history outage is no excuse for not having done it.

## [06:44 ET] NEW RESEARCH STOPPED — consolidation only from here
At roughly 70% of budget as required. Everything found is already captured or logged above;
nothing is being held back for a later write-up.
