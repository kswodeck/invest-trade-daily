# Research log — 2026-12-07

## [06:05 ET] MACRO — regime, Monday 2026-12-07 pre-open
- Rates (FRED, as of 2026-12-03): US10Y **5.08%** (prev 5.07), US2Y **4.86%** (flat),
  fed funds effective **3.89%**, 10y-2y curve **+0.22** (2026-12-04).
  Read: long end at 5%+ with funds near 3.9% = bear steepening. The Fed has eased
  to ~3.9% and the market is charging a term premium for it. That is the single
  most important fact in this tape: it is hostile to long-duration equity and to
  TLT, and it is why XLU/TLT positions have gone nowhere.
  source: https://fred.stlouisfed.org/series/DGS10
- Unemployment **4.0%** (2026-11-01, prev 4.1%) — labour market *tightened*, which
  argues against further rapid cuts. source: https://fred.stlouisfed.org/series/UNRATE
- CPIAUCSL index 337.476 (Oct) vs 336.298 (Sep) = +0.35% m/m, ~4.3% annualised.
  Inflation is NOT beaten. source: https://fred.stlouisfed.org/series/CPIAUCSL
- TLT 80.51 (+0.80%) — the one index-adjacent quote that resolved. source: finnhub
- Crypto (CoinGecko): BTC **$47,588 (+5.73% 24h)**, ETH **$1,483.27 (+4.87%)**,
  SOL **$62.15 (+3.71%)**. BTC in the 47k handle is a deep bear market — the
  2026-11-09 /MBTZ6 short @ 74,075 never filled and the market has since gone
  27k lower without it. Today's +5.7% is a bounce inside that, not a turn.
  source: https://www.coingecko.com/
- DATA GAP: every index/VIX/DXY/gold/WTI quote failed. Finnhub refuses CFD indices
  ("subscription required"), Yahoo is returning **429 Too Many Requests** on both
  query1 and query2, stooq 404s the ^-prefixed symbols, no AlphaVantage key.
  So: no VIX, no SPX, no DXY, no gold, no crude this morning. Levels for anything
  index-like must come from ETF proxies via finnhub, or not at all.

## [06:05 ET] CALENDAR — dated earnings inside horizon (fetched, finnhub)
Four of the nineteen open positions report inside the next 10 sessions. This is
a position-management morning whether or not new ideas show up.
- **ADBE** 2026-12-09 AMC, est EPS 6.4551 / rev $6.965B — OPEN POSITION (entry 218.0)
- **LULU** 2026-12-09 AMC, est EPS 1.1296 / rev $2.361B — OPEN POSITION (entry 106.05)
- **LEN**  2026-12-16 AMC, est EPS 1.5028 / rev $8.928B — OPEN POSITION (entry 79.50)
- **CAG**  2026-12-17, est EPS 0.3477 / rev $2.951B — OPEN POSITION (entry 14.40)
Other dated prints worth hunting: AVGO 12-09 AMC ($35.6B rev est), COST 12-10 AMC,
SNPS 12-08 AMC, ORCL 12-14, MU 12-17 AMC (est EPS 39.39), NKE 12-16 AMC,
ACN 12-17, CCL 12-18 AMC, TOL 12-07 AMC (tonight), AZO 12-08 BMO, CASY 12-08 AMC,
CHWY 12-09 BMO, CIEN 12-10 BMO, RH 12-09, THO 12-09, BIRK 12-10 BMO, KMX 12-17.
source: finnhub earnings calendar, fetched 06:03 ET

## [06:04 ET] DATA GAP — options/implied moves unavailable
`market_data.py implied` returns **401 Unauthorized** from yahoo-options for every
symbol tried (LULU, ADBE, AAPL). So no straddle-implied move today: I cannot say
what the options market prices for the 12-09 ADBE/LULU prints, and no idea today
carries an implied-move check. Noted for data_quality_notes.

## [06:05 ET] POSITION UPDATE — LULU — opened 2026-11-25 @ 106.05, now 102.56, -3.3%
- decision: **hold, but halve the position before the 12-09 AMC print**
- numbers (all fetched): ATR14 4.6311 (4.52%), sma20 106.02, sma50 102.33,
  sma200 124.73, period low 90.38, -46.7% off high. Stop 95.50 = **2.28 ATR below
  entry** (clears the 2.0 swing floor) but only **1.52 ATR below the current price**.
- why: the stop is honest against entry and useless against the print. LULU moves
  4.52% on an ordinary day; a Q3 miss on a name 47% off its high gaps 10-15% and
  does not fill at 95.50. A stop cannot control a binary event — size can.
- street: bullish share **4.7%** and still falling (1 SB / 1 B / 32 H / 6 S / 3 SS,
  2026-12-01). Capitulation is complete. That is why I am trimming rather than exiting.
- R:R 2.00 exactly (reward 21.10 / risk 10.55), baseline 1/(1+2) = 33.3%,
  claimed 38% — a 5-point edge, deliberately small.
- action: captured via add_candidate.py, position_size_pct cut to 1, scale_plan
  carries the pre-print trim and a 2027-01-09 time stop.
- note: LULU has been published 4× in 10 days. This is the amendment, not a 5th pitch.

## [06:05 ET] POSITION UPDATE — AAPL — opened 2026-11-29 @ 358.50, now 345.87, -3.5%
- decision: **hold, no change — and deliberately NOT re-captured as a candidate**
- numbers: ATR14 7.3392 (2.12%), sma20 351.17, sma50 **344.70**, sma200 307.03,
  period high 360.83 (-4.2% off it). Stop 342.00 = 2.25 ATR below entry, clears the
  floor, and sits just under the 50-day — a real level, not a round number.
- current price is **0.53 ATR above the stop**, so an ordinary down day ends this
  trade. That is uncomfortable but it is not a reason to move a correctly-placed stop:
  widening it to buy time is the mirror image of the stop-tightening this report was
  caught doing in KRE.
- street improving slightly: bullish share 64.7%, +0.5pp (12 SB / 21 B / 13 H / 3 S /
  2 SS). No earnings inside 14 sessions on the fetched calendar, so no dated catalyst.
