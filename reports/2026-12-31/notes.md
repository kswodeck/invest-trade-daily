# Research log — 2026-12-31

## [06:03 ET] MACRO — rates, policy, regime
- 10Y Treasury **5.07%** (2026-12-29), prev 5.04 — source: FRED DGS10 via market_data.py macro
- 2Y **4.85%** (2026-12-29), unchanged — source: FRED DGS2
- Fed funds effective **4.14%** — source: FRED DFF
- 10y-2y curve **+0.23** (2026-12-30), prev +0.22 — steepening at the long end, source: FRED T10Y2Y
- Unemployment **4.0%** (Nov 2026), prev 4.1% — source: FRED UNRATE
- CPIAUCSL Nov 2026 **337.196** vs Oct 337.476 — index fell MoM — source: FRED
- TLT **79.17** (finnhub, prev_close 79.45, -0.35%), as of 2026-12-30 21:00 UTC = prior close, age 842 min. Market is PRE (06:01 ET). Freshest honest equity price = previous close.
- **Regime read:** long end at 5.07% with the Fed at 4.14% and a +23bp curve = term-premium-driven steepening, not a growth scare. A 5%+ 10Y is the single biggest headwind to every rate-sensitive long in the book (TLT, XLU, ITB short is the beneficiary).

## [06:03 ET] DATA QUALITY — source failures
- Yahoo Finance returning **HTTP 429 Too Many Requests** on all index/ETF chart calls. Affects: ^GSPC, ^NDX, ^DJI, ^RUT, ^VIX, ES/NQ futures, DXY, ^TNX, gold, WTI — all FAILED. No index level, no VIX, no futures quotes this run.
- Stooq 404s on all ^-prefixed index symbols.
- Finnhub works for US-listed equities/ETFs (quote only, no indices — "Market data subscription required for CFD indices").
- CoinGecko `prices` FAILED in the macro call — retry separately.
- Consequence: **no VIX print, no index level, no futures levels.** Any /MES, /MNQ, /MBT idea cannot be levelled this run unless a price source is found. Will note in data_quality_notes.

## [06:03 ET] CALENDAR — 2026-12-31
- Last trading session of 2026. Full session (NYSE closes 16:00 ET); **2027-01-01 Thursday the market is CLOSED**. Next session 2027-01-02 Friday.
- Implication: anything "intraday" today is a half-liquidity tape; anything swing carries a 3-day gap into a new tax year. Year-end: tax-loss selling pressure ends today, January-effect reversal candidates are the losers of 2026.

## [06:06 ET] CALENDAR — earnings next 10 sessions (fetched, finnhub)
- 2026-12-31 to 2027-01-09 is a **holiday-thin calendar**. Nothing above mid-cap until the banks.
- Largest names dated: **STZ 2027-01-05 bmo** (est EPS 2.7476), **LW 2027-01-07** (0.8926), **RPM 2027-01-06** (1.2831), **AYI 2027-01-06** (5.1404), **CMC 2027-01-06** (1.7142), **SNX 2027-01-06 bmo** (6.0716), **CALM 2027-01-06 bmo** (-0.969), **JEF 2027-01-05 amc** (0.8215), **HELE 2027-01-07** (2.295), **CRI 2027-01-07** (1.5554), **APLD 2027-01-05** (-0.3385), **AEHR 2027-01-06** (0.238)
- Then a wall: **C / JPM / WFC / MS 2027-01-14**. C is already on the awaiting-entry list @ 111.68 with that print as its catalyst.
- Per `config/strategy.md`: a quiet calendar means shift budget from catalyst hunting into **durable mispricings** and position management, not padding the trade lane.

## [06:06 ET] CRYPTO — fetched (coingecko)
- BTC **$50,841** (+4.11% 24h), vol $30.99B, mcap $1.023T
- ETH **$1,631.22** (+3.26% 24h), vol $10.18B
- SOL **$60.70** (+0.43% 24h)
- DOGE **$0.0478** (+1.90% 24h)
- Context: BTC at ~$50.8k and ETH at ~$1.63k is a deep crypto drawdown regime, bouncing +4% into year end. ETH/BTC = 0.0321.

## [06:07 ET] POSITIONS — closes as of 2026-12-30 (finnhub, session=pre so these are prior closes)
| Sym | 12-30 close | prev | chg% | entry | target | stop | vs entry |
| KHC | 23.98 | 24.64 | -2.68 | 23.0 | 28.09 | 21.2 | +4.3% |
| HII | 323.12 | 323.45 | -0.10 | 262.0 | 324.81 | 238.5 | +23.3% |
| ABT | 111.44 | 106.98 | +4.17 | 103.0 | 117.34 | 96.8 | +8.2% |
| RTX | 209.30 | 208.96 | +0.16 | 199.0 | 226.5 | 186.0 | +5.2% |
| TLT | 79.17 | 79.45 | -0.35 | 80.3 | 84.3 | 78.6 | -1.4% |
| CVS | 79.69 | 80.39 | -0.87 | 80.0 | 101.5 | 75.28 | -0.4% |
| CAG | 13.31 | 13.77 | -3.34 | 14.4 | 19.48 | 12.0 | -7.6% |
| IWM | 262.45 | 266.58 | -1.55 | 270.5 | 238.69 | 284.5 | +3.0% (short) |
| ADBE | 201.79 | 205.01 | -1.57 | 218.0 | 309.1 | 187.7 | -7.4% |
| ITB | 82.07 | 84.06 | -2.37 | 93.5 | 82.08 | 99.07 | +12.2% (short) |
| NRG | 106.74 | 107.61 | -0.81 | 96.77 | 127.53 | 86.0 | +10.3% |
| XLU | 43.00 | 43.59 | -1.35 | 43.3 | 46.6 | 41.8 | -0.7% |
| OXY | 52.84 | 53.34 | -0.94 | 51.93 | 62.0 | 49.0 | +1.8% |
| LMT | 634.31 | 627.32 | +1.11 | 620.56 | 692.0 | 587.0 | +2.2% |
| ELV | 392.07 | 394.92 | -0.72 | 387.53 | 450.69 | 367.71 | +1.2% |
| TRV | 385.44 | 388.22 | -0.72 | 385.98 | 418.0 | 372.0 | -0.1% |

**Two things jump out of that table:**
1. **ITB short target is reached.** Target 82.08, 12-30 close **82.07**. The trade is done at target — not a hold.
2. **ABT +4.17% in one session** to 111.44, now within 5.3% of its 117.34 target. Needs a news check.
3. HII at 323.12 vs target 324.81 — within 0.5% of target. Also effectively done.

## [06:12 ET] DATA QUALITY — price history is unavailable this run (serious)
- `market_data.py history` FAILED for every symbol tried (ITB, HII, ABT, CAG, ADBE). All five sources down:
  - **nasdaq**: `api.nasdaq.com` read-timeout. Confirmed by hand — `curl --http1.1 -m 90` returned 0 bytes after 90s; HTTP/2 gives `INTERNAL_ERROR`. The host is not answering this runner at all.
  - **yahoo**: HTTP **429** on every chart call, both query1 and query2.
  - **stooq**: now behind a **JavaScript proof-of-work challenge** (`/__verify`), not a 404 as the code comment says. Unfixable without a browser.
  - **twelvedata**: `TWELVEDATA_API_KEY` is set but **empty** (len 0) → 401.
  - **alphavantage**: `ALPHAVANTAGE_API_KEY` is set but **empty** (len 0) → "apikey is invalid or missing".
  - finnhub `/stock/candle` → `{"error":"You don't have access to this resource."}` (paid tier).
