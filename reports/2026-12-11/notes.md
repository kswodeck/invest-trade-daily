# Research log — 2026-12-11

## [06:01 ET] SETUP
- Research window opened 06:01 ET Fri 2026-12-11. Budget 60 min. Min-20 deadline 06:21, research stop 06:43.

## [06:06 ET] DATA SOURCE FAILURE — macro
- `market_data.py macro` timed out twice (120s and 280s, exit 143). No rates/VIX/DXY/FRED block this run.
- Workaround: pull macro proxies via `quote` (TLT, UUP, ^VIX equivalents, GLD, USO) instead. Record as coverage gap.

## [06:07 ET] CALENDAR — dated earnings inside 10 sessions (source: finnhub via market_data.py earnings)
- Dec 14 amc: **ORCL** (est EPS 1.9338, rev 21.75B) — the week's largest single-name catalyst
- Dec 15: GIS (est 0.9483), HEI amc, NDSN amc, TTC amc, WOR amc
- Dec 16: JBL bmo (est 4.0907), **LEN amc** (est 1.5028, rev 8.93B) — OPEN POSITION, NKE amc (est 0.3801), MLKN amc, FCEL amc
- Dec 17: ACN bmo (est 3.9896), CTAS bmo, FDS bmo, **KMX bmo** (est 0.4653) — AWAITING ENTRY, **MU amc** (est 39.39!), PAYX, **CAG** (est 0.3477) — OPEN POSITION, SCHL amc
- Dec 18: CCL amc (est 0.2214), DRI (est 2.2831), WGO
- Today Dec 11: nothing of size (JOUT bmo, PFX, FWDI micro caps only)
- Read: this is the December fiscal-stub cluster. Three of my own book's names print inside 6 sessions (LEN, CAG, KMX-pending).

## [06:08 ET] PRIOR CONTEXT — the honest read
- 50 closed of 84. **5/50 hit target (10%), avg -5.7%.** This is a bad record and the sample is now
  large enough (50) that it is no longer dismissible as noise.
- stock: 2/36 (6%), avg -7.2% (n=52) — the worst lane and the most used.
- etf: 3/14 (21%), avg -1.9% — the least bad lane.
- long_term: 0/5, avg -16.3% — but n=7 is noise.
- Conviction monotonic in the right direction (2: 0/7 -10.1%; 3: 10% -6.4%; 4: 18% -2.1%), which is
  the one thing working: the evidence count is predictive.
- **19 open positions, 17 of them long equity/ETF.** The book is a one-way long bet with two shorts
  (IWM, ITB). The correlation cap is being respected per-report and violated across the book.
- IMPLICATION FOR TODAY: raise the bar on new long single-stock swings. Favour (a) position
  management on the 19 live rows, (b) ETF over stock where the view is sectoral, (c) event
  contracts and futures, which have no closed-trade record either way but are structurally
  different bets from the 36 long stocks that lost.

## [06:10 ET] MACRO — yesterday (2026-12-10) was a broad liquidation, not a rotation
All prices below are the 2026-12-10 regular-session close, `asof 2026-12-10T21:00Z`, age 848 min,
session `pre` — i.e. the freshest honest price at 06:10 ET is yesterday's close. Source:
finnhub via `market_data.py quote`.

| ETF | Close | Prev close | Chg | Day low |
| --- | --- | --- | --- | --- |
| SPY | 703.50 | 724.75 | **-2.93%** | 702.75 |
| QQQ | 632.60 | 653.69 | **-3.23%** | 631.66 |
| IWM | 264.13 | 272.44 | **-3.05%** | 263.90 |
| GLD | 338.14 | 352.71 | **-4.13%** | 338.03 |
| UUP | 30.27 | 29.92 | **+1.17%** | 30.06 |
| TLT | 81.55 | 81.07 | +0.59% | 80.86 |
| XLE | 61.79 | 62.82 | -1.64% | 61.60 |
| XLV | 179.64 | 183.81 | -2.27% | 179.43 |
| XLU | 42.88 | 43.72 | -1.92% | 42.86 |
| USO | 136.33 | 137.22 | -0.65% | 136.29 |

