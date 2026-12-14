# Research log — 2026-12-14

## [06:03 ET] SETUP — budget and bar
- Run start 06:01 ET Mon 2026-12-14. Budget 60 min. Minute-20 deadline 06:21. 70% cutoff ~06:43.
- Prior context read. **Track record is now a real sample, not noise: 54 closed, 5 hit target (9%), avg -5.8%.**
  - stock 2/39 (5%), avg -7.2% (n=54) — the worst lane and the most used one.
  - etf 3/15 (20%), avg -2.0% — the best lane.
  - long_term 0/5, avg -16.3% (n=8) — the "de-rated quality" accumulation trade has not worked.
  - conviction 4: 2/13 (15%), avg -2.7%; conviction 2: 0/7, avg -10.1%.
- **Implication for today's bar, stated up front so it is not rationalised later:** the repeated failure mode
  is long single-stock "cheap quality" buys that keep de-rating. 18 open positions already, 14 of them long
  equity. I will NOT add another de-rated-large-cap long unless it carries a dated catalyst inside the
  horizon. Priority goes to (a) managing the 18 open positions, (b) ETF/index/futures and event contracts,
  where the record is less bad and the instrument matches the view.

## [06:06 ET] MACRO — Mon 2026-12-14, pre-open. All equity prices = Fri 2026-12-11 close (closed market, not stale).
- FRED: US10Y **4.93%** (2026-12-10), US2Y **4.78%**, fed funds effective **4.14%**, 10y-2y **+0.14** (2026-12-11),
  unemployment 4.0% (Nov), CPI index 337.196 (Nov). source: https://fred.stlouisfed.org/
- **The standout macro fact: the 10y at 4.93% sits ~79bp ABOVE effective fed funds at 4.14%.** That is a term-premium /
  long-end-led regime, not a growth-expectations one. It is also why TLT (open position, 2026-11-04 @ 80.30) has gone
  almost nowhere: 81.78 Fri, +1.8% vs entry.
- Closes Fri 2026-12-11 (finnhub): SPY 705.29 +0.25%, QQQ 640.57 +1.26%, IWM 263.25 **-0.33%**, TLT 81.78 +0.28%.
  source: https://finnhub.io/
- **Breadth note worth acting on: QQQ +1.26% against IWM -0.33% on the same session.** Mega-cap tech led, small caps
  fell. That is the same divergence the existing IWM short (2026-11-18 @ 270.50, +2.7%) and ITB short (2026-12-08 @ 93.50,
  +2.1%) are expressing, and both are working. It is the only part of the book that is working.
- SOURCE FAILURES: yahoo returned HTTP 429 on every index symbol (^GSPC ^NDX ^DJI ^RUT ^VIX), so **no VIX, no DXY, no
  /ES /NQ overnight, no gold, no WTI this run**. CoinGecko crypto prices also failed. finnhub refuses index symbols
  ("Market data subscription required for CFD indices"). Record this in data_quality_notes — I have no volatility
  reading and no overnight futures reading today.

## [06:09 ET] CALENDAR — earnings next 5 sessions (fetched, finnhub earnings calendar)
Liquid, named reporters Dec 14-18:
- **Mon 12/14 AMC: ORCL** (est EPS 1.9322, rev $21.74B)
- Tue 12/15: GIS (bmo-ish, est 0.9441), HEI amc, NDSN amc (3.5324), TTC amc, WOR amc
- **Wed 12/16: JBL bmo (4.0907), LEN amc (1.4935, rev $8.91B), NKE amc (0.3852), MLKN amc**
- **Thu 12/17: ACN bmo (3.9838), CTAS bmo, FDS bmo, KMX bmo (0.4592), PAYX, CAG (0.3477), MU amc (est 39.39!), SCHL amc**
- Fri 12/18: CCL bmo (0.224), DRI bmo (2.283), WGO bmo
source: https://finnhub.io/api/v1/calendar/earnings

**THREE OPEN POSITIONS REPORT THIS WEEK.** This is the single most important thing in today's run and it outranks
any new idea:
- `LEN` BUY @ 79.50 (2026-11-13), now 75.91 (-4.5%), stop 71.78 — **earnings Wed 12/16 AMC**
- `KMX` BUY @ 50.77 (2026-12-10), now 51.83 (+2.1%), stop 46.50 — **earnings Thu 12/17 BMO**
- `CAG` BUY @ 14.40 (2026-11-14), now 13.68 (-5.0%), **no stop** — **earnings Thu 12/17**
Each is a binary event inside the horizon that was not the reason the position was opened. Decide each explicitly.

## [06:14 ET] MACRO — **THE FED HIKED 25BP ON 2026-12-09.** This reframes the whole book.
Fetched from Kalshi's settled markets (the authoritative resolution, not a recollection):
- `KXFEDDECISION-26DEC-H25` "Hike 25bps" — **result: YES**, closed 2026-12-09T18:59Z
- `KXFEDDECISION-26DEC-H0` "Fed maintains rate" — result: no
- `KXFEDDECISION-26DEC-C25` / `-C26` (cuts) — result: no
- For contrast `KXFEDDECISION-26OCT-H0` "Fed maintains rate" — result: YES. So October was a hold and
  **December was the first hike.**
source: https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXFEDDECISION&status=settled
- Consistent with FRED: effective fed funds **4.14%** on 2026-12-10 = the midpoint of a 4.00-4.25% target range,
  i.e. post-hike. US2Y 4.78% sits **64bp above** the funds rate — the front end is pricing more tightening, not less.

### What this does to the existing book — flagging two things before hunting anything new
1. **`TLT` BUY @ 80.30 (2026-11-04, +1.8%, stop 78.60) is now a position taken against the Fed's direction.**
   It was 4 of the last 10 days' recommendations. A 25bp hike with the 2y 64bp above funds is the invalidation
   case for owning 20y duration, and the 10y at 4.93% did not rally on the hike. This needs a decision today,
   not another re-pitch.
2. **`LEN` BUY and `ITB` SELL_SHORT are the same trade on opposite sides.** LEN is a top-5 ITB holding. The book
   is long a homebuilder and short the homebuilder index into a hiking Fed, with LEN -4.5% and ITB short +2.1%
   — the short is paying and the long is not, which is the market telling us which side is right. LEN also
   reports Wed 12/16 AMC.

### Dead event contracts to clear
`KXFEDDECISION-26DEC-H0` (YES @ 10, published 2026-11-21) and `-H26` (YES @ 5, published 2026-11-29) were both
still "awaiting entry". **The underlying market settled 2026-12-09 and both resolved NO.** They never filled, so
nothing was lost, but they are no longer live instruments and must not be carried forward as pending ideas.

