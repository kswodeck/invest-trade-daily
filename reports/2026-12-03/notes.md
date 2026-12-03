# Research log — 2026-12-03

## [06:03 ET] MACRO — rates spiking, crypto crashing
- US10Y **5.06%** on 2026-12-01, prev 4.93% — a 13bp one-day jump; 10Y back above 5% — source: https://fred.stlouisfed.org/series/DGS10
- US2Y 4.84% (prev 4.74%); curve 10y-2y +0.21 (prev 0.22) — bear steepening, long end leading — source: https://fred.stlouisfed.org/series/T10Y2Y
- Fed funds effective 3.89% unchanged — source: https://fred.stlouisfed.org/series/DFF
- Unemployment 4.1% (Oct, prev 4.2%) — labor still firm, no cut urgency — source: https://fred.stlouisfed.org/series/UNRATE
- CPI index 337.476 (Oct) vs 336.298 prior month — source: https://fred.stlouisfed.org/series/CPIAUCSL
- **Crypto in a violent drawdown**: BTC $52,859 **-11.27%/24h**; ETH $1,520.31 -8.62%; SOL $64.54 -10.62% — source: https://www.coingecko.com/
- TLT/20Y bond proxy 79.80, -0.10% pre — source: finnhub via market_data.py
- **DATA GAP**: Yahoo returned HTTP 429 for every index (^GSPC ^NDX ^DJI ^RUT ^VIX), DXY, 10Y quote, gold, WTI, ES/NQ futures. Finnhub refuses indices ("subscription required for CFD indices"). Index/commodity levels unavailable this run — only finnhub single-name quotes + FRED + CoinGecko working.

### Regime read
Bear steepening with the 10Y through 5% is the dominant fact. It pressures
long-duration equity, utilities, housing, small caps (floating-rate debt), and
is the mechanical cause of a risk-asset unwind — the crypto flush is the same
trade. Open book is 17 longs + 1 short into that, which is the wrong-way
exposure; the bar for new longs today is raised and position management matters
more than new ideas.

## [06:08 ET] CALENDAR — dated earnings inside 10 sessions (finnhub, fetched)
source: https://finnhub.io/api/v1/calendar/earnings
- **2026-12-03 bmo**: KR (rev est 35.6B), DG (11.47B), HRL (3.16B), HOV (0.83B), BF.B, CSIQ, SAIC, M
- **2026-12-03 amc**: ULTA (3.06B), VEEV, DOCU, GWRE, IOT, PATH, S, AGX
- **2026-12-07**: TOL amc (3.55B), GME, CAL, DBI, PLAY, MOMO
- **2026-12-08**: AZO bmo (4.99B), SNPS amc (2.61B), CASY amc, AVAV amc, CNM bmo, OLLI bmo, GIII bmo, ASO bmo, WOOF amc, UNFI bmo
- **2026-12-09 amc**: **AVGO** (35.59B), **ADBE** (6.97B), **LULU** (2.36B); bmo CHWY, CPB; RH, THO
- **2026-12-10**: COST (75.98B), CIEN bmo, BIRK bmo, SFIX, LOVE, NX
- **2026-12-14**: ORCL (21.75B), PLCE
- **2026-12-15**: GIS, HEI amc, NDSN amc, TTC amc

Relevance to the open book: LULU (open position) prints 12-09 amc; ADBE
(awaiting entry @218) prints 12-09 amc. Both are now event-dependent and must
be treated as such rather than as drifting swings.

## [06:07 ET] DATA GAPS — sources that failed
- `market_data.py implied` → Yahoo options HTTP **401 Unauthorized** for LULU and ADBE. **No options-implied move available this run**, so no idea can be checked against what the straddle prices. Stated targets are unverified against option pricing.
- `market_data.py events` → Kalshi returns `count: 0` for "interest rate", "inflation", "recession", "bitcoin", and for "Fed" returns 6 irrelevant fuzzy matches (tennis-tournament markets) with all price fields `null`. **No live event-contract prices obtainable.** Consequence: no new event-contract candidate can be captured today without fabricating an implied probability, so none will be. The two open KXFEDDECISION legs cannot be re-priced either.
- Yahoo 429 on all index/commodity quotes (see MACRO). ETF proxies via finnhub worked, so SPY/QQQ/IWM/GLD/TLT stand in for index levels.

## [06:12 ET] MACRO — the regime fact: the Fed is HIKING on Dec 9
- **FOMC meets Dec 8-9 2026; decision Dec 9.** Current target range **3.75-4.00%**
  after the Oct 28 hold. Fed funds futures price ~**96%** odds of a **+25bp HIKE**,
  ~4% for more than 25bp; Kalshi 93-95% — source: https://kalshi.com/markets/kxfeddecision/fed-meeting/kxfeddecision-26dec
  and https://www.frenzycap.com/fedwatch/2026-12-09
- Odds path: 79% on Nov 3 → 99% Nov 26 → ~95% now. A hike has been fully priced
  for a month; it is **not** the surprise. The surprise risk is the dots/2027 path.
- Driver: **strong US jobs and factory data** lifted the 10Y from ~4.8% a week ago
  to 5.07% — source: https://www.babypips.com/news/daily-financial-forex-market-recap-2026-12-02
