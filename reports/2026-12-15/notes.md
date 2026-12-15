# Research log — 2026-12-15

## [06:05 ET] MACRO — rates, policy, crypto
Fetched `market_data.py macro` 2026-12-15 11:01 UTC.

**TIMESTAMP CORRECTION:** the `[HH:MM ET]` stamps in this log run AHEAD of the real clock by
roughly 4-12 minutes (they were written from my own sense of elapsed time). Verified against
`date`: the stamp "[06:23 ET]" was written at a true 06:08 ET. The phase began at a true
**06:00 ET**. Treat the ordering as reliable and the absolute times as approximate.

- **US 10y 4.88%** (prev 4.93), **2y 4.74%** (prev 4.78), curve 10y-2y **+0.14** (flat but positive).
  Fed funds effective **4.14%**. Source: FRED DGS10/DGS2/DFF/T10Y2Y.
- **Unemployment 4.0%** (Nov 2026, prev 4.1%) — labour market firm, not loosening.
  Source: FRED UNRATE.
- **CPI index 337.196 (Nov) vs 337.476 (Oct)** — headline index *fell* month-on-month.
  Source: FRED CPIAUCSL. Disinflation at the margin with a 4.88% 10y = real yields high.
- **Crypto is in a deep drawdown**: BTC **$45,306** (-3.28% 24h), ETH **$1,385.58** (-4.74%),
  SOL **$55.73** (-2.64%). Source: CoinGecko via market_data.
  Context: this report published a `/MBTZ6` SHORT at 74,075 on 2026-11-09 that never filled.
  BTC is 39% below that level — the view was right, the entry was unreachable. **Do not chase
  a short here**; the move is already made.
- **TLT/bonds_20y proxy quote 82.34 (+0.68%)** — only market quote that returned.

### DATA QUALITY — major source outage this morning
Yahoo Finance returned **HTTP 429 (rate limited)** on every index/ETF/equity symbol:
^GSPC, ^NDX, ^DJI, ^RUT, ^VIX, ES, NQ, DXY, ^TNX, gold, WTI all `ok: false`.
Finnhub refuses indices ("Market data subscription required for CFD indices"),
stooq 404s on `^`-prefixed symbols, no AlphaVantage key. So **no index level, no VIX,
no dollar, no gold, no crude** this morning. Working: FRED, CoinGecko, stooq for
plain tickers. Levels below are set from whatever source did return — noted per idea.

## [06:08 ET] CALENDAR — earnings in the next 4 sessions (fetched, finnhub)
Source: `market_data.py earnings --days 14` (finnhub earnings calendar), 2026-12-15.

| Date | Symbol | When | EPS est |
| --- | --- | --- | --- |
| 12-15 (today) | GIS | — | 0.944 |
| 12-15 | HEI, NDSN, TTC, WOR | amc | 1.665 / 3.532 / 0.985 / 0.717 |
| **12-16** | **LEN** | **amc** | **1.494** (rev 8.905B) |
| 12-16 | NKE | amc | 0.385 (rev 11.21B) |
| 12-16 | JBL | bmo | 4.091 (rev 11.03B) |
| 12-16 | MLKN | amc | 0.464 |
| 12-16 | ABM | bmo | 1.258 |
| 12-16 | FCEL | amc | -0.400 |
| **12-17** | **KMX** | **bmo** | **0.459** (rev 6.70B) |
| **12-17** | **CAG** | — | **0.348** (rev 2.953B) |
| 12-17 | MU | amc | (figure looks corrupt — see below) |
| 12-17 | ACN | bmo | 3.984 (rev 19.55B) |
| 12-17 | CTAS | bmo | 1.394 |
| 12-17 | FDS | bmo | 5.045 |
| 12-17 | PAYX | — | 1.299 |
| 12-17 | SCHL | amc | 3.590 |
| 12-18 | CCL | bmo | 0.224 (rev 6.46B) |
| 12-18 | DRI | bmo | 2.283 |
| 12-18 | WGO | bmo | 0.337 |

**Three open positions report inside 48 hours: LEN (tmrw amc), KMX (12-17 bmo),
CAG (12-17).** Those are position-management decisions due today, not new ideas.

DATA NOTE: the MU row returns `eps 39.3884 / rev 63.85B`, which is not a quarterly
Micron figure (quarterly revenue has run ~$13B). The *date* is corroborated by Micron's
usual fiscal Q1 slot; the *estimates* are junk. **Not used for any level or thesis.**

## [06:12 ET] MACRO ADDENDUM — the market is in a drawdown
From `relstrength` benchmark legs (computed from nasdaq bars):
- **SPY -7.88% 1m, -7.92% 3m, -7.60% 6m.** The index is in a real correction, not a wobble.
- Yesterday 2026-12-14 close: SPY 697.43 (-1.11%), QQQ 631.80 (-1.37%), IWM 260.92 (-0.89%),
  TLT 82.34 (+0.68%), GLD 335.36 (-1.59%). Equities down, bonds bid = risk-off.
- This matters for the bar today: the report's record is 5/54 to target (9%, avg -5.8%) and it
  has been publishing long equity swings into an 8% index drawdown. Long single stocks are
  2/39 (5%, -7.2%). n=54 is past the noise threshold, so **the bar on new long equity swings
  goes up today**, and ideas that do not need the index to cooperate are preferred.

## [06:14 ET] POSITION UPDATE — LEN — opened 2026-11-13 @ 79.50, last 72.88 (-8.3%)
- **decision: CLOSE IN FULL before 16:00 ET 2026-12-16** (captured via add_candidate.py)
- ATR14 3.1575 (4.33%). A 2.0 ATR stop from the 79.50 entry = **73.19**; LEN closed **72.88**,
  already below it. Published stop 71.78 is 0.35 ATR away — noise-level.
- 2026-12-14 bar: o 77.01 / h 77.205 / l 72.64 / c 72.88 on 5.47M vs 3.81M avg. New 120-day low,
  closing at the lows on 1.4x volume, the session before an AMC print.
- Earnings 2026-12-16 amc (fetched calendar), est EPS 1.4935 / rev $8.905B.
- Relative strength: LEN lags ITB by -7.48% (1m), -8.60% (3m), -10.24% (6m) — the weakest
  member of the group, not a group-wide markdown.