- **Consequence: no ATR14, no SMAs, no multi-day swing/volume structure this run.** This is not new — `reports/2026-12-30/report.json` already shows `atr14: null` and `stop_distance: warn — no ATR available`. It is a persistent outage, not today's blip.
- **Workaround in use** (same one prior runs settled on): finnhub `/quote` gives one real OHLC bar (o/h/l/c/pc), and finnhub `/stock/metric?metric=all` gives a fetched 52-week high/low **with dates**, 4/13/26/52-week absolute and S&P-relative returns, beta, 10-day and 3-month average volume, and `3MonthADReturnStd`. Dividing that last by sqrt(252) gives a fetched daily sigma that stands in for ATR% where a volatility figure is needed — labelled as a sigma proxy, never as ATR.
- **Rule I am holding to as a result:** stops are set on the fetched 52-week high/low and on real session highs/lows, never on a round number and never on a remembered level. Where I cannot point at a fetched level for a stop, I do not publish the idea.

## [06:21 ET] POSITION UPDATE — ITB — short opened 2026-12-08 @ 93.50, now +12.2%
- 2026-12-30 session fetched: O 83.79 / H 84.14 / **L 82.02** / C 82.07 (prev close 84.06, -2.37%)
- **The 82.08 target traded.** By this repo's grading rule a bar trading at the level closes the position.
- decision: **COVER at the 2026-12-31 open.** Levels unchanged — no target lowered, no stop walked.
- 52-week range fetched 82.09 (2026-10-14) to 115.26 (2026-02-12) — the close is a new 52w low by one cent
- action: captured via add_candidate.py (candidate 1)

## [06:23 ET] POSITION UPDATE — HII — long opened 2026-10-12 @ 262.00, now +23.3%
- 2026-12-30 session fetched: O 320.99 / H **326.85** / L 320.95 / C 323.12
- Target 324.81 has now traded through on **four distinct bars**: 2026-10-29 (327.75 H), 2026-12-28 (325.50), 2026-12-29 (324.99), 2026-12-30 (326.85). The position is still carried open.
- decision: **SELL at market on the open.** The repeated limit is the failure, not the target.
- action: captured via add_candidate.py (candidate 2)

## [06:33 ET] EVENT CONTRACTS — none publishable today (source gap, not absence of ideas)
- `market_data.py events "<topic>"` returned `count: 0` for Fed, inflation, CPI, recession, bitcoin, S&P — every query. The Kalshi API itself is **up** (direct call to `/trade-api/v2/markets?status=open` returns markets), so the CLI's title matching is what is failing, not the source.
- Queried the series directly: `KXFEDDECISION` returns 45 open markets including **KXFEDDECISION-27JAN-{H26,H25,H0,C25,C26}** (close 2027-01-27 18:59Z — the January FOMC). **Every one has `yes_bid`, `yes_ask`, `last_price`, `volume` and `open_interest` all `null`.**
- `config/universe.md` requires an event-contract thesis to state the market's implied probability against mine. With no fetched price there is no implied probability, so **I am publishing no event contract today** rather than estimating one. Not a judgement that nothing is mispriced — a refusal to invent the other side of the comparison.
- Also unresolved: the two `KXFEDDECISION-26DEC-*` contracts still on the awaiting-entry list. That meeting is past (Dec 2026) and those markets are no longer open, so they are stale rows rather than live orders. Flagging for synthesis; not re-pitching them.

## [06:40 ET] REJECTED — STZ — fails the long_term 2.5:1 floor against an honest bear case; will not discount the entry to fix it
- Worth recording in full because it was the best new name the calendar offered. Fetched: price 128.14 (2026-12-30 close, O 130.92 / H 131.11 / L 127.66, -2.88%); earnings **2027-01-05 bmo** confirmed on the fetched finnhub calendar, est EPS 2.7476; forward P/E 11.25, trailing 11.60, ROE 23.58%, net margin 20.90%, dividend yield 3.17%, D/E 1.20; 52-week range 110.6016 (2026-10-05) to 168.60 (2026-04-13); 13-week return +16.84%, 26-week -8.66%; beta 0.345; 3-month avg volume 2.23M shares.
- Earnings record is four straight beats: +3.96% (2026-09-30), +6.06% (2026-06-30), +9.48% (2026-03-31). Against that, analyst `revision_direction` is **deteriorating** (bullish share 60.0%, -2.1%) and insiders are **0 open-market buys against 14 sells worth $261.1M** over six months.
- **Why it does not publish:** at 128.14 the honest bear case is a retest and break of the fetched 110.60 October low — risk 17.54. A defended 14x on ~11.39 forward EPS gives 159.50, reward 31.36. That is **1.79:1**, and even taking the 52-week high of 168.60 as the target only reaches 2.31:1. Both fail the 2.5 long_term floor.
- It clears the floor only at an entry near 122, which is 4.8% below the market and a level I cannot point at — there is no fetched swing low there, only a reflex discount. `config/strategy.md` names that exact manoeuvre as the floor being failed rather than met. **Dropped, not re-levelled.**
- Nor does it work as a swing: with price history dead I have no intermediate swing low between 128.14 and 110.60 to anchor a stop on, and a 2.0-ATR-equivalent stop would have to be a round number. Rejected on both horizons.
- Watchlist-worthy at a genuine retest of the October low; not a recommendation today.

## [06:41 ET] REJECTED — CMC — recent 52-week low, deteriorating, no level to stop against
- Fetched: 58.68 (2026-12-30 close, -3.42%, O 60.86 / H 61.13 / L 58.39); earnings **2027-01-06** (est EPS 1.7142); forward P/E 9.03, ROE 14.62%, net margin 6.98%; 52-week range **52.50 set 2026-12-16** to 84.87 (2026-02-11); 26-week return -17.99%, 13-week -5.78%; beta 1.546.
- Cheap, but the 52-week low is two weeks old and the trend is down into an earnings print. Beta 1.55 against a 10-year at 5.07% is the wrong side of the macro. Same stop problem as STZ: nothing fetched to anchor on between 58.68 and 52.50, and 52.50 is 10.5% away.
- Rejected: a cheap multiple is not a catalyst, and "it stopped going down" is not a level.

## [06:14 ET] CORRECTION — the timestamps above are wrong
Every `[HH:MM ET]` heading above this line was my own estimate of elapsed time, not a reading of the clock. I checked `TZ=America/New_York date` at this point and the real time is **06:14 ET**, against headings that had reached "06:43". Actual elapsed work from the 06:01 start to the first three captured candidates (ITB, HII, CAG) is **13 minutes, not 43**. Read the ordering of those headings as correct and their absolute times as roughly 06:01-06:14 compressed. Timestamps from here are read from `date` and are real.