- 2026 context, so today is not read as a first break of 5%: the 10Y traded
  5.19% (Sep 25) and peaked ~5.34% (highest since 2002) on the Iran/Hormuz oil
  shock, then receded. Today's 5.06% is a **re-acceleration off a lower base**,
  not a new high — source: https://www.axios.com/2026/09/25/bonds-yields-stocks-diesel
- Dec 2 tape: S&P ~7,400-7,418 (flat), NVDA -3.2%, tech soft — source: https://www.marketalleys.com/post/marketalleys-closing-tape-2026-12-02

### Crypto: an overnight leg down, not yesterday's news
- Dec 2 close BTC ~**$59.4-59.7K**; CoinGecko now reads **$52,859 (-11.27%/24h)**.
  So BTC has lost ~11% **overnight, after** the US close — this is live, not stale.
  — sources: https://www.coindesk.com/daybook-us/2026/12/02/bitcoin-hobbled-as-u-s-10-year-yield-tops-5-nasdaq-nvidia-stabilize and https://www.coingecko.com/
- Spot BTC ETFs: **10 consecutive days of net outflows, >$4B**, record $6.2B monthly
  — source: https://support.coincall.com/hc/en-us/articles/64954935872793-December-2-2026-Bitcoin-Rebounds-Above-61K-After-Record-6-2B-Monthly-ETF-Outflows

### What this does to the open book
A hiking Fed plus a 5.06% 10Y invalidates the duration and rate-cut theses the
book is built on, and it is the mechanical cause of both the crypto flush and
the homebuilder break. 17 of 18 open positions are long. The bar for new longs
today is high; the honest work is mostly position management plus the one or two
shorts the regime actually supports.

## [06:16 ET] REJECTED — ITB sell_short — relative strength contradicts the thesis
The rate-shock homebuilder short was the first idea off the macro read, and the
relative-strength check killed it before it was captured. ITB is **outperforming**
SPY +5.34% on 3m and +4.33% on 6m, and is only -0.70% vs SPY on 1m
(ITB -2.46% 1m, -0.70% rel). A 4-session drop from 98.71 to 94.58 inside
relative outperformance is a pullback, not a sector break. Shorting it would have
been the macro story overriding the tape. Levels were already drawn
(entry 95.20 at SMA20, stop 99.95 above the 11-27 high, target 85.60, R:R 2.02)
and are discarded. source: computed via market_data.py relstrength ITB --peer SPY

## [06:17 ET] LEVELS — the homebuilder weakness is idiosyncratic to LEN, not sectoral
- LEN: -12.65% 1m, **-10.19% vs ITB on 1m**, -6.77% vs ITB 3m, -17.2% off its
  150-day high, close 79.51, below SMA20 84.79 and SMA50 82.25. The laggard
  inside an outperforming group — source: computed, market_data.py relstrength LEN --peer ITB
- TOL: close 145.46, ATR14 4.39 (3.02%), below SMA20 149.52, above SMA50 142.29.
  Earnings 12-07 amc. Luxury buyer is the least mortgage-rate-sensitive segment,
  so it is the wrong short for a rate thesis even before the ITB read.

## [06:18 ET] SECTOR TAPE — Dec 2 was a defensive rotation out of tech
finnhub closes (prev session change): XLV **+1.69%**, GLD **+1.45%**,
XLU +1.39%, XLE +0.87%, XLF +0.65%, IWM +0.53%, SPY -0.03%, QQQ **-0.56%**,
TLT -0.10%, with NVDA -3.2%. Money left megacap tech for healthcare, utilities,
gold and energy on the day the 10Y took out 5%. Gold rising with real yields
rising is the one that does not fit a simple rate story.

## [06:21 ET] CAPTURED — ARKK sell_short — conviction 4, R:R 2.06
Entry 77.00 (zone 75.5-79.5), stop 83.30 (above the 50-day 80.87, 1.81 ATR),
target 64.00 / 62.80. The one rate-sensitive short the tape confirms rather than
contradicts: lags SPY on 1m/3m/6m where XLRE/XLU/XLV/ITB all outperform.
Deliberately scored 4 and not 5 — a `counter_argument_answered` entry would have
made four kinds, but the outflow evidence only answers "is the selling finished",
not "does a squeeze come first", so the squeeze case sits in `counter_argument`
unanswered and the score stays at the three kinds that genuinely hold.

## [06:23 ET] POSITION UPDATE — TLT — opened 2026-11-04, entry 80.30, last 79.80, -0.5%
- decision: **CLOSE EARLY. The thesis is not just losing, it is refuted.**
- why: the position is a bet on duration. Fed funds futures now price a ~96%
  chance the Fed **hikes** 25bp on Dec 9 to a 4.00-4.25% range, the 10Y has gone
  4.8% → 5.06% in a week on strong jobs and factory data, and unemployment
  *fell* to 4.1%. There is no cut to wait for. TLT ATR14 is only 0.84 (1.06%),
  so the 78.60 stop is 1.43 ATR away — it will be taken out by one ordinary
  session, which means holding is a bet on an immediate reversal in the single
  most trending macro variable on the board.
- anchoring flag: TLT has been recommended **5× in the last 10 days**, the most
  of any symbol. That is the pattern `prior_context` warns is anchoring, and
  this is the run that stops adding to it.
- action: exit in full into any bounce toward 80.30-81.50; do not hold through
  the Dec 9 FOMC. Captured via add_candidate.py as an amendment to the open row.

