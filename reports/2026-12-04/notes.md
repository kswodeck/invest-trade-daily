# Research log — 2026-12-04

## [06:02 ET] PRIOR CONTEXT — the bar for today

Track record is no longer a small sample: **48 closed trades, 5 hit target
(10%), average -5.9%**. Past runs were allowed to call this noise. At n=48 it
is not noise, and three things in it are specific enough to change what I
capture today:

- **Stocks are the problem, not ETFs.** 2/34 on stocks (6%, avg -7.5%) against
  3/14 on ETFs (21%, avg -1.9%). Single-name idiosyncratic risk is where the
  losses are concentrated.
- **Long-term is 0/5, avg -16.3%.** n=9 tracked is thin, but 0-for-5 with a
  -16% average on the lane that has no stop is the worst cell in the table.
  The invalidation conditions were not doing the work a stop would have.
- **Conviction is monotonic and that is reassuring.** 2 → 0/7 (-10.1%),
  3 → 3/31 (-6.4%), 4 → 2/10 (-1.4%). The evidence-count scale is carrying real
  information. It also says plainly: conviction-2 ideas have lost money every
  single time. The floor permits them; the record says size them at the very
  bottom of the lottery-ticket band or skip them.

**19 open positions is the other constraint.** That is a lot of capital already
committed, and most of it is long defensive/value equity (PFE, KHC, CVS, XLV,
VZ, CAG, KHC, ABT) plus long duration (TLT, XLU). The correlation cap in
strategy.md is about new ideas, but the honest reading is that the book is
already one big bet on "defensives and duration re-rate". I should not add a
fourth or fifth version of that trade today.

So today's posture: manage the 19 open positions first, be stingy about new
single-name longs, and give real weight to the lanes the record has not yet
condemned — ETFs, event contracts (0 closed of 6), futures (0 closed of 2).

## [06:08 ET] MACRO — rates, and a data-source caveat up front

**Source caveat.** Yahoo is returning HTTP 429 on every index symbol this
morning (`^GSPC`, `^NDX`, `^RUT`, `^VIX`, `^DXY`, `^TNX`, futures). Finnhub
refuses indices outright ("Market data subscription required for CFD indices").
So **I have no VIX print, no index print and no futures print today** and will
not invent one — index direction below is read off SPY/QQQ/IWM/DIA, which are
ETFs and did quote cleanly. FRED also worked. Every equity/ETF quote in these
notes is a **2026-12-03 16:00 ET close** (age 842 min at fetch), which at 6am ET
is the freshest honest price, not stale data.