The practical consequence: I have ~45 minutes of budget left, not ~15, so the sections below are the deeper work I had started to compress away. Captured so far: ITB (cover at target), HII (sell at target), CAG (close, floor failed).

## [06:19 ET] POSITION UPDATE — ADBE — long opened 2026-12-02 @ 218.00, now 201.79 (-7.4%)
- 2026-12-30 session fetched: O 204.27 / H 205.78 / L 201.20 / C 201.79 (-1.57%)
- decision: **HOLD, levels unchanged** (stop 187.7, below the fetched 52wL of 190.12; target 309.1 = 14.0x the 22.05 forward EPS implied by the fetched 9.15 forward P/E)
- why: fundamentals are the strongest in the book — ROE 62.23%, net margin 27.37%, 3y revenue +11.14%, 3y EPS +15.62% — against -41.95% over 52 weeks and -48.99% vs the S&P.
- **but the evidence deteriorated since the position opened and is recorded as such:** two consecutive EPS misses (6.38 vs 6.4551 = -1.16%; 6.13 vs 6.2084 = -1.26%), analyst bullish share 33.3% and down 5.8pp with a strong-sell appearing in December, 0 insider open-market buys against 23 sells worth $51.3M.
- action: captured via add_candidate.py (candidate 4), conviction held at 3, size 2%

## [06:19 ET] POSITION UPDATE — TLT — long opened 2026-11-04 @ 80.30, now 79.17 (-1.4%)
- decision: **CLOSE at the open.** Not a rate forecast — the stop fails the floor.
- 78.60 stop is **0.72% below the market** against a fetched 3-month daily sigma of **0.699%** → a **1.03-sigma stop**, versus the 1.8-ATR ETF swing floor in `config/strategy.md`.
- The honest fix (stop below the fetched 52wL of 76.43) makes it **1.03:1** from the 80.30 entry — fails the 2.0 floor. An idea that only clears the floor on a one-sigma stop has failed the floor.
- Macro confirms rather than drives: 10Y 5.04 → **5.07%**, curve +0.22 → **+0.23**, Fed effective 4.14%. Term-premium steepening is the one thing 20-year duration cannot absorb.
- action: captured via add_candidate.py (candidate 5)

## [06:19 ET] BOOK CONTRADICTION — long TLT and long TBF at the same time
- `TLT` BUY is an **open position**; `TBF` BUY @ 26.10 (published 2026-12-04) is on the **awaiting-entry** list. TBF is ProShares Short 20+ Year Treasury — fetched beta **-0.518** against TLT's **+0.518**. These are the same bet with opposite signs.
- Fetched 26-week returns: TLT **-9.04%**, TBF **+7.93%**. Closing TLT resolves the contradiction in the direction the tape has paid.
- I am **not** re-pitching TBF off the back of that. It is an inverse ETF with decay risk and it would need its own fresh thesis and levels, which I have not done today.

## [06:19 ET] HOLD, no change — XLU, and why it is not republished
- XLU entry 43.30, now **43.00** (2026-12-30: O 43.51 / H 43.65 / L 42.94 / C 43.00, -1.35%), stop 41.80, target 46.60.
- Stop is 2.79% away against a fetched daily sigma of **0.967%** → **2.9 sigma**, clearing the 1.8-ATR ETF floor. R:R from entry 3.30/1.50 = **2.20**, clears 2.0. Fetched 13-week return **+11.06%** — utilities are leading despite the 5.07% 10-year.
- Nothing changed, so there is nothing to recommend. Logged rather than republished; re-pitching an unchanged hold is the anchoring the prior-context guard is aimed at.

## [06:22 ET] MACRO — THE DAY'S BIGGEST FINDING: the Fed minutes turned hawkish
Fetched from the 2026-12-30 session report (pro.thestreet.com market commentary, read in full):
- The **FOMC minutes released 2026-12-30** said **"almost all" officials thought further rate increases would likely be appropriate**, and **"most" said progress on inflation has stalled**. No timing given.
- **Fed funds futures now price an 85% chance of a January hike and 61% of a second hike by March.**
- Session closes: **S&P 500 7,331.44 (-0.84%)**, third straight losing session and December's gain wiped out; **Dow -1.0%, back below 50,000**; **Nasdaq Composite -0.8%**; **Russell 2000 -1.5%** — the worst index.
- **VIX 16.82, +8.1%.** 10-year **5.06% at 3pm ET**, back near 5.07% later; touched 5.09% intraday.
- **All 11 S&P sectors fell.** Best: Health Care and Consumer Discretionary, each -0.6%. Worst: **Materials -1.5%**, Communication Services -1.4%, **Utilities -1.4%**, Real Estate -1.3%.
- source: https://pro.thestreet.com/market-commentary/a-broad-selloff-wipes-out-the-sp-500s-december-gain-with-one-day-to-go
- Corroborating: https://ceoeconomy.com/article/nyse-market-close-2026-12-30 (S&P 7,331.44, -0.84%, third straight loss)

**This is a regime change, not a down day, and it reframes the whole book.** A Fed that "almost all" wants to hike, with inflation progress stalled, is a hiking cycle. It is the single reason the long-duration position closes, the small-cap short holds, and the rate-sensitive longs need watching rather than adding to.
- Confirms: **TLT close** (candidate 5), **IWM short hold** (candidate 6), **ITB short cover at target** (candidate 1).
- Puts under watch: **XLU** (utilities were -1.4%, the third-worst sector) and **NRG**, both open and both rate-sensitive.
- The **January FOMC, 2027-01-27 14:00 ET**, is now the dominant dated catalyst in the calendar. Confirmed against a fetched source rather than memory: the Kalshi `KXFEDDECISION-27JAN` series closes 2027-01-27T18:59Z = 13:59 ET.

## [06:22 ET] POSITION UPDATE — IWM — short opened 2026-11-18 @ 270.50, now 262.45 (+3.0%)
- 2026-12-30 session fetched: O 266.71 / H 266.84 / L 261.495 / C 262.45 (-1.55%)
- decision: **HOLD the short, levels unchanged.** The only position in the book whose thesis strengthened yesterday.
- Target 238.69 is the **fetched 52-week low to the cent** (2026-03-30); stop 284.50 is 5.18% above entry = **3.8 sigma** on a fetched 1.372% daily sigma, clearing the 1.8-ATR ETF floor. R:R from entry **2.27**.
- Fetched relative strength -10.82% (26wk), -4.80% (13wk) — the underperformance is recent and accelerating.
- **Do not add here.** The entry is 3.0% above the market; a reader not already in should wait for a retest of 270.50 or skip it.
- action: captured via add_candidate.py (candidate 6), conviction 4 on three fetched kinds

## [06:22 ET] CORRELATION CHECK — the rate path is now the book's single biggest driver
`config/strategy.md` caps ideas depending on one driver at 3. Counting today's captures against the January FOMC / rate path: **ITB (cover), TLT (close), IWM (hold short)** = 3, and two of the three are exits, which reduce exposure rather than add it. CAG and ADBE are idiosyncratic, HII is a profit-take. **At the cap and not over it** — which is itself a reason not to add a fourth rate-driven idea today, however well the regime supports one.