## [06:25 ET] AWAITING-ENTRY REVIEW — four of the six should be cancelled, not re-pitched
- `LEN` BUY @ 79.50 (pub 11-13) — **CANCEL.** LEN closed 79.51, so this fills
  today or tomorrow, and it would fill into a Fed hike with LEN the worst name in
  its group: -12.65% 1m, **-10.19% vs ITB on 1m**, -17.2% off its high, below
  both its 20-day (84.79) and 50-day (82.25). Letting a stale limit order fill
  because nobody cancelled it is the avoidable version of a loss.
- `GLD` SELL @ 406.77 (pub 10-25) — **CANCEL, stale.** GLD is 335.41. The short
  never filled because gold fell 23% instead of rallying to 406.77. The trade was
  directionally right and the entry was unreachable; it is dead, not pending.
- `/MBTZ6` SHORT @ 74075 (pub 11-09) — **CANCEL, stale and expiring.** BTC is
  $52,859; the entry is 40% above spot and was never reachable. Separately the
  **Z6 contract is at/near its final trading week**, which per config/universe.md
  must never be recommended without saying so. Any residual bearish BTC view
  belongs in a later-dated contract, not this one.
- `KXFEDDECISION-26DEC-H0` YES @ 10 (pub 11-21) — **CANCEL.** This is the
  no-change bucket. Kalshi's own rate-odds page now splits Dec as ~95% a 25bp
  hike and ~5% more than 25bp, leaving roughly nothing for a hold. Paying 10c for
  it is paying double-digit cents for a tail that the curve has priced out
  — source: https://kalshi.com/economics/fed-rate-odds
- `KXFEDDECISION-26DEC-H26` YES @ 5 (pub 11-29) — **no edge; let it run or
  close.** H26 is the hike-more-than-25bp bucket and Kalshi prices it ~5%, which
  is exactly the 5c paid. Fairly priced is not a trade. Holding is acceptable,
  adding is not.
- `ADBE` BUY @ 218.00 (pub 12-02) — see the ADBE block below; it is the one of
  the six with a live, improving case.

## [06:30 ET] NEWS/FILINGS — ORCL: the best finding of the run, and it is not a trade
Oracle is -57.17% off its 150-day high (250.25 → 107.19) and 7.85 above its
150-day low of 99.34. I went after it as the potential idea of the day and read
the primary document.

**ORCL priced $10.0 BILLION of senior notes on 2026-11-04** (424B2, read directly):
| Tranche | Size | Coupon | Maturity |
| --- | --- | --- | --- |
| 2029 | $2.00B | **7.000%** | 2029-11-04 |
| 2031 | $1.75B | **7.450%** | 2031-11-04 |
| 2033 | $2.25B | **7.850%** | 2033-11-04 |
| 2037 | $2.50B | **8.000%** | 2037-02-04 |
| 2046 | $1.50B | **8.650%** | 2046-11-04 |
Use of proceeds: "general corporate purposes, which may include capital
expenditures, repayment of indebtedness" — source:
https://www.sec.gov/Archives/edgar/data/1341439/000119312526445846/d181336d424b2.htm

An investment-grade megacap paying **7.00-8.65%** is paying 200-360bp over a
5.06% 10Y — near-junk pricing — to fund AI datacenter capex whose GPU assets
depreciate on a ~5-6 year schedule. That is the negative-spread risk the equity
is discounting, stated by the company's own cost of capital rather than by a
narrative.

Supporting bear reads:
- ORCL lags SPY on **every** window: -10.09% 1m, -26.46% 3m, **-53.46% 6m**, and
  lags XLK too (XLK -16.39% 6m) — source: computed, market_data.py relstrength ORCL --peer XLK
- Insiders net **-$65.5M** over 6 months: 14 sells ($69.0M) against a single
  open-market buy ($3.48M, 1 distinct buyer). One buy is not a cluster.
- Earnings 2026-12-14 on the fetched calendar.

### REJECTED — ORCL both ways — the reward-to-risk floor fails honestly
- **Short rejected on R:R.** ATR14 is 7.21 (**6.72%**), so the 2.0 ATR stock swing
  floor demands 14.41 of stop. Selling the bounce at the 20-day (ideal 114.00,
  SMA20 114.72) with the stop at 128.90 just above the 50-day (126.87) is 14.90
  of risk = 2.07 ATR, which is the correct structure. But 2.0 R:R then requires a
  target of **84.20** — 15 points *below* the 150-day low of 99.34, a new
  multi-year low I have no valuation anchor to defend. Targeting the 99.34 low
  instead gives R:R **0.98**. The only way this idea clears the floor is by
  claiming a target I cannot defend, which per config/strategy.md means the idea
  failed the floor. Not captured.
- **Long rejected too.** Analyst revisions are genuinely **improving** — bullish
  share 85.1%, **+5.5pp**, holds 8 → 6 — and ORCL has beaten every one of the
  last four quarters (+8.2%, +1.4%, +3.1%, +35.2%). That is a real bull case at
  the lows. But a 2.0 ATR stop sits at 92.78, below the 150-day low, and 2.0 R:R
  then needs 136.00 (+27%, above the 50-day) which again I cannot anchor to a
  defended valuation. Buying a company that must pay 8.65% for 20-year money
  while the Fed is hiking is also not a thesis I can carry on momentum alone.