- R:R 2.09 (reward 34.50 / risk 16.50), baseline 32.4%.
- **why no candidate:** nothing changed. Yesterday's report was twelve amendments out
  of thirteen candidates, and re-emitting unchanged positions is how that happens.
  An amendment earns a candidate only when a number or the plan actually moves.

## [06:08 ET] MACRO — **THE FED HIKES WEDNESDAY, AND IT IS 97% PRICED**
This reframes the whole book. `market_data.py events` returns 0 rows for "Fed"
(it fetches only the first 200 open Kalshi markets and filters client-side, so the
rate series never appears — a tooling limit worth knowing). Queried the same public
Kalshi API directly by `series_ticker` instead.

**KXFEDDECISION-26DEC — FOMC decision 2026-12-09, market closes 18:59Z (13:59 ET):**

| Outcome | Ticker | Last | Yes bid/ask | Open interest |
| --- | --- | --- | --- | --- |
| **Hike 25bps** | `-H25` | **0.97** | — / 0.98 (no 0.02/0.03) | 6,299,961 |
| Hike >25bps | `-H26` | 0.02 | 0.01 / 0.02 | 8,810,406 |
| Maintains | `-H0` | 0.02 | — | 12,552,981 |
| Cut 25bps | `-C25` | 0.01 | — | 2,077,528 |
| Cut >25bps | `-C26` | 0.01 | — | 1,186,680 |

**And January is not done:** `KXFEDDECISION-27JAN-H25` last **0.57**, `-H0` last
**0.40**. The market sees a 57% chance of a *second* consecutive hike on 2027-01-27.
source: https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXFEDDECISION

This is fully consistent with every macro number fetched above and I should have
led with it: CPI running **~4.3% annualised** on the last monthly print,
unemployment **tightening** 4.1% → 4.0%, US10Y **5.08%** against effective funds of
**3.89%**. That is not a term-premium story. That is a market pricing a Fed that
has to take back cuts it already made. The 10y-2y at +0.22 is the front end
catching up to the long end.

### Consequences for the open book — this is the important part
- **TLT (BUY, entry 80.30, target 84.30, stop 78.60, now 80.51) is on the wrong
  side of a hiking cycle.** Long duration into a 97%-priced hike plus 57% odds of
  another in January is fighting the tape. TLT has been published **5× in the last
  10 days** — the repetition guard's exact warning sign, and I now think the
  repetition was anchoring rather than conviction.
- **XLU (BUY, entry 43.30, now 44.41)** is a bond proxy and carries the same rate
  risk, though it has a utility-demand story TLT does not.
- **IWM SELL_SHORT (entry 270.50, now 275.80, stop 284.50, target 238.69) is the
  position this macro confirms.** Small caps are the most floating-rate-exposed
  cohort in the index complex. The position is -2.0% and the thesis just got better.
- **`TBF` BUY @ 26.10 (awaiting entry, published 2026-12-04)** — inverse 20y
  Treasury — is the correctly-signed expression of this and never filled.
- The two awaiting-entry Fed contracts are **dead, not pending**:
  `KXFEDDECISION-26DEC-H0` YES @ 10 now trades **2**, and `-H26` YES @ 5 now trades
  **2**. Neither should be carried forward as a live level.

### Is there a trade in the contract itself?
**No on December.** H25 at 0.97 pays 3 cents to risk 97 over two days. Even at a
99% true probability that is a bad bet, and it is the one place on this board where
the payoff is obviously worse than the thesis.
**January at 0.57 is the honest question** and I have no informational edge on it —
see the dedicated block below.

## [06:10 ET] MACRO CONFIRMED INDEPENDENTLY — and the payrolls detail matters
WebSearch corroboration of the Kalshi board, so this is two independent sources:
- FOMC meets **December 8-9, 2026**. A **Reuters poll had all 93 economists** at
  25bps; an **FT survey had 84%**, taking the target range to **4.00-4.25%**.
  CME FedWatch ~95%, fed funds futures ~92% as of 2026-12-04.
  source: https://www.fxempire.com/forecasts/article/interest-rate-forecast-december-fed-hike-likely-despite-weak-jobs-1650052
- **November nonfarm payrolls FELL 6,000** and the Fed is hiking anyway. That is
  the whole regime in one sentence: this is a tightening into a weakening labour
  market, i.e. stagflationary, not a growth-driven hike.
- Waller (Nov 10): a 50bp hike "should be considered" if core CPI held near 0.3%,
  and hiking only 25bps "would put our credibility at risk — a risk I am not eager
  to take". **October core CPI then printed +0.3% m/m for a third straight month**,
  meeting his own stated trigger. CME FedWatch put 50bp at ~12.5% after that print.
  source: https://www.forbes.com/sites/simonmoore/2026/11/13/waller-floats-prospect-of-larger-december-interest-rate-hike/
- Caveat recorded honestly: no official CPI year-over-year was published for October
  because the 2025 shutdown left no October 2025 index to compare against.

## [06:11 ET] RELATIVE STRENGTH — one assumption checked and killed
Ran `relstrength` rather than reasoning from the bond-proxy story, and it was worth it.
- **XLU: +1.83% 1m vs SPY -5.05% = +6.88pp, and +8.56pp over 3m.** Utilities are
  *leading*, not suffering. My "XLU is a bond proxy so the hike hurts it" note above
  is **wrong on the tape** — the datacenter-power demand bid is beating the rate
  drag. XLU stays as-is, untouched, and I am not pitching anything on it.
- **IWM: -2.89% 1m vs SPY -5.05% = +2.16pp.** Uncomfortable for the short: small
  caps have *outperformed* over one month, though -1.36pp over 3m. The short is
  right on 3m and wrong on 1m.
- **LEN: -13.58% 1m vs XHB -4.21% and SPY -5.05%** — underperforming its own sector
  by **9.4pp in a month**. That is company-specific, not a rate story.
- OXY: -4.83% 1m vs XLE -0.96%; -9.13% 3m vs XLE -1.80%. Lagging its sector too.

