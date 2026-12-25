# Research log — 2026-12-25

## [06:02 ET] SETUP
- Run start 06:01 ET Fri 2026-12-25. Budget ~60 min -> hard stop ~07:01 ET.
  Minute-20 deadline 06:21 ET; 70% mark 06:43 ET.
- **US equity markets CLOSED today (Christmas Day, NYSE/Nasdaq holiday).**
  CME equity-index/metals/energy futures also closed Dec 25 (reopen 18:00 ET).
  Crypto trades 24/7. Treat this as a weekend-shaped run per
  config/strategy.md "Weekend behavior": crypto + event contracts are the
  actionable lane; equities are week-ahead prep for Mon 2026-12-28 open.
- Last equity prices available are Thu 2026-12-24 closes (half session, 13:00
  ET close). Any equity price quoted today is a PREVIOUS CLOSE, not stale data.
- Prior context read: 13 open positions, 8 awaiting entry, 61 closed.
  Track record 6/61 to target (10%), avg -5.4%. Sample is well past the
  15-trade noise floor overall, so the bar goes UP today, not down.
  Conviction-2 lane is 0/8 avg -9.4% -> any conviction-2 idea today must be
  genuinely asymmetric, not a thin swing.
- Repetition watch: ITB 5x, VZ 4x, TLT 3x, HII 3x, /MBTZ6 3x. Do not re-pitch
  without a concrete change.

## [06:05 ET] CRYPTO TAPE — source: coingecko via market_data.py
- BTC $50,373 (+4.73% 24h), 24h vol $39.1B, mcap $1.014T
- ETH $1,609.91 (+3.12%), vol $12.7B
- SOL $62.34 (+3.43%), DOGE $0.050938 (+1.90%), LINK $8.02 (+2.06%),
  AVAX $6.04 (+1.64%)
- Read: this is a deep crypto bear market with a sharp 24h bounce. The report's
  own unfilled `/MBTZ6` SHORT @ 74,075 from 2026-11-09 never filled, which
  dates the top above here and confirms BTC has lost ~1/3 since. ETH at 1,610
  and SOL at 62 are multi-year-type levels.
- Everything is green together and by similar magnitude (BTC 4.7 > ETH 3.1 >
  SOL 3.4 > alts 1.6-2.1): a beta bounce, not a rotation. One driver.
  Correlation cap applies hard across crypto today.

## [06:10 ET] LEVELS — BTC structure (coingecko daily + 4h aggregated to daily)
- 120d high 86,597 (2026-09-22). 120d low 43,042 close / **42,516 intraday
  (2026-12-16)**. Now 50,373.
- SMA20 46,900 | SMA50 56,631 | SMA100 69,318 -> price above SMA20 only.
  Textbook severe downtrend; this is a counter-trend bounce, not a new uptrend.
- Daily ATR14 = **$2,235 (4.48% of price)**, computed from CoinGecko 4h candles
  aggregated to daily true ranges, 31 bars.
- Recent daily closes: 12/16 C 43,750 (L 42,516) -> 12/25 C ~49,900, i.e.
  **+18.5% off the low in 9 days**.
- Overhead structure: 12/23 H 49,271, 12/24 H 49,866, 12/25 H 50,103 — price is
  pressing the top of a three-day shelf right now. Next real shelf above is the
  early-Dec breakdown zone 52,886 (12/04) and then 56,600 (SMA50).
- Weekly cadence from the 120d series shows an uninterrupted staircase down
  from 84,842 (10/02) through 61,921 (11/20) to 44,774 (12/18) — no prior
  bounce in that sequence held.

## [06:10 ET] DATA GAP — price history
- `market_data.py history` is DOWN for all five sources: nasdaq ReadTimeout,
  yahoo HTTP 429 on both hosts, twelvedata/alphavantage no api key, stooq
  ConnectTimeout. Same outage reported 2026-12-22/23. No equity OHLCV/ATR
  available from the CLI this run.
- Workaround used for crypto only: CoinGecko OHLC + market_chart direct.
  There is no equivalent keyless OHLCV substitute for equities here, so
  **equity ATR and swing levels cannot be computed this run.**

## [06:16 ET] DATA GAP + WORKAROUND — event contracts
- `market_data.py events "<topic>"` returns count 0 for every topic. Two bugs,
  both confirmed against the raw API, neither a market condition:
  1. It pulls `status=open&limit=200` and filters CLIENT-SIDE. The first 200
     markets Kalshi returns are all one series (`KXMVECROSSCATEGORY`, 195 of
     200), so the needle never matches anything. A `cursor` is present and
     unused. Fix is `series_ticker=`, not a bigger limit.
  2. Kalshi has renamed its price fields to `*_dollars`
     (`yes_bid_dollars`, `no_ask_dollars`, `last_price_dollars`,
     `open_interest_fp`). The CLI reads `yes_bid`/`yes_ask`/`volume`/
     `open_interest`, so every price comes back `None` even when the market
     resolves.
- Worked around this run by querying `/trade-api/v2/markets?series_ticker=...`
  and `/trade-api/v2/markets/<ticker>` directly. Prices below are from the raw
  API in dollars; report scale is cents.
- Live series confirmed open: KXFEDDECISION (through 28JAN), KXBTCD/KXBTC
  (daily BTC), KXCPIYOY (through 27NOV), KXU3 (26DEC, resolves 2027-01-08),
  KXRECSSNBER-26/-27.

## [06:12 ET] MACRO — THE REGIME: the Fed is HIKING
source: https://api.elections.kalshi.com/trade-api/v2/markets/KXFEDDECISION-27JAN-H25
(and sibling legs; prices in cents = implied probability, fetched raw this run)

Jan 2027 FOMC ladder (meeting 2027-01-26/27, market closes 2027-01-27):
| Leg | Yes bid/ask | Last | Prev | OI |
| --- | --- | --- | --- | --- |
| **Hike 25bps** | **87/88c** | 88 | 88 | 1,154,000 |
| Hike >25bps | 1/2c | 2 | 2 | 608,364 |
| Maintain (H0) | 11/12c | 12 | 13 | 695,757 |
| Cut 25bps | 0/1c | 1 | 1 | 821,512 |
| Cut >25bps | 0/1c | 1 | 1 | 154,371 |