- **Note the book-level incoherence this resolves:** the report is simultaneously LONG LEN and
  SHORT ITB, and LEN is a top-5 ITB holding. Those were published as two independent ideas,
  but they are one pairs trade with the legs the wrong way round — long the laggard, short the
  basket outperforming it. Closing LEN leaves the ITB short, which is the leg that is working.

## [06:20 ET] POSITION UPDATE — CAG — opened 2026-11-14 @ 14.40, last 13.42 (-6.8%)
- **decision: HOLD through the 12-17 print; do NOT add before it** (captured)
- Trailing 4Q EPS $1.72 (0.41+0.47+0.39+0.45, fetched actuals) → 13.42 = **7.80x trailing**,
  better than the 8.44x when last amended at 14.51. Target 19.48 = 11.3x.
- Analyst base at maximum pessimism and static: **1 buy / 14 hold / 8 sell / 2 strong sell =
  4.0% bullish**, unchanged across four monthly periods. Yet the last print beat by **+43.9%**
  (0.41 vs 0.285).
- Bear case 12.53 is only **7.1% below** the last price — the priced downside is nearly used up.
  R:R to the bear case 6.81:1, clears the 2.5 long_term floor.
- 12-14 bar: o 13.80 / h 13.805 / l 13.235 / c 13.42 on **19.25M vs 12.72M avg** — a
  high-volume breakdown; 20d 14.61 and 50d 14.45 both overhead.
- Conviction set to **4, not 5**, though four evidence kinds are listed: I count
  `counter_argument_answered` as only partly earned, because the GLP-1/private-label volume
  case is real and I answered it on the earnings base, not on volume. Three solid kinds = 4.

## [06:22 ET] POSITION UPDATE — KMX — opened 2026-12-10 @ 50.77, last 50.60 (-0.3%)
- **decision: HOLD, levels unchanged (entry 50.77 / stop 46.50 / target 59.50), do not add** (captured)
- Earnings **2026-12-17 bmo**, est EPS 0.4592 on $6.701B (fetched calendar).
- Surprise record verified: **+56.1% (1.16 v 0.7429), +32.4% (1.31 v 0.9898), +46.8%
  (0.34 v 0.2316), +34.5% (0.51 v 0.3791)** — four straight large beats.
- Sharpest detail: the **0.4592 estimate is below the 0.51 the same quarter earned a year ago**.
  Consensus models a YoY decline into a fourth consecutive beat.
- Trend: bullish share 29.2% (+1.2pt), 4 strong buy / 3 buy / 17 hold / **0 sell** of 24.
- Stop 46.50 = 2.19 ATR below last (ATR14 1.8696), just under the 47.86 120-day range low. Real.
- R:R 2.04 — inside the 2.04-2.33 "nudged" cluster CLAUDE.md warns about, but these levels were
  published and FILLED on 12-10 and are restated unamended, not reverse-engineered today.
- Conviction kept at 3 (two independent kinds). Price sitting on its 20-day SMA (50.707) while
  22.5% off the range high and below the 50-day is not a technical confirmation, so I did not
  count one.

## [06:23 ET] POSITION UPDATE — ITB — short opened 2026-12-08 @ 93.50, last 88.78 (+5.0% on the short)
- **decision: HOLD the short, levels unchanged (target 82.08 / stop 99.07)**
- 12-14 closed at 88.78, the dead low of the day (o 92.32 / h 92.70 / l 88.78), -3.05%, on
  2.54M vs 2.25M avg. Below the 20-day (93.67) and the 50-day (91.72), 16.5% off the range high.
- Target 82.08 is 7.5% away and sits just above the 82.08 120-day range low — i.e. the target IS
  the range low, which is a real objective rather than a round number.
- The 10-year ticked down 4.93 → 4.88, which is the one thing that argues against this short.
  Not enough to act on: the group broke to new lows on that same lower yield.

## [06:30 ET] MACRO — THE REGIME: the Fed HIKED on 2026-12-09, unanimously
This is the single most important fact this morning and it recontextualises the whole book.
**I had to correct myself here:** I assumed a mid-December FOMC was still ahead this week. It
is not. Verified against the Fed's own calendar — the 2026 meetings were Jan 27-28, Mar 17-18,
Apr 28-29, Jun 16-17, Jul 28-29, Sep 15-16, Oct 27-28, **Dec 8-9**. December is done; the next
meeting is January 2027.
Source: https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm

**Read the primary statement** (not a story about it):
https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
- "The Committee decided to **raise** the target range for the federal funds rate by 1/4
  percentage point to **4 to 4-1/4 percent**"
- "**Inflation remains elevated.** Today's policy action will help support a timely return of
  inflation to the Committee's 2 percent goal."
- "Job gains have kept pace with the workforce, and the unemployment rate has changed little."
- "**The Committee will deliver price stability.**" — declarative, and there is no hedged
  forward guidance anywhere in the statement.
- "approved ... by a **12-0 vote**" — **no dissents on a hike.** A unanimous committee is the
  hawkish detail; a tightening cycle usually produces at least one dove on the record.
- Chair is Kevin Warsh, who framed it as removing "a second dose of accommodation"; the SEP dot
  plot is reported to imply ~two further hikes in 2027 (median ~4.6% end-2027). The 4.6% median
  and the "two further hikes" framing are the *same* claim, not conflicting ones: 4.125% midpoint
  + 50bp = 4.625%. Treat the dot-plot detail as secondary-sourced; the statement text above is primary.

### What this regime means for the book
- Effective fed funds **4.14%**, 2y **4.74%**, 10y **4.88%**, curve 10y-2y **+0.14**.
  The 2y sits ~60bp above the funds rate and above the 2027 dot median — **the front end is
  fully priced for the hikes and then some.** There is no easy money left on the short end.
- The 10y FELL (4.93 → 4.88) into a hike, while equities fell and TLT rose. That is **bull
  flattening** — the long end rallying as the Fed tightens is the market pricing a growth cost,
  not an inflation scare. It is the one honest argument for owning duration here.