## [06:12 ET] LEN — the finding that reverses my own first conclusion
I came to LEN intending to recommend an exit: homebuilder into a hiking Fed,
-13.58% in a month, below sma20 83.53 / sma50 82.17 / sma200 87.52, -32.6% off high,
earnings 2026-12-16 AMC. Then the fundamentals came back and I think an exit is wrong.
- **Berkshire Hathaway has bought $329,017,222 of LEN on the open market in the last
  six months across 24 purchases, with ZERO sells** (`insiders LEN`, finnhub, Form 4
  filer — Berkshire is a >10% holder so it files). The eight tranches the API returns
  in detail are all dated **2026-10-02** at **$77.12-$81.90**, totalling $100.6M:
  842,753 sh @ 80.04 ($67.5M) and 342,553 sh @ 79.03 ($27.1M) are the two big ones.
  source: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000920760&type=4
- **LEN sits at 79.67 — inside the band Berkshire paid.** That is the single
  highest-quality positioning signal available to this report and it is exactly the
  case `config/strategy.md` says insider buying is strongest for: confirming a
  de-rated name is cheap rather than broken.
- The bear case is real and must be stated: **0 beats in the last 4 quarters** —
  surprise -9.22%, -1.12%, -3.95%, -13.73% (`analysts LEN`). A company that misses
  four in a row reports again on 12-16.
- Recent filings: two Form 4s filed 2026-12-02 for 2026-11-30, 8-K filed 2026-10-29.
- **Conclusion: LEN is a long_term accumulation, not a swing.** The reason to own it
  is Berkshire buying a builder at a 33% de-rating, which is a business/valuation
  claim with no catalyst — and the existing swing stop at 71.78 would very likely be
  taken out by a fifth consecutive miss on 12-16, selling exactly what Berkshire is
  buying. Amendment written up below.

## [06:13 ET] KRE — new short idea, parked pending level work
Regional banks are the cleanest *new* expression of this macro and KRE is breaking down:
66.77, **below sma20 70.41, sma50 70.71 AND sma200 71.06**, -14.78% off high, period
low 61.80, ATR14 1.4164 (2.12%), $1.11B/day. A hiking Fed with a +0.22 curve raises
deposit costs and deepens held-to-maturity bond losses.
**Problem: a market-entry short FAILS the floor.** Short 66.77 / stop 70.60 (above the
20-day) / target 61.80 (the fetched period low) = reward 4.97, risk 3.83, **R:R 1.30**.
To clear 2.0 I would need a target of 59.11, below the 200-day low, which is inventing
a number to pass the test. Per `config/strategy.md` that means **the idea failed the
floor**, not that the target needs lifting. Only a rally-to-resistance entry works —
see the dedicated block below. `short KRE` timed out (nasdaq ReadTimeout), so I have
**no short-interest reading** and cannot tell whether the short is crowded.

## [06:16 ET] REGIME — the AI infrastructure complex has been destroyed
Fetched 200-day history on this week's earnings names and the pattern is the story
of the tape, not a collection of single names. Every figure below is fetched.

| Symbol | Last | Off high | sma50 | sma200 | ATR14 % | Earnings |
| --- | --- | --- | --- | --- | --- | --- |
| **ORCL** | 97.52 | **-61.03%** | 125.30 | 150.93 | 7.71% | 12-14 |
| **CIEN** | 278.01 | **-56.39%** | 321.33 | 405.32 | 8.19% | 12-10 BMO |
| **NKE** | 34.74 | -49.28% | 36.62 | 42.86 | 5.03% | 12-16 AMC |
| **MU** | 727.08 | -42.07% | 855.29 | 785.49 | **9.29%** | 12-17 AMC |
| **AVGO** | 317.18 | -35.92% | 337.40 | 367.21 | 6.27% | 12-09 AMC |
| **COST** | 1105.04 | **-1.66%** | 1021.12 | 983.30 | 1.64% | 12-10 AMC |

ORCL is **0.89% off its 200-day low**. Every one of these except COST is below both
its 50- and 200-day. This is what a rate shock does to long-duration equity, and it
is the same force as the TLT call: a 5.08% 10-year repricing assets whose cash flows
are years out. COST is the single name at highs — defensive, membership-model,
pricing power — and it is the shape a stagflation winner takes.
source: https://www.nasdaq.com/market-activity/stocks/orcl/historical

## [06:17 ET] REJECTED — the entire AI-wreckage long lane — insiders are SELLING it
I went looking for the LEN pattern (a de-rated name with insiders buying) in the
names above. It is emphatically not there, and that is a finding, not a blank:
- **AVGO: 1 open-market buy of $373,570 against 68 sells totalling $524,028,163. Net
  -$523.65M.** Insiders are distributing into a 36% drawdown.
- **ORCL: 1 buy ($3,483,800 — Rusckowski, 25,000 sh @ $139.35 on 2026-09-29, now
  -30% on it) against 14 sells totalling $69,006,163. Net -$65.52M.**
- **CIEN: 0 buys, 40 sells, $30,831,182.**
- **NKE: 0 buys, 9 sells, $1,574,773.**
source: https://finnhub.io/docs/api/insider-transactions
So: no long in ORCL, AVGO, CIEN or NKE today. `config/strategy.md` says the absence
of insider buying is not a negative — but 68 sells and $524M is not an absence, it is
a signal, and it points the other way. The contrast with LEN's $329M of buying and
zero sells is the sharpest single comparison in this morning's work.

## [06:17 ET] REJECTED — short the AI complex into earnings — unworkable, not wrong
AVGO prints 12-09 AMC and the directional case is tempting. It fails on mechanics:
ATR14 is **19.87 points**, so a 2.0 ATR stop is ~40 points (12.5% of price) and the
2.0 floor then demands an 80-point target. Shorting a 6.27% ATR name through its own
earnings print needs margin and carries unbounded gap risk. Same for MU at a **9.29%
ATR**. Rejected on position construction, not on direction.