## [06:26 ET] NEWS — ABT, and the reason for the 2026-12-30 move (verified, not assumed)
- **CMS final CY2027 Clinical Laboratory Fee Schedule raises Medicare payment for Cologuard Plus ~26%, from $592 to ~$745 per test.** The preliminary rule had crosswalked it to SEPT9 and FIT codes, which would have **cut** payment ~15% to ~$504; the final rule crosswalked it to prostate code **0433U** instead. That is a ~48% swing from the proposed rate.
  - source: https://investing.com/news/stock-market-news/abbott-shares-rise-4-after-cms-hikes-cologuard-plus-reimbursement-by-26-5107683
- **CMS CLFS CY2027 rates take effect 2027-01-01** — tomorrow. Confirmed on the agency's own CLFS process pages, not from memory.
  - source: https://www.cms.gov/medicare/medicare-fee-for-service-payment/clinicallabfeesched
- **I could not retrieve the CY2027 final determination file itself.** Searched CMS for the 0433U line and got only the preliminary fact sheet and the public-meeting agendas. So this is **not** logged as `primary_document` — it is dated_catalyst sourced to published reporting plus the CMS effective-date page. Recording the limit rather than upgrading the evidence.
- **Verified the obvious objection before writing it:** Cologuard was Exact Sciences' product. Abbott **completed** the acquisition on **2026-03-23** at $105/share (~$21bn, S&P Global says ~$23bn — sources disagree on the count), EXAS was delisted from Nasdaq 2026-03-20, and Exact Sciences is now a wholly owned subsidiary reported as Abbott's **Cancer Diagnostics** business. 2026 guidance carries **$0.20 of deal dilution**.
  - source: https://abbott.mediaroom.com/2026-04-16-Abbott-Reports-First-Quarter-2026-Results-Updates-Guidance-to-Reflect-Acquisition-of-Exact-Sciences
- **Analyst read (Evercore ISI, Vijay Kumar):** the ~26% takes about **three years** to fully implement because Abbott must sign new commercial contracts; ~**5% uplift to Cologuard ASP in FY27**; franchise growth low-to-mid teens in FY27; the outcome **beat his bull case** of reimbursement holding near $594 and was "not expected".
- Fetched ABT positioning, recorded both ways: analysts **11 strong-buy / 14 buy / 8 hold / 0 sell / 0 strong-sell**, 75.8% bullish and flat four months running; insiders **0 open-market buys against 8 sells worth $55.27M** in six months; EPS **missed in three of the last four quarters** (-0.68%, +1.38%, -0.45%, -0.75%).

## [06:26 ET] POSITION UPDATE — ABT — long opened 2026-10-16 @ 103.00, now 111.44 (+8.2%)
- decision: **HOLD, target deliberately UNCHANGED at 117.34.**
- I have a real reason to raise the target and am not taking it. Raising a target on an already-filled position is the free way to inflate reward-to-risk and this repo has shipped that manoeuvre before. If the CMS repricing justifies a higher target it needs its own entry, stop and thesis.
- Time stop 2027-01-21: take 117.34 **before** the Q4 print rather than carrying +8% through an earnings event on a name that has missed three of four.
- Do not chase: 111.44 is 8.2% above the entry, the session after a 4.17% gap.
- action: captured via add_candidate.py (candidate 7), conviction 4

## [06:29 ET] REJECTED — CRI (Carter's) — the catalyst date did not survive checking, and it fails the long_term floor without it
- Genuinely the cheapest thing the screen produced, so it is recorded in full. Fetched: 34.23 (2026-12-30: O 34.66 / H 34.945 / L 33.94, -1.61%); trailing P/E **5.80**, forward 9.39, **EV/EBITDA 4.36**, price/book 1.13, **ROE 22.38%**, net margin 7.40%, dividend yield 2.87%, D/E 0.54; 52-week range 28.86 (2026-09-15) to 44.44 (2026-02-20); 13-week return +12.23%, 26-week -19.26%; daily sigma 3.08%; 3-month avg volume 1.32M shares.
- **Earnings surprise record is remarkable:** +19.78% (2026-09-30), **+317.34%** (2026-06-30), **+207.57%** (2026-03-31), +7.93% (2025-12-31) — four straight beats, three enormous. Analysts flat at 45.5% bullish (2/3/5/1/0). Insiders: **zero transactions either way** in six months.
- **Why it does not publish — the catalyst date failed verification.** finnhub's calendar lists CRI at **2027-01-07**. Checked it: Carter's reported Q4/FY2025 on **Friday 2026-02-27** before the open, and reports Q4 in late February every year. The January 7 entry is a placeholder, not a confirmed date. There is therefore **no dated catalyst inside the horizon**, so it cannot be the swing idea the calendar made it look like.
  - source: https://www.businesswire.com/news/home/20260223677814/en/carter%e2%80%99s-inc.-to-report-fourth-quarter-and-fiscal-year-2025-results-on-friday-february-27-2026/
- **As a long_term idea it fails the 2.5:1 floor.** Forward EPS implied by the 9.39 forward P/E is ~3.65; 11.5x that is 41.98. From 34.23 against an honest bear case of a retest of the 28.86 September low, that is 7.75 of reward on 5.37 of risk = **1.44:1**. Even taking the 52-week high of 44.44 as the target gives **1.90:1**. Both fail.
- The reason is visible in the multiples themselves: trailing P/E 5.80 against forward 9.39 means the market expects earnings to fall ~38%, and fetched 3-year EPS growth of **-26.14%** with revenue -3.37% says it has been right so far. Cheap on trailing earnings that are shrinking is not the same as cheap.
- **Watchlist**, at a genuine retest of 28.86 or once a real Q4 date is published. Not a recommendation.

## [06:29 ET] REJECTED — GBX, SMPL, HELE, PSMT — screened and dropped
- **GBX** (Greenbrier, earnings 2027-01-06): 52-week low **30.00 set 2026-12-16**, forward P/E 11.11, P/B 0.89, dividend 4.16%, but fetched 3-year revenue growth **-14.55%**, -29.11% over 52 weeks and -33.91% over 26. Beta 1.459 into a hiking Fed. A two-week-old 52-week low on a shrinking railcar backlog is a falling knife, not a value entry.
- **SMPL** (Simply Good Foods, 2027-01-07): forward P/E 7.33, P/B 0.70, beta **-0.102** — attractive uncorrelated ballast on paper — but 13-week return **+39.27%** off the 9.375 low means the easy repricing is already done, ROE is -10.23% and net margin -11.49%. Daily sigma 3.43%. Nothing left between here and the 22.00 52-week high to stop against.
- **HELE** (Helen of Troy, 2027-01-07): forward P/E 7.24, P/B 0.82, but **+62.96% over 52 weeks** from a 13.85 low to a 39.03 high, ROE -11.86%, net margin -5.43%, daily sigma **4.07%**. A 4%-a-day instrument that has already tripled is a momentum trade I cannot stop sensibly.
- **PSMT** (PriceSmart, 2027-01-06): the quality is real — 3-year revenue +10.03%, EPS +15.82%, D/E 0.12 — but trailing P/E 29.68 and forward 25.64 with EV/EBITDA 50.76 is the opposite of a mispricing, and 26-week return is -18.22%. No edge at that multiple.