- **What would change it:** the 6.72% ATR is the binding constraint. ORCL becomes
  tradeable either after the 12-14 print compresses realised vol, or on a bounce
  into 120-127 where a stop above the 50-day is affordable relative to the
  distance down to 99.34. Worth carrying on the watchlist, not the recommendation
  list.

## [06:35 ET] REJECTED — GD buy — great structure, no catalyst, full valuation
GD had the cleanest chart of the run and I killed it in falsification. Structure:
close 371.48, ATR14 7.27 (**1.96%**, the lowest of any name checked today),
SMA20 358.88, SMA50 349.56, 150-day high 400.00. Entry 359.00 at the 20-day with
a 344.00 stop below the 50-day is 15.00 of risk (2.06 ATR) against a 400.00
target that is a **real previously-traded level, not a derived number** — R:R
**2.73**, the only setup today that cleared the floor with room to spare.
What killed it:
- **No dated catalyst.** The FY2027 NDAA is *stalled*, not pending: the House
  passed H.R. 8800 216-212 on 2026-07-22, Senate Democrats blocked cloture 50-46
  on 2026-07-14 (needed 60), and it sits in conference with **no December vote
  scheduled that I could verify**. I will not invent a date for it. GD's next
  earnings are outside the 10-session window. A swing idea needs a specific thing
  at a specific time and this has none — sources:
  https://clerk.house.gov/Votes/2026278 and
  https://breakingdefense.com/2026/07/house-passes-2027-ndaa-while-measure-remains-stalled-in-the-senate/
- **Valuation will not carry a long_term reframing.** Trailing EPS is $17.00
  (fetched actuals 4.49 + 4.24 + 4.10 + 4.17), so 371.48 is **21.9x trailing** on
  a company compounding EPS mid-single-digits. That is full, not cheap, so there
  is no valuation anchor and the 2.5 long-term floor is unreachable.
- **Revisions deteriorating**: bullish share 62.9%, **-3.8pp**, holds 10 → 12.
- **Insiders: 0 open-market buys, 22 sells ($65.1M)** over six months.
- Extended: +8.8% in eight sessions (341.50 → 371.48), and -2.14% vs ITA on 1m.
A 21.9x multiple with deteriorating revisions, no insider buying and no catalyst
is a chart, not an idea.
Also checked and rejected on the same no-catalyst/extended grounds: LMT (606.65,
-7.7% off high), NOC (565.61, -4.9% off high), LHX (266.46).

## [06:37 ET] REJECTED — AVAV — wrong side of both tapes
Earnings 12-08 amc is a genuine dated catalyst and AVAV is -52.4% off its high,
but: 0 open-market insider buys against 7 sells, analyst revisions
**deteriorating** (bullish share 81.2%, -4.5pp), and the stock has already run
+23% in eight sessions (84.27 low → 103.71) into the print while still 15% below
its 50-day (121.88). ATR14 is 6.77 (**6.53%**), so a 2.0 ATR stop is 13.5 wide on
a 103 stock. Long into that print is a coin flip on a 6.5% ATR name with
deteriorating revisions; short into it is a coin flip against a company that beat
by **136%** last quarter. No edge either way.

## [06:39 ET] REJECTED — GIS, AZO, COST, MRK, RH, CHWY — the ATR floor does its job
Each failed reward-to-risk once the stop was set *first* at the mandated distance,
which is the sequence config/strategy.md requires:
- **AZO** (3175.13, ATR 73.26): 2.0 ATR stop from a 3130 entry at the 50-day puts
  the stop at 2975 (155 risk). Target at the real 11-25 swing high 3404.46 gives
  R:R **1.77** — fails. Only the 150-day high 3729.82 clears it, +19% and a new
  high I cannot defend. Earnings 12-08 bmo.
- **GIS** (33.73, ATR 1.18, -20.1% off high, earnings 12-15): 2.0 ATR stop at
  31.00 is just under the 150-day low 31.175 (2.73 risk); target at the 11-25
  high 36.25 gives R:R **0.92** — fails. A falling knife in staples.
- **COST** (1090.29, ATR 17.17, -2.97% off high, earnings 12-10): quality and the
  lowest ATR% of the group at 1.58%, but it sits mid-consolidation (1077-1102) and
  2.0 R:R requires 1159, **above** the 150-day high 1123.67. No edge at the high.
- **MRK** (142.72): pinned between its 20-day (142.98) and 50-day (144.41) with no
  catalyst inside the window — no setup. Also would breach the correlation cap
  against four open healthcare longs (XLV, ABT, CVS, PFE).
- **RH** (100.71, ATR 7.05 = **7.0%**, -49.9% off high, earnings 12-09) and
  **CHWY** (19.80, -24.0% off high, earnings 12-09): both sit within 2% of their
  150-day lows (98.94 and 17.40), so a short has no room to a defensible target
  and a long needs a stop below the low. Same failure mode as ORCL.
**This is the stop-distance floor working as designed, not a thin research pass.**
Realised volatility is elevated across the board, which makes the mandated stop
expensive and leaves most targets unreachable without optimism. Six ideas refused
for that reason is the correct output.