Rates, FRED (source: https://fred.stlouisfed.org/):
- US 10y **5.07%** (2026-12-02)
- US 2y **4.86%** (2026-12-02)
- Fed funds effective **3.89%** (2026-12-02)
- 10y−2y curve **+0.22** (2026-12-03)
- Unemployment **4.1%** (Oct 2026)

The shape of that is the single most important macro fact this morning and it
is not a friendly one. **Fed funds at 3.89% against a 10y at 5.07% is a
118bp bear steepening.** The front end has been cut; the long end has gone the
other way. That is the market pricing term premium — inflation risk, supply,
or fiscal — rather than pricing growth. It means:

- The reflexive "cuts are good for long duration" trade is wrong here, and the
  open `TLT` position (entry 80.30, now 79.87, -0.6%) is the book's direct
  expression of it. A 10y at 5.07% is a 21-year high region for this cycle.
- Rate-sensitive long equity (`XLU`, `LEN`, and the whole defensive-yield
  complex the book is loaded with) is leaning into the same headwind.

Prior session (closes 2026-12-03, source: finnhub via market_data.py):

| | last | chg |
| --- | --- | --- |
| SPY | 739.18 | +0.04% |
| QQQ | 672.16 | +0.89% |
| IWM | 276.71 | −0.09% |
| DIA | 511.73 | −0.17% |
| GLD | 342.82 | **+2.21%** |
| XLK | 167.09 | **+1.84%** |
| XLE | 62.83 | −1.27% |
| XLF | 56.60 | −1.07% |
| XLV | 182.52 | −0.72% |
| XLU | 44.65 | +0.34% |
| UUP | 30.04 | +0.27% |

Read: a **narrow** tape. Index flat, but tech +1.84% and gold +2.21% while
financials −1.07% and energy −1.27%. Gold up *with* a firm dollar and a 5.07%
10y is the unusual pair — gold rallying against both a strong dollar and high
real yields is not a rate trade, it is a debasement/term-premium trade, and it
corroborates the bear steepening rather than contradicting it.

## [06:04 ET] CALENDAR — dated catalysts inside 10 sessions

Source: finnhub earnings calendar via `market_data.py earnings --days 14`
(fetched 2026-12-04, 228 events).

**The headline is not a new idea — it is that four things already in the book
report inside the next 10 sessions:**

| Date | Sym | When | Status in book | Est EPS / Rev |
| --- | --- | --- | --- | --- |
| 12-09 | `LULU` | amc | **OPEN** (entry 106.05, now 103.14, stop 95.50) | 1.13 / $2.36B |
| 12-09 | `ADBE` | amc | **AWAITING ENTRY** @218.0, now 217.81 | 6.46 / $6.97B |
| 12-16 | `LEN` | amc | **OPEN** (entry 79.50, now 78.92, no stop) | 1.50 / $8.93B |
| 12-17 | `CAG` | amc | **OPEN** (entry 14.40, now 14.79, no stop) | 0.35 / $2.95B |

That is four of the book's live exposures resolving on a dated event within the
report's own horizon, and none of the prior runs that opened them flagged the
print. Managing these is worth more than any new name I could find today, so
they get worked first.

New-idea catalysts worth the time, same source:

- **12-09 amc `AVGO`** — est rev **$35.59B**, EPS 3.89. The largest AI-adjacent
  print of the window.
- **12-17 amc `MU`** — est rev **$63.82B**, EPS **39.39**. See the flag below.
- 12-10 amc `COST` — est rev $75.98B
- 12-14 `ORCL` — est rev $21.75B
- 12-16 amc `NKE` ($11.22B), `JBL` ($11.03B)
- 12-07 amc `TOL` ($3.55B) — homebuilder, reports **9 days before LEN** and is
  the cleanest read-through to the open LEN position
- 12-08 `AZO` bmo (EPS 35.58), `SNPS` amc, `CASY` amc
- 12-17 `ACN` ($19.58B), `KMX`, `CTAS`

**Flag on the MU estimate — do not build on it unverified.** A $63.8B quarterly
revenue and $39.39 EPS estimate for Micron is roughly 7× the ~$9B/quarter the
company ran at in 2024. That is either a genuine HBM/memory supercycle of
historic scale or a bad feed record. I am treating it as **unverified** until a
second source confirms, and will not write a number from it into a candidate
before then.

## [06:06 ET] POSITION UPDATE — LULU — opened 2026-11-25, 103.14 vs 106.05 entry, -2.0%

Data (history via nasdaq, analysts via finnhub):
- last 103.14 (2026-12-03 close), ATR14 **4.49 (4.35%)**, SMA20 106.48,
  SMA50 **102.31**, 120d range 90.38–128.86, −19.96% off high
- avg dollar volume 30d **$317M** — liquidity is a non-issue
- **Earnings 2026-12-09 AMC**, est EPS 1.13 / rev $2.36B
- Sell-side: **4.7% bullish and deteriorating** — 1 strong buy, 1 buy, 32 hold,
  6 sell, 3 strong sell. Went 2/31/5/2 in September to 2/32/6/3 now.
- Surprise record: +12.5% (Sep Q), −1.5% (Jun Q), +2.8% (Mar Q)

**Decision: cut to a third or exit outright before the Dec 9 close. Do not
carry a full position into the print.**

The arithmetic is what settles it, and it is not close:

- Levels are **locked by the repo's own rules**. Entry stays 106.05 — the
  position is filled and a filled entry is never amended. The stop stays 95.50,
  because 106.05−95.50 = 10.55 = **2.35 ATR**, and raising it toward spot is
  precisely the KRE stop-walking that `check_stop_distance` exists to refuse.
  So I can amend only the target.
- At the standing target the trade is **exactly** at its floor: +21.10 reward on
  10.55 risk = **R:R 2.00** against a 2.0 swing floor. Nothing above it.
- The break-even hit rate at 2.00 is `1/(1+2.0)` = **33.3%**. The target is
  **+23.3% above spot**; the stop is **−7.4% below**. For a 4.35%-ATR name with
  a binary print in three sessions, I do not honestly get above 33.3% on that
  distance asymmetry, and the sell-side configuration is not going to carry a
  23% re-rate. **I am writing win_probability 0.30, which is below the
  baseline — i.e. negative expectancy at the position's own numbers.**
- And the amendment that *would* be reachable fails worse: target 113
  (the Nov 18 108.93/Nov 9 114.69 swing cluster) is +6.95 on 10.55 risk =
  **R:R 0.66**.

So every honest version of LULU-as-a-swing-long fails. That is the finding, and
I am not going to nudge the probability to 0.34 to make it pass.

**Why I am still capturing it as `buy` and not `sell`.** An exit is the right
action, but `merge_report` keys a position on `(symbol, direction)`, so a `sell`
would not amend this long — it would open a **second, short LULU row** beside
it and corrupt the performance record. `sell` as an exit is reserved in
`universe.md` for a holding being closed, and the tracker cannot represent that
without double-counting. So the amendment rides on the existing `buy` row,
carries the honest sub-baseline probability, and puts the instruction in
`catalyst.action`. If 2b/2d demote it to the watchlist on expectancy, **that is
the correct outcome** and the reader still gets the sentence that matters.

Worth recording for the anchoring file: **this report was short LULU at 100.61
targeting 77 through October** (published 7× between 10-07 and 10-27), then
went long it at 106.05 targeting 127.15 on 11-25, and has re-pitched the long
5× since. A 50-point target range on one name in eight weeks is not conviction.

## [06:09 ET] ADBE — the awaiting-entry order has filled, and the setup got worse

Published 2026-12-02 as BUY @218.0. Dec 3 traded 213.375–219.03 and closed
**217.81**, so the 218 level printed — treat it as filled even though
`prior_context` still lists it as awaiting entry.

Data: ATR14 **8.50 (3.9%)**, SMA20 **232.00**, SMA50 **239.94**, 120d range
190.12–294.53, **−26.05% off high**, avg dollar volume $867M.

Against it, three independent reads, all negative:

- **Relative strength is the worst thing here.** ADBE 3m **−23.78%** against
  XLK −10.15% and SPY −4.40% → **−19.38% vs XLK**. 1m −11.51% vs XLK −5.34%.
  This is the "catching something falling relative to everything around it"
  that `strategy.md` names explicitly, and the gap is widening, not closing.
- **Revisions deteriorating**: 33.3% bullish, **−5.8pts** in a month. The
  Sep→Dec drift is 7/11/23/5/0 → 7/8/23/6/1, i.e. buys converting to holds and
  a first strong-sell appearing.
- **Insiders are net sellers, not buyers.** One open-market purchase in six
  months — Ricks David A, 10,000 sh @ 194.51 on 2026-06-25, $1.95M — against
  **13 sells worth $31.45M**, net **−$29.5M**. One buyer is not the cluster
  that makes a de-rating credible, and it was 5 months and 24 points ago.

The one genuinely attractive fact is the multiple. Trailing four quarters of
actual EPS are 6.13 + 5.96 + 6.06 + 5.50 = **23.65**, so 217.81 is **9.2×
trailing**; on the 6.46 Dec-quarter estimate annualised it is **~8.4× forward**.
For a franchise of this quality that is a genuine valuation anchor.

But the EPS surprise record says the print is not the place to collect it:
−1.26%, +0.36%, +1.17%, −0.04%. **ADBE does not beat on EPS; it moves on
guidance**, and guidance is exactly where the AI-disruption question gets
answered. Buying a name 26% off its high, making new closing lows on rising
volume, three sessions before that, is the pattern behind this report's 6%
single-name hit rate.

**Decision: do not add, and do not re-pitch as a fresh buy. Wait for the
print.** `strategy.md` endorses this directly — the right action is sometimes to
wait, with the condition named. Condition: let Dec 9 clear, then buy the
reaction only if FY27 revenue guidance is not cut. If the 218 fill is already
held, keep it small and put a stop under the 190.12 range low; do not average
down into the event. Captured below with `wait: true`.

## [06:10 ET] MU — the MU estimate is REAL, and it is the most interesting thing on the tape

Resolving the flag from the calendar section. **The $63.8B/$39.39 feed estimate
is not a bad record** — it is slightly above the company's own guidance, which I
verified independently:

- Micron guided fiscal Q1 2027 revenue **$61.5B ± $1.5B** and adjusted EPS
  **$38.15 ± $1.00**, against a $36.02 consensus
- Gross margin guided **~86.25%**, versus 87.0% in Q4
- Q4 2026 was a record **$54.23B, +379% Y/Y**, beating by $2.72B
- **"Vast majority" of calendar-2027 HBM bit supply already contracted** at
  significantly higher Y/Y pricing
- **>75% of fiscal-2027 shipments under customer allocation or contract**
- Management guides **sequential revenue growth in every quarter of FY2027**,
  and says **Q1 is the gross-margin floor for the year**

Sources: https://www.kucoin.com/news/flash/micron-forecasts-61-5-billion-revenue-for-fiscal-q1-2027
and https://seekingalpha.com/pr/20670174 (Q4 FY26 release).

An 86% gross margin in memory is without precedent — the business historically
runs 20–40%. So this is the most extreme memory cycle ever recorded, and the
whole question is whether it is priced as such.

Price: last **761.10**, ATR14 **67.04 — 8.81% a day**, SMA20 705.14,
SMA50 **862.36**, 120d range **548.13–1255.00**, −39.35% off high, +38.85% off
the low set on 2026-11-25. Avg dollar volume **$26.5B**, so size is never an
issue.

The striking number: at $38.15 for the December quarter and guided sequential
growth, FY2027 EPS lands somewhere near **$160–180**, which puts 761 at roughly
**4.3–4.8× forward earnings**. The market is not disputing the guidance — the
guidance was public from late September and the stock still fell from 1255 to
548. It is saying *these are peak earnings*. That is the trade, in both
directions, and it is why this needs more work before I capture it.

## [06:13 ET] MU — CORRECTION to the block above, after reading the actual release

I fetched the Q4 FY26 release itself (https://seekingalpha.com/pr/20670174)
rather than relying on the search summaries, and **two of the facts I wrote
above are not in it.** Correcting rather than leaving them standing:

**Confirmed verbatim from the release** (quarter ended 2026-09-03):
- Q4 FY26 revenue **$54.23B** (vs $41.46B prior quarter, $11.32B a year earlier)
- Q4 FY26 diluted EPS **$32.87 GAAP / $33.42 non-GAAP**
- Q4 FY26 net income **$37.70B GAAP / $38.40B non-GAAP**
- Q4 FY26 **operating cash flow $43.97B**
- Q1 FY27 guidance: revenue **"$61.5 billion ± $1.5 billion"**, non-GAAP gross
  margin **"Approximately 86.25%"**, non-GAAP diluted EPS **"$38.15 ± $1.00"**,
  non-GAAP opex ~$2.06B

**NOT in the release, and therefore withdrawn as verified facts:**
- ~~"vast majority of calendar-2027 HBM bit supply contracted"~~ — no statement
- ~~">75% of fiscal-2027 shipments under allocation or contract"~~ — no figure
- ~~"sequential revenue growth every quarter of FY2027" / "Q1 is the
  gross-margin floor"~~ — no such statement

Those three came from secondary write-ups of the earnings call, not from the
release, and I have not read the transcript. They may well be accurate call
commentary, but **I am not building a thesis on them and they do not go in a
candidate.** The strongest *primary* language on contracting is CEO Sanjay
Mehrotra's "our Strategic Customer Agreements provide added confidence in the
durability of Micron's financial performance" — qualitative, unquantified.

This matters, because the "contracted supply de-risks FY27" leg was the main
thing separating this from an ordinary memory-cycle top. Without it the bull
case narrows to: guidance already public, a **$43.97B single-quarter operating
cash flow**, and a 4–5× forward multiple.

## [06:14 ET] MU — the bear case, which is specific and dated

Sources: https://www.kucoin.com/news/flash/micron-stock-drops-10-amid-nand-oversupply-warnings-from-trendforce,
https://adalytica.com/news/micron-target-cut-memory-oversupply-9c5e9ea0,
https://247wallst.com/investing/2026/11/20/micron-stock-plunges-13-as-barrons-calls-memory-stocks-agonizingly-cheap-western-digital-sandisk-and-seagate-sink-in-ai-chip-selloff/,
https://www.trefis.com/stock/mu/articles/623345/what-sent-micron-stock-lower/2026-11-06

- **TrendForce: NAND tips into oversupply in 2027** — note the year. My own
  search query assumed 2028 and was wrong; no source supports 2028.
- **Spot NAND already −20%+** as distributors liquidate inventory.
- **BNP Paribas cut to Neutral and halved its price target**, arguing memory
  supply could match demand by **mid-2027**, earlier than previously thought.
- Chinese cloud providers reportedly cut 2027 memory orders.
- Down ~50% from the June record close at the late-November trough.
- Trefis: the Nov 20 −13% had **no company announcement or filing behind it** —
  it was positioning, not news.

Against that: Dell's COO says no sign of enterprise NAND or server DRAM prices
falling; JPMorgan puts memory supply fulfilment at only **60–70%**.

**The two sides are not talking about the same product.** The bear case is
specifically NAND spot and an aggregate supply/demand crossover by mid-2027.
The bull case is HBM/DRAM contracted pricing. That is a real, unresolved
question about mix — and critically, **Dec 17 will not settle it**, because the
quarter being reported is already guided. So the print is a confirmation event
for the December quarter and an opinion event for 2027.

## [06:16 ET] REJECTED — MU — no directional position, and the reason is the sell-side, not the valuation

Positioning, which is what settled it:

- **Analysts are 91.2% bullish: 18 strong buy, 34 buy, 5 hold, 0 sell, 0 strong
  sell.** Barely changed in four months (−0.2pts).
- **Zero open-market insider buys in six months**, against 122 sells totalling
  $167.4M (net −$167M). Sales at a company whose stock 10×'d are mostly
  comp-driven and weak evidence — but the *absence* of a single purchase after a
  50% drawdown is still notable.
- Relative strength: MU 3m −20.57% vs SPY −4.40%, but vs **SMH only −5.47%**,
  and +1.66% over 6m. **The weakness is sector-wide, not MU-specific** — which
  is the opposite of ADBE, where the deficit was against its own sector.

**A 91.2%-bullish sell-side on a stock down ~50% from its high is the wrong way
round, and it is why I am not buying this.** It means the downgrades are ahead
of the position, not behind it. BNP Paribas has cut to Neutral and halved its
target; the other 52 bullish ratings have not moved yet. Being early into a
consensus long that is only beginning to break is not a contrarian trade — it is
the crowded side.

The cheapness is real but it is cheapness **on peak earnings**, and I worked the
sensitivity rather than asserting it: at the guided $61.5B/quarter run-rate
($246B annualised), even a brutal compression of gross margin from 86% to 50%
leaves roughly $80/share of EPS, i.e. ~9.5× at 761. That is the bull's best
argument and it is a good one. But the bear case is not margin compression, it
is **revenue** compression — in the 2023 bust Micron's revenue roughly halved
and the company posted losses. Halve $246B and take GM to 25% and you are near
break-even. The stock at 761, between a 548 low and a 1255 high, is pricing
somewhere in the middle of exactly that range, which is a fair price for a
genuinely unresolved question rather than a mispricing.

Three further reasons not to force it:

1. **Dec 17 cannot settle the debate.** The December quarter is already guided
   to the dollar. The print is a confirmation event for a known quarter and an
   opinion event for 2027 — and the bear thesis (TrendForce NAND oversupply in
   2027, BNP's mid-2027 crossover) is dated to a period management will only
   talk around.
2. **8.81% daily ATR.** An honest 2.0-ATR swing stop is 134 points — a 17.6%
   stop. Any position small enough to survive that is too small to matter, and
   any position large enough to matter cannot survive it.
3. **It has already bounced 38.85% off the 548.13 low in six sessions.** The
   good entry was 548 on Nov 25. Buying the seventh day of a 39% bounce into a
   print is chasing.

Nor is it a short: 4–5× forward earnings and a demonstrated ability to add 39%
in six sessions make the squeeze risk unbounded. **The correct position is
none.** Watchlist condition if synthesis wants one: revisit on a retest of the
690–705 volume shelf (Nov 18–23 traded 687–720 repeatedly) *after* Dec 17, and
only once the sell-side has actually de-rated — a bullish share under ~70%
would mean the downgrade cycle had happened rather than being pending.

## [06:22 ET] MACRO — THE FINDING OF THE DAY: the Fed is expected to HIKE on Dec 9

Verified against the Federal Reserve's own calendar
(https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm):

- **December 2026 FOMC is December 8–9**, decision Dec 9 ~14:00 ET
- It is a **Summary of Economic Projections meeting** — there is a **dot plot**
- The prior meeting was Oct 27–28 (minutes released Nov 18)

And the pricing, which is the part that matters:

- **Kalshi: ~95% for a 25bp HIKE**, ~5% for >25bp, ~2% for a cut of any size
- **Fed funds futures (Dec 3): 96% for a 25bp hike**, 4% for >25bp
- Target range currently **3.75–4.00%** after the Fed held on Oct 28
- The trend in hike odds: 79% (Nov 3) → 99% (Nov 26) → 96% (Dec 3)

Sources: https://kalshi.com/economics/fed-rate-odds,
https://www.frenzycap.com/fedwatch/2026-12-09,
https://predictionmarketspicks.com/articles/fed-rate-december-2026-odds-half-point-hike-dot-plot-kalshi-polymarket-futures

**I had the regime backwards at 06:08 and so does the book.** My macro block
read fed funds 3.89% against a 10y of 5.07% as "the front end has been cut and
the long end went the other way." That is wrong. The front end has **not** been
cut — the Fed held in October and is 95% priced to **hike** next Wednesday. The
10y at 5.07% is not an isolated term-premium move; it is the long end tracking a
central bank that is still tightening. Gold +2.21% alongside it is the
inflation-hedge leg of the same trade, which is why gold can rise with a firm
dollar and high nominal yields.

**This is a direct, dated problem for the open book, and it is the single most
useful thing this run can tell the reader.** The positions are collectively a
bet on falling rates, one business week before a 95%-probability hike delivered
with a fresh dot plot:

| Position | Side | How the hike hits it |
| --- | --- | --- |
| `TLT` | BUY 80.30 (now 79.87) | **Direct.** Long 20y duration into a hike. The thesis is the opposite of the event. |
| `XLU` | BUY 43.30 (now 44.65) | Utilities are a bond proxy; the discount rate rises. |
| `LEN` | BUY 79.50 (now 78.92) | Homebuilder. Mortgage rates track the 10y, already 5.07%. |
| `VZ` `PFE` `KHC` `CAG` | BUY | Bond-proxy defensives held for yield. |

That is not a diversified book — it is one macro bet expressed eight ways,
against a catalyst that is 95% priced and three sessions away. The correlation
cap in `strategy.md` says no more than 3 ideas on one driver; the live book is
well past that, and nothing I add today should make it worse.

**Dec 9 is also absurdly crowded for a second reason.** On that one day:
FOMC decision + dot plot at 14:00 ET, then **AVGO, ADBE and LULU all report
after the close**. Two of those three (ADBE, LULU) are already book exposures.
Whatever else is true, the report should not be adding a fourth Dec-9 exposure.

**No new Fed event-contract bet.** I could not get a live quote — the Kalshi
public API returned `null` for every bid/ask/last on all five
`KXFEDDECISION-26DEC-*` legs (status active, no quotes), so **I will not write
an entry price for one**. And on the secondary pricing above there is no edge to
claim: buying "hike 25bp" at ~95c pays 5% for five days against a 4-5% chance
of total loss, which is roughly fair, and I have no defensible basis for saying
a >25bp hike is worth more than the ~4-5c it trades at. The two legs already
awaiting entry from prior runs (`H0` hold @10c, `H26` >25bp @5c) should be read
accordingly: **`H0` is now badly offside** — the market puts a hold at 2-5%
against the 10c the order was placed at — and `H26` at 5c is about fair.

## [06:15 ET] NOTE ON TIMESTAMPS

The ET times on the blocks above drifted ahead of the wall clock (I was
estimating rather than reading `date`). The run actually started 06:01 ET and
the Fed block above was written at 06:13:53 ET. Blocks from here carry real
`date` output. Nothing in the findings changes; recording it so the log is not
quietly wrong about its own chronology.

## [06:15 ET] POSITION UPDATE — TLT — opened 2026-11-04, 79.87 vs 80.30 entry, -0.6%

Levels: ATR14 **0.79 (0.99%)**, SMA20 **80.77**, SMA50 **80.04**, 120d range
76.43–87.79, −9.02% off high, avg dollar volume $3.06B.

The existing structure is mechanically sound — this is not a validation
failure. Stop 78.60 is 1.70 off the 80.30 entry = **2.15 ATR** against an 1.8
ETF floor; R:R is (84.30−80.30)/1.70 = **2.35**. Both pass.

**It fails on the thesis, which is the part that matters.** This is a long
20-year duration position three sessions before a hike the market prices at
95-96%, delivered with a dot plot. The 10y is already 5.07%. And the tape
agrees: 79.87 is **below both the SMA20 (80.77) and the SMA50 (80.04)**.

For the 84.30 target to print, the 10y has to fall materially while the Fed is
tightening. The break-even hit rate at R:R 2.35 is `1/(1+2.35)` = **29.9%**, and
I put the real probability near **0.20**. That is decisively negative
expectancy.

**Decision: close the TLT long. Do not wait for the 78.60 stop.** Captured as a
`buy` amendment for the same merge reason as LULU — a `sell` would open a
concurrent short row against the live long. The instruction is in
`catalyst.action`; the sub-baseline win probability is the honest number and
should get it demoted off the actionable list.

Note the whipsaw for the anchoring record: this report published **TLT `sell`**
(entry 81.87, target 78.30) four times in September, then went **long** TLT on
2026-11-04, and has re-pitched the long 5× in the last ten days. The September
short was the correct side of the trade that is now being re-learned.

## [06:15 ET] POSITION UPDATE — XLU — opened 2026-11-02, 44.65 vs 43.30 entry, +2.8% — HOLD

Levels: ATR14 **0.57 (1.28%)**, SMA20 **43.65**, SMA50 **42.39**, range
39.03–46.625, −4.24% off high, avg dollar volume $1.07B.

Structure passes and so does the thesis, which is why this one is a hold rather
than a cut: stop 41.80 is 1.50 off entry = **2.63 ATR** (1.8 ETF floor);
R:R (46.60−43.30)/1.50 = **2.20**. Target 46.60 sits just under the 46.625
range high — a real level, not a round number.

**XLU is the one rate-sensitive position I am not recommending out of**, and the
distinction is worth stating because it looks inconsistent with the TLT call.
Utilities are a bond proxy, so the hike is a headwind — but XLU also has an
idiosyncratic demand driver that TLT does not have at all: datacenter power
load. The tape is pricing that difference rather than ignoring it. XLU closed
**+0.34% on a day when XLF fell 1.07% and XLE fell 1.27%**, it is **above both
moving averages** with the SMA50 rising, and it is the only rate-sensitive
holding in the book that is actually making money.

**Decision: hold as-is, no amendment.** Specifically I am **not** raising the
stop, even though 44.65 against a 41.80 stop leaves 5.0 ATR of open profit
unprotected. `check_stop_distance` measures stop distance from **entry**, so
tightening toward break-even would read as a sub-floor stop and fail — the
same arithmetic that correctly forbids walking a stop in to flatter a ratio
also prevents protecting a winner's gains. I am flagging that as a real tension
in the machinery rather than working around it, and leaving the position alone.

## [06:19 ET] SOURCE FAILURE — no event contracts today, at all

I probed the Kalshi public API directly rather than trusting the one failed
call: `GET /trade-api/v2/markets?status=open&limit=200` returned **200 open
markets and 0 with any price** — every `yes_bid`, `yes_ask`, `last_price`,
`volume` and `open_interest` is `null`, on every market, not just the Fed legs.

So **the event-contract lane is unavailable this run and produces zero
candidates.** Prices are implied probabilities and the entire thesis form
requires stating the market's number against mine; without a quote there is no
candidate to make, and inventing an entry in cents would be exactly the
fabrication the rules forbid. This needs to reach `data_quality_notes`.

Separately, `market_data.py events "Fed"` is close to useless as a search: it
returned six Kalshi multi-leg sports parlays because they contain the player
name **"Federico"**. Querying the `KXFEDDECISION` series ticker directly is the
reliable path and is how I found the FOMC date and leg structure.

## [06:19 ET] MACRO — CORRECTION: gold is not rallying, it is bouncing in a downtrend

My 06:08 block called gold's +2.21% "a debasement/term-premium trade." With the
120-day history in front of me that reading does not survive:

- GLD **342.82**, ATR14 8.15 (2.38%), SMA20 **346.92**, SMA50 **364.73**,
  range **313.96–429.42**, **−20.17% off its high**
- It is **below both moving averages**, and the 313.96 low was set on 2026-11-25
- The +2.21% day came on 14.3M shares against a ~9M recent norm — a real bounce,
  but one day, from 20% down, with the SMA50 22 points overhead

And crypto says the same thing, louder (coingecko, fetched 06:18 ET):

- **Bitcoin $51,219, −3.18% in 24h**, market cap $1.03T
- Ethereum $1,566.93, +3.05%; Solana $67.01, +4.07%

**The honest regime read is a tightening-driven liquidation of everything
long-duration and hard-asset, not a debasement trade.** Gold −20% off its high,
bitcoin at $51k, SPY −4.4% / XLK −10.15% / SMH −15.1% over three months, all
while the Fed is 95% priced to hike again. Hard assets and crypto are being
sold *with* equities because the common factor is the discount rate, not because
anyone is hedging currency debasement. Tuesday's narrow +1.84% XLK day is a
bounce inside that, not a change of regime.

Two stale orders in the book follow directly from this, and both are the same
mistake:

- **`/MBTZ6` SHORT @ 74,075 (published 2026-11-09) never filled, and bitcoin is
  now $51,219** — 30.9% *below* the entry. The short was right by 31% and
  collected nothing, because the entry was set above the market and required a
  rally to fill. (Also note `Z6` is the December contract and is now inside its
  final weeks — not something to re-pitch without saying so.)
- **`GLD` SELL @ 406.77 (published 2026-10-25) never filled, and GLD is now
  342.82** — 18.6% below the entry, another 16% move collected in full by
  nobody. That order should be cancelled, not carried: it is 18.6% above market
  and the thesis that justified it has already played out.

This is the `strategy.md` entry-style problem showing up on the short side, and
it is worse there than for longs: a short entry placed above the market only
fills on a rally, so it systematically misses the declines it correctly
predicted. Two of this book's best macro calls in six weeks — short bitcoin at
74k, short gold at 406 — were both *correct by more than 15%* and both earned
nothing.

## [06:21 ET] SOURCE FAILURE — no futures prices either, so two whole lanes are shut

Tested every relevant contract explicitly rather than inferring from the macro
call: `ES=F`, `MES=F`, `M6E=F`, `GC=F`, `MGC=F`, `MBT=F` — **all six fail**, the
last fallback reporting "no api key" after yahoo 429s, finnhub refuses
index/futures, and stooq 404s.

**Consequence: there can be no futures candidates today, and no event-contract
candidates.** Both of the lanes `universe.md` says to *prefer* are unpriceable,
and I will not write an entry for a contract whose price I could not fetch. In
particular the substitution table cannot be honoured today: `/MES` over SPY,
`/MBT` over BTC, `/MGC` over GLD, `/M6E` for a dollar view are all unavailable,
so **today's report is necessarily equity-and-ETF only**. That is a data
limitation, not a view about which instruments are best, and it belongs in
`data_quality_notes` rather than being passed over in silence.

It also means a bearish crypto view is untradeable today: Robinhood Crypto
cannot short, and the futures route that would express it is unpriceable.

## [06:22 ET] REJECTED — UUP — the best-evidenced thesis of the day, and I still cannot trade it

This is the one I most wanted to publish, so the reasoning is worth writing out.

**The thesis is strong and sourced.** The dollar is the clean expression of the
verified Fed finding, and the mechanism is quantified rather than asserted:

- **DXY is at a 21-month high** (highest since March 2025), pushed by rising
  Treasury yields and bets on further Fed hikes — https://fxstreet.com/news/us-dollar-index-dxy-hits-fresh-21-month-top-as-bulls-look-to-extend-gains-above-10500-202612030457
- **Money markets price 81bp of cumulative Fed tightening by June 2027 against
  57bp for the ECB** — a 24bp relative differential, and the ECB's chief
  economist is citing rising bond yields as a reason not to hurry — https://in.investing.com/news/stock-market-news/global-currency-divergence-banxico-boj-and-ecb-chart-independent-paths-from-the-fed-93CH-5611527
- UUP's own tape is the cleanest trend on my screen: **28.92 on Nov 5 to 30.04
  on Dec 3 without a meaningful pullback**, closing *at* the day's high on each
  of the last four sessions, and sitting at the top of its 120-day range
  (27.87–30.04, 0.0% off high) above a rising SMA20 29.54 and SMA50 29.18.
- It would also be a **breakout** entry, which is the entry style this report
  has almost never used — 31 pullback entries against 1 breakout in month one.

**And it fails the risk rules anyway. The arithmetic:**

- ATR14 is **0.11, i.e. 0.38% a day** — this is a currency ETF.
- The only honest stop is below the Nov 30–Dec 1 breakout shelf (29.82–29.88),
  so 29.78. From a 30.10 breakout entry that is 0.32 of risk = **2.91 ATR**,
  comfortably clear of the 1.8 ETF floor. Good so far.
- R:R 2.0 then demands a target of **30.74**, which is **+2.33% from spot** and
  implies **DXY ≈ 107.4**.
- But the only forecast I have puts DXY at **102–106 through end-2026**, and says
  explicitly that above ~106 requires the Fed to signal *more than one* further
  hike while the ECB stands still — https://cambridgecurrencies.com/usd-forecast-2026/
- The reachable target, 30.50 (+1.53%, DXY ≈ 106.6, at the top of that band),
  gives R:R **1.25**. That fails the 2.0 swing floor.
- And the 24bp relative-tightening differential does not by itself justify a 4%
  currency move; historically that size of differential shift is worth 1–2%.

So the only way to publish UUP is to set the target where the floor needs it
rather than where the evidence puts it. `strategy.md`: "If a target only works
by being optimistic, the idea failed the test." **It failed the test.** The
instrument that would fix this is `/M6E` — leverage makes a 1.5% currency move
a real return — and per the block above I cannot price it today.

Rejected, with the thesis recorded so a future run with working futures data can
pick it up. Watchlist condition: a UUP close above 30.04 *plus* a dot plot on
Dec 9 showing a terminal rate above the current market path.

## [06:25 ET] MECHANISM NOTE — a trailing stop is unrepresentable in this schema

Hit this three times now (XLU, HII, and it applies equally to KHC +11.1%,
UNP +5.2%, CVS +5.2%), so it is worth stating once properly rather than
re-deriving it per position.

For a `buy`, `check_direction` requires the stop to be **below the entry**, and
`check_stop_distance` measures the stop's distance **from the entry** against
the ATR floor. Both are correct rules at publication time. Together they mean:

- On HII, +18.7% from a 262.00 entry, **any stop that would protect the gain is
  above the entry and therefore fails `direction_consistency` outright.** A stop
  at 290 — a perfectly sensible trail under the SMA20 at 299.34 — is
  unpublishable.
- On XLU, +2.8%, a stop raised toward break-even collapses the from-entry ATR
  distance and fails `check_stop_distance` as a sub-floor stop, which is the
  same arithmetic that correctly refuses the KRE stop-walking.

So the schema can express "where this thesis is wrong" but not "where I would
now protect profit", and the two diverge as soon as a position works. The
consequence for today's report is that **every winning position is published
with its original, now-distant stop**, and the open profit is genuinely
unprotected in the record even where the sensible management action is a trail.

I am not working around it — inventing a second stop field or quietly moving
entries would corrupt the performance record, and "a filled position can have
its exits amended but never its entry" is the rule that keeps the tracker
honest. Flagging it as a real gap for whoever next touches
`validate_report.py`: the fix is a separate `trail_stop` that grades as an exit
rather than overloading `stop`.

## [06:25 ET] POSITION UPDATE — ABT — opened 2026-10-16, 102.11 vs 103.00 entry, -0.9% — HOLD, do not add

ABT closed **−3.74% on 2026-12-03**, the largest single-day move in the book, so
it needed explaining rather than noting. Levels: ATR14 2.95 (2.89%),
SMA20 **106.86**, SMA50 **104.32**, range 87.21–117.34, −12.98% off high,
avg dollar volume $811M. It is now **below both moving averages**.

What I found, **with an honest dating caveat**: recent coverage attributes an
Abbott selloff to a **cut in full-year adjusted EPS guidance from $5.55–5.80 to
$5.38–5.58**, tied to the **$21B Exact Sciences acquisition**, with the stock
down ~26% over five months and CEO Robert Ford calling the reaction "a little
bit of an overreaction" on CNBC. Source: https://finance.yahoo.com/news/abbott-laboratories-abt-drops-lower-150101663.html

**I could not date that guidance cut, and it matters.** The piece is undated and
I found no coverage specific to Dec 3. If the cut predates 2026-10-16 then the
position was opened in full knowledge of it and the 117.34 target is a
considered judgement; if it postdates it, the target is a pre-cut high and the
thesis has materially changed. **I am not going to assume which, so I am not
amending the levels on a fact I cannot place in time.** Flagging it for the red
team as the single most useful thing to verify on this name.

The arithmetic as it stands, measured from spot rather than entry, because the
position is slightly underwater: reward to 117.34 is 15.23, risk to 96.80 is
5.31, so **2.87:1 from here** against a 25.8% break-even. I put the real
probability at **0.29** — a thin positive edge. The 6.20 stop distance from
entry is 2.10 ATR, clearing the 2.0 floor.

**Decision: hold, do not add.** At the $5.48 guidance midpoint, 102.11 is 18.6×
earnings, which is not cheap enough to average down into a guidance cut, and
117.34 would be 21.4×.

## [06:26 ET] POSITION UPDATE — IWM — opened 2026-11-18, 276.71 vs 270.50 short entry, -2.4% — HOLD, reduced

The one position in the book that is **correctly aligned** with the Fed finding:
short the Russell 2000, the most rate-sensitive equity cohort, into a
95%-priced hike. Thesis intact and I want to say so plainly, because every other
macro-exposed position in the book is on the wrong side.

Levels: ATR14 5.64 (2.04%), SMA20 272.90, SMA50 276.21, range 256.32–305.18,
avg dollar volume $7.02B.

**The structure is the problem, not the thesis.** The 284.50 stop is 14.00 off
the 270.50 entry = 2.48 ATR, which passes the 1.8 ETF floor — but measured from
today's 276.71 the stop is only **2.8% away** while the 238.69 target is
**13.7% away**, and 238.69 sits **6.9% below the 120-day range low of 256.32**.
IWM is above its SMA20 and marginally above its SMA50, so the short is offside
on trend.

I checked whether a less ambitious target fixes it and it does not: pulling the
target up to the 256.50 range low gives R:R **1.00** from entry, failing the 2.0
floor outright. **The 2.0 floor is what forces the sub-range-low target** — the
only structures available are "aggressive target" or "does not publish", which
is worth noting as a case where the floor pushes toward optimism rather than
away from it.

Honest win probability **0.25** against a 30.6% break-even at R:R 2.27 — below
baseline, driven entirely by the near stop. **Decision: hold at reduced size,
expect resolution within days either way, and do not add.** `requires_margin`
is true; `/M2K` would be the better vehicle per `universe.md` and is
unpriceable today.

## [06:30 ET] SYSTEMATIC FINDING — the reward-to-risk floor is being cleared by walking the TARGET out

`CLAUDE.md` documents two ways the 2.0 floor has been gamed: nudging targets up
to just clear it (the 2.04–2.33 cluster), and walking the stop in (KRE, 2.19 →
4.07 at an unchanged entry). Checking AAPL's 393 target against its 360.83
120-day high made me wonder whether there is a third, so I measured **every**
open long target against that symbol's fetched 120-day range high:

| Sym | Target | 120d high | Target vs high |
| --- | --- | --- | --- |
| `PFE` | 42.00 | 31.44 | **+33.6%** |
| `CAG` | 19.48 | 16.73 | **+16.4%** |
| `LEN` | 108.50 | 96.03 | **+13.0%** |
| `AAPL` | 393.00 | 360.83 | **+8.9%** |
| `XLV` | 201.00 | 192.32 | **+4.5%** |
| `KHC` | 28.09 | 28.09 | +0.0% |
| `UNP` | 315.99 | 315.99 | +0.0% |
| `ABT` | 117.34 | 117.34 | +0.0% |
| `VZ` | 51.00 | 51.66 | −1.3% |
| `LULU` | 127.15 | 128.86 | −1.3% |
| `RTX` | 226.50 | 226.88 | −0.2% |
| `XLU` | 46.60 | 46.62 | −0.1% |
| `HII` | 324.81 | 334.53 | −2.9% |
| `TLT` | 84.30 | 87.79 | −4.0% |
| `OXY` | 62.00 | 64.95 | −4.5% |
| `CVS` | 101.50 | 110.68 | −8.3% |
| `DKS` | 175.50 | 244.38 | −28.2% |
| `HUN` | 10.82 | 16.09 | −32.7% |

**5 of 18 open long targets sit above a price the instrument has not traded at
in 120 days**, and the stop column is where it gets serious: **`PFE` and `CAG`
carry no stop at all** alongside targets 34% and 16% above their ranges. `LEN`
was the third and I have already fixed it above.

This is a third way to clear the floor, and the ratio cannot detect it, because
R:R is arithmetic on three numbers and says nothing about whether the target is
a *place the price has been*. Walking the target out is also strictly worse than
walking the stop in: a tightened stop at least fails
`check_stop_distance`, whereas an inflated target passes every mechanical check
in `validate_report.py` while quietly making the ratio fiction.

The counter-case is real and I am not claiming all five are wrong — a genuine
long-term re-rating *should* target above a recent range, and `HUN` (−32.7%) and
`DKS` (−28.2%) show plenty of conservative targets too. But a target above the
range needs a **valuation anchor** carrying it, which is exactly what
`long_term` requires and exactly where this report is 0/5 with a −16.3%
average.

**Suggested check for `validate_report.py`**, in the spirit of the existing
ones: flag any target more than ~5% above the fetched 120-day high that is not
accompanied by a `valuation_anchor` evidence entry and a stated
`bear_case_price`. That would have caught PFE, CAG, LEN and AAPL this morning.

## [06:35 ET] SELF-CHECK — recomputed every candidate from fetched data

Ran an independent recomputation of all 11 captured candidates: reward-to-risk
from `entry`/`target`/`stop`-or-`bear_case_price`, stop distance in ATRs against
the asset-class floor, and `win_probability` against the `1/(1+R:R)` baseline.

**Every claimed `risk_reward` matches the recomputation exactly** — no
arithmetic errors to report. The flags that did come up are all deliberate, and
synthesis should treat them as findings rather than defects:

| Sym | Flag | Deliberate? |
| --- | --- | --- |
| `ADBE` | R:R 1.89, below the 2.0 floor | **Yes** — the recommendation is explicitly to WAIT, not to buy |
| `PFE` | R:R 2.36, below the 2.5 floor | **Yes** — honest bear case; 21.84 would have made the floor and I refused to use it |
| `HII` | +43pts of claimed edge | **Yes** — position is +18.7%, so the from-entry baseline does not describe it; explained in `key_risk` |
| `CAG` `PFE` `AAPL` | target above the 120-day high | **Yes** — the systematic finding above; CAG and PFE now carry valuation anchors, AAPL is flagged as unsupported |
| 7 candidates | `win_probability` ≤ baseline | **Yes** — see below |

**On the seven sub-baseline probabilities** (LULU, ADBE, TLT, LEN, ABT, IWM,
AAPL): this is the single most important thing for synthesis to read correctly.
I did not accidentally publish seven negative-expectancy ideas. **I was asked to
manage 19 open positions one business week before a 95%-priced rate hike that
most of them are on the wrong side of, and the honest probabilities say most of
them no longer clear the bar.** Every one of those numbers is the figure I
actually believe, chosen over the figure that would have passed — and in several
cases the passing figure was 2-4 points away.

If 2b/2d demote most of them to the watchlist, **that is the correct output**,
and the report should say plainly that it happened and why: the actionable list
today is short because the book is positioned against the calendar, not because
research came up empty.

One reconciliation to flag rather than paper over. For `ABT` my notes called the
edge "thin positive" and the validator will likely call it negative. Both are
right: the position sits 0.9% below entry, so R:R from **entry** is 2.31
(baseline 30.2%) while R:R from **spot** is 2.87 (baseline 25.8%), and my 0.29
estimate falls between them. I have left the number at 0.29 rather than moving
it to suit whichever reference is used.

## [06:36 ET] CORRELATION CHECK — what today actually adds

`strategy.md` caps ideas on one driver at 3. Counting only **new risk**:

- **New capital committed today: one idea, `TBF`.** Everything else is an
  amendment to something already open, and three of them (`TLT` size 0, `LULU`
  cut to a third, `IWM` cut) *reduce* exposure.
- Rate-driven items are `TBF` (new), `TLT` (exit), `LEN` (reduce), `XLU` (hold),
  `IWM` (hold, reduce). Only one adds risk, and it adds it on the **opposite
  side** to the book's existing rate exposure, so it lowers rather than raises
  the aggregate bet.
- **Dec 9 is the concentration to watch**: FOMC + dot plot at 14:00, then AVGO,
  ADBE and LULU reporting after the close. Two of those three are book
  exposures, and `TBF`'s catalyst is the same afternoon. I deliberately did not
  add a fourth Dec-9 name — `AVGO` was the obvious candidate and I left it
  alone for that reason, noted below.

## [06:36 ET] REJECTED — AVGO — good setup, wrong day

Last 344.08, ATR14 **19.55 (5.68%)**, SMA20 327.59, SMA50 338.07, range
278.00–432.73, −20.49% off high, avg dollar volume **$10.0B**. Earnings
**2026-12-09 amc**, est rev $35.59B / EPS 3.89 — the largest print of the window.

Genuinely attractive: above both moving averages with the SMA20 rising, 20% off
its high, and deep liquidity. A 2.0-ATR stop at ~305 with a target near 422
(inside the 432.73 range high) would structure at roughly R:R 2.0 honestly.

Rejected on two grounds, neither of which is about the company: it would be a
**fourth exposure to Dec 9**, a day that already carries the FOMC plus two book
positions reporting; and a 5.68%-ATR name bought three sessions before its own
print on the same afternoon as a dot plot is two binary events stacked on one
position. Revisit after Dec 9 — the setup survives the print either way, and
buying the reaction is the better version of this trade.

## [06:37 ET] NEWS/POSITIONING — insider screen across ten December-catalyst names

Ran `market_data.py insiders` over every liquid name with a catalyst in the
window. Six-month open-market purchases against sales:

| Sym | Buys | Distinct buyers | Buy value | Sells | Net |
| --- | --- | --- | --- | --- | --- |
| **`KMX`** | **6** | **5** | $1.27M | **0** | **+$1.27M** |
| `ACN` | 3 | 2 | $3.20M | 16 | −$3.27M |
| `ORCL` | 1 | 1 | $3.48M | 14 | −$65.52M |
| `JBL` | 1 | 1 | $0.15M | 17 | −$1.62M |
| `NKE` `AZO` `SNPS` `COST` `CTAS` `TOL` | 0 | 0 | — | 2–20 | −$1.6M to −$59.6M |

**`KMX` is the only net buyer in the set, and the only name with zero sales.**
Five distinct directors is the cluster pattern the skill names as one of the few
genuinely predictive public signals, and it is why KMX is captured. Full
reasoning is in the candidate; the load-bearing caveat repeated here because it
would be easy to oversell: **every purchase was 2026-06-22 to 06-25 at
52.01–53.39, so the cluster is 5.5 months old and all five buyers are underwater
against the 50.02 close.** It remains a cluster; it is not fresh conviction.

What made it a candidate rather than a curiosity is that the insider read is
corroborated by two things that are current: **analyst revisions are improving**
(29.2% bullish, +1.2pts, the lone sell rating dropped between October and
November) — **the only improving revision direction I found anywhere this run**,
against "deteriorating" on LULU, ADBE, MU and PFE — and four consecutive
earnings beats of +56.1%, +32.4%, +46.8% and +34.5%.

`ACN` noted for a future run: 2 distinct buyers and $3.20M of purchases, the
largest buy value in the screen, with earnings Dec 17. I did not have time to
set levels on it. **Watchlist.**

## [06:38 ET] CORRECTION — I over-claimed the `primary_document` evidence kind

Reviewing my own evidence arrays before closing. On **`CAG`** and **`PFE`** I
listed a `primary_document` entry whose source is the fetched **finnhub earnings
actuals** — a data feed. `strategy.md` is explicit that the kind "counts only
when you read the filing, transcript or release — **not a story about it**", and
an API row is not a filing I read either.

So both of those are mis-kinded, and it matters arithmetically because
conviction is the count of **distinct** kinds:

- **`CAG`**: claimed 4 on kinds {valuation_anchor, primary_document,
  dated_catalyst, technical_level}. Strictly it is 3 kinds → **conviction 4 is
  still correct** (3 kinds = 4), since the earnings-beat fact folds into
  `valuation_anchor`, which was already listed separately. No change needed.
- **`PFE`**: claimed 3 on kinds {valuation_anchor, primary_document,
  positioning}. Strictly 2 kinds → **conviction 3 is still correct** (2 kinds =
  3). No change needed.

Both land on the same score by luck rather than by my getting it right, so the
scores stand but **the red team should re-kind those two entries.** The one
genuine `primary_document` in this run is the **MU** Q4 FY26 release, which I
actually fetched and read — and which is the entry that produced the correction
at 06:13, where reading the release contradicted the secondary summaries.
`ADBE`'s `valuation_anchor` and `KMX`'s evidence deliberately avoid the kind.

## [06:39 ET] NOT REACHED — coverage gaps, stated rather than glossed

Named honestly so the next run can pick them up and so nothing here reads as
having been checked when it was not:

- **Event contracts: zero coverage.** Kalshi returned no prices on any of 200
  open markets. Structural, not a choice.
- **Futures: zero coverage.** All six test contracts failed. `/MES`, `/MBT`,
  `/MGC`, `/M6E`, `/M2K` all unpriceable, so every `universe.md` substitution
  was unavailable and the dollar thesis died on it.
- **No VIX, no index levels, no futures levels** — Yahoo 429 throughout, finnhub
  refuses indices. Regime read is inferred from sector ETFs.
- **Options-implied moves: none.** `market_data.py implied` returned HTTP 401 on
  yahoo-options for LULU, so I could not check a single target against what
  options price — including for the three positions reporting inside 10 sessions.
  This is the most material gap, because `strategy.md` asks for it at
  level-setting and four book exposures face prints.
- **Short interest: not obtained.** `market_data.py short ADBE` timed out
  against api.nasdaq.com; I did not retry for other names.
- **Small and micro caps: not hunted.** The explicit instruction to reach below
  the mega-cap tier went unserved — the budget went to the 19 open positions and
  the Fed finding. `HUN` ($9.42) is the only sub-$2B name in the book and I did
  not reach it. A real gap, not a judgement that nothing was there.
- **Crypto: no actionable idea.** BTC $51,219 and falling, and a bearish view is
  untradeable — Robinhood Crypto cannot short and the futures route is
  unpriceable.
- **Open positions I did not individually review**: KHC (+11.1%), UNP, RTX, CVS,
  XLV, HUN, DKS, VZ, OXY. Quotes and targets-vs-range-high were checked for all
  of them in the table above; none had a dated catalyst inside 10 sessions or a
  missing stop, which is why they were deprioritised. `XLV`'s target is 4.5%
  above its 120-day high and is the one worth a look next run.
- **`ABT`'s guidance-cut date** remains unverified and is the single highest-value
  thing for the red team to pin down.

## [06:41 ET] SELF-CHECK 2 — conviction scores deviate from the mechanical rule, deliberately

Re-ran the check including a conviction-vs-evidence-count audit. All 13
`risk_reward` figures still recompute exactly, every candidate has thesis,
key_risk, counter_argument and sources, and **no stop is below its asset-class
ATR floor** (thinnest: `TBF` 1.90 vs 1.8, `KMX` 2.03 vs 2.0 — both pass, both
tight enough to mention).

But four candidates score conviction **below** what the distinct-kind count
implies, and the red team will see the mismatch:

| Sym | Scored | Kinds | Rule implies |
| --- | --- | --- | --- |
| `ADBE` | 3 | 4 | 5 |
| `TLT` | 3 | 3 | 4 |
| `LEN` | 3 | 3 | 4 |
| `IWM` | 3 | 3 | 4 |

**This is under-scoring, not inflation, and I am leaving it — but the reason
needs to be on the record, because the mechanical fix would make the report
worse.** The conviction scale is built to measure *confirmations that you should
take a position*. Three of these four are recommendations **not** to hold one:
`TLT` says close it, `ADBE` says wait, `LEN` and `IWM` say reduce. Their
evidence arrays are well-populated precisely because I did the work to establish
that the positions are wrong — ADBE's `positioning` entry is three *negatives*
(relative strength −19.4% vs XLK, revisions −5.8pts, insiders net −$29.5M).

Scoring ADBE a 5 would be literally true under the rule and badly misleading in
effect: conviction drives both ranking and the sizing tier, so a "do not buy"
would rank at the top of the report and carry a high-conviction position size.

So this is a genuine gap in the scale rather than my arithmetic: **`conviction`
is undefined for exit and wait recommendations**, and the count of distinct
evidence kinds measures how thoroughly a question was researched, not how
strongly the answer favours holding. Flagging for whoever next edits
`strategy.md`: either exits need a conviction convention of their own, or
`check_conviction_evidence` should skip ideas whose `catalyst.action` is an exit.

Note the two cases that now agree: after the 06:38 re-kinding correction,
`CAG` drops to 3 kinds (→4, matches) and `PFE` to 2 kinds (→3, matches). Those
were accidental agreements before the correction and are correct after it.

## [06:42 ET] RESEARCH COMPLETE

- **candidates: 13** (`reports/2026-12-04/candidates.jsonl`), all recomputed
  from fetched data; every `risk_reward` verified, no arithmetic errors
- **1 new position** (`TBF`) + **1 new single-name idea** (`KMX`) + **11
  position updates** on a 19-position book
- **Shape of the day, and it is deliberately lopsided**: this was a
  position-management run, because the central finding made it one. The Fed is
  **95–96% priced to hike on Dec 9** with a dot plot, and most of the open book
  is a bet on falling rates. Managing that was worth more than new names.
- **7 of 13 carry `win_probability` at or below their break-even baseline.**
  Intentional. Those are the honest numbers on positions that no longer clear
  the bar, chosen over the 2–4 points that would have passed. If 2b/2d demote
  them to the watchlist the report is correct, and it should say so plainly
  rather than reading as a thin research day.

**Three corrections I made to my own work, all recorded above rather than
silently fixed:** the regime read (I had the Fed cutting; it is hiking — 06:22);
the MU "contracted supply" facts (not in the release I then fetched — 06:13);
and gold (a bounce 20% off its high, not a debasement trade — 06:19).

**Two findings that are about the system, not the market:**
- **Targets are being walked out past the range to clear the R:R floor** — 5 of
  18 open longs target above their own 120-day high (PFE +34%, CAG +16%,
  LEN +13%, AAPL +9%, XLV +4.5%), two of them with no stop at all. A third
  gaming route after target-nudging and stop-walking, and the only one no
  existing check can see (06:30).
- **A trailing stop is unrepresentable** — `check_direction` plus
  `check_stop_distance` together make any profit-protecting stop unpublishable
  on a winner (06:25).

- **coverage gaps**: event contracts (no Kalshi prices at all), futures (every
  contract unpriceable, so no `universe.md` substitutions), options-implied
  moves (HTTP 401), VIX/index/futures levels (Yahoo 429), short interest
  (timeout), and **small/micro caps, which I did not hunt** — a real gap against
  an explicit instruction, not a judgement that nothing was there. Nine open
  positions got table-level review only.
- **sources that failed**: Yahoo (429 on all indices and futures; 401 on
  options), finnhub (refuses indices — "Market data subscription required for
  CFD indices"), stooq (404 on indices), alphavantage (no api key), Kalshi
  (null prices on all 200 open markets), api.nasdaq.com (read timeout on short
  interest), `market_data.py macro` crypto sub-call (failed; coingecko worked
  when called directly)
- **unverified and flagged for the red team**: the date of ABT's guidance cut to
  $5.38–5.58 (undated source; determines whether its 117.34 target is pre- or
  post-cut), and the re-kinding of the `primary_document` entries on CAG and PFE

## [06:44 ET] POST-COMPLETION ADDENDUM — the small-cap gap, now partly closed

I wrote RESEARCH COMPLETE at 06:42 with budget still on the clock, and the
honest thing to do with it was to go back to the gap I had just admitted rather
than stop. So: I ran the same insider screen that surfaced KMX across **sixteen
small-cap December reporters** (CAL, DBI, PLAY, ASO, GIII, BIRK, SFIX, LOVE,
DLTH, NX, JOUT, WOR, SCHL, AVO, WGO, MLKN).

Four showed net insider buying:

| Sym | Buys | Distinct | Buy value | Net | Verdict |
| --- | --- | --- | --- | --- | --- |
| **`AVO`** | 15 | 4 | **$42.72M** | +$39.49M | **CAPTURED** |
| `LOVE` | 3 | 3 | $0.49M | +$0.40M | rejected, below |
| `GIII` | 1 | 1 | $1.12M | +$1.12M | one buyer, not a cluster — watchlist |
| `PLAY` | 3 | 2 | $0.19M | +$0.19M | tiny value — watchlist |

The other twelve showed zero open-market purchases. `SFIX` is worth noting for
the opposite reason: 19 sales and no buys.

**`AVO` captured** as candidate 14 — full reasoning in the candidate, with the
decomposition that matters stated in `key_risk` rather than buried: $31.8M of
the $42.72M is one entity (**Globalharvest Holdings Venture Ltd**, 2.42M shares
over four July days at 12.73–13.42), and only ~$1.7M is individual officers.
Quoting "$42.7M of insider buying" without that split would have been the kind
of number that makes a thin idea look sturdy.

## [06:45 ET] REJECTED — LOVE — the cluster is the best shape in the screen and the chart is the worst

Worth a line because it is the closest call of the small-cap screen and it went
the other way. **Three distinct individual officers** — Nelson (CEO), Fox,
Heyer — is a cleaner signal *in form* than AVO's entity-dominated cluster.

It fails on everything else:

- All three bought **2026-06-18 to 06-22 at 13.64–14.68**, six months ago and
  **13–16% underwater** against the 12.66 close
- **−34.22% off its high**, and spot is 3.2% above the 120-day low of 12.265
- Below the SMA20 (14.41) **and** SMA50 (14.85), with both well overhead
- **ATR 5.82% a day**, so an honest 2.0-ATR stop is 11.6% wide
- Avg dollar volume **$2.56M** — half of AVO's and the thinnest name I looked at
- Q3 earnings Dec 10 bmo at an estimated EPS of **−0.6895**, i.e. a loss

A stale, underwater officer cluster on a loss-making name sitting on its range
low, below both averages, is a falling knife with a good story attached. The
insider signal is a reason to look, not a reason to buy, and nothing else here
confirmed it. **Rejected.**

Revised close: **14 candidates.** The small-cap gap in my RESEARCH COMPLETE
block is now **partly** closed — one captured idea (`AVO`) and three watchlist
names from a sixteen-name screen. It is not fully closed: the screen was driven
entirely by the December earnings calendar, so it only ever saw small caps that
happen to report in the next two weeks, and it tested one signal. A genuine
small-cap hunt would screen on liquidity, valuation and price structure
independently of the calendar, and there was never time for that today.