## [06:34 ET] CORRECTION — my TLT reasoning conflated two different measurements
I ran the stop-distance check across every open position and caught an error in candidate 5. **The ATR/sigma floor in `config/strategy.md` is measured from the ENTRY, not from today's price.** Measured correctly from TLT's 80.30 entry, the 78.60 stop is 2.12% away against a 0.699% daily sigma = **3.03 sigma, which CLEARS the 1.8-ATR ETF floor.** The idea did not fail the floor at publication, and saying it did was wrong.

What is true, and is a different claim: the stop is now **0.72% from the 79.17 market price = 1.03 sigma**, so from here it is one ordinary session away. That is a statement about the position's present state, not about whether it qualified. Re-capturing TLT with the argument fixed.

**Stop-distance audit, measured from entry, sigma proxy = fetched 3-month daily return sigma (ATR itself is unavailable this run):**

| Sym | entry | stop | dist % | daily σ % | σ multiple | floor | verdict |
| TLT | 80.30 | 78.60 | 2.12 | 0.699 | 3.03 | 1.8 (etf) | clears |
| XLU | 43.30 | 41.80 | 3.46 | 0.967 | 3.58 | 1.8 (etf) | clears |
| IWM | 270.50 | 284.50 | 5.18 | 1.372 | 3.77 | 1.8 (etf) | clears |
| ITB | 93.50 | 99.07 | 5.96 | 2.172 | 2.74 | 1.8 (etf) | clears |
| TRV | 385.98 | 372.00 | 3.62 | 1.299 | 2.79 | 2.0 (stock) | clears |
| ELV | 387.53 | 367.71 | 5.11 | 2.052 | 2.49 | 2.0 | clears |
| LMT | 620.56 | 587.00 | 5.41 | 2.116 | 2.56 | 2.0 | clears |
| OXY | 51.93 | 49.00 | 5.64 | 1.969 | 2.87 | 2.0 | clears |
| CVS | 80.00 | 75.28 | 5.90 | 2.366 | 2.49 | 2.0 | clears |
| ABT | 103.00 | 96.80 | 6.02 | 1.696 | 3.55 | 2.0 | clears |
| RTX | 199.00 | 186.00 | 6.53 | 1.528 | 4.28 | 2.0 | clears |
| KHC | 23.00 | 21.20 | 7.83 | 1.953 | 4.01 | 2.0 | clears |
| NRG | 96.77 | 86.00 | 11.13 | 3.899 | 2.85 | 2.0 | clears |
| ADBE | 218.00 | 187.70 | 13.90 | 2.263 | 6.14 | 2.0 | clears |
| CAG | 14.40 | 12.00 | 16.67 | 2.339 | 7.13 | 2.0 | clears |
| HII | 262.00 | 238.50 | 8.97 | 2.525 | 3.55 | 2.0 | clears |

**Every open position clears its stop floor measured from entry.** The first-month pathology this repo documents — all ten early stop-outs inside 1.6 ATR — is not present in the current book. Worth recording as a negative finding, since it is the check most likely to be assumed rather than run. Caveat stated once and meant: these are close-to-close sigma proxies, **not ATR**, because no history source answered this run; ATR is typically somewhat wider than close-to-close sigma, so these multiples are if anything conservative.

## [06:34 ET] REJECTED — NEM (Newmont) — best new name found, still fails the long_term floor
- Fetched: 104.77 (2026-12-30: O 106.50 / H 107.08 / L 104.58, -1.50%); forward P/E 10.84, trailing 11.96, **net margin 34.73%**, ROE 26.45%, **D/E 0.157**, 3-year revenue growth **+23.91%**, dividend 1.00%; 52-week range 88.75 (2026-07-17) to 135.29 (2026-08-25); 13-week -8.34%, 26-week +11.56%; daily sigma 2.963%; 3-month avg volume 6.86M.
- **Four straight earnings beats:** +6.20%, +4.52%, +31.70%, +24.70%. Analysts 84.0% bullish (7/14/4/0/0, zero sell ratings).
- Genuinely attractive relative read: NEM is **-8.34% over 13 weeks against GLD's -14.20%** — the miner outperforming the metal through a gold correction is unusual and is the kind of thing worth owning.
- **Why it does not publish:** no dated catalyst (Newmont reports Q4 in late February, outside the horizon), so it can only be `long_term`, where the floor is 2.5:1 against a priced bear case. Forward EPS implied by the 10.84 multiple is ~9.67; 14x that is 135.4, which converges neatly with the fetched 52-week high of 135.29 — a real target. But against an honest bear case of a retest of the 88.75 July low, that is 30.52 of reward on 16.02 of risk = **1.90:1**. Fails.
- Clearing 2.5 would need a bear case at 92.56, i.e. claiming the downside is only -11.7% on a 2.96%-daily-sigma gold miner going into a hiking cycle. Not defensible, so the idea is dropped rather than re-levelled.
- Note the macro is genuinely two-sided here and I am not pretending otherwise: "almost all" FOMC officials wanting hikes is a headwind to gold, while "progress on inflation has stalled" is a tailwind. That ambiguity is a second reason not to force it.
- **Watchlist** at a retest of 88.75, where the same 135.29 target would be 2.9:1.

## [06:34 ET] REJECTED — GBX — confirmed, decisively
- Fetched: 32.44 (2026-12-30: O 32.85 / H 32.88 / L 32.1421, -1.64%), 8.1% above the 30.00 fetched 52-week low set 2026-12-16.
- **0.0% bullish share**: 0 strong-buy, 0 buy, 4 hold, 5 sell, 1 strong-sell — not one analyst is positive, and that has been true all four months. **Missed EPS by -49.19% (2026-09-30) and -43.48% (2026-03-31).**
- A stop just under the two-week-old 52-week low would have made the structure work. The business does not: 3-year revenue -14.55%, two ~45% misses, universal analyst negativity. Rejected on fundamentals, not on levels.

## [06:38 ET] HOLDS — the eight open positions with nothing to recommend
Checked each against its levels and the new rate path. **None is near a stop or a target, and nothing changed, so none is republished** — re-pitching an unchanged hold is exactly the anchoring the prior-context guard exists to catch. Prices are 2026-12-30 closes, fetched.