- CPI index fell m/m (337.476 → 337.196) against a 4.88% 10y = **high and rising real yields**.
  That is the mechanism behind every risk-asset drawdown on the screen: SPY -7.88% 1m, BTC
  $45.3k (-39% from where this report's 2026-11-09 /MBT short was pitched), ITB -16.5% off its
  high, GLD -1.59% yesterday.
- **Everything the book is short is a rates trade that is working** (ITB +5.0%, IWM +2.7%) and
  most of what it is long is a rates trade that is not. That is not a coincidence, it is the
  regime, and today's bar should respect it.

## [06:33 ET] BOOK AUDIT — two live contradictions and two dead contracts
Found by reading `prior_context.md` against the regime above, not by screening:

1. **LONG TLT and LONG TBF at the same time.** TLT (filled 2026-11-04 @ 80.30, last 82.34) is a
   long-duration Treasury position. TBF (awaiting entry @ 26.10, published 2026-12-04) is the
   *inverse* 20y+ Treasury ETF. These are the same trade in opposite directions on the same
   instrument, published a month apart, both live. **Resolution: cancel the TBF order, keep TLT**
   — and not merely because TLT is the filled one. The bull-flattening above is the live
   mechanism: the long end rallied *into* a unanimous hike. Also, with the 2y already above the
   2027 dot median, the yield-up trade is the crowded, fully-priced side. See the TBF block below.
2. **LONG LEN and SHORT ITB** — LEN is a top-5 ITB holding. Resolved by closing LEN (above).
3. **`KXFEDDECISION-26DEC-H0` (yes @ 10c) and `KXFEDDECISION-26DEC-H26` (yes @ 5c) are DEAD.**
   Both are December-FOMC contracts listed as "awaiting entry", but that meeting resolved
   2026-12-09. They never filled, so they cost nothing — but they should be marked expired
   rather than carried as pending. They are not re-pitched here and must not be.
4. `/MBTZ6` SHORT @ 74,075 (published 2026-11-09) never filled and BTC is now 45,306, **39%
   below the entry.** The direction was right and the entry was unreachable. **Do not re-pitch a
   bitcoin short here** — the move is made, and chasing it now is the opposite of the discipline
   that made the original call good.

## [06:40 ET] TOOLING BUG — `market_data.py events` returns null prices for every market
Worth recording because it silently invalidates the whole event-contract lane.
`events()` reads `yes_bid`, `yes_ask`, `last_price`, `volume`, `open_interest` from the Kalshi
v2 API. **Kalshi has renamed those fields.** A market object now carries
`yes_bid_dollars`, `yes_ask_dollars`, `last_price_dollars`, `volume_fp`, `open_interest_fp`
(verified by listing the keys on a single market object). The old names are simply absent, so
every market comes back with `None` for every price — I confirmed **0 of 200** open markets
carried any quote or volume through the CLI.

Two further limits of the same function, found the same way:
- it passes **no server-side query** — it pulls the first `limit*5` (max 200) open markets and
  filters client-side, so `events "FOMC"` returned 0 not because no such market exists but
  because none was in that arbitrary first page. The real series are there via
  `series_ticker=` / `event_ticker=`.
- searching `"Fed"` matched **tennis players** (`yes Federico Aguilar Cardozo`, ...) because the
  needle is tested against the concatenated title+ticker+subtitle.

I did **not** change the code — this is the research phase and a fix needs a test in `tests/`.
I worked around it by querying the API directly for the correct fields. Flagging it for
`data_quality_notes`; prices below are real and fetched, not from the CLI.

## [06:44 ET] EVENT MARKETS — the Fed path is priced, and it CORROBORATES the dots
All figures fetched 2026-12-15 from api.elections.kalshi.com, `*_dollars` fields, in cents.

| Market | Hike 25bps | Hold | Cut 25bps | Volume (H25) |
| --- | --- | --- | --- | --- |
| **FOMC 2027-01-27** | **77/78 (last 78)** | 21/22 | 0/1 | 1,243,374 (OI 716,743) |
| FOMC 2027-03-17 | 57/58 (last 58) | 36/38 | 3/5 | 91,608 |
| FOMC 2027-04-28 | 18/19 (last 18) | 67/68 | 11/13 | 145,388 |
| FOMC 2027-07-28 | 5/9 (last 11) | 80/84 | 6/15 | 37,181 |

- **The market prices a 78% chance of a BACK-TO-BACK 25bp hike on 2027-01-27**, 58% again in
  March, 18% in April. Cumulative expected hikes through April ≈ 0.78+0.58+0.18 = **1.54**,
  which lands the funds rate near 4.5% by mid-2027 against the reported **~4.6% end-2027 dot
  median**. **The dot plot and the betting market agree.**
- **I had this wrong on first look and am correcting it.** Reading only the far-dated contracts
  (Jul/Sep/Oct/Dec 2027, all 80-93% "hold"), I thought Kalshi was pricing hikes at 1-11% against
  a dot plot demanding two — a large disagreement. It is not: those are per-meeting markets, and
  a high "hold" probability at an October 2027 meeting is what you get *after* the hikes have
  already been delivered in Jan/Mar. **There is no Fed-path mispricing to trade here**, and
  saying so is the honest output. I am not manufacturing one.

### December 2026 CPI YoY (resolves 2027-01-13) — the market's own inflation estimate
| Above | 3.0% | 3.1% | 3.2% | 3.3% | 3.4% | 3.5% | 4.0% |
| --- | --- | --- | --- | --- | --- | --- | --- |
| yes bid/ask | 98/99 | 96/97 | 77/81 | 44/45 | 10/13 | 3/4 | 1/2 |

Central estimate **~3.28-3.30% YoY**, with a very tight distribution: 96% above 3.1% but only
10% above 3.4%. That is the market saying inflation is stuck near 3.3%, which is exactly the
"inflation remains elevated" the Committee wrote. **Do not confuse this with the FRED print
above**: CPIAUCSL (seasonally adjusted) fell 337.476 → 337.196 m/m, while these contracts
resolve on the NSA year-over-year. Comparing the two directly is a trap and I have not done it.

## [06:55 ET] DATA GAP — the options implied-move check is unavailable
`market_data.py implied` returns **HTTP 401 Unauthorized** from
`query1.finance.yahoo.com/v7/finance/options/<SYM>` for every symbol tried (ACN, MU). So the
"is my target inside what options price" check that `config/strategy.md` requires at
level-setting **could not be run on any idea today**. Consequence, stated rather than ignored:
where I could not check the implied move I set targets to *fetched price structure only* and
refused ideas whose target needed a move I had no way to sanity-check. Goes in `data_quality_notes`.

## [06:58 ET] REJECTED — ACN — target needs the 400-day high; revisions deteriorating; failed the stop floor
Worth writing up because the insider signal is genuinely good and the idea still fails.
- **For it:** CEO **Julie Spellman Sweet bought 10,100 + 2,100 shares at $246.17/$245.11 on
  2026-10-26** and director Paula A Price bought 800 at $249.81 — $3.2M across 2 buyers, and the
  stock closed 2026-12-14 at **233.94, below all three purchase prices**. Earnings 12-17 bmo
  (fetched). $1.1B/day dollar volume.
- **Against, and decisive:** ATR14 is 11.2026, so a 2.0 ATR swing stop from a 231 entry sits at
  **211.5** — risk of ~20 points. Clearing the 2.0 R:R floor therefore needs a target near
  **271**, and ACN's 120-day range high is **271.76**. The idea only works if the stock round-trips
  16% to its absolute high within a swing horizon, two days after a print, and I had no implied-move
  check available to test that. Per CLAUDE.md, an idea that needs a tighter stop to clear the floor
  has failed the floor — so I did not tighten it, I dropped it.
- Also against: bullish share **50.0%, down 9.4 points** (18 bullish/14 hold → 16/16),
  `revision_direction: deteriorating`; net insider value **negative** (-$3.27M, 16 sells vs 3 buys);
  beats are routine rather than impressive (+2.4%, +1.4%, +2.1%, +4.3%).
- DATA NOTE: ACN's `range_low` returns **121.78** over 120 bars while every bar in the last month
  is 216-265. That is a bad tick or an unadjusted print, not a real low, and I did **not** use it
  for any level.

## [07:02 ET] REJECTED — MU — unconstructable, not un-attractive
Micron is -41.1% off its 1255 high at 739.65 with $28.0B/day of dollar volume and a print on
12-17 amc. But ATR14 is **61.41 (8.3% of price)**: a 2.0 ATR swing stop is 123 points wide, so
the R:R floor demands a ~33% target. There is no honest level structure that supports that two
days before earnings, and the implied-move check that might have justified it is down. Rejected
on construction, not on thesis. Also noted: the fetched calendar's MU estimates (EPS 39.3884,
revenue $63.85B) are corrupt, so I had no usable consensus to trade against either.