Mar 2027 FOMC: Hike 25bps **61/62c** (last 62, prev 60), Maintain 35/36c,
Cut 25bps 2/4c.

- **The market prices an 88% chance of a 25bp HIKE in January and a further
  61% hike in March.** This is a tightening cycle, not a cutting one, and it
  reframes the whole book. The legs sum sensibly (88+2+12+1+1 = 104, i.e. ~4c
  of bid/ask width) and OI is >1.1M on the hike leg, so this is a real,
  deeply-traded price and not a thin quote.
- Dec 2026 FOMC (closed 2026-12-09): `KXFEDDECISION-26DEC-H0` "Fed maintains
  rate" last 1c on OI 25.2M -> **resolved NO, so the Fed moved at the December
  meeting.** With January at 88% hike, December was near-certainly a hike too.
- CONSEQUENCE FOR THE OPEN BOOK: the two `KXFEDDECISION-26DEC` legs in
  "awaiting entry" (H0 YES @ 10, H26 YES @ 5) are on a market that CLOSED
  2026-12-09. They are dead tickets, not live orders. Flag to synthesis for
  removal — do not re-pitch.
- CONSEQUENCE FOR TLT: the open TLT long (entry 80.3, last 79.89, target 84.3)
  is a long-duration bet against an 88%-priced hike plus a 61%-priced follow-up.
  That is fighting the Fed. See POSITION UPDATE below.
- CONSEQUENCE FOR CRYPTO: BTC -42% from its 2026-09-22 high of 86,597 is
  consistent with a liquidity drain, which makes the current +18% bounce a
  counter-trend move against a tightening Fed rather than a cycle turn.

## [06:13 ET] EVENT MARKET — recession odds
- `KXRECSSNBER-27` "Will there be a recession in 2027?" yes **25/26c**,
  last 25, prev 28, OI 538,712, vol24 7,000. Resolves on two consecutive
  quarters of negative GDP growth Q4 2026-Q4 2027 per BEA (rules_primary read
  from the API, not a summary of it). Note this is a GDP-definition market
  despite the NBER ticker.
- `KXRECSSNBER-26` yes 0/1c, OI 896,473 -> 2026 recession effectively resolved
  NO.
- `KXU3-26DEC` ladder (Dec unemployment, resolves 2027-01-08) is quoted 0/9c
  across every strike with **OI 0 and 24h volume 0** -> not a market, no
  tradeable price. Rejected as a source of edge, not used.

## [06:15 ET] MACRO — what the Fed actually did, and why
- **Dec 8-9 2026 FOMC raised the target range 25bp to 4.00%-4.25%, unanimous
  12-0.** Second hike of 2026 (first in September, hold in October).
  source: https://www.advisorperspectives.com/dshort/updates/2026/12/09/feds-interest-rate-decision-december-9-2026
  source: https://www.investmentnews.com/equities/fed-delivers-rate-hike-as-advisors-face-prospect-of-another-in-2027/269398
- **Core driver: inflation re-accelerated.** PCE price index ran **3.8% in
  October**. The statement framed the hike as supporting "a timely return of
  inflation to the Committee's 2% goal".
  source: https://investinglive.com/central-banks/the-full-statement-from-the-december-2026-fed-decision/
- Dec SEP median projects the benchmark rate to **4.6% by end-2027** — roughly
  two more hikes — and nearly all officials submitting projections expected
  rates to rise further in 2027. Treat the 4.6% as single-sourced until the SEP
  itself is read; the DIRECTION is corroborated by the Kalshi ladder above
  (88% Jan, 61% Mar), which is independent of the press.
  source: https://www.advisor.ca/economy/policy/fed-lifts-key-interest-rate-and-signals-more-hikes-to-come-despite-trumps-pressure/
- Chair is now **Warsh** (Powell exited in 2026) — a materially more hawkish
  reaction function than the one most of this book's open positions were
  opened under.
  source: https://www.latintimes.com/fed-raises-rates-signals-more-hikes-through-2027-602494
- Hiking into political pressure: Trump has been publicly demanding cuts and
  the Committee hiked anyway, unanimously. A unanimous 12-0 under that much
  pressure is the strongest available signal that the reaction function is
  genuinely inflation-first.
  source: https://www.opb.org/article/2026/12/09/federal-reserve-raises-interest-rate-despite-trump-pressure/
- NOTE a conflicting result (nam.org, "Fed Lowers Rates Again") is from
  December 2025 and was discarded.

**REGIME SUMMARY — the lens for every idea today:** inflation ~3.8% PCE and
rising, policy rate 4.00-4.25% and going to ~4.6%, a new hawkish chair, and an
equity/crypto complex that has been de-rating since late September. This is a
tightening-into-sticky-inflation tape. It favours: real assets, energy,
short-duration cash-generative value, and anything that reprices UP with rates.
It punishes: long duration (TLT), high-multiple growth, crypto, small caps,
rate-sensitive housing (ITB). The open book's two shorts (IWM +1.4%, ITB +9.9%)
are the positions aligned with this regime; TLT is the one directly against it.

## [06:16 ET] OPEN BOOK — refreshed to the 2026-12-24 CLOSE (finnhub)
`prior_context.md` was built on 12/23 closes, one session stale. Every one of
the 13 names closed UP on the 12/24 half-session, so several figures in the
prior-context table understate the position. Figures below are the 12/24 close
(`asof 2026-12-24T21:00Z`, age ~853 min). **These are previous closes on a
closed market, not stale quotes** — next print is the 2026-12-28 open.