- **Every single one of these closed at or within a tick of its day low.** That is a liquidation
  close, not a dip that found buyers.
- The signature is the important part: equities -3%, **gold -4%**, dollar **+1.2%**, bonds only
  +0.6%. Gold falling 4% with stocks is not a growth scare — in a growth scare gold rallies.
  Dollar up + gold down + everything down = a positioning/deleveraging event or a hawkish
  repricing of real rates, with cash the only thing bid.
- TLT up only 0.6% against SPY -2.9% is the tell against "flight to quality". Duration barely
  caught a bid. Consistent with the shock being a *rates/liquidity* shock rather than a
  demand shock.
- XLU -1.9% (the defensive) confirms it: in a risk-off rotation utilities outperform. They did not.

## [06:13 ET] MACRO — the cause, now identified
Three overlapping drivers for the 2026-12-10 selloff (sources below):
1. **A hawkish FOMC on 2026-12-09.** The market now fears rates go higher than the Fed signalled
   the day before. This is why gold fell with stocks and the dollar rose — all three are the
   same real-rate trade. Source: https://piqmarkets.com/story/s-p-500-falls-2-9-as-ai-selloff-hits-wall-street
2. **Hot inflation data.** Cited as a co-driver of the move.
   Source: https://longbridge.com/en/news/308444632
3. **AI-capex financing doubt** — construction paused on an Nvidia-backed datacenter linked to
   Anthropic, on top of broader worry about how AI infrastructure is being financed.
   Source: https://piqmarkets.com/story/s-p-500-falls-2-9-as-ai-selloff-hits-wall-street
- Index levels from the move: S&P 500 cash **7,046**, -2.91%; Dow -3.1%; Nasdaq -3.3%. Described as
  the broadest US sell-off in over a year. Source: https://longbridge.com/en/news/308444632
- **Goldman trading desk: if the S&P 500 fails to hold 7,164, CTAs flip to sellers.** 7,046 is
  already 118 points *below* that line, so on their own framing the systematic seller is now live.
  Source: https://longbridge.com/en/news/308444632
- Overnight: Nasdaq 100 futures a further -1.2%, so the tape is not stabilising into today.
  Source: https://www.bloomberg.com/news/articles/2026-12-10/stock-market-today-dow-s-p-live-updates
- Gold figures conflict across sources (-4% on the Reuters relay vs -1.7% intraday on another).
  GLD's own close is the number I will use: **-4.13%**, which is a fetched price, not a relay.
- NOTE: the December FOMC has therefore **already happened (Dec 9)**. The two
  `KXFEDDECISION-26DEC` event contracts sitting in my awaiting-entry list are now moot — they
  were never filled and the event has passed. They must not be re-pitched.

## [06:16 ET] MACRO — THE REGIME: this is a HIKING cycle, and my book is positioned for the last one
2026-12-09 FOMC, verified across four independent write-ups:
- **Raised 25bp to 4.00%–4.25%, unanimous 12-0.**
- **End-2027 median dot rose to 4.6% from 4.1% in September — two more hikes next year**, with
  nearly half of officials at three.
- **Growth and core inflation forecasts both revised higher.** Short-end yields rose.
- Chair **Kevin Warsh**: "further action was needed" to bring inflation down; no forward guidance.
- Sources: https://www.cnbc.com/2026/12/09/fed-rate-decision-december-2026-live-updates.html ,
  https://www.chase.com/personal/investments/learning-and-insights/article/december-2026-federal-reserve-raises-rates-25-basis-points ,
  https://www.vlsi.kr/en/fomc-december-2026-en/ , https://macroodds.com/blog/fed-dot-plot-december-2026
- Dissent in framing worth recording: RBC called the projections "benign" even while the chair was
  hawkish, and one member saw two *cuts*. Warsh submitted no dot. So the hawkishness is real but
  it is the chair's, and the committee is less unanimous on 2027 than on December.

**TWO INTERNAL CONTRADICTIONS IN MY OWN BOOK, both created by this.** This is the most valuable
thing in today's research and neither is a new idea — both are position management:

