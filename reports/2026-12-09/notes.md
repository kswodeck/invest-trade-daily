# Research log — 2026-12-09

## [06:02 ET] PRIOR CONTEXT read — the bar today

- Book is **19 open positions** + 8 awaiting entry. Track record 5/49 target (10%), avg -5.6%.
- `stock` 2/35 (6%), avg -7.2% (n=51) vs `etf` 3/14 (21%), avg -1.9%. Single-name selection is the
  weak link; baskets are holding up better. Not a reason to stop single names, but the bar is higher.
- `conviction 2`: 0/7, avg -10.1% (n=10). Sample is under 15 so it is noise by the config's own rule,
  but combined with the stock record I will only capture a 2 today if it is genuinely asymmetric and
  sized as a lottery ticket.
- `long_term` 0/5, avg -16.3% (n=7) — noise sample, do NOT over-fit. Config explicitly wants this lane.
- Repetition warning: LULU 5x, LEN 4x, ADBE 4x, TLT 4x, CAG 3x. LULU is -8.6% and the most re-pitched
  loser in the book. No re-pitch today without something concrete and new.
- **Priority order for this run: (1) manage the 19 open positions, (2) new ideas.** With a book this
  large and a 10% hit rate, position management is the higher-value work.

## [06:06 ET] MACRO — rates and policy
- FRED `us10y` **5.01%** (2026-12-07), `us2y` **4.79%** (2026-12-07), `fed_funds` **3.89%** (2026-12-07),
  `10y2y` curve **+0.18** (2026-12-08), unemployment **4.0%** (2026-11-01).
  source: https://fred.stlouisfed.org/ via scripts/market_data.py macro
- The notable fact: the 10y at 5.01% sits **112bp above effective fed funds at 3.89%**. Long rates are
  not following policy down. That is a term-premium / fiscal story, not a growth story, and it is the
  single most important thing on the board for the rate-sensitive longs in the book (TLT, XLU, LEN).
- Prior closes (2026-12-08 21:00Z, finnhub, pre-market session so these are **previous closes**, not stale):
  SPY 724.36 (+0.45%), QQQ 649.73 (+0.86%), IWM 270.49 (-0.35%), TLT 80.38 (-0.31%),
  GLD 344.61 (-0.51%), VIXY 19.77 (-4.22%).
- Regime read: large-cap tech leading (QQQ +0.86% vs IWM -0.35%), vol being sold, small caps lagging.
  That divergence is the live `IWM` short's whole thesis and it is working directionally today.
- DATA GAP: Yahoo returned HTTP 429 for every index symbol, so ^GSPC/^NDX/^VIX/DXY/ES/NQ and the
  CoinGecko price block all failed this run. Index levels below are read off the ETF proxies instead.
  No VIX level and no dollar index this morning — recorded for data_quality_notes.

## [06:07 ET] CALENDAR — the thing that dominates today
Fetched earnings calendar (finnhub, 175 rows, next 12 days). **Two open positions report TONIGHT:**

- **`ADBE` 2026-12-09 AMC**, EPS est 6.4551, rev est $6.965B — open since 2026-12-02, **no stop**,
  target 331.1, last 214.91 (-1.4%). Pitched 4x in 10 days.
- **`LULU` 2026-12-09 AMC**, EPS est 1.1296, rev est $2.361B — open since 2026-11-25, **-8.6%**,
  entry 106.05, stop 96.25, last 96.89. Pitched 5x. **Price is $0.64 above the stop into a print.**

Both are binary events inside 10 hours. These are the two highest-value decisions in this report and
they get worked before any new idea. source: finnhub earnings calendar via market_data.py

Other dated catalysts in range:
- 2026-12-09 AMC: **AVGO** (est 3.8908), RH, JACK, MTN, THO, DAKT; BMO: CHWY, CPB, PLAB
- 2026-12-10: **COST** AMC, CIEN BMO, BIRK BMO, SFIX AMC, UEC BMO, LOVE/VRA/HOFT/DLTH BMO
- 2026-12-14: **ORCL** AMC, PLCE
- 2026-12-15: GIS, HEI AMC, NDSN AMC, TTC AMC, WOR AMC
- 2026-12-16: **LEN** AMC (open position), **NKE** AMC, JBL, MLKN, ABM BMO, FCEL AMC
- 2026-12-17: **MU** AMC, **ACN**, **CAG** (open position), CTAS, FDS, PAYX, KMX
- 2026-12-18: CCL AMC, DRI, WGO