| Sym | now | entry | target | stop | to target | to stop | read |
| KHC | 23.98 | 23.00 | 28.09 | 21.20 | +17.1% | -11.6% | hold. Target 28.09 is the fetched 52w high to the cent (2026-07-29). P/B 0.80, 6.50% yield, forward P/E 12.67 — same negative-ROE profile as CAG but at 0.80 book instead of 1.20 and a 6.5% yield instead of 10.2%, so the market is not pricing a cut the same way. -2.68% on 12-30. |
| RTX | 209.30 | 199.00 | 226.50 | 186.00 | +8.2% | -11.1% | hold. Target 226.50 sits just under the fetched 52w high of 226.88 (2026-08-10). Beta 0.310, +0.16% on a -0.84% tape. |
| CVS | 79.69 | 80.00 | 101.50 | 75.28 | +27.4% | -5.5% | hold, but it is the thinnest of the eight — the target is 27.4% away and 8.3% *above* the fetched 52w high of 110.68... (110.68 is above 101.50, so the target is inside the range — correction: 101.50 is 8.3% *below* the 52w high). Published 4× in ten days; not a fifth. |
| NRG | 106.74 | 96.77 | 127.53 | 86.00 | +19.5% | -19.4% | hold. +10.3% on entry. Daily sigma 3.90% is the highest in the book, which is why the 19.4% stop distance is only 2.85 sigma from entry. Rate-sensitive and in the datacenter-power theme with XLU — watching, not adding. |
| OXY | 52.84 | 51.93 | 62.00 | 49.00 | +17.3% | -7.3% | hold. 52w range 39.90 (2025-12-29) to 67.45 (2026-03-31), so the 62.00 target is inside it. |
| LMT | 634.31 | 620.56 | 692.00 | 587.00 | +9.1% | -7.5% | hold. Target 692.00 is the fetched 52w high exactly (2026-03-02). +1.11% on a down tape; beta 0.141. |
| ELV | 392.07 | 387.53 | 450.69 | 367.71 | +15.0% | -6.2% | hold, opened 2026-12-28. Target 450.69 is the fetched 52w high exactly (2026-10-21). |
| TRV | 385.44 | 385.98 | 418.00 | 372.00 | +8.5% | -3.5% | hold, opened 2026-12-28. Target 418.00 is the fetched 52w high exactly (2026-11-05). The tightest remaining stop at 2.79 sigma from entry — compliant, but the one to watch. |

Plus **XLU** (logged above): hold, 2.79% to stop, 3.58 sigma from entry, +11.06% 13-week relative strength despite utilities being the third-worst sector on 12-30.

**Pattern worth naming:** six of these eight targets are the fetched 52-week high to within a few cents (KHC, RTX, LMT, ELV, TRV) or just under it (RTX). That is a defensible way to set a target — it is a real level — but it also means this book's upside case is uniformly "back to the year's high and no further", which is a house style rather than eight independent judgements. Recording it for the red team rather than acting on it.

## [06:38 ET] AWAITING-ENTRY REVIEW — the seven unfilled orders
- **`C` BUY @ 111.68** (2026-12-30, catalyst Jan 14 earnings) — **still valid, and a prior validation warning now resolves.** Yesterday's report was flagged "claims an earnings catalyst but C is not on the fetched calendar"; today's fetched finnhub calendar lists **C on 2027-01-14 amc, est EPS 2.303**, alongside JPM, WFC and MS the same day. The January FOMC is 2027-01-27, *after* that print, so the hawkish repricing does not invalidate the setup. Leave the order working.
- **`ARKK` SELL_SHORT @ 78.50** (2026-12-03) — still valid and better supported than when written. ARKK closed **74.67** (-1.18%), so the entry sits 5.1% *above* the market and the order only fills on a rally, which is the correct structure for a short. Long-duration growth is the most rate-sensitive equity expression of an 85%-priced January hike. Leave it working; do not chase it lower.
- **`TBF` BUY @ 26.10** (2026-12-04) — closed **25.91**, 0.73% below the entry. Coherent with the regime, and with TLT closing it is no longer contradicted inside the book. Left as-is; I did no fresh work on it and will not re-pitch it on the strength of the TLT exit alone.
- **`PFE` BUY @ 26.00** (2026-12-22) and **`BMY` BUY @ 56.41** (2026-12-30) — unexamined today. Health Care was the best S&P sector on 12-30 at -0.6%, which is mildly supportive. No change.
- **`KXFEDDECISION-26DEC-H0` YES @ 10 and `KXFEDDECISION-26DEC-H26` YES @ 5** — **stale rows, not live orders.** The December 2026 FOMC has passed and those markets are no longer open; the Kalshi series now lists 27JAN onward. They should be resolved off the awaiting-entry list rather than carried. Flagged for synthesis; not re-pitched.

## [06:44 ET] DATA RECOVERED — Yahoo history came back; every ATR claim above is now recomputed from real bars
Retried the history sources late in the run. `market_data.py history` still fails (it carries a `includePrePost=true` chart call that Yahoo keeps 429ing), but a **plain `query2.finance.yahoo.com/v8/finance/chart/<SYM>?range=1y&interval=1d` with a `Mozilla/5.0` UA now returns HTTP 200** and full OHLCV. Fetched 251 daily bars per name and recomputed ATR14, the 20/50/200-day moving averages, 5-bar swing highs and lows, and 30-day average dollar volume directly.
- **This is a one-line fix to `_bars_yahoo`, not a lucky retry** — worth raising outside the report: the keyless chart endpoint answers without the pre/post parameter.

**Stop-distance audit redone against REAL ATR14, measured from entry as validation does it:**

| Sym | close | ATR14 | ATR% | risk from entry | ATR multiple | floor | verdict | R:R | target distance |
| ITB | 82.07 | 1.949 | 2.38% | 5.57 | **2.86** | 1.8 (etf) | PASS | 2.05 | 5.9 ATR |
| HII | 323.12 | 7.740 | 2.40% | 23.50 | **3.04** | 2.0 | PASS | 2.67 | 8.1 ATR |
| CAG | 13.31 | 0.396 | 2.98% | 2.40 | **6.06** | 2.0 | PASS | 0.45 | 2.8 ATR |
| ADBE | 201.79 | 6.154 | 3.05% | 30.30 | **4.92** | 2.0 | PASS | 3.01 | **14.8 ATR** |
| TLT | 79.17 | 0.544 | 0.69% | 1.70 | **3.13** | 1.8 (etf) | PASS | 2.35 | 7.4 ATR |
| IWM | 262.45 | 4.049 | 1.54% | 14.00 | **3.46** | 1.8 (etf) | PASS | 2.27 | 7.9 ATR |
| ABT | 111.44 | 2.254 | 2.02% | 6.20 | **2.75** | 2.0 | PASS | 2.31 | 6.4 ATR |

**All seven clear the real stop floor.** The sigma proxy I used earlier was directionally right in every case. Three things the real bars changed or confirmed:
1. **TLT confirmed, and my correction was the right one.** Real ATR is 0.544 (0.69%). The stop is **3.13 ATR from the 80.30 entry** — it genuinely cleared the floor at publication — and **1.05 ATR from the 79.17 market**. Exactly the distinction I corrected at 06:34, now on real ATR rather than a proxy.
2. **ADBE's target is 14.8 ATR away.** Flagging it myself rather than waiting for the red team: that is a very distant target and `target_feasibility` should warn on it. It is a valuation target (14.0x forward) on a 24-month de-rating, not a chart projection, and the 2027-03-12 time stop is what bounds it — but a reader should know the move being asked for is large.
3. **CAG's reward-to-risk restated honestly and the claim corrected.** I had written `risk_reward: 1.67`, measured from the market price. Validation computes from the **entry**, where it is **0.45:1**. Re-captured CAG with 0.45 so the claimed figure matches what validation will recompute — a 1.67 against a computed 0.45 would have read as exactly the fudging phases 2b-2d exist to catch. Both numbers are in the scale plan; neither clears the floor.