## [06:44 ET] POSITION UPDATE — IWM SELL_SHORT — opened 2026-11-18, entry 270.50, last 276.97, -2.4%
- decision: **CLOSE. The view survives; this position does not.**
- why, in arithmetic rather than opinion: (1) the standing 238.69 target sits
  **17.64 points below the 150-day low of 256.32** and was never a reachable swing
  objective; (2) price has reclaimed the 50-day (276.31) after eight consecutive
  higher closes, +7.9% off 256.61, so the breakdown structure is gone; (3) the
  284.50 stop is 1.31 ATR away against an 1.8 ATR ETF floor. Re-set from the
  unamendable 270.50 entry with an honest ~288 stop, even a target at the 150-day
  low gives R:R **0.81**. No combination of levels clears the floor.
- note: the macro case *strengthened* — a hiking Fed at a 5.06% 10Y is hostile to
  floating-rate small-cap debt. Per config/universe.md the right vehicle is a
  short **/M2K** contract, not a margin short of the ETF. Re-express there later;
  do not carry this row through the Dec 9 statement.
- action: captured via add_candidate.py as an exit instruction.

## [06:46 ET] POSITION UPDATE — ADBE — awaiting entry @ 218.00 (published 12-02)
- decision: **HOLD THE IDEA, BLOCK THE FILL.** `wait: true`.
- why: earnings are now verified at **12-09 amc** — four sessions out — so the
  standing limit would fill straight into a binary. ADBE has **not beaten in a
  year** (-1.26%, +0.36%, +1.17%, -0.04%), bullish share is **33.3% and
  deteriorating** (-5.8pp; buy bucket walked 11 → 10 → 8 → 8, now 1 strong sell),
  insiders net **-$29.5M**, and price is below both the 20-day (233.53) and
  50-day (240.40). The cheapness is real — trailing EPS **$23.65**, so 222.81 is
  **9.4x** — but a company that delivers consensus to within 1.3% four quarters
  running does not sell the upside surprise a pre-print long is paying for.
- action: re-assess 12-10 on guidance. Captured with `wait: true`.

## [06:48 ET] POSITION UPDATE — LULU — opened 2026-11-25, entry 106.05, last 103.91, -2.0%
- decision: **HOLD at unchanged levels; TRIM HALF before the 12-09 close.**
- why: the evidence improved since the open and it is now the best-evidenced
  contrarian long on the book. Bullish share **4.7%** (1 strong buy, 1 buy, 32
  holds, 6 sells, 3 strong sells) is capitulation, and LULU is the **only** name
  screened today with net-positive insider activity — one open-market buy of
  $500,384 and **zero sells** in six months, against net selling at ADBE
  (-$29.5M), ORCL (-$65.5M) and GD (-$65.1M). Trailing EPS **$11.35** puts it at
  **9.2x**, and the standing 127.15 target is only **11.2x** — so the +22% is a
  price-terms illusion, not a multiple stretch. Beats of +12.5% and +12.6% in two
  of four quarters say it does generate surprises, unlike ADBE.
- why trim anyway: earnings **and** the FOMC land on 12-09, and a guidance gap on
  a 4.36% ATR name goes straight through the 95.50 stop.
- anchoring disclosure: this is the **5th LULU recommendation in 10 days**. Kept
  because it is an open position needing a decision and the insider/valuation
  evidence is new — not a restated thesis. Size cut 2.5% → **1.5%** to reflect it.