## [06:22 ET] POSITION UPDATE — LULU — STOPPED OUT 2026-12-08, not re-pitched
- opened 2026-11-25 @ 106.05, stop 96.25. **2026-12-08 bar: o 96.43 h 98.54 l 95.11 c 96.12.**
  The low of 95.11 traded through the 96.25 stop. The position is closed at the stop, about -9.2%.
  source: https://api.nasdaq.com/api/quote/LULU/historical
- Volume on that bar was **9,367,488 against a 30-day average of 3,142,009** — a 3x distribution day
  going into the print. Price is below SMA20 (104.51) and SMA50 (102.15); ATR14 4.74 (4.93%).
- decision: **closed, and deliberately NOT re-entered.** LULU reports tonight (2026-12-09 AMC, EPS est
  1.1296). Re-entering a name that just stopped out, hours before a binary print, on the fifth
  consecutive day it has been pitched, is the exact anchoring the prior-context guard is aimed at.
  Five pitches into a -9.2% stop-out is the record; there is no new information this morning, only a
  lower price. No candidate captured for LULU.
- If tonight's print gaps it down into the high 80s there may be a long worth having tomorrow. That is
  tomorrow's work, with the print in hand, not a position to hold into it tonight.

## [06:22 ET] POSITION UPDATE — ADBE — reports TONIGHT, held with an invalidation finally attached
- opened 2026-12-02 @ 218.00, target 331.1, **no stop and no stated downside**. Last close 220.58 (+1.2%).
- what changed since the last pitch: the catalyst is no longer days away, it is tonight at ~16:20 ET,
  and the position still had no downside case written against it. This amendment supplies one.
- fetched: ATR14 8.69 (3.94%), SMA20 228.55, SMA50 238.91, range 213.375-294.53, -25.1% off high,
  avg dollar volume $874M/day. Trailing 4q EPS 23.65 -> 9.3x.
- positioning is **against** the idea and is recorded as such, not laundered into the conviction count:
  revision_direction `deteriorating`, bullish share 33.3% (-5.8pp over 4 months), first strong_sell
  appeared on the 2026-12-01 period, insiders net -$29.5M over 6 months (13 sells, 1 buy).
  The single buy: Ricks, 10,000 sh @ 194.513, 2026-06-25.
  sources: finnhub recommendation + insider-transactions
- earnings surprise record is the load-bearing detail: -1.26%, +0.36%, +1.17%, -0.04%. ADBE does not
  beat big. Tonight is a guidance event, not an EPS event.
- decision: hold, add nothing before 16:00, bear case 175 (7.0x forward), R:R 2.63. Captured.
- conviction 4 on three distinct evidence kinds (dated_catalyst, valuation_anchor, technical_level).
  I did NOT count `positioning` — it is measured and it points the other way, and counting a
  counter-signal as a confirmation is how a thin idea looks sturdy. I also did not claim
  `counter_argument_answered`: I cannot settle the AI-disruption question with anything I fetched.

## [06:29 ET] BOOK COHERENCE — the most important finding of this run
With the 10y at 5.01% against fed funds at 3.89% and a 2s10s of only +18bp, the book is **holding
three rate-sensitive longs that all need long yields to fall, while two of its eight pending ideas
are the opposite bet.** Fetched levels (all 2026-12-08 closes, nasdaq):

| Position | Last | Entry | Stop | ATR14 | Rates exposure |
| --- | --- | --- | --- | --- | --- |
| `TLT` long | 80.38 | 80.30 | 78.60 | 0.818 (1.02%) | needs long yields DOWN |
| `XLU` long | 43.72 | 43.30 | 41.80 | 0.580 (1.33%) | bond proxy, needs yields DOWN |
| `LEN` long | 76.32 | 79.50 | 71.78 | 3.069 (4.02%) | mortgage rates, needs yields DOWN |
| `TBF` buy *pending* @ 26.10 | — | — | — | — | needs long yields **UP** |
| `ITB` short *pending* @ 93.50 | — | — | — | — | needs mortgage rates **UP** |

Two direct contradictions, and they are not subtle:
- **`TBF` is the inverse of `TLT`.** ProShares Short 20+ Year Treasury against a filled 20+ Year
  Treasury long. Opening TBF while holding TLT pays two spreads to hold approximately nothing.
- **`ITB` short against the `LEN` long.** Lennar is a top-two weight in ITB. Shorting the basket
  while long the biggest name in it is a bet on Lennar's relative performance, which is nobody's
  stated thesis here.