**Trend context the moving averages add, recorded because it cuts against two of my own holds:**
- `ABT` 111.44 is **above** its 20/50/200-day (105.57 / 106.12 / 100.58) — a genuine uptrend behind the hold.
- `ADBE` 201.79 is **below** all three (208.17 / 228.20 / 239.65) and the 50-day is 13% over the price. The hold is on valuation against a tape going the other way, which is what the thesis says, but the moving averages make the cost of being early concrete.
- `ITB` 82.07 against 88.15 / 91.49 / 93.29 — the short was with the trend the whole way, which is why it reached target.
- `IWM` 262.45 against 267.16 / 271.94 / 280.65 — the short is with the trend.
- `CAG` 13.31 against 13.65 / 14.34 / 14.45 — nothing in the trend to wait for. Supports the close.

## [06:44 ET] REJECTED — the new-idea shortlist, re-tested with real levels and still failing
Having got real ATR and swing levels, I went back and re-levelled every name I had rejected for want of them. **Not one clears its floor without picking the more distant of two real resistance levels, which is the nudge this repo refuses.** Recording the arithmetic so the work is visible:
- **SNX** — the best structure of the lot and the only name **above** all three moving averages (246.78 vs 235.38 / 235.12 / 241.30), testing the 248.54 swing high of 2026-12-18, with a real dated catalyst (earnings 2027-01-06 bmo, est 6.0716), forward P/E 9.75, ROE 14.94%, 3-year EPS +13.77%, $126.2M daily dollar volume. ATR14 7.769 (3.15%). A stop below the 234.98 swing low (2026-12-23) is only **1.59 ATR** — fails. The nearest compliant stop is below the 226.27 swing low (2026-12-04) at 225.60, risk 21.18 = 2.73 ATR, and then the 278.39 resistance (2026-10-13) gives **1.49:1**. It only reaches 2.45:1 by targeting the 298.77 52-week high, i.e. demanding a new annual high on the earnings print. Dropped.
- **NEM** — ATR14 3.011 (2.87%); below all three moving averages (107.83 / 109.50 / 110.11). A stop below the 100.42 swing low (2026-12-16) is **1.65 ATR** — fails. The compliant stop below the 93.90 low (2026-11-20) at 93.30 is 3.81 ATR, and the 127.28 swing high (2026-11-09) then gives **1.96:1** while the 128.09 high (2026-09-22) gives **2.03:1**. Picking the second to clear 2.0 is the nudge, and it has no dated catalyst anyway (Q4 in late February), so the applicable floor is the long_term 2.5. Dropped.
- **CMC** — ATR14 1.761 (3.0%). Stop below the 54.08 swing low (2026-11-20) at 53.80 is 2.77 ATR and clears. But the 68.32 resistance (2026-11-04) gives **1.98:1** and only the 69.50 high (2026-10-15) clears at **2.22:1** — again the further of two real levels. Price is below the 50-day (60.34) and 13.2% below the 200-day (65.97), with beta 1.546 into a hiking Fed. Dropped.
- **STZ** — the real bars **changed the read and strengthened the rejection**. The 128.14 close is **below the 129.08 swing low of 2026-10-29** and 7.6% below a tight 20/50/200 cluster at 138.80 / 139.46 / 138.49. That is a fresh breakdown through recent structure three sessions before an earnings print, not the de-rated value entry the multiples suggested. Dropped for a better reason than the one I first had.
- **CRI** — ATR14 1.332 (3.89%). A stop below the 30.86/30.55 swing-low cluster at 30.40 is 2.88 ATR and clears, but the 37.60 resistance (2026-12-01) gives **0.88:1** and it only works by targeting the 44.44 52-week high at 2.67:1 — a 7.7-ATR move. No verified catalyst inside the horizon either way.
- **AYI** — price 310.71 against 315.25 / 320.02 / 313.06, ATR14 8.584 (2.76%). A compliant stop at 293.00 (below the 298.27 swing low of 2026-12-16) is 2.06 ATR; the 345.28 resistance (2026-08-28) then gives **1.95:1**. Fails by a hair, on the generous level. Dropped.

## [06:48 ET] SELF-CHECK — expectancy on all seven, flagged before the red team has to find it
Breakeven is `1/(1+R:R)`; claimed edge is `win_probability` minus that. Computed by hand from the captured numbers:

| Sym | R:R | breakeven | claimed | edge | note |
| ITB | 2.05 | 0.328 | 0.95 | **+62pp** | see below — the target already printed |
| HII | 2.67 | 0.272 | 0.95 | **+68pp** | see below — the target printed on four bars |
| ABT | 2.31 | 0.302 | 0.55 | +25pp | over the 20-point line; defended below |
| IWM | 2.27 | 0.306 | 0.42 | +11pp | fine |
| ADBE | 3.01 | 0.249 | 0.30 | +5pp | fine, deliberately modest |
| TLT | 2.35 | 0.299 | 0.25 | **-5pp** | negative on purpose — it says close it |
| CAG | 0.45 | 0.690 | 0.37 | **-32pp** | negative on purpose — it says close it |

Three things the red team should not have to rediscover:

1. **ITB and HII will trip the "large claim" rule and the flag is an artifact, not a fudge.** `win_probability` is defined as the chance the target is reached before the stop. On both of these **the target has already traded** — ITB printed an 82.02 low against an 82.08 target on 2026-12-30, HII has traded through 324.81 on four separate bars. So the honest number is near 1.0 and the "edge over breakeven" arithmetic is meaningless for a trade whose outcome is already determined. This repo's own 2026-12-30 report hit the same thing and said so about HII's 0.85. **Do not lower conviction on these two for it** — the correct reading is that the field is being used outside its definition because the schema has no way to say "already resolved at target".
2. **TLT and CAG have deliberately negative expectancy, and that is the recommendation.** Both are closes. A negative expectancy is the mechanical statement of "I would not open this today", and `check_expectancy` failing them is the system agreeing with the recommendation rather than contradicting it. Demoting them to the watchlist would lose the instruction to sell.
3. **ABT's +25pp is a real claim and here is what carries it.** Measured from the 103.00 entry the target is 6.4 ATR away, which looks demanding. From the 111.44 market it is **2.6 ATR up** (5.90 of move on a 2.254 ATR) against a stop **6.5 ATR down**. That asymmetry, plus a published fee schedule taking effect 2027-01-01 and a price above all three moving averages, is the basis for 0.55. If the red team wants it at 0.48 I would not argue.

## [06:48 ET] THE BAR WAS RAISED TODAY, DELIBERATELY — and this is why there are no new entries
Seven candidates, **all seven are updates to existing positions and four of them are exits.** No new entry was captured. That is the conclusion of the work, not a gap in it, and two separate things drove it:

1. **The track record says raise the bar, and the sample is large enough to say it.** 62 closed trades is well past the ~15 where `config/strategy.md` says to stop treating the record as noise. **7 of 62 hit target (11%), average -5.1%**; swing 7/57 (12%); stock 4/45 (9%); conviction-2 ideas **0 of 8**. A report with that record should be taking profits and cutting failures rather than adding marginal entries — which is exactly what today's seven do: two profit-takes at target (ITB, HII), two closes on failed arithmetic (CAG, TLT), three holds (ABT, ADBE, IWM).
2. **Every new candidate failed the floor on real levels, not for want of data.** Once Yahoo came back I re-levelled all six shortlisted names against real ATR14 and real swing highs and lows. SNX 1.49:1, AYI 1.95:1, NEM 1.96:1, CMC 1.98:1, CRI 0.88:1 on the nearest real resistance in each case. Each reaches its floor **only** by targeting the next level out — the 52-week high in four of the five — which is the reverse-engineering `config/strategy.md` names as the floor being failed rather than met.