## [06:17 ET] DATA GAP — short interest unavailable all morning
`market_data.py short` returns `ReadTimeout` from api.nasdaq.com on every symbol
tried (KRE twice, ORCL). So **no short-interest or days-to-cover reading on any idea
today**, including the KRE short below — I cannot tell whether a short is crowded.
Recorded for data_quality_notes.

## [06:18 ET] NEW IDEA — KRE short, and why it has to wait for a bounce
`relstrength KRE --peer XLF` is the evidence that made this publishable:
- 1m: KRE -9.93% vs XLF -4.65% vs SPY -5.05% → **-5.28pp vs sector**
- 3m: KRE -11.29% vs XLF -2.84% → **-8.45pp**
- 6m: KRE -4.85% vs XLF **+7.93%** → **-12.78pp**
Large banks are up 8% over six months and regional banks are down 5%. Both face the
same curve, so this is not a rate-*level* story — it is balance sheet: deposits
reprice now, HTM securities and CRE loans do not, and the 10y-2y at +0.22 leaves no
carry to earn. That divergence is the reason this is a sector short rather than a
macro hunch.
- Captured: entry **70.40** (the sma20 70.41 / sma50 70.71 / sma200 71.06 shelf),
  stop **73.60** (3.20 = **2.26 ATR**, clears the 1.8 ETF floor), target **61.80**
  (fetched period low). Reward 8.60 / risk 3.20 = **R:R 2.69**, baseline 27.1%,
  claimed 35%.
- `catalyst.wait = true` and that is the point: at the 66.77 spot the trade is
  R:R 1.30 and **fails the floor**. I am not lifting the target to fix that. If KRE
  never bounces to the shelf, the idea does not happen.
- Still missing: short interest (nasdaq timeout). Stated in key_risk.

## [06:18 ET] REJECTED — COST — no margin of safety and it misses its own numbers
COST is the only name in the earnings set at highs (-1.66% off, above sma20/50/200)
and was the obvious "stagflation defensive" long. Fetched `analysts COST` kills it:
**only 1 beat in the last 4 quarters**, with the last three all slight misses —
-0.84%, -1.90%, -1.54% — and bullish share 64.6%, -0.6pp. Buying an all-time high at
a 1.64% ATR into a print from a company that has missed three straight leaves no room
for error: a 2.0 ATR stop is 36.33 points and the 2.0 floor would then need a target
of 1177.70, which is 4.8% above its own period high of 1123.67. Inventing a new
all-time high as a target to pass the floor is the exact move `config/strategy.md`
forbids. Rejected.

## [06:21 ET] POSITION UPDATE — ADBE — opened 2026-12-02 @ 218.00, now 218.60, +0.3%
- decision: **hold through the 12-09 print; amend the idea to carry a bear case and an
  invalidation condition, which it did not have**
- the position was published with target 331.10, **stop None and no stated downside**.
  For a `long_term` idea `config/strategy.md` requires an explicit invalidation and a
  priced bear case, and it had neither. That is what this amendment fixes.
- valuation, computed from fetched quarterly actuals rather than asserted:
  trailing 4-qtr EPS = 6.13 + 5.96 + 6.06 + 5.50 = **$23.65**.
  At 218.60 → **9.24x trailing**; vs the fetched Q4 est of 6.4551 annualised (25.82)
  → **8.47x forward**. Target 331.10 = **12.8x forward**. Bear case **175 = 6.8x
  forward**, 8% below the fetched period low of 190.12. R:R = 113.10 / 43.00 = **2.63**,
  clearing the 2.5 long_term floor without touching the target.
- I had initially written the 331.10 target off as absurd (+52% from entry). Having
  done the arithmetic that was wrong: it is a move from distressed to merely cheap,
  not a re-rating to Adobe's historical 25-35x.
- **positioning is against this and is recorded as such, not as support:** 1 insider
  buy of $1,945,130 vs **13 sells totalling $31,454,837**; bullish share 33.3%,
  **-5.8pp** m/m. Not counted as an evidence kind — conviction 4 on three kinds
  (valuation_anchor, dated_catalyst, technical_level).
- invalidation (stated because there is no stop): net-new Digital Media ARR turns
  negative, or subscription revenue falls y/y for two consecutive quarters.
- quality of the quarterly numbers: 2 of last 4 beat, surprises -1.26%, +0.36%,
  +1.17%, -0.04% — a narrow beater, so the multiple is de-rating, not the earnings.
- note: ADBE published 3× in 10 days; what changed is the bear case and invalidation.

## [06:24 ET] POSITION UPDATE — CAG — opened 2026-11-14 @ 14.40, now 14.51, +0.8%
- decision: **hold; add the bear case and invalidation the position was missing**
- it was published `stop: None` with no priced downside. For `long_term` that is not
  permitted — an explicit invalidation is mandatory and the 2.5 floor is measured
  against a stated bear-case price.
- valuation from fetched actuals: trailing 4-qtr EPS = 0.41 + 0.47 + 0.39 + 0.45 =
  **$1.72**. At 14.51 → **8.44x trailing**. Target 19.48 = **11.3x**. Bear case
  **12.53** = the fetched period low = 7.3x. R:R = 5.08 / 1.87 = **2.72** ✓ (floor 2.5),
  reached without moving the target.
- the mispricing signature: **bullish share 4.0%** (unchanged) against **3 beats in
  4 quarters**, the last a **+43.86% surprise** (0.41 vs 0.285 est). A dying franchise
  does not do that.
- insider: Brase John P bought **35,000 sh @ $14.5895** on 2026-07-17, zero sells —
  within pennies of today's 14.51.
- invalidation: dividend cut, or organic volume down y/y two quarters running.
- earnings 2026-12-17 (est 0.3477 / $2.951B) is the checkpoint.

## [06:25 ET] POSITION UPDATE — DKS — opened 2026-11-13 @ 144.50, now 142.54, -1.4%
**The uncomfortable one, and the arithmetic is the finding.**
- The published stop of 129.00 was 15.50 below entry against ATR14 **8.5102** =
  **1.82 ATR**, i.e. **inside the 2.0 stock floor**. It should not have published.