- Resolution I am recommending: **keep the filled positions and their stops, drop the two pending
  ideas.** TLT and LEN are real positions with stops that will resolve them; TBF and ITB never
  filled, so cancelling them costs nothing and removes the incoherence. Do not open either.
- Direction of travel is against the longs, which is why this matters today rather than eventually:
  TLT 12-08 opened 81.01 and closed 80.38, reversing the whole day. XLU fell 44.16 -> 43.72 on
  26.3M shares against an 18-24M norm. LEN gapped 78.57 -> 77.00 open and closed 76.32 on 4.83M
  against a ~3.3M norm. All three sold on above-average volume on the same day. That is one trade.
- **Correlation cap check:** TLT + XLU + LEN is already three ideas on one driver (the long end of
  the curve), which is the cap in `config/strategy.md`. **No fourth rate-sensitive idea may be
  captured today**, in either direction, and that explicitly rules out adding TBF or an XLRE/XLP
  substitute. Noted here so synthesis does not quietly breach it.
- The coherent rates-up expression already in the book is the **`IWM` short**, which is working:
  entry 270.5, last 270.49, 12-08 low 268.94, a lower low against the 12-04 high of 278.25.
  Small caps carry floating-rate debt, so a 5% 10y is their problem more than the S&P's.
  QQQ +0.86% vs IWM -0.35% on 12-08 is that divergence in one line.

## [06:34 ET] DATA GAP — event contracts could not be priced this run
- `market_data.py events "Fed"` returns `ok: true` from kalshi but the 12 rows are **tennis
  cross-category markets** matched on player surnames, not Fed markets. Queries "FEDDECISION",
  "fed funds rate", "CPI", "Fed decision", "interest rate" and "inflation" all returned **n=0**.
- Consequence: the two pending event contracts, `KXFEDDECISION-26DEC-H0` (yes @ 10) and
  `KXFEDDECISION-26DEC-H26` (yes @ 5), **cannot be re-priced or updated today.** I will not restate
  a cent price I could not fetch, so neither is carried forward as a candidate and neither is
  cancelled on a guess — they stay pending, unpriced, and that is said out loud.
- This also means no new event-contract idea is captured today despite the config actively wanting
  them. That is a tooling gap, not an absence of opportunity, and it belongs in data_quality_notes.

## [06:52 ET] POSITION UPDATE — LEN — EXIT recommended, not re-pitched (4th pitch refused)
- opened 2026-11-13 @ 79.50, target 96.03, stop 71.78. Last 76.32 (-4.0%). Earnings 2026-12-16 AMC.
- The published levels are mechanically fine, and that is the point — they pass and the idea still
  fails. R:R = (96.03-79.50)/(79.50-71.78) = 16.53/7.72 = **2.14**, clears the 2.0 swing floor.
  Stop distance = 7.72/3.0689 = **2.52 ATR**, clears the 2.0 stock floor. Nothing to flag.
- What fails is the target. 96.03 is **+25.8% from the current 76.32**, and I cannot defend that with
  the 10y at 5.01%: mortgage rates track the long end, and the long end is not following policy down.
  An honest target is the SMA20/SMA50 cluster at 82.26/81.98. Run that: (82.00-79.50)/7.72 = **0.32**.
  Substituting a target I believe for one I do not takes this to a third of the floor.
- Per `config/strategy.md`: "If a target only works by being optimistic, the idea failed the test."
  So **LEN is not captured.** No candidate. The decision is to exit rather than carry it into the
  12-16 print, and I am explicitly refusing the fourth consecutive re-pitch.
- The tape agrees and it is worth recording: 12-08 gapped 78.57 -> 77.00 open, low 75.65, close 76.32
  on **4,827,690 shares against a ~3.3M norm**. Below SMA20 82.26 and SMA50 81.98, -19.85% off high,
  and the 71.78 stop is the 90-day range low exactly — the position is 1.48 ATR from being stopped
  anyway, going into earnings in 5 sessions. source: https://api.nasdaq.com/api/quote/LEN/historical
- Corollary already logged above: with LEN exited, **also cancel the pending `ITB` short @ 93.50.**
  It was a hedge against this position. Remove the position, remove the hedge.

## [06:53 ET] POSITION UPDATE — CAG — EXIT recommended, target is not defensible (3rd pitch refused)
- opened 2026-11-14 @ 14.40, target 19.48, **no stop and no invalidation condition**, long_term.
  Last 14.23, so the position is -1.2%, not the +0.8% prior_context showed off the 12-07 close.