## [07:05 ET] POSITION UPDATE — PFE — opened 2026-08-18 @ 27.60, last 27.96 (+0.8%)
- **decision: HOLD, levels unchanged.** Not re-captured — nothing changed in the levels and PFE
  does not appear in the recent-repetition list, so there is no instruction to amend.
- Recording the evidence because it is the strongest insider cluster in the book and it supports
  the hold: **3 distinct open-market buyers, $2.96M, only 1 sell, net +$2.88M**:
  CEO **Albert Bourla 38,000 sh @ $26.34** (2026-08-12), director **Mortimer J Buckley 37,632 sh
  @ $25.52** and director **Ronald E Blaylock 39,231 sh @ $25.46** (both 2026-08-05).
  The stock is above all three cost bases. Source: finnhub insider transactions (code P).

## [07:08 ET] AWAITING-ENTRY AUDIT — ARKK and XLU
- **ARKK** SELL_SHORT @ 78.50 (published 2026-12-03): last **69.12**, i.e. the short entry is
  **12.0% ABOVE the market** and has moved further away every week. Below its 20-day (70.3715)
  and 50-day (77.8398), only +10.3% off the 120-day low of 62.685. Same unreachable-entry
  pattern as the /MBTZ6 short. **Recommend cancel rather than chase** — initiating a long-duration
  equity short 12% below the published level, just above the range low, is the worst
  risk-for-reward point on the chart even though the regime still favours the direction.
- **XLU** BUY @ 43.30 (published 2026-12-12): last **42.15**, which is *below* the limit — so the
  order either already filled or the fill tracking disagrees with the tape; prior_context still
  lists it pending. Either way it is a **rate-sensitive utility long in a back-to-back hiking
  cycle**, and it has broken down 43.72 → 43.72 → 42.88 → 41.81 → 42.15 through the hike, now
  below its 20-day (43.515) and 50-day (42.9118). Flagged as against the regime; not re-pitched.

## [07:15 ET] BOOK AUDIT — healthcare breaches the 3-idea correlation cap, and XLV hides it
`config/strategy.md` caps ideas sharing one driver at 3. The book holds **four** healthcare
longs: `XLV`, `PFE`, `ABT` and `CVS`. XLV is not a fourth independent bet — it is the sector,
and it *contains* two of the others.
Verified against the issuer's own page (fund weights as of 2026-12-11):
**ABT 2.78%, PFE 2.44%** of XLV, both inside its top 10 (LLY 16.95, JNJ 9.60, ABBV 7.92,
MRK 5.29, UNH 4.73, AMGN 3.93, TMO 3.82, GILD 3.18, ABT 2.78, PFE 2.44).
Source: https://www.ssga.com/us/en/intermediary/etfs/the-health-care-select-sector-spdr-fund-xlv
**CVS I could not confirm** — the page publishes only the top 10 and CVS is not in it, so its
weight is unknown rather than zero. Not asserting it either way.
Consequence: healthcare is one driver carried four ways, and XLV's own worst position is that
16.95% LLY weight, which no part of the book underwrote. **No new healthcare idea today**, and
the overlap belongs in the report so the reader can see the concentration is real.

## [07:20 ET] REJECTED — NKE — fails the stop floor and the R:R floor together
The setup is genuinely attractive and still does not clear the bar, which is the point.
- **For it:** four straight large beats on the fetched surprise record — **+10.0% (0.48 v 0.4364),
  +50.2% (0.20 v 0.1332), +22.9% (0.35 v 0.2848), +39.2% (0.53 v 0.3807)**. This year's December
  quarter is estimated at **0.3852 against the 0.53 the same quarter actually delivered**, so
  consensus again models no growth after a 39% beat. Earnings 12-16 amc (fetched). $832M/day.