1. **`TLT` BUY (entry 80.3, tgt 84.3) vs `TBF` BUY awaiting entry @ 26.1.** TBF is the inverse
   20-year Treasury fund. I am long duration and queued to short duration at the same time. The
   Fed hiking with core inflation revised *up* and two more hikes dotted for 2027 settles which
   one survives: the long-duration position is the one fighting the regime. TBF was published
   2026-12-04, five days *before* the hike — the hike is exactly the "what changed".
2. **`LEN` BUY (entry 79.5, tgt 96.03) vs `ITB` SELL_SHORT (entry 93.5, tgt 82.08).** LEN is one
   of the two largest holdings in ITB. I am long the biggest component of an index I am short.
   With two more hikes dotted, mortgage rates are going the wrong way for homebuilders, and LEN
   prints **2026-12-16 amc** into that. The short-the-sector leg is the one consistent with the
   regime; the single-name long is the one to retire.

Also note `LEN` appears 4x in the last 10 days' recommendations and `TLT` 4x. Both are flagged
repeats, and in both cases the honest action today is *reduce/exit*, not another re-pitch.

## [06:29 ET] CORRECTION TO THE 06:16 NOTE — the long end is RALLYING into the hikes
I had the duration contradiction pointing the wrong way. Fetched history settles it:
- **TLT** close **81.55**, ATR14 0.8526 (1.05%), SMA20 80.597, SMA50 80.2519. Dec 1→Dec 10:
  79.88, 79.80, 79.87, 80.51, 80.63, 80.38, 81.07, **81.55**. Eight sessions, straight up,
  and the Dec 10 close of 81.55 is the top of that run (day high 81.66).
- **TBF** (inverse 20y) close **25.49**, and it *fell* on both the hike day (25.68) and the day
  after. It never filled at 26.10 and it is moving away from the entry.
- So the market is **bull-flattening**: it reads a credible hiking Fed as inflation-killing, bids
  the long end, and sells the front end. TLT was one of only two things in my whole macro sample
  that closed green on 2026-12-10 (the other was UUP).
- **Therefore: TLT long is the position the regime is helping, and TBF is the trade to withdraw.**
  The reverse of what I wrote at 06:16. Being long duration and queued short duration was still
  incoherent; I just had the wrong leg identified as the survivor.

## [06:30 ET] POSITION UPDATE — TLT — opened 2026-11-04, entry 80.3, last 81.55, +1.6%
- decision: **hold, no change to levels** (target 84.3, stop 78.6).
- why: thesis is working and strengthened by the Dec 9 outcome. Stop 78.6 is 1.70 below entry =
  2.0 ATR, already at the ETF floor, so there is nothing to tighten without breaking the stop-
  distance rule. Target 84.3 is 2.75 above the market and below the 120-day range high of 87.79.
- action: no candidate captured — an unchanged hold needs no amendment, and TLT has already been
  published 4x in 10 days. Republishing it unchanged would be the anchoring the guard is for.

## [06:31 ET] WITHDRAWN — TBF — BUY @ 26.10 published 2026-12-04, never filled
- The 2026-12-09 hike is the concrete new information and it went **against** this idea: a
  credible hiking Fed is bid for the long end, not offered. TBF closed 25.49, moving away from a
  26.10 breakout entry, and it directly opposes my own live TLT long.
- Not re-captured. Do not republish.

## [06:32 ET] POSITION UPDATE — ITB — opened 2026-12-08, SHORT entry 93.5, last 90.89, +2.8%
- ITB close 90.89 (-3.87% on the day, closed **exactly on its day low**), ATR14 2.5467 (2.8%),
  SMA20 94.041, SMA50 91.5918, 120-day range 82.08-106.38, -14.56% off high. Now below SMA50.
- decision: **hold, levels unchanged** (target 82.08, stop 99.07).
- why: two more hikes dotted for 2027 is a direct hit to mortgage rates and the thesis. But the
  stop cannot be tightened: from the 93.5 entry the 1.8-ATR ETF floor requires a stop at least
  4.58 away, i.e. no closer than 98.08. The existing 99.07 is 2.19 ATR. Walking it to 97.50 to
  "lock in" would be exactly the KRE mistake — a better-looking ratio and a strictly worse trade.
- action: no amendment captured; nothing changed that I am permitted to change.