- Fetched: ATR14 0.5925 (4.16%), SMA20 14.836, SMA50 14.4404, range 12.88-16.735, -14.97% off high,
  avg dollar volume $168M/day. Earnings 2026-12-17. source: nasdaq historical + finnhub calendar
- The long_term floor is 2.5 against a stated bear case, and CAG cannot reach it on any honest pair
  of numbers. EPS est 0.3477 this quarter implies ~1.40 annualised, so 14.23 is ~10.2x.
  - Published target 19.48 is **13.9x** that 1.40 — a full multiple for a packaged-food business in
    secular volume decline. My honest bear case is 8x on 1.35 = **10.80**.
    R:R = (19.48-14.40)/(14.40-10.80) = 5.08/3.60 = **1.41**. Fails 2.5.
  - Substitute a target I can defend, 11x on 1.40 = 15.40: R:R = 1.00/3.60 = **0.28**. Fails worse.
  - The only way to 2.5 is a bear case of 12.37 — above the 12.88 range low is not reachable, and
    picking 12.37 *because* it clears the floor is precisely the reverse-engineering the config bans.
    I am naming the number I would have had to invent rather than quietly inventing it.
- **Not captured.** Decision: exit into or before the 12-17 print. If the position is nonetheless
  carried, the invalidation it has never had is: **two consecutive quarters of negative organic
  volume growth with gross margin under 26%** — that is the thesis being wrong, as distinct from the
  price falling.

## [06:54 ET] REJECTED — MU — ATR 9.96% makes an honest swing frame unpublishable in the time left
- Last 665.15, earnings 2026-12-17 AMC, EPS est 39.3915. -47.0% off a 1255.00 high, range low 548.13.
  SMA20 704.68, SMA50 839.43. ATR14 **66.23 = 9.96% a day.** avg dollar volume $23.5B.
- The arithmetic that rejects it: a 2.0 ATR stock stop is **132.5 points**, so a stop sits near 533 —
  below the 548.13 range low — and clearing 2.0 R:R from 665 then needs a target near **930, +40%**.
  I will not publish a +40% target to make a stop legal, and I cannot justify a tighter stop on a name
  that moves 10% a day. The instrument is too volatile for this report's risk frame, not uninteresting.

## [06:54 ET] REJECTED — AVGO, CHWY, CPB, RH, JACK, MTN, THO, PLAB — print is tonight
- All confirmed on the fetched finnhub calendar for 2026-12-09 (AVGO AMC, est 3.8908; CHWY/CPB/PLAB BMO).
  Entering any of them today means buying hours before a binary event with no time to read a filing.
  That is the mistake LULU just cost 9.2% to demonstrate. No candidates.

## [06:54 ET] REJECTED — COST (12-10), CIEN (12-10) — same reason, one day out
- COST last 1085.86 (-0.99%), CIEN last 263.74 (-2.46%), both reporting 2026-12-10. Prior run already
  opened and rejected COST on 12-08. Not re-litigated.

## [06:56 ET] REGIME — correcting my own first read
My 06:06 note called 12-08 "large-cap tech leading." That was right about the day and wrong about the
trend, and the distinction changes how every long in this report should be read:
- **QQQ is -14.83% off its 120-day high** (649.73 vs 762.86), **below SMA20 657.69 and SMA50 694.55.**
  ATR14 20.18 (3.11%). source: https://api.nasdaq.com/api/quote/QQQ/historical
- So 12-08's +0.86% was a bounce inside a correction, not leadership. The Nasdaq is in the same
  condition as the names inside it.
- The AI-infrastructure complex is where the damage is concentrated, and the numbers are of one piece:
  **ORCL -48.3%** (187.99 -> 97.18), **MU -47.0%** (1255.00 -> 665.15), **ADBE -25.1%** (294.53 -> 220.58).
  Against QQQ's -14.8%, that is a sector unwind rather than a market selloff.
- Consequence for this report, stated plainly: **both new-money longs captured today (ORCL, ADBE) are
  knife-catches in a correcting index.** Each is sized at 2.0-2.5%, both carry the drawdown in
  key_risk, and the correlation between them is real — they are two expressions of "the AI de-rating
  has overshot." That is 2 of the 3 permitted on one driver. A third was available (MU) and was
  rejected above on its own volatility, which keeps the cluster inside the cap by accident rather
  than by design; recording it so synthesis does not add a fourth.