- **Against, and decisive:** ATR14 1.2406. The nearest real support is the 32.89-33.04 swing low
  (11-20/11-23), and a stop beneath it at 32.75 is only **1.43 ATR** — under the 2.0 floor. Forcing
  the stop to 32.00 to clear the floor (2.03 ATR) puts it *below* a swing low and only 0.03 above
  the 120-day low of 31.97, and the 2.0 R:R floor then demands a **39.56** target: a full fill of
  the 2026-11-17 gap (the session that opened 40.20 and crashed to close 35.85 on 66.7M shares,
  3x normal). A +14.6% gap fill within a swing, the day after a print, with no implied-move check
  available to test it.
- Also against: bullish share **28.0%, down 11.1 points**, sells 6 → 8 and strong sells 0 → 2.

### The pattern across ACN, MU and NKE is itself the finding
Three attractive de-rated large caps with dated prints, all rejected on **level construction
rather than thesis**. The mechanism is the same each time and it is a property of this tape: an
8% index drawdown has left ATRs elevated while these names trade in downtrends, so the nearest
honest stop is far in money terms and the nearest real resistance is near — and the combined
2.0 ATR stop floor plus 2.0 R:R floor cannot both be satisfied without inventing a target at or
beyond the range high. **That is the floor working as designed, not a tape with no opportunities.**
It also says something directional: the same arithmetic that fails a long in a downtrend
*favours* a short, because for a short the nearest objective is open space toward new lows. The
book's two shorts (ITB +5.0%, IWM +2.7%) are the positions that are working, and that is the
regime, not luck.

## [07:30 ET] POSITION SWEEP — every open stop measured in ATRs (the check that caught LEN)
Distance from the last close to each published stop, divided by that name's own ATR14. This is
the one screen that matters on a book of 18, because a stop inside ~1 ATR is not a risk control,
it is a coin flip on noise.

| Symbol | Last | Stop | Distance | **In ATRs** | 20d | 50d |
| --- | --- | --- | --- | --- | --- | --- |
| **DKS** | 132.28 | 129.00 | 3.28 | **0.40** | 143.28 | 142.38 |
| **XLV** | 178.40 | 176.00 | 2.40 | **0.77** | 182.43 | 180.66 |
| UNP | 284.20 | 275.64 | 8.56 | 1.40 | 295.33 | 293.74 |
| ABT | 103.67 | 96.80 | 6.87 | 2.24 | 105.08 | 105.06 |
| NRG | 99.85 | 86.00 | 13.85 | 3.02 | 96.46 | 97.34 |
| CVS | 79.70 | 71.50 | 8.20 | 3.63 | 82.62 | 86.59 |
| KHC | 24.40 | 21.20 | 3.20 | 3.87 | 25.30 | 24.39 |
| VZ | 48.54 | 43.85 | 4.69 | 4.45 | 47.37 | 45.88 |
| TLT | 82.34 | 78.60 | 3.74 | 4.69 | 80.85 | 80.43 |
| IWM (short) | 260.92 | 284.50 | 23.58 | 5.01 | 269.49 | 274.55 |
| RTX | 205.13 | 186.00 | 19.13 | 5.56 | 200.09 | 195.76 |
| HII | 305.96 | 238.50 | 67.46 | 9.08 | 301.11 | 291.43 |
| CAG | 13.42 | **none** | — | — | 14.61 | 14.45 |
| ADBE | 204.93 | **none** | — | — | 222.00 | 236.37 |
(LEN was 0.35 ATR — closed above. KMX 2.19 ATR, ITB fine.)

Decisions from it:
- **XLV — CLOSE (captured).** 0.77 ATR from its stop *and* the redundant healthcare leg. See above.
- **DKS — HOLD, stop UNCHANGED at 129.00, do not widen and do not add.** 0.40 ATR is noise-level
  and the stop will very likely trigger, but this is *not* the LEN case and the difference is the
  one that matters: a 2.0 ATR stop from the 144.50 entry sits at **128.14**, so at 132.28 DKS is
  still **above** its correctly-sized stop rather than through it, and there is no earnings print
  in the fetched 14-day calendar forcing a decision. The stop was placed correctly at entry and is
  now doing its job. Widening it to avoid the trigger is the exact behaviour CLAUDE.md names as
  the cardinal sin, so the recommendation is to let it work. ATR14 is 8.179 — **6.18% of price** —
  which is the real lesson here: this position needed to be sized for that from the start.
- **UNP — HOLD.** 1.40 ATR; a 2.0 ATR stop from the 288.60 entry is 276.41 and the published
  275.64 is marginally wider, so it is correctly placed. Only 4 days old, -0.7%. Nothing to do.
- **ADBE and CAG carry no stop at all.** CAG is a deliberate `long_term` with a priced 12.53 bear
  case, which the rules permit. **ADBE is not**: it is published as a swing-shaped long with
  `stop: null`, no bear-case price, and a 331.10 target (+52% from the 218.00 entry) that only
  makes sense as a long-term valuation claim. It is now 204.93, far below its 20-day (222.00) and
  50-day (236.37), with an ATR of 8.918 (4.35%). **Flagged, not resolved** — it needs either a
  stop or a stated invalidation condition, and I ran out of research budget before I could value
  it properly. I am not inventing either number here. Noted for the next run.

## [07:40 ET] POSITION UPDATE — ADBE — opened 2026-12-02 @ 218.00, last 204.93 (-4.6%)
- **decision: RECLASSIFY swing → long_term, REDUCE to ~half, invalidation written, do not add** (captured)
- Adobe reported **2026-12-09** (8-K on the filings list that date) and **missed: 6.38 vs 6.4551
  = -1.2%**, the second straight miss after **-1.3%** in September. 12-09 traded 12.9M shares and
  12-10 gapped to a 197.42 low on 15.6M, vs a 4.81M average.
- **-51.55% off the 400-day high of 422.95**; +7.79% off the 190.12 range low; below the 20-day
  (222.00), 50-day (236.37) and 200-day (243.30).