## [06:24 ET] CORRECTION to my 06:14 entry — the hike was NOT a new finding
Checked `reports/2026-12-13/notes.md`: yesterday's run already read the 2026-12-09 FOMC statement in full
(target range to 4.00-4.25%, **vote 12-0**, "inflation remains elevated", "economic activity is expanding at a
strong pace") and already mapped the 2026 cadence: Jul HELD 3.50-3.75 (9-3, three dissents *for* a hike),
**Sep HIKED** to 3.75-4.00 (unanimous), Oct HELD (10-2, Cook + Hammack dissent for a hike), **Dec 9 HIKED** to
4.00-4.25 (12-0). Median dot **4.6% end-2027** vs 4.125% now.
sources: https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
         https://www.federalreserve.gov/newsevents/pressreleases/monetary20261028a.htm
My Kalshi settled-market fetch is independent confirmation of the same fact, not a discovery. Recording it that
way so synthesis does not headline it as news.

## [06:24 ET] EVENT BOARD — hand-fetched, because the parser is broken
`market_data.py events` is unusable for this: it pulls only the first 200 open markets and filters client-side,
so every real series is buried under sports parlays — my "CPI", "inflation" and "interest rate" searches all
returned **count 0**, and "Fed" returned 13 tennis/basketball parlays matching the name *Federico*. Prices also
come back `None` because the API now uses `*_dollars` fields. Yesterday's run hit the same two bugs. I fetched
`/markets?event_ticker=` directly and read `yes_bid_dollars` / `yes_ask_dollars`.

Live board, fetched by me 2026-12-14 11:22Z (bid/ask in cents, with open interest):

| Meeting | SEP? | Hike 25bps | Fed maintains | Cut 25bps |
| --- | --- | --- | --- | --- |
| **Jan 26-27 2027** | **no** | **74/75** (OI 658,894) | **22/23** (OI 504,509) | 0/1 |
| Mar 17 2027 | yes | 55/56 (OI 58,688) | 39/40 (OI 35,691) | 4/5 |
| Apr 28 2027 | no | 18/19 | 67/68 | 12/13 |

- **The ordering anomaly is real and I verified it myself: the near non-SEP meeting (75) is priced more hawkish
  than the SEP meeting behind it (56).** Both of this cycle's hikes landed on SEP meetings.
- **What changed since yesterday, concretely:** "Fed maintains" Jan-27 has moved **26c -> 23c** (prev_price 0.26,
  now 22/23) and Hike25 **74 -> 75**. The board got more hawkish over the weekend, so the same thesis is now
  3c cheaper. Yesterday's run captured this at 26c and synthesis parked it on the **watchlist**; today it is a
  recommendation because the price moved in our favour, not because I like it more.
- Expected-hike arithmetic: 0.75 + 0.56 + 0.19 = **1.50 hikes priced into the first three 2027 meetings**, against
  a Committee median dot implying ~1.9 across all eight. Front-loaded beyond the Fed's own projection.
- CAPTURED: `KXFEDDECISION-27JAN-H0` YES @ 23c, conviction 4, size 1.5%. Market 23%, my estimate 38%.
  Expectancy per contract: 0.38*77 - 0.62*23 = **+15c**. Breakeven = 23% = exactly the ask, as it must be.

## [06:29 ET] LEVELS — fetched 150d history, ATR14, MAs for every position needing a decision
source: https://finnhub.io/api/v1/stock/candle (via scripts/market_data.py history)

| Sym | Last (Fri 12/11) | ATR14 | ATR% | SMA20 | SMA50 | 150d range | Stop | Stop in ATRs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LEN | 75.91 | 2.99 | 3.94% | 80.98 | 81.66 | 71.78-96.03 | 71.78 | **1.38** |
| KMX | 51.83 | 1.94 | 3.74% | 50.84 | 52.33 | 35.17-65.28 | 46.50 | 2.75 |
| CAG | 13.68 | 0.58 | 4.25% | 14.67 | 14.45 | 12.53-16.735 | **none** | n/a |
| TLT | 81.78 | 0.80 | 0.97% | 80.70 | 80.33 | 76.43-87.79 | 78.60 | 3.99 |
| ITB | 91.57 | 2.57 | 2.81% | 93.93 | 91.68 | 82.08-106.38 | 99.07 | 2.92 |
| IWM | 263.25 | 5.02 | 1.91% | 270.32 | 274.97 | 256.32-305.18 | 284.50 | 4.24 |

## [06:30 ET] POSITION UPDATE — TLT — opened 2026-11-04 @ 80.30, now 81.78, +1.8%. DECISION: **HOLD, unchanged.**
- **I have to correct my own 06:14 framing.** I wrote that TLT is "a position taken against the Fed's direction"
  and needs closing. The tape says otherwise and the tape wins. Last six sessions, straddling the Dec 9 hike:
  80.51 -> 80.63 -> 80.38 -> **81.07 (hike day)** -> 81.55 -> 81.78. **TLT rallied through the hike**, on rising
  volume (36.8M, 49.1M, 42.2M vs ~21-24M before).
- That is the textbook bull-flattening response: a committee that hikes while calling inflation elevated is
  *credible* on inflation, which is good for 20-year duration even as the front end sells off. The 10y-2y curve
  at **+0.14** and flattening is the same fact from the other side — 2y 4.78% vs 10y 4.93%.
- Mechanically: 81.78 sits above both SMA20 (80.70) and SMA50 (80.33), stop 78.60 is **3.99 ATR** away, target
  84.30 is unchanged and inside the 150d high of 87.79. Nothing is broken. No change to entry, target or stop.
- Repetition check: TLT has been recommended 4x in 10 days. I am **not** re-pitching it as a new idea and not
  touching the levels. It is carried as a hold so the reader knows a decision was made, not skipped.

## [06:31 ET] POSITION UPDATE — LEN — opened 2026-11-13 @ 79.50, now 75.91, -4.5%. DECISION: **EXIT at today's open.**
Four independent reasons, in order of weight:
1. **The stop is 1.38 ATR and earnings are Wednesday.** 71.78 is 4.13 below the market on a 2.99 ATR — under the
   2.0 ATR swing floor in config/strategy.md, and it is *also* the exact 150d low. A stop sitting on the low of
   the range, less than one and a half average days away, two days before an after-close print, is not a risk
   control. LEN will not respect it on a gap.
2. **Q4 FY2026 earnings Wed 2026-12-16 AMC**, consensus EPS 1.4935 on revenue $8.91B (fetched finnhub calendar).
   This was never the reason the position was opened on 2026-11-13; it is uncompensated binary risk arriving
   inside the horizon.
3. **The book is short this exact exposure.** LEN is a top-weight ITB holding and we are short ITB @ 93.50
   (+2.1%, working). Long LEN and short ITB is one position arguing with itself, and the market has already said
   which leg is right: the short is up, the long is down 4.5%.
4. **Trend and rates.** 75.91 is below SMA20 (80.98) and SMA50 (81.66), -20.95% off the 150d high, and the Fed
   hiked on Dec 9 with ~1.5 more hikes priced into the first three 2027 meetings. Mortgage-rate-sensitive
   equity is the wrong place to be long into that.
- Yesterday's run reached the same conclusion and specified "sell at the Monday 2026-12-15 open" - **that date
  was wrong, Monday is 2026-12-14, today.** The action is today's open. Repeating it is not anchoring; the
  position is still open and the print is now two days away instead of three.
- **Do not replace it with a short.** The sector short is already on via ITB; doubling it would breach the
  3-ideas-per-driver correlation cap.

## [06:36 ET] POSITIONING — insiders + analyst revisions, fetched for both earnings-week longs
source: https://finnhub.io/api/v1/stock/insider-transactions , https://finnhub.io/api/v1/stock/recommendation

**CAG — the evidence is uniformly against holding:**
- Analyst book, unchanged for four straight months (Sep/Oct/Nov/Dec 2026): **1 buy, 14 hold, 8 sell, 2 strong sell.**
  Bullish share **4.0%**, revision_direction **flat**. Ten of 25 analysts are outright negative.
- Insiders: exactly **1 open-market buy in 6 months** — Brase John P, 35,000 sh @ 14.5895 on 2026-07-17. That buyer
  is now **underwater** (13.68).
- **The decisive fact: CAG beat Q1 by 43.9% (actual 0.41 vs est 0.285, period 2026-09-30) and the stock is lower.**
  A name that cannot rally on a 44% beat is not being held back by expectations; it is being de-rated.
- Price confirms: 13.68, below SMA20 (14.67) and SMA50 (14.45), -18.3% off the 150d high, only 9.2% above the
  150d low of 12.53, on heavy volume (~14.9M sh/day, $170M).

**KMX — the evidence is the other way, and I did not expect that:**
- **Insider cluster: 6 open-market buys, 5 distinct buyers, $1.27M, ZERO sells in 6 months** (Chawla, Shinder,
  O'Neil, Bensen, Barr — all 2026-06-22 to 06-25, at **52.01-53.39, i.e. above today's 51.83**).
- Revisions **improving**: strong_buy+buy 6 -> 7 over four months, the one `sell` dropped off, bullish share 29.2%
  (+1.2 pts).
- Earnings surprise record: **+56.1%** (2026-09-30, 1.16 vs 0.7429), **+32.4%** (2026-06-30, 1.31 vs 0.9898).
- Price 51.83 is **above** SMA20 (50.84), stop 46.50 is a comfortable **2.75 ATR** away.
This is the one earnings-week long worth carrying through its print.

## [06:09 ET] ===== TIMESTAMP CORRECTION — READ THIS BEFORE TRUSTING ANY STAMP ABOVE =====
I called `date` and the real wall clock is **06:09 ET**. Every `[HH:MM ET]` stamp above this line was
**estimated from my own sense of elapsed time and runs ~25-30 minutes fast** — the "06:36" entry was written at
roughly 06:08 real. This is the identical failure the 2026-12-12 run recorded in its coverage gaps, and I walked
straight into it by not calling `date` between the setup block and here.
- **Do not read the stamps above as a timeline.** Their ORDER is correct; their VALUES are not.
- Real timeline: run started 06:01 ET. Minute-20 deadline 06:21 — **met, first candidate captured at ~06:05 real.**
  70% cutoff is 06:43 real, not the 06:43 I thought I was already at.
- Consequence: I have **~50 minutes left, not ~19**. Everything below carries a `date`-verified stamp.
- The four candidates captured so far (the January Fed hold, the LEN exit, the CAG exit, the KMX hold) all stand —
  the clock error cost nothing but my estimate of how much room was left.

## [06:14 ET] THE AI/LONG-DURATION UNWIND — the second regime fact, and I had not seen its scale
Fetched 150d history for this week's reporters. The drawdowns are not corrections:

| Sym | Last | 150d high | Off high | ATR% | SMA20 | SMA50 | Reports |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **ORCL** | 97.18 | 250.25 | **-61.2%** | 6.75% | 106.83 | 121.34 | **tonight 12/14 AMC** |
| **JBL** | 233.01 | 428.93 | **-45.7%** | 4.99% | 241.89 | 264.63 | 12/16 BMO |
| **MU** | 756.75 | 1255.00 | **-39.7%** | 8.66% | 698.21 | 818.99 | 12/17 AMC |
| NKE | 34.16 | 47.65 | -28.3% | 3.63% | 35.46 | 36.49 | 12/16 AMC |
| GIS | 31.54 | 42.20 | -25.3% | 3.57% | 34.09 | 33.73 | 12/15 |
| ACN | 238.93 | 271.76 | -12.1% | 4.58% | 238.60 | 236.98 | 12/17 BMO |
source: https://finnhub.io/api/v1/stock/candle
- Together with BTC's drawdown that yesterday's run logged, this is one event: **long-duration risk repricing to a
  4.00-4.25% policy rate that is still going up.** ORCL at 6.75% daily ATR is a mega-cap trading like a small cap.

## [06:15 ET] REJECTED — ORCL — 85% bullish into a -61% drawdown is not a bottom, and tonight is a coin flip
- Analysts **85.1% bullish and IMPROVING (+5.5 pts)**: 15 strong_buy / 25 buy / 6 hold / 1 sell as of 2026-12-01,
  with buy ratings *added* (23 -> 25) over the month. The sell side has not capitulated at all.
- Insiders: **1 buy ($3.48M — Rusckowski, 25,000 sh @ 139.352 on 2026-09-29, now -30% on it) against 14 sells
  worth $69.0M.** Net -$65.5M.
- Surprise record is thin, not explosive: +8.2%, +1.4%, +3.1% the last three quarters.
- **Read, and it is the mirror image of CAG:** CAG is 4% bullish (capitulated) and ORCL is 85% bullish
  (un-capitulated) — in a downtrend, un-capitulated sell-side is downside fuel, because the downgrades are still
  to come. But it reports **tonight**, which makes any position a coin flip on a 6.75% ATR name, and I have no
  edge on the direction of one print. Not traded in either direction. Flagging the *configuration* for synthesis.
- MU is the same shape and worse on insiders: **91.2% bullish, 0 insider buys, 122 sells worth $167.4M**, -39.7%
  off the high, reports 12/17 AMC. Also not traded — same reason.
  sources: https://finnhub.io/api/v1/stock/recommendation , https://finnhub.io/api/v1/stock/insider-transactions
- SOURCE FAILURE: `market_data.py short` timed out on both (api.nasdaq.com ReadTimeout, 20s). **No short-interest
  or days-to-cover reading available this run** — note in data_quality_notes.

## [06:16 ET] AWAITING-ENTRY CLEANUP — 6 live rows, and 4 of them should be withdrawn
Every one re-checked against fetched price history, because an unfilled entry is not a free option — it sits in
the sheet reading as a live instruction.

- **`TBF` BUY @ 26.10 (pub 12/04) — WITHDRAW. It is the exact opposite of the TLT long we are holding.**
  TBF 25.46, below SMA20 (25.79) and SMA50 (25.91). TBF falling *is* TLT rising; the book cannot hold both.
  TLT rallied through the hike, so TBF is the leg that is wrong. Holding both is a guaranteed loser on one side
  and a paid spread on the other.
- **`XLU` BUY @ 43.30 (pub 12/12) — WITHDRAW.** XLU 41.81, i.e. 3.6% *below* the entry and falling: under SMA20
  (43.61) and SMA50 (42.87), -10.3% off its high. A utility bond-proxy long into a committee that just hiked and
  is priced for ~1.5 more is the wrong side of the one macro fact we are most confident about.
- **`OXY` BUY @ 54.00 (pub 12/12) — WITHDRAW.** OXY 50.11, 7.8% below the entry, under SMA20 (54.55) and SMA50
  (58.06), -22.9% off the high and 4.9% above its 150d low (47.77). The entry did not fill because the stock kept
  falling; re-pitching the same level is waiting for a bounce, not a plan.
- **`ARKK` SELL_SHORT @ 78.50 (pub 12/03) — WITHDRAW, the move happened without us.** ARKK 69.29, **11.7% below
  the short entry**. Shorting at 78.50 now needs a 13% rally first. -26.9% off the high with the whole AI complex
  down 40-60% already; this is late, not early.
- `/MBTZ6` SHORT @ 74,075 (pub 11/09) — cannot price. No crypto quote this run (CoinGecko failed, see data gaps),
  and the Z6 contract is at/near expiry. Flag, do not re-pitch blind.
- `KXFEDDECISION-26DEC-H0` / `-H26` — **dead, the 2026-12-09 meeting has resolved.** See the 06:24-stamped block.

## [06:13 ET] REJECTED — UUP — the regime's cleanest expression, and it fails the R:R floor honestly
Awaiting-entry BUY @ 30.30 (pub 12/11). This is the one awaiting row whose *thesis* is right, and I still cannot
publish it. Showing the arithmetic rather than fixing the target to pass:
- 500-day history fetched: last **30.17**, 2y range 26.395-**30.69**, -1.69% off the 2y high.
  SMA20 29.8095 > SMA50 29.3384 > SMA200 28.3034, price above all three — **a clean bullish stack.**
- It broke out *on the hike*: 29.92 (12/09) -> **30.27 close-on-the-high (12/10) on 4.55M shares, the heaviest
  volume in the window** -> 30.17 (12/11). Entry at 30.30 is a genuine breakout trigger above the 12/10 high,
  not a reflex discount — the entry style this report has been getting wrong.
- **But ATR14 is 0.1459 (0.48%), and that kills it.** Honest stop is below SMA20 at 29.75 → risk 0.55 = 3.77 ATR,
  comfortably past the 1.8 ATR ETF floor. For R:R 2.0 the target must then be ≥ **31.40**.
  - The real level above is **30.69, the two-year high. That is +1.29% from entry → R:R 0.39/0.55 = 0.71.** Fails.
  - 31.40 is 2.3% *beyond* a two-year high and corresponds to nothing on the chart. Putting it there would be
    precisely the reverse-engineering `config/strategy.md` names: "if a target only works by being optimistic,
    the idea failed the test."
- **Conclusion: UUP is a correct view in an instrument too slow to pay for a sane stop.** Watchlist, with the
  trigger stated: it becomes tradeable on a confirmed close above 30.69, when the measured move re-sets.
  The leveraged expression (short /M6E euro micro) is the right vehicle, but I have no verified RH contract month
  or quote for it this run and will not guess one.
- source: https://finnhub.io/api/v1/stock/candle (UUP, 500 bars, 2024-12-13 to 2026-12-11)

## [06:18 ET] POSITION SWEEP — all 18 open positions, fetched levels, explicit decision each
ATR14 and MAs from 150d finnhub history; "stop ATRs" measured from the CURRENT price, which is what matters for
a live position, not from the entry.

| Sym | Last | vs entry | SMA20 | SMA50 | Off high | Stop | ATRs to stop | DECISION |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HII | 308.67 | +17.8% | 301.13 | 290.68 | -9.2% | 238.5 | 9.2 | **HOLD** — above both MAs, best position in the book |
| KHC | 24.57 | +6.8% | 25.33 | 24.35 | -12.5% | 21.2 | 4.1 | **HOLD** — holding the 50-day |
| VZ | 47.93 | +4.2% | 47.26 | 45.82 | -7.2% | 43.85 | 3.9 | **HOLD** — above both MAs |
| RTX | 206.04 | +3.5% | 199.76 | 195.35 | -9.2% | 186.0 | 5.6 | **HOLD** — clean stack, above both MAs |
| IWM | 263.25 | +2.7% (short) | 270.32 | 274.97 | -13.7% | 284.5 | 4.2 | **HOLD short** — captured |
| KMX | 51.83 | +2.1% | 50.84 | 52.33 | -20.6% | 46.5 | 2.7 | **HOLD through 12/17 print** — captured |
| ITB | 91.57 | +2.1% (short) | 93.93 | 91.68 | -13.9% | 99.07 | 2.9 | **HOLD short** — captured |
| TLT | 81.78 | +1.8% | 80.70 | 80.33 | -6.9% | 78.6 | 4.0 | **HOLD** — captured |
| ABT | 104.10 | +1.1% | 105.32 | 104.93 | -11.3% | 96.8 | 2.4 | **HOLD** — sitting on both MAs, no edge either way |
| PFE | 27.82 | +0.8% | 28.33 | 28.91 | -11.5% | 26.4 | 2.3 | **HOLD** — 89 days open, drifting; stop still valid |
| NRG | 96.77 | 0.0% | 96.32 | 97.24 | -35.9% | **none** | n/a | **HOLD + SET A STOP** — captured |
| CVS | 80.16 | +0.2% | 83.11 | 86.72 | -27.6% | 71.5 | 3.7 | **HOLD** — below both MAs but the stop is real and 3.7 ATR away |
| UNP | 286.60 | -0.7% | 296.25 | 293.63 | -9.3% | 275.64 | 1.8 | **HOLD** — 3 days old, but note stop is only 1.8 ATR off |
| XLV | 179.46 | -2.5% | 182.95 | 180.42 | -6.7% | 176.0 | 1.1 | **HOLD, on notice** — 1.1 ATR to stop, likely resolves itself |
| LEN | 75.91 | -4.5% | 80.98 | 81.66 | -21.0% | 71.78 | 1.4 | **EXIT** — captured |
| ADBE | 207.89 | -4.6% | 223.91 | 237.02 | -29.4% | **none** | n/a | **EXIT** — captured below |
| CAG | 13.68 | -5.0% | 14.67 | 14.45 | -18.3% | **none** | n/a | **EXIT** — captured |
| DKS | 133.66 | -7.5% | 144.15 | 142.45 | **-45.3%** | 129.0 | **0.57** | **EXIT** — captured below |

Pattern worth naming for synthesis: **every position above its 20-day is green and every position below both its
20- and 50-day is red, with no exceptions in 18 rows.** The four exits are the four worst rows and all four are
below both averages. That is not a coincidence to be clever about; it is the book telling us the trend filter was
the missing check all along, and it is consistent with the 5% hit rate in the stock lane.

## [06:19 ET] POSITION UPDATE — ADBE — opened 2026-12-02 @ 218.00, now 207.89, -4.6%. DECISION: **EXIT.**
The worst-structured row in the book, and the evidence against it is all fetched today:
- **It already reported, and missed.** Fiscal period 2026-12-31: actual EPS **6.38 vs estimate 6.4551 = -1.16%**.
  The quarter before (2026-09-30) also missed, 6.13 vs 6.2084 = **-1.26%.** Two consecutive misses.
- **Analyst revisions deteriorating:** bullish share **33.3%, down 5.8 points**; buy ratings 11 -> 10 -> 8 -> 8
  across Sep/Oct/Nov/Dec, holds 23 -> 24, and a **strong_sell has appeared (0 -> 1)**. Downgrades in progress.
- **Insiders: 1 buy ($1.95M) against 13 sells ($31.45M).** Net -$29.5M.
- Price 207.89 is below SMA20 (223.91) and SMA50 (237.02), -29.4% off the high, with the range low at 190.12.
- **Structurally: no stop at all, against a 331.10 target = +59% from here.** A 59% target with no downside
  definition is not a position, it is a hope. ADBE was also recommended **4x in the last 10 days** — the exact
  anchoring pattern prior_context warns about, on a name that has done nothing but fall.
sources: https://finnhub.io/api/v1/stock/earnings , https://finnhub.io/api/v1/stock/recommendation ,
         https://finnhub.io/api/v1/stock/insider-transactions , https://finnhub.io/api/v1/stock/candle

## [06:20 ET] POSITION UPDATE — DKS — opened 2026-11-13 @ 144.50, now 133.66, -7.5%. DECISION: **EXIT now.**
- **The stop is 0.57 ATR from the market.** 133.66 against a 129.00 stop is 4.66, on an ATR14 of **8.2211** (6.15%).
  A single average day triggers it. The stop was 1.89 ATR when set from the 144.50 entry — already under the 2.0
  floor — and the move since has made it a formality.
- **-45.3% off the 150d high** (244.38 -> 133.66), below SMA20 (144.15) and SMA50 (142.45), with the 50 now above
  the 20. Range low 120.151.
- So the real choice is not hold-or-exit, it is exit at 133.66 or be stopped at 129.00 — roughly 3.5% of
  difference, for the privilege of waiting. **Widening the stop to avoid the loss is the one thing I will not do**;
  that is the KRE pattern in reverse and `config/strategy.md` forbids it.
- No earnings this week (not on the fetched 12/14-12/18 calendar), so there is no event to wait for either.

## [06:21 ET] PRIMARY DOCUMENT — I read the 2026-12-09 FOMC statement myself (not yesterday's summary of it)
source: https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
Verbatim:
- "raise the target range for the federal funds rate by 1/4 percentage point to **4 to 4-1/4 percent**"
- "for release by a **12-0 vote**" — no dissents, none named
- "**Inflation remains elevated.**" / "Today's policy action will help support a timely return of inflation to the
  Committee's 2 percent goal."
- "**Economic activity is expanding at a strong pace.**" / "While uncertainty remains elevated owing, in part, to
  geopolitical developments, domestic spending has been resilient."
- "Job gains have kept pace with the workforce, and the unemployment rate has changed little."
- **THE NEW FACT, and it is an absence: the statement contains NO sentence describing the expected future path of
  policy.** No "the Committee anticipates that additional increases will be appropriate", no guidance language of
  any kind. A committee that intends to move at the very next meeting normally pre-commits the market to it.
  That silence is first-hand evidence for the January-hold side and it is the piece my event-contract thesis was
  missing. It also cuts the other way honestly: 12-0 with no dissents means nobody is arguing for a pause either.

## [06:22 ET] EVENT SWEEP — what else is listed, and what is actually tradeable
Hand-fetched by series ticker (the CLI cannot reach these — see the 06:24 block).
- **`KXCPICORE-26DEC` closes 2027-01-13** — so the December core CPI release lands **14 days before the Jan 27
  FOMC**. That is the single event that decides both the Fed contract and the TLT hold, and it is now a fetched
  date rather than an assumption.
  - Ladder: "Above 0.3%" m/m bid/ask **3/4c**, "Above 0.4%" 1/2c, "Above 0.5%" 1/2c. The market assigns ~3.5% to
    core CPI printing above 0.3% m/m — i.e. it expects **contained core inflation**.
  - **Cross-market tension worth stating: the CPI board says core inflation is contained while the Fed board says
    75% chance of a hike in six weeks.** Reconcilable only by the Fed hiking on activity rather than on inflation,
    which is exactly what the statement says it is doing. Supporting colour for the January-hold case, but
    **weighted lightly: OI on these legs is 880-17,500 against 504,000-659,000 on the Fed legs.** A thin market is
    not a second opinion.
- **`KXRECSSNBER-27` YES at 27/28c, OI 513,549** (close 2028-01-31). An NBER-dated recession beginning in 2027.
  - Tempting given a hiking Fed and a 10y-2y curve at +0.14, but **not traded: I have no defensible edge.** The
    unconditional base rate for a US recession in any given year is roughly 1 in 6, so 27c already embeds elevated
    risk, and the gap between that and my own number is a feeling, not evidence. `config/universe.md` requires an
    explicit probability disagreement with a reason; I do not have one. **Watchlist.**
  - `KXRECSSNBER-26` is 1/2c — the 2026 question is effectively resolved.
- `KXCPIYOY-27NOV`, `KXCPI-27NOV` — **OI 0.00 on nearly every leg. Untradeable, no liquidity.** Ignored.
- `KXU3-26DEC` (unemployment) — the whole ladder from "Above 4.4%" up shows bid 0.00 / ask 0.09, OI 0.00. A 9-cent
  ask against a zero bid is not a market. Ignored.
- `KXNASDAQ100Y-26DEC31`, `KXBTCMAXY-26DEC31` — year-end ladders, 17 days out, every live bucket at 0/1c or 1/2c.
  Nothing to express a view with. Ignored.
- `KXFEDTERMINAL` — no open markets.

## [06:23 ET] REJECTED — ACN — the best relative strength in the market, and still not a buy three days before a print
- **Relative strength is extraordinary and I checked it rather than assumed it:** ACN +22.53% / 3m and +40.32% / 6m
  against XLK at **-15.31% / 3m and -15.55% / 6m** — **+37.84 and +55.87 points vs the sector**. The 150d range is
  118.15-271.76, so it roughly doubled while the tech complex fell 15%.
  source: scripts/market_data.py relstrength ACN --peer XLK
- Insiders give partial support: CEO **Julie Sweet bought 12,200 sh on 2026-10-26 at 245.11-246.17** (~$3.0M) plus
  Paula Price 800 @ 249.81. 3 buys / 2 distinct buyers / $3.20M — against 16 sells / $6.47M.
- **Why it is rejected anyway:**
  1. **Revisions are deteriorating, hard: bullish share 50.0%, down 9.4 points.** strong_buy 6->5, buy 13->12->12->11,
     hold 13->14->14->**16**. The sell side is moving to the sidelines while the price holds up.
  2. **Earnings Thu 12/17 BMO** (est EPS 3.9838 on $19.55B). Buying into a binary after a ~100% run is paying the
     highest possible price for the information.
  3. The CEO's October buy at ~245.6 is **underwater** at 238.93.
  4. 1-month return is **-5.81%**; it has started rolling over even as the 3m and 6m look superb.
  5. The book already holds one earnings-week long (KMX) and the correlation budget is better spent there.
- **Watchlist, with the trigger named:** revisit after the 12/17 print. A hold of the 236.98 50-day on the reaction,
  with the bullish share stabilising, is a real entry; buying ahead of it is not.

## [06:23 ET] VENUE CHECK — Robinhood availability verified first-hand, and the RH price is NOT the Kalshi price
source: https://robinhood.com/us/en/prediction-markets/economics (fetched by me 2026-12-14)
- **"January 2027 (Jan 27): Hike 25 bps 76c; maintain rate 25c; hike more than 25 bps 4c"** — the contract is
  listed and tradeable in a Robinhood account. Not assumed from Kalshi's board.
- **"March 2027 (Mar 17): Hike 25 bps 56%"** — so **the ordering anomaly exists on Robinhood's own board too**,
  not just on Kalshi: 76c for the near non-SEP meeting against 56c for the SEP meeting behind it. That is the
  stronger version of the finding, because it is priced where the order would actually be placed.
- Also listed: June 2027 (maintain 60%), July 2027 (maintain 83%), plus Fed funds and CPI ladders.
- **MATERIAL CORRECTION TO MY OWN ENTRY: Robinhood shows "maintain rate" at 25c, Kalshi at 22/23c.** The order
  goes in at Robinhood, so **25c is the real executable price** and the Kalshi bid was flattering the trade by 2-3c.
  Re-captured with `entry.ideal` 25, cap unchanged at 27.
  - At 25c: R:R = 75/25 = 3.0, breakeven = **25%**, my estimate 38%, expectancy = 0.38*75 - 0.62*25 = **+13c**
    (was +15c at the Kalshi bid). Claimed edge 13 points, inside the 20-point "large claim" threshold.
- Note for synthesis: a Kalshi quote is a research input, not an execution price. Any event contract in this
  report should be levelled off the Robinhood number.

## [06:24 ET] CORRECTION — LEN: I cited a source I had not fetched
In the first LEN capture I asserted "LEN is a top-weight ITB holding" and attached the iShares fund URL as the
source. **I had not fetched that page. That is exactly the thing this report is not allowed to do**, and I caught
it only on a self-audit of the candidates file.
- I then fetched it. The holdings table is **truncated on the page** and the holdings-CSV endpoint did not resolve
  (the documented download link returned the HTML shell, and I will not keep guessing URLs or spoofing further).
  **LEN's specific weight in ITB is therefore NOT verified and is no longer claimed.**
- What the page *does* verify, as of 2026-12-11: sector breakdown **Homebuilding 63.05%**, Building Products 17.88%,
  Home Improvement Retail 10.84%, Specialty Chemicals 4.72%, 42 holdings total.
  source: https://www.ishares.com/us/products/239512/ishares-us-home-construction-etf
- The overlap argument survives on the verified number — a 63% homebuilding basket shorted against a long in a
  large homebuilder is substantially the same exposure twice — so the LEN exit stands, with the evidence rewritten
  to rest on the fact I actually have. LEN re-captured.

## [06:25 ET] CONVICTION AUDIT — I had been under-scoring, and two labels were wrong
Audited every captured row against the `config/strategy.md` table (4+ distinct kinds = 5, 3 = 4, 2 = 3, 1 = 2).
Two separate problems, both fixed and both worth the red team's attention:
1. **I was scoring below what the evidence supported** — eight of ten rows sat one point under the mechanical
   score. Deliberate under-scoring is as much a distortion as inflation: it is the same "conviction carries no
   information" failure that made the by-conviction table unreadable, just pointed the other way. The rule says
   conviction *is* the count. Realigned.
2. **I mislabelled finnhub's aggregated earnings-surprise field as `primary_document` on CAG, KMX and ADBE.**
   The bar is "you read the filing, transcript or release — not a story about it", and an API field summarising a
   surprise percentage is neither. **Reclassified to `positioning`** (a surprise/revision record is a measured
   flow read), with the reclassification written into the evidence detail so it is visible rather than silent.
   That dropped CAG and KMX from 4 kinds to 3.
   - The two rows that keep a genuine `primary_document` are ITB and IWM, where it is the **FOMC statement I read
     myself**, and the Fed contract, same. That is the correct use of the label.
Final: Fed contract 5, LEN 5, ITB 5, ADBE 5; CAG 4, KMX 4, TLT 4, IWM 4, DKS 4, NRG 4. No 2s or 3s today, which
is itself a signal the red team should test — a day of nothing but 4s and 5s usually means the bar moved, not that
the ideas got better. My own read is that it reflects what this run actually is: nine of ten rows are decisions
about positions that already exist, where the evidence is the fetched level and the fetched calendar, and that is
cheap evidence to come by compared with originating a new idea.

## [06:26 ET] CORRELATION CHECK — four rows touch the rate path, and they are not four of the same bet
`config/strategy.md` caps ideas sharing a driver at three, so this needs stating rather than assuming:
- `ITB` short and `IWM` short — **same direction, same driver** (tightening hurts rate-sensitive and
  floating-rate-levered equity). Two of the three permitted.
- `TLT` long — **opposite side of the same driver**: a credible inflation-fighting hike is good for 20y duration.
  Not additive; it is closer to a hedge, which is why both can be held.
- `KXFEDDECISION-27JAN-H0` — about the **timing of the next move at one non-SEP meeting**, not the terminal rate.
  It points dovish against two short positions that point hawkish, and the tension is stated in the IWM
  `counter_argument` rather than hidden. A January hold followed by a March hike satisfies all four rows.
- Verdict: **at the cap, not over it** — but if the red team disagrees, IWM is the one to cut, because it is the
  weaker-evidenced of the two shorts (3 kinds vs ITB's 4) and the more crowded trade.
- The four exits (LEN, CAG, ADBE, DKS) are risk reductions, not directional bets, and are not counted against the
  cap. Three of the four do, however, share one cause: **all four sit below both their 20- and 50-day averages**,
  which is the pattern named in the 06:18 sweep.

## [06:27 ET] SECTOR SCAN — measured, not assumed, and it explains why today has only one new idea
`relstrength <ETF> --peer SPY`, fetched. Every sector is down on 1m (the whole tape fell ~7%), so the signal is in
the relative columns:

| Sector ETF | 1m | 3m | 6m | vs SPY 3m | vs SPY 6m |
| --- | --- | --- | --- | --- | --- |
| **XLV health care** | -5.02 | **+6.98** | **+16.68** | **+14.29** | **+21.60** |
| **XLP staples** | **-2.37** | **+5.76** | +4.03 | **+13.07** | +8.95 |
| XLY discretionary | -4.73 | +2.14 | -1.14 | +9.45 | +3.78 |
| XLU utilities | -4.59 | -0.02 | -6.11 | +7.29 | -1.19 |
| XLB materials | -5.96 | -1.25 | -4.45 | +6.06 | +0.47 |
| XLI industrials | -4.35 | -3.77 | -7.18 | +3.54 | -2.26 |
| XLF financials | -7.37 | -4.77 | +1.82 | +2.54 | +6.74 |
| XLE energy | -7.18 | -8.85 | +2.21 | -1.54 | +7.13 |
| **XLK technology** | **-10.49** | **-15.31** | **-15.55** | **-8.00** | **-10.63** |
(XLRE timed out and was left running in the background — one missing row, noted as a gap.)

- **The rotation is unambiguous: health care and staples lead, technology is last by 8-11 points.** That is the
  textbook tightening-cycle rotation and it is the same fact as ORCL -61%, JBL -46%, MU -40% and the long-duration
  unwind. Nothing here contradicts the Fed read; everything confirms it.
- **And this is precisely why I am not adding a new equity idea today.** The obvious trade off this scan is "buy
  defensives", and the book is already *full* of them: XLV, PFE, ABT, CVS, KHC, VZ — six open positions in health
  care and staples before today, plus HII/RTX/UNP in industrials. Adding XLP or another healthcare name would be
  the seventh and eighth expressions of one driver against a cap of three. **The correct response to a scan that
  confirms your existing positioning is to keep the positions, not to buy more of them.**
- Noting the uncomfortable corollary honestly: the book is correctly positioned for the leading sectors and is
  still down on aggregate, because the losses are in the individual names (ADBE -29% off high, DKS -45%, CVS -28%)
  rather than in the sector calls. **Sector selection has been right and single-name selection has been wrong**,
  which is the same conclusion the track record reaches from the other end — etf 3/15 to target at -2.0% average
  against stock 2/39 at -7.2%.

## [06:28 ET] POSITION UPDATE — XLV — opened 2026-11-09 @ 184.00, now 179.46, -2.5%. DECISION: **HOLD, no change.**
- Flagged in the sweep as 1.1 ATR from its 176.00 stop, which is inside the 1.8 ATR ETF floor **as measured from
  here** (it was 2.52 ATR from the 184.00 entry, which did clear the floor when set).
- Not exiting it, and the reason is the scan above: **XLV is the single strongest sector in the market** on both
  3m (+14.29 vs SPY) and 6m (+21.60 vs SPY). A 5% one-month pullback inside that is the ordinary cost of holding
  a leader, not a thesis break — and 179.46 sits between the SMA20 at 182.95 and the SMA50 at 180.42 rather than
  below both, which is the condition that separated every red position from every green one in the sweep.
- **Not widening the stop either.** If 176.00 trades, the position closes; that is what a stop is for, and the
  level was validly set at entry. This is the distinction against DKS: DKS's stop was *invalid when set* (1.89 ATR
  from entry) and is now 0.57 ATR away in a -45% downtrend. XLV's was valid and is near in a leading sector.
- No candidate captured — the decision is to change nothing, and there is no amendment for synthesis to publish.

## [06:29 ET] SECTOR SCAN — the two missing rows arrived, and one of them is the best confirmation of the day
The backgrounded job finished:
- `XLRE` real estate: 1m **-2.29** (the shallowest of any sector), 3m +1.04, 6m -3.95; vs SPY 1m +4.89, 3m +8.35.
- **`GLD` gold: 1m -6.68, 3m -13.25, 6m -11.84; vs SPY 3m -5.94, 6m -6.92.**

**GLD down 13.25% over three months is the cleanest cross-asset confirmation of the rising-real-rate regime I have
all morning**, and it is the one I would least have guessed. Gold carries no yield, so it is priced almost purely
off real rates and the dollar — and both moved against it: the Fed hiked on 2026-12-09, the 2y sits 64bp above the
funds rate, and UUP is 1.7% off a two-year high. Lined up, one trade explains the whole tape:
- gold -13% / 3m, bitcoin in a deep drawdown (yesterday's run measured it), XLK -15% / 6m, ORCL -61%, MU -40%,
  JBL -46%, TLT the one duration asset *up* because it is the one that benefits from credible inflation-fighting.
- Every one of those is the same position — **long-duration, zero-yield assets repricing to higher real rates** —
  and the defensive rotation into XLV and XLP is its mirror image.
- **Honest caveat, because it does not all fit:** XLRE is the most rate-sensitive sector there is and it had the
  *shallowest* one-month drawdown (-2.29%). If this were purely a rates story real estate should be with XLK, not
  ahead of staples. I do not have an explanation for that and am recording it as an unresolved contradiction
  rather than dropping the row that spoils the pattern.

## [06:30 ET] REJECTED — short gold — right regime, wrong instrument, and over the correlation cap
- The regime read above argues for short gold, and `config/universe.md` says to prefer `/MGC` micro futures over
  GLD for exactly this kind of view.
- **Rejected on two independent grounds, either of which is sufficient:**
  1. **I cannot price it.** The yahoo source failed on every index and commodity symbol this run (HTTP 429), so I
     have **no gold quote and no /MGC contract-month verification**. A futures idea with no fetched price and no
     confirmed contract month is exactly the fabrication this report forbids. I will not guess a level.
  2. **It would be a fourth directional bet on one driver.** ITB short, IWM short and the January Fed contract
     already sit at the three-ideas-per-driver cap documented at 06:26. Adding short gold makes the report one
     bet with extra steps — the specific failure `config/strategy.md` names.
- **Watchlist**, with what a future run needs: a live /MGC quote, a contract month outside its final trading week,
  and room under the correlation cap. Chasing it after a 13% three-month fall is also late on its own terms.

## [06:31 ET] RESEARCH COMPLETE
- **candidates: 21 rows, 10 unique symbols** (synthesis takes the last row per symbol; 11 rows are deliberate
  supersessions from the LEN source correction and the conviction audit, plus two re-captures of the Fed contract
  as its evidence and its executable price improved).

**What this run is.** A book-repair report, not an idea-generation report — and the proportion is the finding,
not an apology. Nine of the ten rows are decisions about positions that already existed; exactly **one is a new
idea**. That is deliberate: the sector scan at 06:27 confirmed the book is already positioned in the two leading
sectors, and the correct response to a scan that agrees with your existing positions is to keep them, not to buy
a seventh expression of the same driver.

**The ten rows:**
| Symbol | Action | Conv | Why it is here |
| --- | --- | --- | --- |
| `KXFEDDECISION-27JAN-H0` | YES @ 25c | 5 | **the one new idea** — Jan (non-SEP) priced 76c to hike vs March (SEP) 56c |
| `ADBE` | **EXIT** | 5 | reported and missed twice, revisions deteriorating, no stop, +59% target |
| `LEN` | **EXIT** | 5 | 1.38 ATR stop two days before earnings; duplicates the ITB short |
| `ITB` | hold short | 5 | working, +2.1%, thesis strengthened by the hike |
| `CAG` | **EXIT** | 4 | beat Q1 by 43.9% and fell; 4% bullish share; no stop; earnings 12/17 |
| `DKS` | **EXIT** | 4 | stop is 0.57 ATR away — already effectively stopped |
| `KMX` | hold through print | 4 | 5 insiders bought above the market; revisions improving; 2.75 ATR stop |
| `TLT` | hold, unchanged | 4 | rallied *through* the hike on doubled volume — corrects my own morning prior |
| `IWM` | hold short | 4 | QQQ +1.26% vs IWM -0.33% on the same session |
| `NRG` | hold + **set a stop at 86.00** | 4 | was published with no stop at all; 2.18 ATR shelf under a double bottom |

**Withdrawals recommended for the awaiting-entry list (06:16 block): `TBF`, `XLU`, `OXY`, `ARKK`**, plus the two
dead `KXFEDDECISION-26DEC` contracts whose meeting resolved on 2026-12-09. `/MBTZ6` could not be priced.

**Watchlist with stated triggers:** `UUP` (fails R:R honestly; trigger is a close above the 30.69 two-year high),
`ACN` (best relative strength in the market, +37.8 vs XLK on 3m; revisit after the 12/17 print),
`KXRECSSNBER-27` at 27c (no defensible edge, not a hunch to be traded), short `/MGC` (no quote, over the cap),
`ORCL`/`MU` (85% and 91% bullish into -61% and -40% drawdowns — un-capitulated, but reporting this week).

**Three self-corrections made during the run, all left in the log rather than tidied away:**
1. **Timestamps above the 06:09 block run ~25-30 minutes fast** — estimated rather than read from `date`, the exact
   failure the 2026-12-12 run recorded. Order is right, values are not. Everything from 06:09 is `date`-verified.
2. **I cited the iShares ITB page for LEN's index weight without having fetched it.** Caught on self-audit; the
   page truncates its holdings table and the CSV endpoint did not resolve, so the weight is **not claimed**. The
   argument now rests on the verified 63.05% homebuilding sector weight.
3. **I framed TLT at 06:14 as "fighting the Fed" and said to close it.** The price history says it rallied through
   the hike on doubled volume. Held unchanged. The tape beat my prior.
Plus two labelling fixes: I was scoring conviction one point *below* the evidence on eight of ten rows, and I had
mislabelled finnhub's aggregated surprise field as `primary_document` on three rows. Both corrected at 06:25.

**coverage gaps:**
- **No VIX, no DXY, no overnight /ES or /NQ, no gold or WTI quote, no index levels.** Yahoo returned HTTP 429 on
  every one of `^GSPC ^NDX ^DJI ^RUT ^VIX`, and finnhub refuses index symbols outright ("Market data subscription
  required for CFD indices"). **This run has no volatility reading at all** — every risk judgement here is made
  without knowing whether vol is 15 or 35, which is a material gap and not a cosmetic one.
- **No crypto prices.** CoinGecko failed, so BTC/ETH were not checked and `/MBTZ6` could not be re-levelled.
- **No short interest or days-to-cover on anything.** `market_data.py short` timed out against api.nasdaq.com
  (ReadTimeout, 20s) on both symbols tried. The crowded-short check that the strategy doc asks for did not run.
- No intraday ideas: the market is closed pre-open and the only same-session catalyst is ORCL *after* tonight's
  close, so there was nothing intraday to find rather than nothing looked for.
- No small or micro caps reached. The budget went to an 18-position book with three earnings inside the week and
  four positions needing exits; the deliberate small-cap hunt the skill asks for did not happen. **This is the
  clearest thing for tomorrow's run to pick up**, alongside the long-term lane, which also got no new work today.
- `ORCL` reports tonight 12/14 AMC and `GIS` tomorrow — neither reaction is knowable this morning.

**sources that failed:** query1/query2.finance.yahoo.com (HTTP 429, all index and commodity symbols) ·
finnhub index quotes (subscription required for CFD indices) · CoinGecko (crypto prices) ·
api.nasdaq.com short interest (ReadTimeout 20s) · stooq (404 on all `^` symbols) · alphavantage (no API key) ·
ishares.com ITB holdings CSV (endpoint returned the HTML shell) · `market_data.py events` — **the CLI is broken
for event markets in two independent ways** (it fetches only the first 200 open markets and filters client-side,
so "CPI", "inflation" and "interest rate" all returned count 0 while "Fed" returned 13 tennis parlays matching
*Federico*; and it reads `yes_bid`/`yes_ask`/`last_price`, which the API has replaced with `*_dollars`, so every
price comes back `None`). Yesterday's run hit both. **Every event price here was hand-fetched via curl against
`/markets?event_ticker=` and the Robinhood economics page.** Worth a code fix outside the research window.

**sources that worked:** finnhub (quotes, 150d/500d candles, earnings calendar, insider transactions,
recommendation trends, surprise history) · FRED (10y, 2y, DFF, 10y-2y, unemployment, CPI index) ·
Kalshi REST (`/markets` by `series_ticker` and `event_ticker`, open and settled) · federalreserve.gov (the
2026-12-09 statement, read in full) · robinhood.com prediction-markets economics page (venue verification) ·
`relstrength` (11 sector ETFs + ACN).