- Widen to the nearest legal distance, **127.00 (2.06 ATR)**: risk 17.50, reward 31.00,
  **R:R 1.77 — FAILS the 2.0 swing floor**.
- To clear 2.0 I would need a target of 179.50. **I am not lifting it.** 175.50 is
  already 14.85x trailing EPS of $11.82 against 12.06x today. `config/strategy.md`:
  "If an idea needs a tight stop to clear the reward-to-risk floor, it has failed the
  floor." So DKS is captured as a **sub-floor position that should be demoted to the
  watchlist**, marked hold-and-do-not-add — not as a buy.
- Why not a straight exit: the **second-strongest insider cluster in the book** —
  **9 open-market buys by 7 DISTINCT buyers, $5,588,664, zero sells**, at
  **$129.00-$136.39** (Barrenechea 17,000 @ 130.72; Gupta 7,707 @ 129.75; Barnes
  3,665 @ 136.39; Fitzgerald 1,860 @ 131.67; Colombo 913 @ 133.19 and 1,100 @ 129.00).
- **The geometry works again at their price, not at mine**: entry ~130 with a 112 stop
  (2.12 ATR) against 175.50 gives **R:R 2.53**. So 129-136 is the add zone and nothing
  above it. The error was the entry, not the thesis.
- Internal tension stated: holding a discretionary retailer long while shorting IWM
  and KRE on a hiking Fed is inconsistent, and DKS is the weaker of the two sides.

## [06:26 ET] REJECTED — all crypto and crypto-futures ideas — no OHLCV, so no honest levels
Spot prices resolved fine (CoinGecko, 06:19 ET): **BTC $47,644 (+5.64% 24h)**,
**ETH $1,480.08 (+4.89%)**, **SOL $61.97 (+3.40%)**; BTC market cap $958.8B.
But `history BTC-USD` fails on **every** source — nasdaq has no rows, Yahoo is
**429** on both hosts, twelvedata and alphavantage have no API key, stooq has no rows.
No OHLCV means **no ATR**, and the crypto swing stop floor is **2.5 ATR**. I will not
publish a stop I cannot derive from fetched price history, so there is no crypto idea
and no `/MBT` or `/MET` futures idea today. Recording rather than guessing.
Two further notes for the record:
- The `/MBTZ6` short @ 74,075 published 2026-11-09 never filled and BTC has since
  traded to 47.6k — right in direction, 27k of it missed, and it should not be carried
  forward as a live level: a December contract is also now near expiry.
- Any future BTC futures idea needs the **January contract**, not `Z6`, and the month
  must be named per `config/universe.md`.

## [06:27 ET] REJECTED — BRZE — it is a closed merger, and the ATR gave it away
BRZE showed up on the 12-08 AMC earnings list with an **ATR14 of 0.2357 (0.51%)**
while sitting **-0.47% off its period high** and **+205% off its low**. A 0.51% ATR on
a stock that tripled is not a quiet stock, it is a stock pinned to a fixed number, so
I checked rather than pitching it.
**Salesforce signed a definitive agreement on 2026-10-20 to acquire Braze for $47.50
cash per share** (~$5.66B EV); BRZE closed 45.57 that day, +51.7%, so the standalone
price was ~$30.04. Expected close in Salesforce FY2028, which begins February 2027.
source: https://www.braze.com/press-releases/salesforce-signs-definitive-agreement-to-acquire-braze
- Spread: 47.50 - 46.59 = **$0.91, 1.95% gross** over roughly 2-5 months.
- Break risk: back toward 30.04 = **-16.55**. **R:R = 0.055.**
- Rejected. Merger arb is a high-probability/low-payoff structure that this report's
  reward-to-risk floors cannot publish, correctly — 1.95% of upside against 35% of
  downside is not a retail trade. Also note the 12-08 "earnings catalyst" is **void**:
  a stock under a signed cash deal does not trade on its print.

## [06:28 ET] REJECTED — the whole small-cap long lane today — hunted, evidence absent
`config/universe.md` asks for these deliberately, so this is a reported result rather
than an omission. Screened every small/mid cap with a print inside 4 sessions
(fetched calendar, revenue est $20M-$400M), pulled 200-day history on six finalists,
then ran insiders on each:
| Symbol | Last | Off high | ATR% | $vol30 | Insiders (6m) |
| --- | --- | --- | --- | --- | --- |
| PLAB | 26.33 | -52.98% | 6.43% | $25.8M | **0 buys / 4 sells $1.11M** |
| OXM | 22.94 | -53.73% | 6.90% | $12.4M | not run — 3.19% off its LOW, est EPS **-1.30** |
| MTN | 134.25 | -18.14% | 3.80% | $78.5M | 0 buys / 0 sells |
| DAKT | 19.06 | -32.58% | 4.37% | $9.8M | 1 buy of **$3,302** / 2 sells $149,636 |
| JACK | 14.35 | -37.74% | 7.56% | $6.8M | **0 buys / 13 sells $506,743** |
| BRZE | 46.59 | -0.47% | 0.51% | $225.2M | merger — rejected above |
Not one carries the insider confirmation that made LEN and DKS worth holding, and
three show active distribution. Per `config/strategy.md` the *absence* of insider
buying is not a negative — but it is also not a reason to publish a conviction-2
lottery ticket, and I would be buying small caps while short IWM on the same macro.
No new small-cap long today.

## [06:28 ET] MACRO — **NOVEMBER CPI IS PRICED NEGATIVE, AND IT LANDS THE DAY AFTER THE HIKE**
This is the finding that cuts against my own TLT recommendation, so it goes in loudly.
`KXCPI-26NOV`, resolving **2026-12-10 13:29Z = 08:29 ET** (the print itself), asks
"will CPI rise more than X% in November 2026" (single-decimal m/m, headline):

| Strike | Last | Yes bid/ask | Open interest |
| --- | --- | --- | --- |
| > -0.3% | 0.94 | 0.94 / 0.95 | 51,670 |
| > -0.2% | 0.72 | 0.72 / 0.73 | 74,500 |
| > -0.1% | 0.29 | 0.28 / 0.29 | 96,697 |
| **> 0.0%** | **0.04** | 0.03 / 0.04 | 98,929 |
| > 0.1% | 0.01 | 0.00 / 0.01 | 133,035 |
| > 0.3% | 0.01 | 0.00 / 0.01 | 51,016 |