| Sym | Side | Entry | Target | Stop | 12/24 close | % vs entry | to target | to stop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KHC | buy | 23.00 | 28.09 | 21.20 | 24.57 | +6.8% | +14.3% | -13.7% |
| HII | buy | 262.00 | 324.81 | 238.50 | 322.18 | **+23.0%** | **+0.8%** | -26.0% |
| ABT | buy | 103.00 | 117.34 | 96.80 | 108.03 | +4.9% | +8.6% | -10.4% |
| RTX | buy | 199.00 | 226.50 | 186.00 | 211.38 | +6.2% | +7.2% | -12.0% |
| TLT | buy | 80.30 | 84.30 | 78.60 | 79.67 | -0.8% | +5.8% | **-1.3%** |
| CVS | buy | 80.00 | 101.50 | 71.50 | 80.43 | +0.5% | +26.2% | -11.1% |
| CAG | buy | 14.40 | 19.48 | 12.00 | 13.53 | -6.0% | +44.0% | -11.3% |
| IWM | short | 270.50 | 238.69 | 284.50 | 268.07 | +0.9% | -11.0% | +6.1% |
| VZ | buy | 46.00 | 51.00 | 43.85 | **51.29** | **+11.5%** | **TARGET EXCEEDED** | -14.5% |
| ADBE | buy | 218.00 | 309.10 | 187.70 | 209.30 | -4.0% | +47.7% | -10.3% |
| ITB | short | 93.50 | 82.08 | 99.07 | 84.54 | +9.6% | -2.9% | +17.2% |
| NRG | buy | 96.77 | 127.53 | 86.00 | 109.45 | **+13.1%** | +16.5% | -21.4% |
| XLU | buy | 43.30 | 46.60 | 41.80 | 43.69 | +0.9% | +6.7% | -4.3% |

Three things jump out of that table:
1. **VZ printed 51.29 on 12/24 against a 51.00 target, with a 51.42 high — the
   target FILLED on 12/24.** prior_context still carries it as open at 50.86
   because it was built on the 12/23 close. This is a closed winner, not a
   position to manage, and it must not be re-pitched. Flag to synthesis/grading.
2. **HII is 0.8% from its target** (322.18 vs 324.81, 12/24 high 323.295).
   Effectively done.
3. **The big winners carry stops 17-26% away** (HII -26.0%, NRG -21.4%,
   ITB +17.2%). A 23% gain defended by a 26%-distant stop is an unprotected
   gain, and that asymmetry is the main management problem in the book today.

## [06:16 ET] POSITION UPDATE — TLT — opened 2026-11-04, -0.8% after 51 days
- decision: **CLOSE EARLY** on the 12/28 open.
- why: the 78.60 stop sits 1.34% below the 79.67 mark, about 1.1x a normal TLT
  day and inside the 1.8 ATR ETF swing floor. Widening it to 76.50 takes
  reward-to-risk against the unchanged 80.30 entry from 2.35 to 1.05, through
  the 2.0 floor. An idea that clears the floor only on a sub-ATR stop has
  failed the floor. The 88c Jan hike is the corroboration, not the reason.
- counter kept on the page: hiking the front end can flatten the curve and
  rally the long end, which is how TLT reaches 84.30 anyway. Hence CLOSE, not
  reverse to short.
- action: captured via add_candidate.py (candidate 1).

## [06:18 ET] MACRO — rates, inflation, labour, oil (FRED, fetched direct)
`market_data.py macro` timed out twice at 100s/420s, so these came from the
FRED API directly with the repo's own key. source: https://api.stlouisfed.org/fred/

| Series | Latest | Date | Prior prints |
| --- | --- | --- | --- |
| 30y UST (DGS30) | **5.41%** | 12-22 | 5.41, 5.37, 5.38, 5.30 (12-16) |
| 10y UST (DGS10) | **5.02%** | 12-22 | 5.02, 4.98, 4.99, 4.90 (12-16) |
| 2y UST (DGS2) | 4.85% | 12-22 | 4.86, 4.81, 4.81, 4.71 (12-16) |
| 10y-2y (T10Y2Y) | +0.19 | 12-24 | 0.17, 0.17, 0.16, 0.17 |
| Fed funds effective (DFF) | 4.14% | 12-22 | flat 4.14 |
| U-3 unemployment (UNRATE) | **4.0%** | 11-01 | 4.1 (Oct), 4.2 (Sep), 4.1 (Aug) |
| Core PCE index (PCEPILFE) | 131.71 | 11-01 | 131.387, 130.977, 130.516, 130.153 (Jul) |
| 10y breakeven (T10YIE) | 2.17% | 12-24 | 2.17, 2.16, 2.15, 2.14 |
| VIX (VIXCLS) | **15.68** | 12-23 | 17.35, 17.00, 17.39, 20.38 (12-17) |
| Broad dollar (DTWEXBGS) | 125.88 | 12-18 | rising |
| WTI crude (DCOILWTICO) | **$86.64** | 12-22 | 84.47, 83.67, 83.67, **80.10 (12-16)** |

Readings that matter, in order of how much they change the book:

- **The long end is selling off, not rallying.** 30y 5.30 -> 5.41 and 10y
  4.90 -> 5.02 in four sessions, i.e. +11-12bp while the Fed hiked. The curve
  is STEEPENING (+0.16 -> +0.19), which is the opposite of the
  flattening/inversion mechanism that would save a long-duration position.
  This is independent confirmation of the TLT close above, and it closes the
  counter-argument rather than merely asserting against it.
- **Core PCE is running ~3.6-3.7% annualised** over the four months Jul->Nov
  (130.153 -> 131.71 is +1.20% in 4 months). Consistent with the 3.8% headline
  PCE the Fed cited.
- **U-3 fell to 4.0% and has fallen three months running** (4.2 -> 4.1 -> 4.0).
  A tightening labour market alongside ~3.7% core inflation is the cleanest
  possible justification for the hikes, and it is the single most important
  fact against a near-term recession.
- **WTI +8.2% in four sessions, 80.10 -> 86.64.** This is a live inflation
  impulse and plausibly the proximate cause of the hawkish repricing.
- **VIX 15.68, down from 20.38 on 12-17.** Equity vol is priced for calm while
  the policy rate heads to ~4.6% and crude rips. That gap is the thing to
  respect: positions are not being paid much to carry risk here.
- **10y breakeven is only 2.17%** against ~3.7% realised core. The bond market
  is pricing the Fed to WIN. That is a genuine tension with the nominal yield
  rising, and it is the reason not to be dogmatically short duration either.

## [06:24 ET] LEVELS — BTC structure CORRECTED from 4-day OHLC
My earlier 06:10 read of the low was wrong and the corrected structure is the
basis of the short. source: https://api.coingecko.com/api/v3/coins/bitcoin/ohlc?vs_currency=usd&days=90
- The crash is the **2026-12-05/08 candle: O 59,552 H 61,407 L 42,615 C 45,316**
  — about -28% in one four-day window.
- **True cycle low 41,034** on the 12-09/12 candle. The 42,516 I cited at 06:10
  is the *retest* low on the 12-17 candle, not the low.