## [06:57 ET] POSITION REVIEW — the remaining 12, held unchanged, no candidates
Checked all twelve against the fetched 175-row finnhub earnings calendar for the next 12 days:
**PFE, KHC, OXY, HII, ABT, RTX, CVS, XLV, HUN, DKS, VZ, AAPL — none has an earnings date in range.**
With no dated catalyst inside the horizon and no new filing or price event found this morning, the
correct action on each is hold at existing levels, and the correct number of candidates to capture is
zero. Re-pitching twelve positions with nothing new to say about them is how a report becomes noise.
Last closes for the record (nasdaq, 2026-12-08): PFE 28.73, KHC 25.34, OXY 54.42, HII 306.52,
ABT 107.67, RTX 203.59, CVS 83.31, XLV 185.10, HUN 8.72, DKS 141.48, VZ 49.03, AAPL 354.05.
- Worth flagging for a future run rather than acting on today: **HII is +17.0%** and is the book's best
  position by a wide margin, with its target at 324.81 against a 306.52 last — within 1 ATR of target.
  It deserves a trim-or-raise decision, but that needs its ATR and a level read I did not get to.
- **HUN at 8.72** is below its 9.00 entry with a 8.09 stop and is the only sub-$10 name in the book;
  it is the next most likely stop-out after LEN.

## [06:58 ET] RESEARCH COMPLETE
- **candidates: 5** — ADBE (hold through tonight's print, bear case finally attached), ORCL (new, swing
  long into the 12-14 print), IWM (hold short, levels unchanged), XLU (hold, levels unchanged),
  TLT (hold, levels unchanged, plus cancel TBF).
- **Positions actioned without a candidate, deliberately:** LULU (stopped out 12-08 at 96.25, not
  re-entered into tonight's print), LEN (exit, target not defensible at 5.01% long rates, 4th pitch
  refused), CAG (exit, fails the 2.5 long_term floor on any honest bear case, 3rd pitch refused).
- **Pending ideas to cancel:** `TBF` buy @ 26.10 (inverse of the TLT position), `ITB` short @ 93.50
  (hedge against the LEN position now being exited).
- **Shape of today, honestly:** this is a position-management report, and a subtractive one. Three
  positions are being closed or refused and two pending ideas cancelled, against a single new idea.
  That is the right shape for a book of 19 running a 10% hit rate — the problem is not a shortage of
  ideas, it is that too many are being carried past the point where their own numbers still work.
- **Repetition guard honoured:** LULU (5 prior pitches), LEN (4), CAG (3) were all re-examined and all
  three refused. ADBE (4 prior) and TLT (4 prior) were re-captured, each with a stated change —
  ADBE's catalyst is now tonight and it gained the bear case it never had; TLT gained the explicit
  TBF cancellation. No symbol was re-pitched on price alone.
- **coverage gaps:**
  - Event contracts could not be priced at all. `events "Fed"` returns tennis markets; "FEDDECISION",
    "CPI", "fed funds rate", "Fed decision", "interest rate", "inflation" all return n=0. The two
    pending Fed contracts are left unpriced rather than restated from memory, and no new event idea
    was captured despite the config actively wanting them.
  - No options-implied move for any finalist: `implied` returns HTTP 401 from yahoo-options. So the
    "is your target inside what the market prices" check was not run on ORCL or ADBE.
  - Yahoo returned HTTP 429 for every index symbol, so there is **no VIX level and no dollar index**
    in this report, and no CoinGecko prices — hence **no crypto idea was even screened today.**
  - Index levels are read off ETF proxies (SPY/QQQ/IWM) rather than ^GSPC/^NDX/^RUT.
  - Not reached: HII trim-or-raise decision (+17%, within 1 ATR of target), a relstrength read on any
    finalist, insider checks on ORCL's peers, and the small/micro-cap lane entirely — no screen was
    run below $2B market cap this run.
- **sources that failed:** yahoo chart API (429, all index symbols), yahoo-options (401, all symbols),
  finnhub CFD indices (subscription required), stooq (404 on ^-prefixed symbols), alphavantage (no API
  key), CoinGecko price block (ok:false), Kalshi macro market search (n=0).
- **sources that worked:** finnhub (quotes, earnings calendar, recommendation trend, insider
  transactions), nasdaq (OHLCV history and all ATR/SMA figures), FRED (rates, unemployment).