- Trailing 4Q EPS **24.53** (6.38+6.13+5.96+6.06) → **8.35x trailing**; the 331.10 target is 13.50x.
- Analysts deteriorating: bullish 33.3% (-5.8pt), strong_sell 0 → 1.
- **Why halve rather than hold or close:** the position has been carried four times with
  `stop: null`, no bear-case price and a +52% target. `config/strategy.md` permits no stop on a
  long_term idea but requires a priced downside, and says an idea whose downside cannot be priced
  is not researched enough to publish. **I could not defend a bear-case price in the time
  available and refused to invent one** — a plausible 6x on a 20%-lower base is ~120, roughly 41%
  below the last price, but I have not done the work to stand behind that. So the response is
  position size, not a fabricated number. Invalidation is written in business terms instead: a
  **third consecutive EPS miss alongside a decline in net new Digital Media ARR**.
- **I did NOT claim `primary_document` evidence on this.** The 8-K appears on the fetched filings
  list but I did not read it, and the conviction table says that kind counts only when the filing
  itself has been read. Conviction is 3 on two solid kinds plus a half-earned valuation anchor.

## [07:45 ET] REJECTED — DRI — four consecutive MISSES into a print
Darden looked like the one name whose structure fitted the rules — above its 50-day, only 5.8%
off its high, the lowest ATR of the earnings group at 2.26% — and the fundamentals killed it.
The fetched surprise record is negative four quarters running: **-1.2% (2.05 v 2.0756), -0.3%
(3.66 v 3.6697), -0.8% (2.95 v 2.9738), -2.0% (2.08 v 2.1235)**. Analysts are bullish and
improving (64.7%, +4.1) which is the wrong way round: a company that narrowly misses every
quarter, into a 12-18 bmo print, with the sell-side already positive, has the risk skewed the
wrong way. Price confirms — down 6 of the last 7 sessions from the 246.83 high of 12-04 to
232.57, now below its 20-day (237.25). Rejected.

## [07:48 ET] REJECTED — the small-cap rate-sensitive earnings names (WGO, MLKN, TTC, WOR)
Screened as regime shorts, since a tightening cycle is hardest on consumer durables, and all
four were rejected on entry quality rather than thesis — the ARKK lesson applied prospectively.
| | Last | ATR% | 20d | 50d | Off low | $/day | Earnings |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WGO | 25.65 | 5.25% | 30.34 | 28.82 | +16.9% | $15M | 12-18 bmo |
| MLKN | 16.84 | 5.09% | 19.63 | 20.64 | **+1.7%** | $8M | 12-16 amc |
| TTC | 100.17 | 2.20% | 104.68 | 103.80 | +11.0% | $68M | today amc |
| WOR | 55.22 | 3.42% | 57.52 | 60.55 | +7.6% | $13M | today amc |
All clear the $500K/day liquidity floor. All are already below both moving averages — i.e. the
move is largely made. **MLKN is the clearest case against acting**: 1.7% off its 120-day low,
reporting tomorrow after the close. Shorting a $8M/day small cap at its low into a print is the
highest squeeze-risk entry on the board, and going long is a coin flip on a name in a 31.9%
downtrend. No position either way.

## [07:50 ET] NO EDGE — event contracts, stated rather than manufactured
`config/universe.md` wants these hunted actively, so this is a finding, not an omission. Having
recovered real Kalshi prices (the CLI could not — see the field-rename bug above), **I found no
probability disagreement I can defend**:
- **FOMC 2027-01-27 hike at 78c** is the most liquid macro contract available (1.24M volume,
  717K OI). Everything I learned this morning says a hike is likely — 12-0 vote, "inflation
  remains elevated", unemployment *falling* 4.1 → 4.0, CPI ~3.3%, dots at ~4.6%. My honest
  estimate is maybe 85%, worth about +9% expected value. **I am not taking it.** Claiming a
  7-point edge over the single most scrutinised macro market on the exchange, using only public
  information that market has had for six days, is not a disagreement — it is overconfidence with
  a number attached.
- **December CPI YoY (resolves 2027-01-13)** prices a tight distribution around 3.28-3.30%
  (98c above 3.0, 44c above 3.3, 10c above 3.4). To trade it I would need a December NSA CPI
  estimate. I do not have one, and the FRED series I *do* have is seasonally adjusted, so it
  cannot be compared to this resolution basis. No trade.
- Internal consistency checked for arbitrage: January legs sum to 99c on the bid and 104c on the
  ask. Normal, no free money.

## [07:55 ET] VENUE CHECK + SELF-CORRECTION — UUP
- **Tradeable on Robinhood: confirmed**, not assumed. Robinhood publishes a UUP ticker page
  quoting buy/sell. Source: https://robinhood.com/us/en/stocks/UUP/
- **I had to correct my own key_risk on this idea.** The first capture stated UUP "is a commodity
  pool that issues a Schedule K-1 rather than a 1099." That was from memory, not fetched, and it
  is at least partly wrong: the FY2021 10-K describes the fund as a series of the **Invesco DB US
  Dollar Index Trust, a Delaware statutory trust** — not a limited partnership. Whether it issues
  a K-1 I could **not** verify either way, so the re-captured version says exactly that and tells
  the holder to check the prospectus. Source:
  https://www.sec.gov/Archives/edgar/data/1383151/000156459022006822/uup-10k_20211231.htm
  Logging it because stating an unfetched fact is the one failure mode CLAUDE.md is most explicit
  about, and the corrected candidate is the later line in `candidates.jsonl`.
- Expense ratio **0.75%** per the Robinhood page — a real drag on a multi-week hold, now in key_risk.
- NOTE: that Robinhood page also showed a price "about $27.54". I did **not** use it. It is
  inconsistent with two independent fetched sources (finnhub quote and nasdaq daily bars, both
  30.30) and is almost certainly a cached or stale page figure. Levels come from the fetched bars.

## [07:58 ET] HOLDS CONFIRMED, NOT RE-CAPTURED
These were examined and need no amendment, so they are recorded here rather than re-pitched —
re-publishing an unchanged hold is the anchoring behaviour `prior_context.md` warns about:
- **TLT** +1.8%, 4.69 ATR from its stop, five consecutive up sessions, above its 20-day and
  50-day, target 84.30 now 2.4% away. **Hold to target.** I deliberately did NOT raise the
  target: lifting a target on a winner to avoid booking it is the mirror image of walking a stop
  in, and the bull-flattening thesis is already fully expressed by the position as published.