Read: a **96% chance November headline CPI is zero or negative**, with the modal
outcome around **-0.2% m/m**. Deeply liquid — 133k of open interest at one strike.
source: https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXCPI

### Reconciling this with the hike, because it looks like a contradiction
It is headline vs core, and the commodity complex is the bridge. Fetched this morning:
**DBC -12.83% off high, XLE -10.32%, XOP -16.75%, GLD -29.51%, SLV -51.07%.** An
energy and commodity collapse of that size produces a negative headline print while
**October core CPI was +0.3% m/m for a third straight month** — which is what the Fed
is actually hiking on. Both facts are true at once.

### What it does to today's ideas — stated, not buried
**The sequence is: hawkish hike Wednesday 14:00 ET, then a negative CPI print Thursday
08:30 ET.** That is a bond-bullish one-two — "the Fed is over-tightening into
disinflation" is exactly the narrative that squeezes a short-duration position. My
TLT `sell` captured at 06:08 did not account for it. Three reasons it does not kill
the call, and one change it forces:
1. It is **96% priced**, so a -0.2% print is not news; a *positive* print is the only
   surprise available and that is the 4-cent side.
2. The Fed is hiking on **core**, which a commodity-driven headline dip does not touch.
3. US10Y at **5.08%** against 3.89% funds is a term-premium and supply story, not a
   one-month CPI story.
4. **The change:** the *exit* of the TLT long is unaffected and if anything more
   urgent. The *optional short leg* should wait until after the 08:30 ET print on
   12-10 rather than being established into it. Re-capturing TLT with that.

## [06:29 ET] REJECTED — a CPI event-contract trade — no documented disagreement
Tempting to buy ">0.0%" YES at 4 cents for the 24:1. I am not, and the reason is the
discipline that made the Fed 50bp trade publishable: there I had a *named, sourced*
disagreement — Waller's own 0.3% trigger met, CME at 12.5% against Kalshi's 2%. Here
I have nothing of the kind. Monthly CPI m/m is nowcast from energy and food prices
that are largely observable before the print, and this board carries 98,929 of open
interest at that very strike. "Feels underpriced" is explicitly not a thesis per
`config/universe.md`. No CPI trade.

## [06:29 ET] SYSTEMATIC AUDIT — stop distance and reward-to-risk across all 19 open positions
DKS turned up a stop inside the floor, so I checked every position rather than
assuming it was isolated. ATR14 from fetched 200-day history in every case; floors
per `config/strategy.md` (2.0 ATR stock, 1.8 ATR ETF; R:R 2.0 swing).

| Symbol | Entry | Stop | Risk | ATR14 | Stop ATR | R:R | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PFE | 27.60 | 26.40 | 1.20 | 0.5926 | **2.02** | 3.20 | ok, thin |
| KHC | 23.00 | 21.20 | 1.80 | 0.7684 | 2.34 | 2.83 | ok |
| OXY | 54.00 | 50.15 | 3.85 | 1.4329 | 2.69 | 2.08 | ok |
| HII | 262.00 | 238.50 | 23.50 | 8.6827 | 2.71 | 2.67 | ok |
| ABT | 103.00 | 96.80 | 6.20 | 2.9784 | **2.08** | 2.31 | ok, thin |
| RTX | 199.00 | 186.00 | 13.00 | 4.2620 | 3.05 | 2.12 | ok |
| XLU | 43.30 | 41.80 | 1.50 | 0.5899 | 2.54 | 2.20 | ok |
| TLT | 80.30 | 78.60 | 1.70 | 0.8105 | 2.10 | 2.35 | ok — exited on macro, not geometry |
| CVS | 80.00 | 71.50 | 8.50 | 2.6907 | 3.16 | 2.53 | ok |
| XLV | 184.00 | 176.00 | 8.00 | 3.6595 | 2.19 | 2.13 | ok |
| HUN | 9.00 | 8.09 | 0.91 | 0.3850 | 2.36 | **2.00** | ok, exactly at floor |
| LEN | 79.50 | 71.78 | 7.72 | 3.0356 | 2.54 | 2.14 | ok |
| **DKS** | 144.50 | 129.00 | 15.50 | 8.5102 | **1.82** | 1.77 | **FAIL — amended** |
| **CAG** | 14.40 | *none* | — | 0.6082 | — | — | **no downside — fixed as long_term** |
| IWM | 270.50 | 284.50 | 14.00 | 5.5347 | 2.53 | 2.27 | ok |
| VZ | 46.00 | 43.90 | 2.10 | 1.0333 | **2.03** | 2.38 | ok, thin |
| LULU | 106.05 | 95.50 | 10.55 | 4.6311 | 2.28 | **2.00** | ok, exactly at floor |
| AAPL | 358.50 | 342.00 | 16.50 | 7.3392 | 2.25 | 2.09 | ok |
| **ADBE** | 218.00 | *none* | — | 8.7096 | — | — | **no downside — fixed as long_term** |

**Result: one stop-distance violation (DKS) and two missing-downside cases (CAG,
ADBE). All three are addressed in captured candidates. The other sixteen clear.**
Four sit uncomfortably close to a floor — PFE 2.02 ATR, ABT 2.08, VZ 2.03, and HUN
and LULU at R:R exactly 2.00 — which is the fingerprint of levels set to just clear
the test. They pass, so none is amended, but the pattern is worth the red team's eye.

Two positions approaching target, no action needed, noted so they are not forgotten:
- **HII 315.12 vs target 324.81 — 3.1% away**, +20.3% and the best position in the
  book. Its 200-day sits at 321.95, just under the target, so that is the level that
  decides it.
- **VZ 48.45 vs target 51.00 — 5.3% away**, +5.3%, and above its 200-day of 47.12.