- **BTC already bounced to 50,990 on the 12-13/16 candle and failed entirely**,
  giving the whole move back to 42,516 within days. Spot 50,373 is the SECOND
  test of that shelf. This is the single most useful fact on the chart today.
- Overhead breakdown shelf: 55,298 (11-23 candle low) to 57,848 (12-01 candle
  low) — where the stop belongs.

## [06:25 ET] VENUE CHECK — Robinhood futures
- Micro Bitcoin (/MBT) confirmed offered: Robinhood's crypto futures launch
  lineup is Bitcoin, Micro Bitcoin, Bitcoin Friday, Ether and Micro Ether via
  CME, later extended with micro XRP and SOL. Micro crude (/MCL) is described
  in Robinhood's own support material as 1/10th of /CL.
  source: https://www.nasdaq.com/articles/hood-unveils-micro-futures-btc-sol-xrp-riding-crypto-demand
  source: https://robinhood.com/us/en/support/articles/before-trading-a-futures-contract
  NOTE the canonical contract-list URL in this skill
  (`/support/articles/futures-contracts-available-on-robinhood/`) now returns
  **HTTP 404**. Verified from the above instead. Worth fixing in the skill.
- **`/MBTZ6` (Dec 2026) expires today** — CME bitcoin futures last-trade is the
  last Friday of the contract month and 2026-12-25 is that Friday. The
  `/MBTZ6 SHORT @ 74,075` sitting in "awaiting entry" since 2026-11-09 is
  therefore a **dead ticket on an expiring contract**, not a live order. Flag
  to synthesis. The new idea is `/MBTF7` (Jan 2027, last trade 2027-01-29) at a
  completely different level — a new contract at 50,700, not a re-pitch of a
  74,075 order.

## [06:26 ET] NEW — /MBTF7 SHORT — captured (candidate 2)
- entry 50,700 (zone 50,100-51,200), stop 56,500, target 39,100 / 41,100
- risk 5,800 = **2.60 ATR** vs the 2.5 ATR futures floor; R:R 2.00 vs the 2.0
  floor. Neither was reverse-engineered: the stop was placed at the breakdown
  shelf FIRST and the target is what 2.0 then implied.
- win_probability 0.40 against a 0.333 baseline — a +6.7pt claim, deliberately
  modest, because the target needs a new cycle low below 41,034.
- voiding condition stated on the idea: a daily close above 51,200.

## [06:27 ET] REJECTED — TBF — contradicts the TLT close, same view twice
- TBF (inverse 20y+ Treasury) is awaiting entry @ 26.1 since 2026-12-04 and the
  regime appears to endorse it: 30y 5.30 -> 5.41 in four sessions, curve
  steepening, 88c Jan hike.
- Rejected anyway, on internal consistency. The TLT recommendation above is
  explicitly "stand aside, not reverse to short", because the 2.17% 10y
  breakeven says the bond market expects the Fed to win and a credible hiking
  Fed can rally the long end. Publishing a TLT close AND a TBF buy on the same
  morning would be asserting both that I have no view on duration and that I
  have a strong short one. Pick one; I have no edge on the long end.
- Secondary: TBF is an inverse ETF, so a multi-week hold carries decay, and
  30y at 5.41% is historically high ground from which to start a short.

## [06:20 ET] CALENDAR — earnings inside the horizon
- Fetched calendar, 378 rows, spanning 2026-12-28 to 2027-01-22.
  source: https://finnhub.io/api/v1/calendar/earnings
- Of the 13 open positions plus the 8 awaiting entry, **exactly one appears:
  ABT, 2027-01-20 amc, consensus EPS 1.6551.** Nothing else in the book has a
  dated earnings event inside the horizon.
- The window is dominated by the bank reporting cluster (JPM/WFC/C/MS 01-14,
  BAC/USB/STT/CFG 01-15, BLK 01-13). No position in this book is a bank.
- Consequence: nearly every position update today has to be justified WITHOUT a
  dated catalyst, which is a real cap on conviction and is reflected in the
  scores, not written around.

## [06:21 ET] POSITION UPDATE — HII — opened 2026-10-12, +23.0% after 74 days
- decision: **TAKE PROFIT.** 12/24 high 323.295 vs the 324.81 target = 0.82%
  away, with the stop 25.96% below. ~97% of the underwritten move is paid.
- note: stop deliberately NOT walked in. Per the repo rule against re-stopping a
  filled position to flatter its ratio, the published 238.50 stop stands and
  the operative instruction is the sell limit.
- action: captured (candidate 3).

## [06:22 ET] POSITION UPDATE — NRG — opened 2026-12-12, +13.1% after 13 days
- decision: **HOLD, trim one third.**
- why trim not re-stop: from 109.45 the stop is 21.4% below and the target
  16.5% above — poor remaining asymmetry. But moving the stop to 94.00 would
  lift R:R to ~11:1 on a sub-ATR stop. That is the KRE pattern this repo was
  rebuilt to prevent, so the asymmetry is banked by selling a third instead of
  manufactured by moving a line.
- for: analyst revisions **improving** — bullish share 85.7%, +4.7pts over four
  months, 6 strong-buy/12 buy/3 hold/0 sell at 12-01; Q3 beat +39.1% (4.68 vs
  3.3634). Merchant generators reprice output in an inflation regime where
  regulated utilities cannot.
  source: https://finnhub.io/api/v1/stock/recommendation?symbol=NRG
- against: insiders 0 open-market buys, 2 sells, **-$1.76M net** over 6 months.
  source: https://finnhub.io/api/v1/stock/insider-transactions?symbol=NRG
- action: captured (candidate 4).

## [06:23 ET] POSITION UPDATE — ITB — opened 2026-12-08, +9.6% after 17 days
- decision: **HOLD the short, work the 82.08 cover limit.** Target 2.91% below
  the 84.54 mark, stop 17.18% above — six-to-one asymmetry, already paid.
- the macro behind it STRENGTHENED: 30y 5.30->5.41, 10y 4.90->5.02 in four
  sessions to 12-22, curve steepening +0.16->+0.19. Mortgage rates follow the
  long end and the long end is rising.
- honest flag: this is the **fifth** consecutive publication of ITB. It is
  published again only because it is an exit instruction — nothing added, no
  target lowered. If the cover fills it is done.