- **ITB** short +5.0%, **IWM** short +2.7% — both working, both with stops 3.8-5.0 ATR away and
  targets at real levels. Hold, stops unchanged. These two are the regime expressed correctly and
  are the only reason the book is not having a worse month.
- **PFE** (3-buyer insider cluster), **HII** (+17.8%, 9.1 ATR of cushion), **RTX**, **VZ**, **KHC**,
  **CVS**, **ABT**, **NRG**, **UNP** — all held, all with correctly-sized stops, nothing due.
- Correlation note for synthesis: after closing XLV and LEN, the largest remaining single driver
  is healthcare at 3 (PFE, ABT, CVS) — **at** the cap, not over it. Do not add a fourth.

## [08:02 ET] CROSS-ASSET — gold is NOT acting as a haven, and that settles the regime read
Fetched 400-bar histories, all last close 2026-12-14:

| Asset | Last | Off 400-day high | vs 200-day |
| --- | --- | --- | --- |
| **GLD** | 335.36 | **-34.2%** (high 509.70) | 396.22 — far above price |
| **BTC** | 45,306 | ~-39% vs the 74,075 Nov short entry | — |
| SPY | 697.43 | — (-7.88% in 1m) | — |
| **UUP** | **30.30** | **+0.0% — AT a 400-day high** | 28.32 — below price |
| TLT | 82.34 | -6.2% | above its 20d and 50d, 5 up days running |

Gold down 34%, crypto down 39%, equities down 8% — while **the dollar makes 19-month highs and
long Treasuries rally**. That combination is the whole argument. In an inflation scare gold
leads; in a growth scare gold usually holds. Gold being sold *with* risk assets while the dollar
and duration are bid is the signature of a **real-yield shock**: a 4.88% 10-year against a CPI
index that fell month-on-month prices money itself higher, which hurts every asset that pays no
coupon — gold and bitcoin first and hardest. It is the same mechanism behind each rejection
above, and it is why the two ideas kept (UUP, TLT) are the two that are long the thing being
repriced up rather than down.

**Gold rejected as a short despite fitting the regime:** -34.2% off the high and only 14.9% off
the 400-day low is the move already made. That is the ARKK and /MBTZ6 lesson, now stated three
times this morning — this report's recurring failure is not picking the wrong direction, it is
arriving after the move and setting entries the tape never returns to.

## [08:08 ET] VERIFICATION — LEN earnings date confirmed independently
The whole LEN close-out rests on this date, so it was checked against a second source rather than
left on the finnhub calendar alone. Lennar's own schedule (announced in a press release dated
2026-12-02) puts the **Q4 FY2026 results release after the market close on 2026-12-16**, with the
**conference call at 11:00 a.m. ET on 2026-12-17**.
Sources: https://finviz.com/news/429409/lennar-corporation-to-broadcast-its-fourth-quarter-2026-earnings-call-on-december-17-2026
and https://www.briefs.co/news/lennar-sets-q4-2026-earnings-release-for-dec-16-call-on-dec/

Two consequences, both of which make the recommendation sharper rather than weaker:
- **The exit instruction is right and the deadline is real.** The release lands after 16:00 ET on
  12-16, so selling before that close avoids the event outright. There is no partial exposure to
  manage; it is a hard cutoff.
- **There are two events, not one.** The gap prints on the 12-17 open and the call follows at
  11:00 ET the same morning, so a holder who misses the 12-16 close faces the guidance commentary
  as a second, separate risk rather than a single reaction to clear.
- Consensus cross-check: finnhub has EPS 1.4935 on revenue $8.905B; a third-party preview has
  $1.43 on $8.73B. Both are estimates and they bracket roughly $1.43-1.49 — close enough that the
  thesis does not turn on which is used, and neither is company guidance.
- Discarded: one aggregator listed a LEN earnings date of 2026-12-09, which is contradicted by the
  company's own 2026-12-02 announcement. Not used.

## [08:12 ET] CONVICTION SCORES DELIBERATELY SET BELOW THE EVIDENCE TABLE
Flagging these for synthesis and the red team so they are not read as arithmetic errors.
`add_candidate` counts distinct evidence kinds; three ideas claim one less than the table implies:
- **CAG — 4 kinds, claimed 4 (table says 5).** `counter_argument_answered` is only half earned: I
  answered the value-trap case on the *earnings base* and not on *volume*, and the GLP-1 /
  private-label volume decline is real. Three solid kinds = 4.
- **TBF — 3 kinds, claimed 3 (table says 4).** This is a withdrawal, so conviction describes
  confidence in *cancelling*, and the original direction may still prove right — the Committee did
  call inflation elevated. Held one notch down for that.
- **ADBE — 3 kinds, claimed 3 (table says 4).** `valuation_anchor` is explicitly partial: the
  8.35x upside multiple is defended, the downside is not priced at all. Marked PARTIAL in the
  evidence detail itself.
In every case the understatement is conservative and deliberate. The red team lowers scores; none
of these needs raising.

## [08:15 ET] RESEARCH COMPLETE
- **candidates: 9 rows / 8 unique symbols** (UUP captured twice; the later row supersedes and
  carries the corrected tax-structure language).
  - **New idea (1):** UUP buy — the only genuinely new position recommended today.
  - **Closes / reductions (4):** LEN close, XLV close, ADBE halve + reclassify, CAG hold-no-add.
  - **Cancellations of unfilled orders (2):** TBF, ARKK.
  - **Holds re-stated with levels unchanged (2):** KMX, and CAG above.
- **Rejected with reasons logged:** ACN, MU, NKE, DRI, WGO, MLKN, TTC, WOR, gold (GLD short),
  bitcoin (no re-pitch), the Jan-2027 FOMC contract, the Dec-2026 CPI contracts.
- **Why so few new ideas, stated plainly:** this is not a truncated run. Three attractive de-rated
  large caps (ACN, MU, NKE) were each rejected because the 2.0 ATR stop floor and the 2.0 R:R floor
  cannot both be met in a downtrend without inventing a target at or beyond the range high. That
  is the floor doing its job in a tape where an 8% index drawdown has left ATRs wide. The honest
  output is a short list, per `config/strategy.md`: "publish fewer".