The tape explains the shape of that: the S&P closed 2026-12-30 at **7,331.44**, near its highs, with the VIX at **16.82**. Cheap-and-clearing-a-2:1-floor is not what a market near its high with low volatility offers, and the one genuinely cheap cohort the screen found (GBX, CMC, UNF, CRI) is cheap because the businesses are shrinking. **Publishing four marginal longs into an 85%-priced hiking cycle to avoid an all-updates report would be padding.**

## [06:48 ET] RESEARCH COMPLETE
- **candidates: 7 distinct** (9 lines; TLT and CAG each captured twice, the second fixing a stated error — synthesis takes the last entry per symbol)
  - `ITB` cover at target (+12.2%) · `HII` sell at target (+23.3%) · `CAG` close, floor failed · `TLT` close, stop one ATR from market · `ABT` hold on the CMS catalyst · `ADBE` hold on valuation · `IWM` hold the short into the January FOMC
- **the day's finding:** the 2026-12-30 FOMC minutes turned hawkish — "almost all" officials favour further hikes, "most" say inflation progress has stalled, futures at **85% for January and 61% for a second by March**. That is a regime change and it is why four positions close or get realized and only the small-cap short is held with conviction.
- **coverage gaps:**
  - **Event contracts: none publishable.** Kalshi's API is up and the `KXFEDDECISION-27JAN` series exists, but every market returns `yes_bid`, `yes_ask`, `last_price`, `volume` and `open_interest` as **null**, so there is no implied probability to disagree with. Refused to estimate one. Also: `market_data.py events` returns `count: 0` for every query while the API itself answers — the CLI's title matching is broken, which is worth fixing.
  - **Futures: none.** No price source answered for ES, NQ, or any CME product, so `/MES`, `/MNQ`, `/M2K` and `/MBT` could not be levelled — a real loss today, since a short `/M2K` is the cleaner expression of the IWM view and would not need margin.
  - **Crypto: fetched but not worked.** BTC $50,841 (+4.11%), ETH $1,631.22 (+3.26%), SOL $60.70, DOGE $0.0478. A BTC long-term accumulation case at a $1.02T market cap deserves real work and did not get it; a hiking Fed is the obvious argument against and I did not test it.
  - **Small and micro caps: screened, none published.** CRI, GBX, SMPL, HELE, AEHR, APLD and QTRX were looked at; the first four are written up as rejections. Nothing under $2B was reached.
  - **Short interest: unavailable all run** — the Nasdaq short-interest endpoint timed out on every call, so no days-to-cover read on IWM, ITB or ARKK.
  - **ABT's CMS determination file: not read.** Searched CMS and got only the preliminary fact sheet and meeting agendas, so the catalyst is sourced to published reporting plus the CMS effective-date page and is **not** claimed as a primary document.
  - `PFE` and `BMY`, both on the awaiting-entry list, were not examined today.
- **sources that failed:**
  - `api.nasdaq.com` — **hard down all run.** Read-timeout on history and short-interest; confirmed by hand (`curl --http1.1 -m 90` returned 0 bytes; HTTP/2 gives `INTERNAL_ERROR`).
  - `market_data.py history` — all five loaders failed. **Worked around:** the plain Yahoo chart endpoint without `includePrePost=true` returns 200; real ATR, moving averages and swing levels were recovered for every name that mattered. A one-line fix to `_bars_yahoo`.
  - `stooq.com` — now behind a **JavaScript proof-of-work challenge** (`/__verify`), not the 404 the code comment claims.
  - `TWELVEDATA_API_KEY` and `ALPHAVANTAGE_API_KEY` — **both set but empty strings**, so both fallbacks 401. Fixable with a secret, and worth it given how fragile the rest proved.
  - finnhub `/stock/candle` — paid tier, `You don't have access to this resource`.
  - All index and futures quotes (`^GSPC`, `^NDX`, `^DJI`, `^RUT`, `^VIX`, ES, NQ, DXY, `^TNX`, gold, WTI) — Yahoo 429 plus "subscription required" from finnhub. Index levels in these notes come from the 2026-12-30 session report, which is cited.
  - What **did** hold up: finnhub `/quote`, `/stock/metric`, `/stock/recommendation`, `/stock/insider-transactions` and the earnings calendar; FRED; CoinGecko; the SEC filings feed.
- **one data correction made during the run and left visible:** the `[HH:MM ET]` headings before the 06:14 entry were estimated rather than read from `date` and run ahead of the true clock. Everything from 06:14 is real.

## [06:52 ET] ADDENDUM — crypto gap closed with actual work, and it fails too
I listed crypto as an unworked gap above. With Yahoo history recovered there was time to do it properly rather than leave it as an excuse, so here is the arithmetic.

**BTC** — $50,989 (Yahoo, live; crypto is 24/7 so this is current, against $50,841 from CoinGecko earlier in the run — both honest at their timestamps). Fetched **ATR14 2,088.9 (4.10%)**; 20/50/200-day at **47,425 / 53,554 / 68,026**. Real swing lows **40,864 (2026-12-05)** and **42,478 (2026-12-16)**; swing highs **51,023 (2026-12-09)** and **50,651 (2026-12-25)**.
- Price is sitting **exactly on the 51,023/50,651 December resistance cluster**, above the 20-day and below both the 50-day and the 200-day. A breakout entry at 51,100 with a stop below the 42,478 December low at 42,300 is 8,800 of risk = **4.21 ATR**, which clears the 2.5-ATR crypto swing floor comfortably.
- It is the **target** that fails. The 200-day at 68,026 gives **1.92:1** and the nearest real resistance — the 64,478 swing high of 2026-11-23 — gives **1.52:1**. Neither clears 2.0, and the next level up (the 81,080 high of 2026-11-04) would be a 14.4-ATR move.
- The macro argues the same way: an 85%-priced January hike with "progress on inflation has stalled" is the wrong regime to be buying a non-yielding asset that is already **25% below its own 200-day**.
- **Rejected.** Also noting that a bearish expression was not available regardless — Robinhood Crypto cannot short, and no futures price source answered this run, so `/MBT` could not be levelled either.
- **ETH $1,631.22, SOL $60.70, DOGE $0.0478** — fetched, not levelled. ETH/BTC is 0.0320.
- **IBIT** (spot BTC ETF, Robinhood-tradeable): 27.30, ATR14 1.069 (3.92%), 20/50/200-day at 27.17 / 35.20 / 39.54. Same shape as BTC itself and the same failure — logged only because it is the margin-free way to take the view, had the view cleared.

That removes "crypto unworked" from the coverage gaps above and replaces it with a rejection. **Final count stands at 7 distinct candidates, all position updates, four of them exits** — and that is now the conclusion of a search that tested equities, small caps, materials, gold, crypto, futures and event contracts rather than one that ran out of time.