## [06:36 ET] DATA SOURCE FAILURE — event contracts and implied move
- `market_data.py events "Fed"` returned a **tennis match** (`KXMVECROSSCATEGORY-...`, player names
  as the yes-side). `events "inflation"` and `events "CPI"` returned **nothing at all**.
  The event-contract lane is unsearchable this run — no event ideas captured, and that is a tool
  failure, not an absence of opportunity. Worth fixing before the next run.
- `market_data.py implied UUP` returned `401 Unauthorized` from yahoo-options. No options-implied
  move check was possible on any name today, so the "is my target inside what the market prices"
  test in config/strategy.md went unrun. Recorded as a gap on every candidate.
- `market_data.py macro` timed out twice (120s, 280s). No FRED/VIX/DXY block.

## [06:38 ET] NEWS — ORCL is the AI-financing stress point, and it prints 2026-12-14 amc
Fetched history: close **96.76**, ATR14 **7.0107 (7.25%)**, SMA20 108.33, SMA50 122.16,
120-day range 92.27-174.33, **-44.5% off high**, avg dollar volume $3.66B/day.
- Debt ~**$156B** on one estimate, ">$125B" on another, with **CDS pricing higher default odds**.
  Source: https://simplywall.st/stocks/us/software/nyse-orcl/oracle/news/debt-fueled-ai-buildout-might-change-the-case-for-investing
- **OpenAI missed its own internal Q4 revenue target by nearly 20%** (WSJ, relayed), and Truist
  puts OpenAI at just under **half of Oracle's backlog**.
  Sources: https://blockonomi.com/oracle-orcl-stock-falls-6-as-openai-revenue-miss-tests-125b-debt-load/ ,
  https://invezz.com/nz/news/2026/12/09/oracle-stock-rises-as-this-analyst-says-shares-are-too-cheap-to-ignore/
- ~**$90-95B planned capex, negative free cash flow**; raised $20B of stock earlier in the fiscal
  year, then another $10B stock + $10B bonds in November.
  Sources: https://www.perplexity.ai/finance/ORCL ,
  https://www.fool.com/investing/2026/12/04/oracle-stock-just-closed-below-usd100-for-the-first-time-since-2023-here-s-the-1-number-to-watch-during-earnings-on-dec-14/
- First close below $100 since May 2023. Citi still Buy into the print.
- CAUTION ON SOURCING: several search hits (Fortune, ts2.tech) are **December 2025** articles about
  last year's print. I have excluded them. This is the kind of date trap that makes a stale fact
  read as news.

## [06:40 ET] REJECTED — ORCL — no tradeable direction into a 7.25% ATR print in 2 sessions
A swing stop must clear 2.0 ATR = 14.02 points, i.e. 14.5% of the price, and the reward-to-risk
floor then demands a 28-point target — a 29% move. I cannot defend either side of that at 2:1
honestly, and the information that decides it (FCF, capex guide, whether the backlog holds) is
disclosed on Dec 14. **The correct action is to wait for the print, not to guess it.**
WATCHLIST, not a recommendation: revisit after 2026-12-14 with the FCF and backlog numbers in hand.

## [06:41 ET] REJECTED — MU — ATR 9.75% makes the required stop wider than the whole thesis
Close 709.77, ATR14 **69.17 (9.75%)**, SMA50 825.81, -43.44% off the 1255 high, range low 548.13.
Dec 10 traded 705.00-776.73 — a 10% range in a single session. Earnings 2026-12-17 amc, est EPS
39.39. A 2.0-ATR swing stop is **138 points (19.5%)** and the 2:1 floor then needs a 277-point
target. Not defensible. Relative strength is genuinely interesting (-2.12% 1m vs SMH -14.5%, so
memory is leading the semis down-tape) but it cannot be sized into this volatility.

## [06:42 ET] CRYPTO — the lane already moved without me, and my queued short is in a dead contract
- BTC **46,823** (-2.85% 24h), ETH **1,460.88** (-0.88%), SOL **57.24** (-4.62%). Source: coingecko.
- My awaiting-entry `/MBTZ6` SHORT @ **74,075** (published 2026-11-09) never filled and BTC is now
  **36.8% below that entry** — the entire move happened without the position. Worse, **Z6 is the
  December 2026 contract and is at or inside its final trading week**, so it must not be
  republished at any price. Not re-captured. If the short view is wanted it has to be rolled to a
  2027 contract, and at 46,823 after a 37% decline I am not initiating a fresh short here.