## [06:30 ET] FALSIFICATION — correlation cap, and I am at or over it
`config/strategy.md`: no more than **3 ideas whose outcome depends on the same
driver**. Counting honestly, today's nine ideas are not nine bets:

**Rate-tightening cluster (3 — exactly at the cap):**
- `TLT` sell — long-end yields rise
- `IWM` short — small caps break on floating-rate exposure
- `KRE` short — regional bank NIM and HTM losses

**A fourth Fed-linked idea, on a different question:** `KXFEDDECISION-26DEC-H26` is
about the *size* of one decision, not the rate path. It is genuinely not the same bet
— as noted in the TLT key_risk, a 50bp hike steepens via the front end and could
leave the long end roughly unchanged, so H26 and TLT can win and lose independently.
**But if the red team judges "the Fed is hawkish" to be one driver, this is 4 ideas on
it and one must go.** My recommendation in that case: cut `IWM`, because it is the one
whose relative strength actively disagrees (+2.16pp vs SPY over 1m) and whose entry is
already filled and underwater.

**Genuinely independent of the Fed:** `LEN` (Berkshire accumulation, book value),
`ADBE` (8.5x earnings de-rating), `CAG` (8.4x packaged food), `LULU` (earnings print),
`DKS` (insider cluster) — five ideas on company-specific evidence.

**An internal contradiction I am leaving in rather than hiding:** `DKS` long and `LEN`
long are both consumer/discretionary-adjacent, held alongside two shorts premised on
tightening hurting exactly that cohort. DKS is the weaker side and is already marked
sub-floor and hold-do-not-add. LEN survives it on the Berkshire evidence.

## [06:30 ET] FALSIFICATION — conviction scores re-checked against the evidence table
Caught one of my own errors. Distinct `kind` count vs score, per the table
(1 kind = 2, 2 = 3, 3 = 4, 4+ = 5):
| Symbol | Entries | Distinct kinds | Score | Correct? |
| --- | --- | --- | --- | --- |
| LULU | 3 | 3 | 4 | yes |
| TLT | 4 | 4 | 5 | yes |
| LEN | 5 | 5 | 5 | yes |
| IWM | 3 | 3 | 4 | yes |
| KRE | 3 | 3 | 4 | yes |
| ADBE | 3 | 3 | 4 | yes |
| CAG | 5 | 5 | 5 | yes |
| DKS | 3 | 3 | 4 | yes |
| KXFEDDECISION-26DEC-H26 | 3 | 3 | **3 → 4** | **was wrong, re-captured** |
I had scored the Fed contract a 3 because the *outcome* is improbable. That is the
error the config warns about from the other direction: "conviction is about evidence
quality, not expected return... a 5 can be a modest, high-probability move". The
thinness of a 5% shot belongs in the `lottery` risk tier and the 0.5% size, which is
where it now sits. Under-claiming corrupts the by-conviction table exactly as
inflation does, and this report's by-conviction table is already unreadable.

Deliberately NOT counted as evidence anywhere, because it points against the idea:
ADBE's insider record (1 buy $1.9M vs 13 sells $31.5M) and its -5.8pp bullish share.
Those are in `counter_argument`, not in `evidence`.

## [06:31 ET] RESEARCH COMPLETE
- **candidates: 9 distinct symbols** (11 lines in `candidates.jsonl`; TLT and
  KXFEDDECISION-26DEC-H26 were each re-captured to correct them, and synthesis takes
  the last entry per symbol).

**Shape of the day, stated plainly.** One macro fact dominates and it was fetched, not
remembered: **the Fed hikes 25bps on 2026-12-09 at 97 cents priced, and November CPI
prints 2026-12-10 at a 96% chance of being zero or negative.** A tightening into
falling payrolls (-6,000 in November) and a commodity-led disinflation. Four of nine
ideas descend from that, three are position amendments forced by a systematic audit,
and two are company-specific value cases.

**New ideas (2):** `KRE` short (waits for a bounce to the 70.40 moving-average shelf —
it fails the floor at spot and I did not lift the target to fix that) and
`KXFEDDECISION-26DEC-H26` yes at 2 cents (a documented 2% vs 9-12.5% disagreement).

**Amendments (7), each for a stated reason rather than a re-pitch:**
`TLT` sell — exit a 5x-republished long that is on the wrong side of the macro;
`LEN` hold — Berkshire's $329M reversed my intended exit;
`DKS` — stop was 1.82 ATR, inside the floor, widened to 127.00 and the idea then
fails R:R at 1.77, so it is published as sub-floor and should be demoted;
`CAG` and `ADBE` — both had `stop: None` and no priced downside, now carry bear cases
(12.53 and 175.00) and explicit invalidation conditions;
`LULU` — halve before the 12-09 print, because the stop is 1.52 ATR from spot and
cannot survive an earnings gap;
`IWM` — hold, restated on the macro, with the contrary relative-strength read stated.

**Coverage gaps:**
- **No crypto or crypto-futures idea.** OHLCV failed on every source, so no ATR, so no
  honest stop. Spot prices only (BTC 47,644 / ETH 1,480 / SOL 61.97).
- **No index, VIX, DXY, gold or crude quote all morning** — finnhub refuses CFD
  indices, Yahoo 429s both hosts, stooq 404s the ^-symbols, no AlphaVantage key.
  Index context came from ETF proxies.
- **No options-implied move on anything** — `implied` returns 401 from yahoo-options.
  So no straddle check on the 12-09 ADBE/LULU prints.
- **No short interest or days-to-cover on anything** — api.nasdaq.com timed out every
  time. This matters most for `KRE`, a new short I cannot test for crowding.
- **No intraday idea.** Pre-open Monday with Friday's closes as the freshest honest
  prices; nothing intraday could be levelled.
- Did not reach: FDA calendars, index rebalances, unlocks, court dates, or any
  non-Fed event-market series beyond CPI, unemployment and the Fed board.
- `market_data.py events` is of limited use for macro series: it pulls only the first
  200 open Kalshi markets and filters client-side, so "Fed" and "CPI" both returned
  nothing while the markets were live. Queried by `series_ticker` directly instead.