- action: captured (candidate 5).

## [06:24 ET] POSITION UPDATE — ABT — opened 2026-10-16, +4.9% after 70 days
- decision: **HOLD unchanged, reassess before the 2027-01-20 print.**
- the catalyst is weaker than its date looks: ABT landed within 1.4% of
  consensus in each of the last four quarters (-0.7%, +1.4%, -0.5%, -0.7%).
  A scheduled print on a name that never surprises is a date, not an edge.
- revisions FLAT: bullish share 75.8%, change 0.0 over four months.
- insiders: 0 buys, 8 sells, **-$55.3M net**.
- scored **conviction 2** — one distinct kind of confirmation (dated_catalyst).
  The insider/revision picture is conceded, not answered, so it does not count
  as `counter_argument_answered`. 70 days for 4.9% with no positive
  confirmation is dead capital and is marked as such.
- action: captured (candidate 6).

## [06:25 ET] ** VZ — TARGET FILLED 2026-12-24, NOT A POSITION TO MANAGE **
- VZ closed **51.29** on 12/24 with a **51.42 session high**, against the
  51.00 target. The target filled intraday on 12/24.
  source: https://finnhub.io/api/v1/quote?symbol=VZ
- `prior_context.md` still carries VZ as open at 50.86 because it was built on
  the 12/23 close. **This is a closed winner (+11.5%, 32 days), the second
  target hit in the book's history to come from the position-management lane.**
- Deliberately NOT captured as a candidate: emitting it would re-open a closed
  position in `merge_report`. Synthesis and grading should mark it
  target-reached as of 2026-12-24. Flagged here because equity price history is
  down this run, so automatic fill detection may not see it.

## [06:24 ET] EVENT CONTRACTS — three hunted, three rejected, arithmetic shown
Kalshi series catalogue pulled (1,068 economics series) and the three with any
bearing on today's regime were priced and tested.
source: https://api.elections.kalshi.com/trade-api/v2/series?category=Economics

### REJECTED — KXRATEHIKE-2027 ladder — no edge, and no market
| Hikes in 2027 | 0 | 1 | 2 | 3 | 4 | 5+ |
| --- | --- | --- | --- | --- | --- | --- |
| last (c) | 7 | 35 | 33 | 17 | 6 | 3 |
| OI | 14,958 | 8,322 | 2,724 | 2,981 | 2,567 | 2,225 |
- Sums to 101c, so the ladder is internally coherent. **Market-implied expected
  hikes = 1.91** (0x.07 + 1x.35 + 2x.33 + 3x.17 + 4x.06 + 5x.03).
- The December SEP median of ~4.6% end-2027 from a 4.00-4.25% base implies
  +47.5bp, i.e. **~2 hikes**. Market 1.91 vs dots ~2.0. There is no gap to
  trade — the thing I thought might be mispriced is priced.
- Cross-check for an inconsistency against the FOMC ladder: P(Jan)=0.88 and
  P(Mar)=0.61 imply P(>=2 in 2027) of roughly 0.88 x 0.70 = 0.62 once later
  meetings are allowed for, against 59c priced here (33+17+6+3). A ~3pt gap,
  inside the 4-8c bid/ask spreads. Not an edge.
- **Decisive: 24h volume is 0.00 on every single leg.** Same standard I applied
  to KXU3 — a market with no volume has no price, whatever the OI says.

### REJECTED — KXPCECORE-26DEC-T0.2 — fairly priced; my hunch was wrong
- "Above 0.2%" = single-decimal m/m core PCE for Dec 2026 per BEA, resolves
  2027-01-28, close 08:25 ET. Rules read from the API, not summarised.
  source: https://api.elections.kalshi.com/trade-api/v2/markets/KXPCECORE-26DEC-T0.2
- Market **41/42c**, last 42, prev 47. Opened only 2026-12-23, so OI 385 is
  newness rather than a dead book (vol24 384 of 385).
- I expected this to be cheap off the recent run. Base rates computed from the
  PCEPILFE index say otherwise:

  | Window | Above 0.2% |
  | --- | --- |
  | full 39 months | 19/39 = **48.7%** |
  | last 6 months | 3/6 = **50.0%** |
  | last 12 months | 9/12 = 75.0% |
  | last 24 months | 13/24 = **54.2%** |

  42c sits inside the 48.7%/50.0%/54.2% cluster. The 75% figure is the outlier,
  carried by a hot Jan-May 2026 run that has since cooled (Jun 0.1, Jul 0.1).
- Against it specifically: **November printed 0.2458%, i.e. 0.2, just under the
  line**, and the last three Decembers printed **0.1, 0.2, 0.3** — only 1 of 3
  above. No edge either way. Rejected.

### FINDING FOR A FUTURE RUN — the January seasonal, not the December one
- The same table shows **every January in the sample printed above 0.2%:
  2024-01 0.4, 2025-01 0.3, 2026-01 0.4 — 3 of 3** — which is the documented
  residual-seasonality effect from annual price resets. That, not December, is
  where this ladder is worth money.
- **`KXPCECORE-27JAN` is not listed yet** — only the five 26DEC strikes are
  open, and the December market itself only opened 2026-12-23. So the edge is
  real and not yet tradeable. Check for the January strikes around 2027-01-20
  and size it then. Recording here so the next run does not have to re-derive
  the base rates.

### REJECTED — KXRECSSNBER-27 @ 25c — direction is right, price is not wrong
- Yes 25/26c, last 25, prev 28, OI 538,712, vol24 6,999 — a genuinely liquid
  market, unlike the two above.
- A Fed hiking to ~4.6% into 3.8% PCE is the classic recession setup, so the
  instinct is to buy. **U-3 argues the other way and it is hard data: 4.0% in
  November, down three months running (4.2 Sep, 4.1 Oct, 4.0 Nov).** Two
  consecutive negative GDP quarters do not usually begin with unemployment
  falling.
- The NO side at 74/75c risks 75 to make 25 and needs better than 75%
  confidence over a five-quarter window while the Fed tightens into restrictive
  territory. I do not have that. **No position on either side.**