- No crypto candidate. Robinhood Crypto cannot short, and the long side of a 37% downtrend into a
  hiking Fed and a 120-day-high dollar is not an idea I can support today.

## [06:47 ET] REJECTED — gold short — fails the reward-to-risk floor once the stop is set honestly
GLD close **338.14**, ATR14 **9.0361 (2.67%)**, SMA20 340.253, SMA50 **360.7744**, 150-day range
**313.96-436.20**, -22.48% off high. Dec 9 spiked to 352.91 then Dec 10 closed 338.14 near the day
low of 338.03 — a failed rally below the 20-day, with the 50-day 22 points overhead. The setup
reads well and the hiking Fed is a real-rate headwind for gold.
It still does not qualify, and the arithmetic is the whole reason:
- Short entry 343.00 on a bounce into the broken 342.82-346.38 shelf.
- An honest stop goes above the Dec 9 reversal high **and** above the SMA50 that defines the
  downtrend: **361.00**. Risk 18.00 = **1.99 ATR**, just clearing the 1.8 ETF floor.
- The 2.0 floor then demands a target of **307.00** — *below the 150-day range low of 313.96*.
  I cannot defend a target beyond anything in the sample.
- Targeting the range low 313.96 instead gives R:R **1.61**, which fails.
A stop tight enough to make this work (354.50 → 1.27 ATR) is precisely the KRE manoeuvre.
**So the idea failed the floor and is dropped, not re-shaped.** No gold candidate.

## [06:48 ET] VENUE CHECK — futures quotes unavailable this run
`market_data.py quote MGC=F GC=F` timed out (exit 143). I therefore have **no fetched price for any
futures contract today**, so no `Robinhood Derivatives` idea can be levelled without inventing a
number. Per the non-negotiables that means no futures candidates this run, even where
config/universe.md would prefer one (gold, index shorts). Recorded as a coverage gap, not a
judgement that futures were unattractive.
Also note `/MBTZ6` is a **December** contract now at/inside final trading week — expired-contract
risk, independently disqualifying.

## [06:50 ET] CORRELATION — today's report is one macro bet worn three ways. Say so.
Everything that cleared today traces to the same driver: the Dec 9 hike and the 2027 rate path.
- `UUP` long — the rate differential directly.
- `LEN` exit — the rate path hitting mortgages.
- `ITB` short reaffirm — the same, one level up.
Plus the live `IWM` short and `TLT` long are the same trade again. That is **at** the 3-idea
correlation cap for new/amended ideas and over it across the book. If the Dec 9 hawkishness is
walked back in January — and it might be: RBC called the projections "benign", two members are off
the hiking path and Warsh submitted no dot — then four or five positions go wrong together.
**This belongs in `data_quality_notes`.** It is the honest shape of today, not a diversified report.

## [06:53 ET] FALSIFICATION — ITB — the short's own relative strength is against it
`relstrength ITB --peer XLY`: ITB 1m **-5.51%**, 3m **+1.51%**, 6m -7.01%; SPY -6.19/-7.95/-4.64;
XLY -5.53/+1.24/-1.67. So ITB is **outperforming SPY on 1m and 3m**, and over three months it is
*up* 1.51% while SPY is down 7.95%. Homebuilders have been a leadership group in a falling market.
- This is a real negative, not a quibble: shorting relative strength is the wrong side of the tape.
- My rebuttal — that the 3m outperformance was built on rate-cut hopes the Dec 9 dot plot has now
  removed, and that Dec 10 (ITB -3.87% vs SPY -2.93%, closing on the low, losing the SMA50) is the
  first tick of that unwind — is a *thesis about the future*, not a fact in the data.
- So I have **scored ITB 3, not 4, and deliberately did not count my own rebuttal as a
  `counter_argument_answered` evidence kind.** Two honest kinds, conviction 3.