**Sources that failed:** yahoo (429, all quotes/history/options), yahoo-options (401),
finnhub CFD indices (subscription), stooq (404 on index symbols), api.nasdaq.com
(ReadTimeout, short interest), alphavantage + twelvedata (no key), `KXRECSSGDP` and
`KXINFLATION` (no open markets).

**Prices:** every figure in these notes and in `candidates.jsonl` is a fetched
2026-12-04 16:00 ET close (the freshest honest equity price at 06:00 Monday, a closed
market rather than stale data), except CoinGecko crypto and the Kalshi boards, which
are live as of the timestamps shown. No price here was estimated.

## [06:33 ET] ADDENDUM — sector concentration already in the open book
Not a new idea, but it falls out of the audit and the report should say it. Four of
the nineteen open positions are **healthcare**: `PFE` (28.86), `ABT` (103.81),
`CVS` (86.05) and `XLV` (185.38) — the sector ETF plus three of its constituents,
which is one driver held four ways and over the 3-idea correlation cap.

The good news is that it is the right sector to be concentrated in for this regime,
and the tape says so rather than the story: **XLV is -3.61% off its period high and
above its 20-, 50- AND 200-day (184.22 / 179.10 / 162.05)** — one of only two things
I found all morning that is actually working, alongside XLU. Defensive healthcare
leading while ORCL is -61% and CIEN -56% is what a stagflationary tightening looks
like. So: no action recommended on any of the four, but holding XLV *and* three of its
largest-weight names means the sector is sized about a third larger than the position
list implies. Worth the red team's attention when it ranks, not a reason to sell.

CVS is the one to watch of the three: it sits below its 50-day (87.16) and 200-day
(89.59) at -22.25% off its high, so it is the laggard inside a leading sector.

## [06:34 ET] NOTE ON THIS LOG'S TIMESTAMPS
Corrected four headings that ran 2-4 minutes ahead of the wall clock: I had been
estimating elapsed time between `date` calls instead of reading it. Verified readings
this run were 06:01 (start), 06:05, 06:13, 06:16, 06:24, 06:27, 06:31 and 06:33 ET.
Headings are now within a minute of a real reading. Recording it because a research
log whose times are invented is a log that cannot be audited, and the same habit is
what produces invented prices.

## [06:35 ET] VENUE CHECK — Robinhood DOES carry the Fed contracts, and there is a fee catch
Verified rather than assumed, per `config/universe.md`.
- **Robinhood lists Fed rate decision contracts** under Prediction Markets > Economics
  > Fed decision, for meetings through 2027, and a December 2026 listing showed a
  **25bps hike at 95%** — consistent with the 97 cents on the Kalshi board I priced
  from. Resolution is on the change to the fed funds target range as announced by the
  FOMC, and if the meeting is cancelled the 0bps contract resolves YES (matching the
  Kalshi rules_secondary I read). So `KXFEDDECISION-26DEC-H26` is tradeable.
  source: https://robinhood.com/us/en/prediction-markets/economics/fed-decision/
- **The catch, and it is material at 2 cents: Robinhood's prediction-market fees are
  probability-weighted, 5% for Gold members and 10% for everyone else.** On a contract
  bought at 2 cents the fee is a meaningful fraction of the whole stake rather than a
  rounding error, and the entire thesis here is a 2-cents-against-4-6% price gap.
  source: https://www.wallstreetsurvivor.com/robinhood-prediction-markets/
- Working the expectancy through, taking the fee as roughly 10% of the
  probability-weighted value (~0.2 cents at P=0.02), so an effective cost near 2.2:
  at a 5% true probability EV is about +2.8 cents; at 4% it is about +1.8. Paying
  3 cents takes effective cost to ~3.3 and at 4% true the EV falls to about +0.7.
  **The edge survives but it is thinner than the raw price suggested**, which tightens
  my own instruction: take it at 2 cents, 3 is the absolute ceiling, and Gold
  membership roughly halves the drag. Re-capturing H26 with this in the thesis.
- I am NOT presenting the fee arithmetic as exact — Robinhood's precise
  probability-weighting formula was not in the sources I could read, so the 0.2-cent
  figure is an order-of-magnitude estimate and is labelled as one on the idea itself.

## [06:33 ET] ADDENDUM — expectancy self-check on all nine, before validation does it
`win_probability` against the `1/(1+R:R)` break-even baseline, computed from the
captured numbers rather than asserted. Every claimed edge is positive and every one is
inside the 20-point "large claim" threshold:

| Symbol | R:R | Baseline | Claimed | Edge |
| --- | --- | --- | --- | --- |
| DKS | **1.77** | 36.1% | 38% | **+1.9** |
| LEN | 2.14 | 31.8% | 35% | +3.2 |
| KXFEDDECISION-26DEC-H26 | 49.0 | 2.0% | 5% | +3.0 |
| LULU | 2.00 | 33.3% | 38% | +4.7 |
| TLT | 2.05 | 32.8% | 40% | +7.2 |
| KRE | 2.69 | 27.1% | 35% | +7.9 |
| IWM | 2.27 | 30.6% | 40% | +9.4 |
| **ADBE** | 2.63 | 27.5% | 45% | **+17.5** |
| **CAG** | 2.72 | 26.9% | 45% | **+18.1** |

Two things the red team should push on rather than take from me:
- **ADBE and CAG carry the two largest claimed edges (+17.5 and +18.1 points)** and
  both are long_term ideas whose "baseline" is measured against a bear case I chose,
  not a stop the market can hit. That makes the baseline softer than it looks on the
  other seven, and 45% is me asserting that an 8.4-8.5x earnings multiple is more
  likely than not to re-rate. It is the largest unsupported-by-arithmetic claim in
  today's work.
- **DKS is the thinnest at +1.9 points on a sub-floor 1.77 ratio** — it is published
  expecting demotion, and if the red team cuts one idea today this is the one.

Sizing is within limits throughout: largest is 4% (ADBE, CAG), nothing in futures,
nothing above 5%, and the only conviction-adjacent lottery ticket is 0.5%.