## [06:26 ET] POSITION UPDATE — ADBE — opened 2026-12-02, -4.0% after 23 days
- decision: **CLOSE EARLY** on the 12/28 open.
- why: the quarter the position was opened into has reported and it MISSED —
  **6.38 actual vs 6.4551 consensus, -1.2%**, following **-1.3%** in Q3. Two
  straight misses.
- revisions **deteriorating**: bullish share 33.3%, -5.8pts over four months;
  buy ratings 11 -> 8 since September; sells 5 -> 6; and a **strong-sell
  appeared in December where there was none**.
  source: https://finnhub.io/api/v1/stock/recommendation?symbol=ADBE
- separately, the published 309.10 target is **+47.7%** above the 209.30 mark.
  That is a valuation claim wearing a swing target's clothes — no multi-week
  catalyst was ever going to deliver it, and nothing is scheduled (ADBE absent
  from the calendar through 2027-01-22).
- DATA GAP: `market_data.py short ADBE` failed — nasdaq ReadTimeout. No short
  interest or days-to-cover available for any name this run.
- action: captured (candidate 7).

## [06:27 ET] POSITION UPDATE — IWM — opened 2026-11-18, +0.9% after 37 days
- decision: **HOLD the short, unchanged levels, ON NOTICE.**
- for: the cleanest macro fit in the book — small caps carry the most
  floating-rate/refi exposure, policy rate 4.00-4.25%, Jan 88c to hike, 30y
  5.41%.
- against, and it is serious: **37 days and +0.9%.** The Russell has absorbed
  two hikes without breaking, and VIX at 15.68 (from 20.38 on 12-17) says no
  stress is priced at all.
- resolution: time-box rather than hand-wave. Stated instruction is to close
  the position after the January FOMC if IWM is still inside 265-275,
  regardless of the stop. The thesis gets its catalyst and is then retired.
- action: captured (candidate 8).

## [06:28 ET] CORRELATION CHECK — the cap is now REACHED, deliberately
Ideas that ADD or MAINTAIN directional exposure to the Fed tightening path:
1. `ITB` sell_short (maintain)
2. `IWM` sell_short (maintain)
3. `/MBTF7` short (new)
That is **3 of a maximum 3** under the correlation cap in config/strategy.md.
Nothing further on the rate path may be published today, which is precisely why
TBF was rejected at 06:27 and why no fourth short was hunted. Note also that
IWM's and ITB's `positioning` evidence is the SAME FRED yield series — one
confirmation shared between two ideas, not two.
The other five captured ideas REMOVE or REDUCE exposure (TLT close, ADBE close,
HII take profit, NRG trim) or are neutral (ABT hold), so they do not count
against the cap. Stated here so synthesis does not read eight rows as eight bets.

## [06:29 ET] POSITION UPDATE — CAG — opened 2026-11-14, -6.0% after 41 days
- decision: **HOLD unchanged — but the 19.48 target is mislabelled.** It is
  44.0% above the 13.53 mark; no multi-week catalyst delivers that on a
  packaged-food name. The position has been carried as a `swing` while actually
  being a long-term de-rating bet.
- NOT closed alongside ADBE, and the distinction is the direction of evidence
  rather than the size of the loss: CAG **beat Q3 by +43.9%** (0.41 vs 0.2850)
  and revisions are **flat**; ADBE **missed twice** and revisions are
  **deteriorating**.
- street at maximum pessimism and static: **4.0% bullish**, 0 strong-buy / 1 buy
  / 14 hold / 8 sell / 2 strong-sell, identical in Sep, Oct, Nov and Dec.
  source: https://finnhub.io/api/v1/stock/recommendation?symbol=CAG
- action: captured (candidate 9).

## [06:30 ET] POSITION UPDATES — the remaining four, HOLD UNCHANGED, not captured
Decided, as the skill requires, but deliberately NOT emitted as candidates:
each is "hold at unchanged levels with no new information", and a row that says
that adds nothing to the sheet while diluting nine rows that do say something.
Recorded here so it is visible that they were judged rather than skipped.

- **KHC** buy, entry 23.00, 12/24 close 24.57, **+6.8%**, target 28.09 (+14.3%
  away), stop 21.20. HOLD. The only name in the book beating consensus every
  quarter — +23.8%, +4.8%, +14.2%, +8.6% over four — with revisions marginally
  improving (bullish share 7.4%, +0.3pts). Target is reachable, unlike CAG's.
  No earnings inside the horizon. source: https://finnhub.io/api/v1/stock/recommendation?symbol=KHC
- **RTX** buy, entry 199.00, close 211.38, **+6.2%**, target 226.50 (+7.2%
  away), stop 186.00. HOLD. Defense is the group a hawkish, inflationary,
  geopolitically tense regime does not punish, and the target is 7.2% out with
  the stop 12.0% below — ordinary, intact, nothing to do. Not trimmed alongside
  HII because it is not 0.8% from its target.
- **CVS** buy, entry 80.00, close 80.43, **+0.5%**, target 101.50 (+26.2%
  away), stop 71.50. HOLD. Same target-realism caveat as CAG at a smaller
  magnitude. Carried on the CEO's $2.0M open-market purchase at $83.895 cited
  in the 12/23 report; nothing has changed since and no new information was
  found today.
- **XLU** buy, entry 43.30, close 43.69, **+0.9%**, target 46.60, stop 41.80,
  opened 12/12 (13 days). HOLD, but flagged twice over. (1) Utilities are a
  bond proxy and the 30y went 5.30 -> 5.41 in four sessions, which is the wrong
  direction for the trade. (2) It **overlaps NRG** — both are power exposure,
  and NRG was trimmed today. XLU is the weaker of the two in this regime
  precisely because regulated utilities cannot reprice output while merchant
  generators can. If capital is needed, XLU is the first sale in the book
  after ADBE and TLT.

## [06:31 ET] ** DEAD TICKETS IN "AWAITING ENTRY" — three of eight **
These are not live orders and must not be carried forward:
1. **`KXFEDDECISION-26DEC-H0` YES @ 10c** (published 2026-11-21) — the market
   **closed 2026-12-09** and settled; last 1c on 25.2M OI, i.e. resolved NO.
2. **`KXFEDDECISION-26DEC-H26` YES @ 5c** (published 2026-11-29) — same closed
   December market.