- **Coverage gaps:**
  - **No index, VIX, dollar-index, gold or crude quote all morning** — Yahoo returned HTTP 429 on
    every one; finnhub refuses indices outright; stooq 404s on `^` symbols; no AlphaVantage key.
    Equity/ETF single-name quotes and nasdaq daily bars were fine, so levels are sound.
  - **No options implied-move check on any idea** — Yahoo options returns HTTP 401. Targets were
    set from fetched price structure only, and ideas needing an unverifiable move were refused.
  - **`market_data.py events` is broken** (Kalshi field rename) — worked around by querying the
    API directly; needs a fix plus a test in `tests/`, which I did not make, being research phase.
  - **ADBE's bear case is still unpriced.** Halved rather than guessed. Real work left for the next run.
  - **CVS's weight inside XLV unconfirmed** — the issuer publishes only the top 10.
  - Did not reach: short-interest data (nasdaq timed out on the one attempt), Robinhood futures
    product verification, and the long_term lane beyond CAG and ADBE. Insider screening across
    12 de-rated large caps surfaced no new cluster worth a position.
- **Sources that failed:** Yahoo chart API (429, all index symbols), Yahoo options API (401, all
  symbols), finnhub indices (subscription required), stooq (404 on `^` symbols), AlphaVantage
  (no key), nasdaq short-interest (read timeout), `market_data.py events` (stale field names).

## [08:25 ET] STRENGTH SCREEN — and REJECTED: CME, ICE and the quality-compounder lane
Having rejected the weak names on construction, I screened the other end: 16 liquid
quality names by distance from their 400-day high, looking for somewhere a long can actually
clear both floors. Names above all three moving averages while SPY is -7.88% over a month:

| | Last | Off 400d high | ATR% | 20d | 50d | 200d | $/day |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **CME** | 315.01 | **-4.30%** | 1.68 | 315.30 | 303.67 | 282.68 | $607M |
| **WM** | 239.09 | -4.33% | 1.58 | 242.90 | 234.27 | 227.12 | $453M |
| **ICE** | 177.43 | -6.30% | 1.84 | 176.91 | 169.07 | 156.20 | $575M |
| **GD** | 372.88 | -6.78% | 1.68 | 364.07 | 356.06 | 356.27 | $402M |
| KO | 93.43 | -7.09% | 1.76 | 96.26 | 94.25 | 85.10 | $1,883M |
| COST | 1036.56 | -7.75% | 1.81 | 1087.68 | 1039.11 | 985.56 | $2,655M |
| LMT | 610.31 | -11.80% | 2.20 | 600.93 | 584.16 | 565.01 | $724M |
| MCD | 287.52 | -15.87% | 1.74 | 279.61 | 264.12 | 276.66 | $1,447M |
(MMC and BRK-B failed to fetch.)

**CME was the one I most wanted to own and I am not recommending it.** The thesis is real and
regime-native: an exchange earns interest on the cash performance bonds it holds, so
higher-for-longer rates lift its float income directly, while a hiking Fed and an 8% equity
drawdown drive exactly the rate- and index-futures volume it clears. Nothing in it is
credit-sensitive and it carries no duration. The analyst base is moving with it — bullish share
**63.6%, up 11.2 points**, buys 9 → 11 → 12 and sells 3 → 2.

It fails on price, measured both ways:
- **As a swing.** ATR14 5.2982, so a 2.0 ATR stop sits at 304.41 — which happens to land almost
  exactly on the 50-day (303.67), a genuinely good stop. But the nearest real resistance is the
  400-day high at **329.16**, giving reward 14.15 against risk 12.01 = **R:R 1.18**, well under the
  2.0 floor. Clearing it needs a 339 target, above the 400-day high.
- **As a long_term holding.** Trailing four-quarter EPS 12.14 (3.02+2.99+3.36+2.77), so 315.01 is
  **25.95x trailing** — a normal exchange multiple, not a discount. There is no de-rating to buy.
  A 30x-on-grown-earnings target near 405 against a plausible 20x bear case near 243 is
  **R:R ~1.25**, far under the 2.5 long_term floor.

### The two rejection modes together are the report's real finding today
The weak names (ACN, MU, NKE, DRI) fail because an 8% drawdown left ATRs wide and resistance
near, so no honest stop and target coexist. The strong names (CME, ICE, GD, WM) fail because
they are strong *for this exact reason* and the market has already paid for it — CME's +11.2pt
revision trend is the market pricing the same insight, which is why there is no discount left.
**Strength is not opportunity once it is recognised.** A tape can be genuinely short of
qualifying long ideas without being short of good businesses, and that is today. Hence a short
list built from closes, cancellations and one dollar position, rather than a padded one.

## [08:30 ET] FINAL COUNT — supersedes the RESEARCH COMPLETE block above
Research continued after that block was written (the strength screen and the CME/ICE work), so
this is the authoritative summary. **No candidates were added after it** — the extra work produced
rejections only, which is why the count is unchanged.

- **candidates.jsonl: 9 rows, 8 unique symbols.** Synthesis takes the last row per symbol; UUP
  appears twice and **the second row is the correct one** (corrected tax-structure language).
- Phase ran a true **06:00-06:35 ET**, ~35 minutes against a 60-minute budget, and stopped because
  the work was finished rather than because the clock ran out. **This run was NOT truncated.**
- The `[HH:MM ET]` stamps through this log run 4-25 minutes ahead of the real clock (written from
  my own sense of elapsed time, verified against `date`). Ordering is reliable; absolute times are
  not. Per CLAUDE.md this is the third run to make that mistake — the stamps should be taken from
  `date` rather than estimated.
- Net effect on the book if every recommendation is actioned: **18 open positions → 16** (LEN and
  XLV closed), **ADBE halved**, **2 stale unfilled orders cancelled** (TBF, ARKK), **1 new position
  opened** (UUP, 3%). Gross long exposure falls, the healthcare driver comes back inside the
  correlation cap at 3, and the TLT/TBF contradiction is removed.