## [06:58 ET] POSITION UPDATE — CAG — opened 2026-11-14, entry 14.4, last 13.81, -4.0%
- CAG close 13.81, ATR14 0.5936 (4.3%), SMA20 14.717, SMA50 14.4418, range 12.88-16.735,
  -17.48% off high, $169M/day. Earnings **2026-12-17**, est EPS 0.3477.
- decision: **set a protective stop at 12.80** — the position is carried with `stop: null`, i.e.
  no downside defined at all, four sessions before a print. 12.80 is just under the 12.88 range
  low and is 2.70 ATR from entry, so it clears the 2.0-ATR stock floor on its own merits.
- **the target is the problem and I am flagging rather than fixing it**: 19.48 is inherited from
  the original publication and sits *above* the 120-day range high of 16.735 — a 41% move. I could
  not re-derive a valuation anchor for it in this run. On the honest nearby level (16.735) the
  ratio is **1.46 and fails the swing floor**. Red team should re-derive the target or demote to
  watchlist. I captured it with the inherited target **marked UNVERIFIED in key_risk** rather than
  silently publishing a ratio I cannot defend.
- action: captured via add_candidate.py.

## [06:59 ET] NOT REACHED — open positions I could not review individually
15 of the 19 open positions got no individual work this run: PFE, KHC, OXY, HII, ABT, RTX, XLU,
CVS, XLV, HUN, DKS, IWM, VZ, AAPL, ADBE. The macro regime read above applies to all of them but I
did not pull levels or news on any. Three that most need it next run:
- **ADBE** — published 5x in 10 days, -4.5%, and carried with `stop: null`. Same unset-stop defect
  as CAG and it went unaddressed today purely for want of time.
- **HII** +17.6% — the book's best position, no trailing-stop review done.
- **IWM** short -0.7% — IWM closed 264.13 (-3.05%) against a 270.5 entry, so it is now *working*
  (+2.4%) and prior_context's -0.7% is stale by a session. Target 238.69, stop 284.5. No change
  recommended, but it deserved a proper look.
Also unreviewed: the `ARKK`, `UNP`, `KMX` awaiting-entry orders. **KMX prints 2026-12-17 bmo**
(est EPS 0.4653, fetched) at 50.04 against a 50.77 entry — a queued order about to meet an
earnings print, which is the single most time-sensitive thing I am leaving undone.

## [07:00 ET] RESEARCH COMPLETE
- candidates: **4** — UUP (buy, conv 4, new), LEN (sell/EXIT, conv 4, position update),
  ITB (sell_short, conv 3, position update, levels unchanged), CAG (buy, conv 3, stop amendment).
- Only ONE is a genuinely new idea (UUP). The other three are position management, which is where
  the value was today: the Dec 9 hike reframed a book of 19 positions built for the last regime.
- shape of today: a hawkish-Fed regime break. Hiked 25bp to 4.00-4.25%, two more hikes dotted for
  2027, core inflation revised up; equities -3%, gold -4%, dollar to a 120-day high, long end
  rallying. **All four candidates trace to the same driver — the report is one macro bet worn four
  ways and that must be said in `data_quality_notes`.**
- deliberately NOT published: ORCL (7.25% ATR into a Dec 14 print — wait for it), MU (9.75% ATR,
  stop wider than the thesis), gold short (fails R:R once the stop is honest), any crypto (lane
  already moved 37% without me; /MBTZ6 is an expiring contract), any futures idea at all (no
  fetched futures price available).
- coverage gaps: **no macro block** (`macro` timed out twice); **no event-contract ideas** — the
  `events` search is broken, returning a tennis match for "Fed" and nothing for "inflation"/"CPI";
  **no options-implied-move check on any name** (yahoo-options 401), so the "is my target inside
  what the market prices" test went unrun everywhere; **no futures quotes** (timeout); 15 of 19
  open positions not individually reviewed.
- sources that failed: `market_data.py macro` (timeout x2), `market_data.py quote MGC=F GC=F`
  (timeout), `market_data.py implied` (yahoo-options 401), `market_data.py events` (wrong/empty
  results for all three queries).
- all prices in this log are the **2026-12-10 regular-session close**, `asof 2026-12-10T21:00Z`.
  At 06:00 ET that is the freshest honest equity price, not stale data. Crypto is live (coingecko).