3. **`/MBTZ6` SHORT @ 74,075** (published 2026-11-09, re-pitched 3x) — Dec 2026
   micro-bitcoin futures, and CME bitcoin futures last-trade is the last Friday
   of the contract month, **which is today**. With BTC at 50,373 the 74,075
   entry was never within 32% of filling after 12-05.
Remaining five awaiting-entry tickets, judged:
- **`TBF` BUY @ 26.1** — explicitly REJECTED today, see 06:27. Contradicts the
  TLT close; I have no edge on the long end in either direction.
- **`ARKK` SELL_SHORT @ 78.5** (2026-12-03) — the view is right for the regime
  but it would be a **fourth** rate-path short against a cap of three. Not
  re-pitched today for that reason alone, which is a portfolio constraint and
  not a change of view.
- **`OXY` BUY @ 51.93**, **`PFE` BUY @ 26.0**, **`LMT` BUY @ 620.56** — left
  standing at unchanged levels. No new information on any of the three, and
  with equity OHLCV down this run I cannot re-derive their levels honestly, so
  re-pitching them at numbers I could not verify would be worse than silence.

## [06:32 ET] LEVELS + REJECTED — /MCL crude — right shape, wrong risk to be short
Structure first (FRED DCOILWTICO spot, 175 daily closes to 12-22):
- WTI **86.64**, 2026 high 112.25 (05-18), 2026 low 69.60 (07-06).
- **SMA20 83.32, SMA50 91.80, SMA100 91.72** -> above the 20, below the 50 and
  100. Structurally the SAME setup as BTC: a sharp bounce inside a downtrend.
- Bounced **77.73 (12-15) -> 86.64 (12-22), +11.5% in five sessions**, straight
  into the 86.72-87.39 shelf (12-01/12-02 closes) with 89.53 (11-17) above.
- Volatility proxy: avg absolute daily CLOSE change $1.51 (14d), $2.15 (50d).
  **This is not a true ATR** — FRED publishes no OHLC, so intraday range and
  overnight gaps are both missing and the real ATR is higher than $2.15.
- Attractive feature: a crude SHORT would HEDGE rather than compound the three
  rate-path shorts, since lower crude means a less hawkish Fed. Not a
  correlated add.

**Rejected anyway, and the reason is decisive:** the bounce has a live
geopolitical cause, not a technical one.
- Renewed **Strait of Hormuz** maritime disruption is named as the major
  catalyst behind December's recovery, with Middle East tanker attacks and
  declining US crude inventories cited again mid-month.
  source: https://www.briskmarkets.com/blog/crude-oil-market-outlook-supply-fears-fuel-december-rally/
  source: https://www.oilandgas360.com/oil-prices-rise-more-than-2-as-u-s-crude-inventories-decline-and-middle-east-tanker-attacks-renew-supply-concerns/
- Shorting a leveraged micro contract into an active shipping-chokepoint
  disruption is a short gamma position on a headline. One tanker strike gaps it
  10% overnight and no stop protects against that. The bearish fundamentals are
  real but they are the slower force.
- Worth recording that the FUNDAMENTALS are bearish and would support the short
  if the geopolitical bid cleared: the IEA's December report has crude moving
  from a 2026 deficit to a **2027 surplus**; the EIA has global inventories
  **already building by >1mb/d in Q4 2026**; the forward curve is in
  **contango**; and OPEC+ broke up on 11-29 with no 2027 targets, pushing quota
  talks to June.
  source: https://www.iea.org/reports/oil-market-report-december-2026
  source: https://commodity-board.com/crude-oil-prices-rebound-as-futures-curve-signals-long-term-surplus
- Note a benchmark discrepancy, unresolved: press has front-month WTI settling
  near $78 and the Jan-27 contract at $78.34 on 12-16, where FRED spot WTI
  Cushing shows 80.10 the same day. Different series, roughly $2 apart. Levels
  above are the FRED spot series throughout; **anyone trading /MCL must re-base
  them to the contract.** This is part of why no crude idea was published.

## [06:36 ET] SELF-AUDIT of the nine candidates — two corrections made
Recomputed R:R, the `1/(1+R:R)` baseline, expectancy and the evidence-kind
count for every captured candidate before finishing. Two problems found and
fixed by re-emitting (candidates.jsonl is a log; synthesis takes the last entry
per symbol):

1. **HII and ITB both claimed `technical_level` evidence they had not earned.**
   Each pointed at a single session's high or low from a fetched quote. The
   rule requires a level from real price history — a prior swing, a moving
   average, a volume shelf — and one day's extreme with no surrounding
   structure is not that. The structure could not be established because equity
   OHLCV failed from every source this run. **Both entries removed rather than
   reworded**, which drops HII from conviction 3 to **2** and leaves ITB at 3
   (it was briefly supported at 4 by the same bad entry). This is the correct
   outcome: the run's central data gap should show up in the conviction scores,
   not be papered over by them.
2. Final state — every score now equals its distinct-kind count:

| Sym | Conv | kinds | R:R | baseline | win_prob | expectancy |
| --- | --- | --- | --- | --- | --- | --- |
| TLT | 3 | 2 | 2.35 | 0.298 | 0.30 | +0.006 |
| /MBTF7 | 4 | 3 | 2.00 | 0.333 | 0.40 | +0.200 |
| HII | 2 | 1 | 2.67 | 0.272 | 0.82 | +2.012 |
| NRG | 3 | 2 | 2.86 | 0.259 | 0.50 | +0.928 |
| ITB | 3 | 2 | 2.05 | 0.328 | 0.68 | +1.074 |
| ABT | 2 | 1 | 2.31 | 0.302 | 0.42 | +0.391 |
| **ADBE** | 3 | 2 | 3.01 | 0.250 | **0.22** | **-0.119** |
| IWM | 3 | 2 | 2.27 | 0.306 | 0.42 | +0.374 |
| CAG | 3 | 2 | 2.12 | 0.321 | 0.36 | +0.122 |

### ** ADBE's negative expectancy is the recommendation, not a defect **
`win_probability` 0.22 sits below the 0.250 baseline, so expectancy is -0.119
and `check_expectancy` will register a hard failure. **That is deliberate and
it is the whole argument.** ADBE is a CLOSE instruction: the claim is precisely
that this position no longer has positive expectancy at its own published
levels, because the 309.10 target is 47.7% away, the quarter it was opened into
missed, and revisions are deteriorating. Raising the figure above 0.25 to clear
the check would be fabricating the one number that carries the finding.
**Do not let the enforcement step demote this to the watchlist.** A demotion
silently drops a close instruction on a live, losing position, which is the
opposite of what the flag is for. The same applies in weaker form to TLT, whose
+0.006 expectancy is near-zero by construction for the same reason.