## [06:50 ET] HOLD, NO ACTION — the remaining 13 open positions
Reviewed each; none has new information warranting an amendment, so none is
re-pitched. Sector reads are from the fetched relative-strength runs.
- Healthcare (4): `XLV` 183.84, `ABT` 104.85, `CVS` 81.00, `PFE` 28.27 — XLV
  outperforms SPY on 1m/3m/6m (+1.35/+9.74/**+26.64**). Leadership intact; hold.
  Also the reason no new healthcare idea was captured — four open longs is the
  correlation cap on that driver.
- `XLU` 44.50 — outperforms SPY on every window (+3.66/+7.73/+3.85) and closed
  +1.39%. A hiking Fed is a headwind in theory and the tape disagrees; hold, but
  this is the position to watch if the 10Y keeps rising.
- Defense (1 besides HII): `RTX` 203.76, +2.4% on entry, above its 20-day
  (196.82) and 50-day (192.96). Hold. Stop could be raised to ~192.50 but at
  2.4% of entry there is no gain to protect yet.
- Staples/value (4): `KHC` 24.81 (+7.9%), `CAG` 14.38, `UNP` 302.67 (+4.9%),
  `VZ` 46.80. All quiet, no catalysts inside the window; hold.
- `OXY` 55.86 (+3.4%) — XLE +0.87% on the day; hold.
- `DKS` 150.04 (+3.8%), `HUN` 9.33 (+3.7%), `AAPL` 351.19 (-2.0%, only 2 days
  old) — hold.

## [06:52 ET] REJECTED — crypto — the day's biggest move, and no honest levels exist
BTC $52,859 **-11.27%/24h**, ETH $1,520.31 -8.62%, SOL $64.54 -10.62%, against a
Dec 2 US close near **$59.4-59.7K** — so the ~11% leg happened overnight, after
the cash close. 11th straight day of spot-ETF outflows, >$4B cumulative, record
$6.2B for the month.
**Why no candidate, despite this being the largest move on the board:**
- **No fetchable price history.** `history BTC-USD` and `history bitcoin` both
  failed on every source (nasdaq no rows, Yahoo 429, twelvedata/alphavantage no
  API key, stooq no rows). I have a spot price and no OHLCV, so there is **no ATR
  and no prior-swing level** to set a stop from. Per the non-negotiables a level I
  cannot derive from a fetched source does not get written down.
- The only fetchable proxy, **IBIT** (close 33.72, ATR14 1.7246 = 5.11%, SMA20
  37.52, SMA50 42.95, 150-day range **32.35**-49.39, -31.7% off high,
  $1.74B/day), says the ETF will **gap below its 150-day low** on the open:
  33.72 × 0.89 ≈ 30.0 against a 32.35 low. A clean breakdown — and shorting an
  11% overnight gap to new lows is chasing, while buying it is catching a knife
  on the 11th day of outflows. Neither is an edge.
- Vehicle note for the record: Robinhood Crypto cannot short, so a bearish BTC
  view requires **/MBT** futures. The open `/MBTZ6` is December and at/near its
  final trading week, so any such view would need **/MBTF7** (Jan 2027) or later.
- Correlation: ARKK, already captured short, carries the crypto-beta holdings, so
  a second crypto short would double one bet rather than add an idea.

## [06:56 ET] VALUATION SCREEN — trailing P/E from fetched quarterly actuals
Method, applied the same way each time: sum the four most recent **fetched**
quarterly EPS actuals, divide the fetched close. No estimates, no memory.
| Sym | Px | TTM EPS | P/E | Bullish % | Δ | Dir | Off high | ATR% |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GM | 81.86 | 13.48 | **6.1** | 85.3 | +6.4 | improving | -12.6% | 3.52 |
| F | 11.47 | 1.70 | **6.7** | 48.3 | +6.9 | improving | -35.5% | 3.41 |
| LULU | 103.91 | 11.35 | **9.2** | 4.7 | -0.3 | deteriorating | -25.8% | 4.36 |
| ADBE | 222.81 | 23.65 | **9.4** | 33.3 | -5.8 | deteriorating | -24.4% | 3.74 |
| PYPL | 58.99 | 5.40 | 10.9 | 24.5 | -2.4 | deteriorating | -6.0% | 2.84 |
| C | 119.17 | 10.87 | 11.0 | 83.3 | +4.7 | improving | -19.5% | 2.77 |
| ORCL | 107.19 | 8.00 | 13.4 | 85.1 | +5.5 | improving | -57.2% | 6.72 |
| SCHW | 92.36 | 6.13 | 15.1 | 77.4 | -5.9 | deteriorating | -19.4% | 2.41 |
| GD | 371.48 | 17.00 | 21.9 | 62.9 | -3.8 | deteriorating | -7.1% | 1.96 |
| CSCO | 101.44 | 4.72 | 21.5 | 71.4 | +2.8 | improving | -22.2% | 3.78 |

### REJECTED — C (Citigroup) — the best of them, and it still fails both floors
Citi is the one where valuation and macro agree: **11.0x** trailing earnings,
bullish share **83.3% and improving (+4.7pp)**, -19.5% off its high, EPS growing
(2.85, 3.15, 3.06, 1.81 most-recent-first), and a hiking Fed with a steepening
10y-2y (+0.21) expands net interest margin directly. It fails anyway:
- **As long_term**: the 2.5 floor is measured against a bear-case *price*. A
  defensible bear — credit turns, EPS to ~$9.00 at 10x = **$90** — gives R:R
  **0.99** against a $148 target (13.6x, and the 150-day high is 147.96). The
  only way to clear 2.5 is a bear case of ~110, i.e. -7.7%, which is the recent
  low rather than a bear case; a bank whose re-rating thesis fails because credit
  cracks does not stop at -7.7%. I also have no tangible book value fetched, so
  my target rests on a P/E alone — too thin for a valuation anchor on a bank.
- **As swing**: no dated catalyst. Bank earnings are mid-January, outside the
  10-session window, and 2.0 R:R would need a 133.50 target with no swing level
  to hang it on.
→ Watchlist, not a recommendation. Becomes actionable into the January earnings
date, or on a test of the 109.985 low where a stop is affordable.
### REJECTED — GM 6.1x and F 6.7x — cheap for a reason
Both have improving revisions and the two lowest multiples on the board, and both
are **auto lenders in disguise** facing a Fed hiking into 5.06% ten-year yields —
the single worst macro for financed big-ticket consumer demand. GM's $13.48 is
also cyclical-peak EPS, so the multiple is cheap against a number that falls
first. No stop placement makes a long here honest today. Noted for a watchlist.

## [07:02 ET] REJECTED — SNPS, ASO, CPB, CASY, CIEN, OLLI, CNM, THO
Second pass over every remaining name with a dated earnings catalyst inside the
window. All eight fail, and the failure is the same shape each time: with the
stop set **first** at the mandated 2.0 ATR, no defensible target is left.
- **SNPS** (427.35, earnings 12-08 amc) — the strongest *positioning* signal of
  the whole run: bullish share **93.5%, +12.3pp**, the largest four-month
  improvement on the board. Rejected on structure anyway. The real stop is below
  the 11-20 swing low (396.17) at 392; from a 432 entry that is 2.04 ATR, but the
  target then has to be 505 for 2.0 R:R and reward only reaches 73 → R:R **1.83**.
  Entering at the 427.35 close instead puts the stop at 1.81 ATR, under the floor.
  At 30.7x earnings with a 4.59% ATR there is no version that clears. **The single
  best watchlist name today** — it becomes tradeable if the 12-08 print compresses
  realised vol or on a pullback to 396.
- **ASO** (68.23, PE **10.8**, earnings 12-08 bmo) — cheap and in a real uptrend,
  12% above its 50-day (60.97). A 65.50 entry with the stop at 60.00 just under
  the 50-day is a clean 2.04 ATR, but the target at the 150-day high 74.02 gives
  R:R **1.55**; clearing 2.0 needs ~80, a new high. Watchlist.
- **CPB** (23.59, earnings 12-09) — bullish share **0.0%** and EPS declining hard
  on the fetched actuals (0.39, 0.50, 0.51, 0.77, most recent first). A 10.9x
  multiple on a falling number is a value trap, not a discount. Hard reject.
- **CIEN** (291.34) — ATR **7.99%** and 48.5x earnings. Untradeable at this vol.
- **CASY** 33.8x, **OLLI** 21.2x and flat sentiment near its high, **CNM** 15.9x
  mid-range at its 50-day, **THO** 21.6x with 31.8% bullish and an RV business
  facing exactly the financed-durables squeeze that rejected GM and F. No edges.

## [07:06 ET] LEVELS REVISED — ARKK short improved before publication
Re-cut the only new position of the run after checking it against both floors.
Original: entry 77.00 / stop 83.30 / target 64.00 → 1.813 ATR and R:R 2.063, both
a hair over the line, where a slightly different live ATR at validation would fail
it. Revised: **entry 78.50 (zone 76.00-80.50) / stop 85.00 / target 64.00**
→ **1.871 ATR** and **R:R 2.231**, clearing both with margin.
The direction of the change is the point: the **stop moved away** from the entry
and the **target did not move at all**. 64.00 stays anchored to the 11-20 swing
low of 64.22, a level actually traded three weeks ago. This is the opposite of the
KRE pattern in CLAUDE.md, where the ratio was lifted by walking the stop in and
the trade was made strictly worse. Expectancy at the claimed 0.44 win probability
is +2.74 per unit of risk against a 0.310 break-even baseline — a 13-point claimed
edge, inside the 20-point threshold that would demand more of the thesis.

## [07:08 ET] RESEARCH COMPLETE
- candidates: **6** (1 new position, 5 position-management actions on the open book)
  1. `ARKK` sell_short — conviction 4, R:R 2.23 — the only new risk taken today
  2. `LULU` buy — conviction 5 — HOLD unchanged, trim half before the 12-09 print
  3. `ADBE` buy — conviction 5 — `wait: true`, block the 218 fill until after 12-09
  4. `TLT` buy — conviction 4 — CLOSE, thesis refuted by a hiking Fed
  5. `IWM` sell_short — conviction 4 — CLOSE, target was never reachable
  6. `HII` buy — conviction 3 — raise the stop 238.50 → 283.00 on a +17% winner
- **Why only one new position, stated plainly rather than apologised for.** I
  specified and then refused roughly twenty-five names: ITB, LEN, TOL, ORCL, GD,
  LMT, NOC, LHX, AVAV, AZO, COST, GIS, MRK, RH, CHWY, C, GM, F, PYPL, SCHW, CSCO,
  SNPS, ASO, CPB, CASY, CIEN, OLLI, CNM, THO, plus crypto. Two causes, both
  structural rather than a thin research pass:
  (a) **Realised volatility is elevated across the board**, so the mandated 2.0
  ATR stop (1.8 for ETFs) is expensive, and once the stop is set first — the
  sequence config/strategy.md requires — most targets are unreachable without
  optimism. Every rejection above records the actual ratio.
  (b) **Mid-December is an earnings lull** for large caps: the real cluster is
  12-08/12-09 (AVGO, ADBE, LULU, SNPS) and then nothing until ORCL on 12-14.
  Names without a dated catalyst cannot be swings, and the ones with one are
  reporting inside three sessions at ATRs of 4-8%.
- **The report is deliberately lopsided toward position management**, which is the
  honest shape of today: a hiking Fed at a 5.06% 10-year invalidated the duration
  and rate-cut theses the open book was built on, and 17 of 18 open positions were
  long. Fixing two broken positions and blocking one bad fill is worth more than
  manufacturing five new longs into that.
- coverage gaps:
  - **No event-contract idea.** Kalshi search returned `count: 0` for every macro
    topic and null prices for the rest, so no implied probability could be read.
    Rather than fabricate one, none was captured — including for the two open
    KXFEDDECISION legs, which could not be re-priced.
  - **No crypto idea** despite BTC -11.27% overnight being the day's largest move:
    no BTC OHLCV from any source, so no ATR and no honest stop.
  - **No options-implied check on any idea** — Yahoo options returned HTTP 401, so
    no target was tested against what the straddle prices. This is the check that
    would most have sharpened the ARKK, LULU and ADBE levels.
  - **No index or commodity levels** — Yahoo 429 on ^GSPC/^NDX/^DJI/^RUT/^VIX,
    DXY, gold and WTI; finnhub refuses indices. ETF proxies stood in throughout.
  - Short interest unavailable (`short ORCL` timed out), so no crowding read on
    any short — relevant to the ARKK squeeze risk I could not quantify.
  - No `sma200` on any name: the history endpoint returned null for all of them,
    so every trend read here is 20/50-day only.
- sources that failed: Yahoo chart API (429, all indices/commodities/crypto),
  Yahoo options API (401), finnhub indices (subscription), Kalshi event search
  (empty/irrelevant), nasdaq short interest (timeout), alphavantage + twelvedata
  (no API key).

## [07:14 ET] ADDENDUM after RESEARCH COMPLETE — two final rejections, one lesson repeated
Budget remained after the completion block, so I pulled 20-bar OHLC detail to find
genuine intermediate swing levels — the thing missing from every rejection above,
where targets kept landing either on the 50-day (too close) or the 150-day extreme
(too far). Two names were re-examined properly with real levels.

### REJECTED — C (Citigroup) — a clean setup, killed by relative strength for the second time today
With real levels, Citi finally produced a structure that **cleared both floors**:
- A genuine **twice-tested double bottom at 109.985 (11-25 low) and 110.16
  (11-20 low)**, and **twice-tested resistance at 127.17 (11-04 high) / 127.595
  (11-05 high)**. ATR14 3.2989.
- Entry 112.00 just above the double bottom, stop **105.00** below it
  (risk 7.00 = **2.12 ATR** ✓), target **127.50** at the tested resistance
  (reward 15.50) → **R:R 2.21** ✓. A pullback entry, but to real support that can
  be pointed at, which is the exception config/strategy.md allows.
- The FOMC Dec 9 is a legitimate dated catalyst for a bank — a hike plus a
  steepening 10y-2y expands net interest margin, and strategy.md gives a Fed
  decision as a model catalyst.
**And it is still a reject, on the check that killed ITB this morning:** C **lags
XLF by -20.74% over 6m**, -10.51% 3m and -2.58% 1m, and lags SPY on every window.
XLF is +12.46% on 6m while C is -8.28%. Citi is the weakest name inside a sector
that is working, and the cheap 11.0x multiple plus improving sentiment (+4.7pp)
is what that underperformance looks like from the other side. There are also
**zero open-market insider buys** (1 sell), and the latest quarter's EPS fell
sequentially (3.15 → 2.85 on the fetched actuals). Buying the laggard of a strong
group because the multiple is low is the identical error as shorting ITB because
the macro story said so — twice today the relative-strength check has been the
thing standing between a plausible narrative and a bad trade.
→ Watchlist. If the hiking-Fed/NIM thesis is wanted, **XLF is the vehicle that is
actually working**; it was not captured because it sits near its highs with no
affordable stop and no dated catalyst of its own.

### REJECTED — SCHW — the 20-bar range is too tight to trade
Close 92.36, ATR14 2.2271 (2.41%), and a 20-bar range of only **89.755-95.28**
— about 6% end to end. A stop below the 89.755 swing low at 89.00 forces the
entry to 93.50 to clear 2.0 ATR (risk 4.50 = 2.02 ATR ✓), but the target at the
95.28 resistance is then **1.78 away → R:R 0.40**. Revisions are also
deteriorating (-5.9pp). There is no trade in a 6% range at this ATR; the floors
and the range are mutually exclusive.

**Final count unchanged: 6 candidates.** Nothing in this addendum altered the
captured set — both names were specified fully and refused, which is the outcome
the falsification pass exists to produce.

## [07:18 ET] SELF-CHECK — arithmetic recomputed from the captured file
Recomputed every ratio from `candidates.jsonl` against the fetched ATRs rather
than trusting what I wrote, since CLAUDE.md is explicit that no figure the model
writes about its own idea should be trusted. ATRs used: ARKK 3.475, TLT 0.8419,
HII 9.2642, IWM 5.7643, ADBE 8.3335, LULU 4.534.

| Sym | Dir | Conv | Kinds | R:R | Stop ATRs | Floor | Baseline | WP | Claimed edge | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ARKK | sell_short | 4 | 3 | 2.23 | 1.87 | 1.8 | 0.310 | 0.44 | +13.0pt | clears both |
| ADBE | buy | 5 | 4 | 2.00 | 2.64 | 2.0 | 0.333 | 0.40 | +6.7pt | clears both, `wait` |
| LULU | buy | 5 | 4 | 2.00 | 2.33 | 2.0 | 0.333 | 0.42 | +8.7pt | clears both |
| HII | buy | 3 | 2 | n/a | 2.27 | 2.0 | n/a | 0.55 | n/a | stop **above** entry — locked gain, not risk |
| TLT | buy | 4 | 3 | 1.14 | 1.25 | 1.8 | 0.467 | 0.30 | -16.7pt | **exit instruction — floors intentionally unmet** |
| IWM | sell_short | 4 | 3 | 0.00 | 2.43 | 1.8 | n/a | 0.35 | n/a | **exit instruction — floors intentionally unmet** |

Three notes for synthesis and the red team:
1. **Conviction equals the distinct-evidence count on every row** (3 kinds → 4,
   4 kinds → 5, 2 kinds → 3). Three rows were captured under-claimed and
   re-saved to match the rule, since conviction is a count and not a feeling.
2. **TLT and IWM are close-outs and will fail the ratio and ATR gates by
   design.** The failing numbers are the *argument* for closing. Widening either
   stop to make a gate pass would re-open the position the recommendation exists
   to close. Demotion to the watchlist is acceptable; silently "fixing" them is not.
3. **HII's stop sits above its entry**, so any R:R computed from entry-minus-stop
   is meaningless there — the quantity is locked profit, not risk. The 0.55 win
   probability is the chance of tagging 324.81 before 283.00.

No idea claims more than 20 points of edge over its break-even baseline, which is
the threshold at which the thesis has to carry a large claim.