## [06:38 ET] COUNTER-CHECK — what would make today's report wrong
The eight regime-driven rows all rest on one claim: the Fed keeps tightening.
The strongest evidence against my own framing, stated rather than buried:
- **The 10y breakeven is 2.17%** against ~3.7% realised core PCE. The bond
  market does not believe the inflation is persistent. If it is right, the Jan
  hike is the last one, and ITB/IWM/`/MBTF7` are all wrong together.
- **U-3 at 4.0% and falling** is not a late-cycle reading. The soft-landing
  case is live, which is why the recession contract was left alone.
- **VIX 15.68** says nobody is paying for protection. Three correlated shorts
  carried into a calm tape is the configuration that bleeds.
- **IWM has not worked for 37 days** despite two hikes — the single most direct
  piece of evidence that the tightening trade is already in the price. It is
  why IWM carries an explicit post-FOMC close condition rather than a hold.

## [06:40 ET] RESEARCH COMPLETE
- **candidates: 9 distinct symbols** (11 lines in candidates.jsonl; HII and ITB
  were re-emitted after the self-audit above, and synthesis takes the last
  entry per symbol).
- **Shape, stated plainly: one new idea and eight position-management rows.**
  That is the honest consequence of two facts and not of thin research. (1) US
  equity markets are CLOSED for Christmas, so no equity entry can be set for
  today and the next print is the 2026-12-28 open. (2) Equity OHLCV failed from
  every available source, so no ATR, moving average or prior swing could be
  computed for any US equity — which makes publishing a NEW equity swing idea
  with invented levels impossible to do honestly. The one new idea is the one
  asset class where real OHLC was obtainable (BTC, via CoinGecko) and it is
  routed to futures because Robinhood Crypto cannot short.
- **The regime finding is the main output**, and it was not in prior context:
  the Fed hiked to 4.00-4.25% on 2026-12-09, is 88c priced to hike again on
  2027-01-26/27 and 61c in March, with core PCE ~3.7% annualised, U-3 falling
  to 4.0% and the 30y at 5.41%. Eight of the nine rows are reappraisals of
  open positions against that, including two closes (TLT, ADBE).
- **Also flagged for synthesis, each needing an action outside the candidate
  file:** VZ's target filled on 2026-12-24 and it is a closed winner carried in
  prior context as open; three "awaiting entry" tickets are dead (two settled
  `KXFEDDECISION-26DEC` legs and `/MBTZ6`, expiring today).
- coverage gaps:
  - **Equity OHLCV / ATR — total outage.** `history` failed on all five
    sources (nasdaq ReadTimeout, yahoo HTTP 429 both hosts, twelvedata and
    alphavantage keys present but EMPTY STRINGS, stooq unreachable/HTTP 000),
    and finnhub's candle endpoint is 403 on this plan. Quotes worked throughout.
  - `market_data.py macro` timed out at 100s, 100s and 420s — never returned.
    Worked around via the FRED API directly.
  - `market_data.py events` returns 0 for every query: it filters 200
    client-side markets that are all one series, and reads price fields Kalshi
    has renamed to `*_dollars`. Worked around via raw series queries. **Both are
    code bugs, not outages, and no event-contract idea can be sourced from the
    CLI until they are fixed.**
  - `market_data.py short` failed (nasdaq ReadTimeout) — no short interest or
    days-to-cover for any name, which weakened the ITB and IWM reviews.
  - The skill's own Robinhood futures URL
    (`/support/articles/futures-contracts-available-on-robinhood/`) is HTTP 404.
  - Not reached: small/micro caps (no liquidity or OHLCV screen possible
    without price history), relative strength, SEC filings, `implied` (options
    move), and the long_term lane. The long_term gap is the one that matters —
    the track record there is 0/5 — and it was lost to the data outage, since a
    valuation anchor still needs a price history to set an accumulation zone.
- sources that failed: api.nasdaq.com (timeout, repeatedly), query1/query2
  .finance.yahoo.com (429), stooq.com (connect timeout, then HTTP 000),
  finnhub candle endpoint (403), twelvedata and alphavantage (no key),
  `market_data.py macro` (timeout x3), `market_data.py events` (returns empty),
  robinhood.com futures-contracts-available article (404).
- sources that worked: finnhub quote/earnings-calendar/recommendation/insider,
  FRED API direct, CoinGecko OHLC and market_chart, Kalshi trade-api v2 direct.

## [06:42 ET] CONTRACT VERIFICATION — /MBTF7, the run's only new idea
Checked rather than remembered, because a wrong contract month makes the one
new idea untradeable.
source: https://www.cmegroup.com/education/lessons/micro-bitcoin-futures-product-overview.html
source: https://investors.interactivebrokers.com/en/trading/cme-micro-bitcoin.php
- **Contract unit 0.10 bitcoin.** At a 50,700 entry that is ~$5,070 notional per
  contract — the right granularity for a 1.5% position and the reason to use
  the micro rather than the 5-BTC standard contract.
- **Trading terminates 16:00 London time on the last Friday of the contract
  month**, cash-settled to the CME CF Bitcoin Reference Rate.
- Two consequences, both load-bearing:
  1. **It confirms `/MBTZ6` died today.** 2026-12-25 is the last Friday of
     December 2026. The 74,075 short in "awaiting entry" is settled, not
     pending.
  2. **`/MBTF7` terminates Friday 2027-01-29** — about 35 days out. The target
     is 5.2 ATR away and the stop 2.6 ATR, both reachable in that window, but
     **the January FOMC is 2027-01-26/27, only two sessions before termination.**
     A move that starts on the FOMC will not have finished by expiry, so the
     position must be rolled to /MBTG7 rather than held into settlement. Stated
     here because the candidate's horizon and its contract's life are nearly the
     same length, which is a practical risk the R:R arithmetic does not show.
- Six consecutive monthly contracts are listed at any time, so F7 and G7 are
  both available. Tick is 5 index points = $0.50.
