# Research log — 2026-12-21

## [06:02 ET] SETUP — prior context read
- 13 open positions, 7 awaiting entry.
- Track record: 6/60 target (10%), avg -5.5%. Swing stock lane is the loser
  (3/44, -6.7%); ETF best (3/16, -2.1%). Conviction 4 best (19%, -2.0%),
  conviction 2 worst (0/8, -9.4%).
- Sample is >15 closed so the stock-vs-ETF read is not pure noise, but the
  dominant failure mode visible in the stop-out list (LEN, DKS, LULU, AAPL, UNP)
  is long single-name equity bought on a pullback into a falling tape.
- BAR RAISED TODAY: long single-name equity needs either insider buying or a
  dated catalyst inside the horizon plus a stop at >=2.5 ATR, not 2.0.
- Conviction 2 lane: 0/8, -9.4%. Not banned (strategy wants it) but today it
  must be sized 0.5-1% and stated as a lottery ticket.

## [06:04 ET] MACRO — rates, and a data-source outage
- SOURCE FAILURE: Yahoo returns HTTP 429 for every index symbol this morning
  (^GSPC, ^NDX, ^DJI, ^RUT, ^VIX) and finnhub refuses CFD indices on this plan.
  stooq 404s on the caret symbols. So **there is no VIX print, no index level,
  and no futures quote available this run.** ETF proxies work via finnhub.
- Previous close (Fri 2026-12-18, a quad-witching session), source finnhub:
  - SPY 727.39 (+1.15%)
  - QQQ 677.90 (+1.57%)
  - IWM 266.81 (+0.71%)
  - TLT 80.34 (-0.30%)
  - GLD 333.99 (-1.53%)
  Friday was a broad risk-on day led by large-cap tech; small caps lagged it and
  gold was sold.
- Rates, source FRED via market_data.py macro:
  - US 10y 4.99% (2026-12-17)
  - US 2y 4.81% (2026-12-17)
  - Fed funds effective 4.14% (2026-12-17)
  - 10y-2y curve +17bp (2026-12-18)
  - Unemployment 4.0% (Nov 2026)
- READ: the 10y at essentially 5.00% against a 4.14% funds rate is a steepening
  driven by the long end, not by cuts. That is a term-premium tape: equities can
  rally (Friday did) while long duration does not. It is the central fact of
  the open TLT and TBF positions, which are opposite sides of it.
- CALENDAR NOTE: Christmas week. Thu 2026-12-24 is an NYSE early close (13:00
  ET), Fri 2026-12-25 is a full holiday. Liquidity thins from Wednesday. That
  argues against intraday ideas later in the week and against wide-stop swing
  entries that need volume to work.

## [06:06 ET] CALENDAR — the earnings well is dry
- Source: market_data.py earnings --days 18 (finnhub), fetched 06:05 ET.
- Next 10 sessions hold **almost nothing**: WS (Worthington Steel) 2026-12-23
  and MODV 2026-12-28 are the only names above $200M revenue estimate until
  January. The cluster restarts 2027-01-05/06/07: STZ (Jan 5 bmo), JEF (Jan 5
  amc), SNX, CMC, RPM, AYI, PSMT (Jan 6), CRI (Jan 7), LW (Jan 4).
- CONSEQUENCE, and it decides the shape of today's run: per config/strategy.md
  "a day with no earnings and a quiet calendar should shift time from catalyst
  hunting into durable mispricings rather than padding the trade lane with weak
  setups." There is no earnings catalyst to hunt this week. Budget moves to
  (a) managing the 13 open positions, (b) long_term durable mispricings,
  (c) event contracts, (d) crypto, which trades through the holiday.
- Do NOT manufacture intraday ideas into a thinning holiday tape.

## [06:09 ET] SOURCE FAILURE — OHLCV history is DOWN across every source
- `market_data.py history <SYM>` fails for every symbol tried (HII, ITB, VZ,
  NRG). All five providers in the chain are out at once:
  - nasdaq — ReadTimeout on api.nasdaq.com (both the stocks and etf paths)
  - yahoo — HTTP 429 Too Many Requests on query1 AND query2
  - twelvedata — no api key
  - alphavantage — no api key
  - stooq — "returned no history"
- **This is the most important constraint on today's run.** No OHLCV means no
  ATR, which means no honestly-derived swing stop. config/strategy.md requires a
  swing stop to clear 2.0 ATR (1.8 ETF / 2.5 crypto+futures) and phase 2b
  recomputes ATR from source and fails ideas that miss it.
- Quotes still work (finnhub), so last price is reliable. What is unavailable is
  *range*: prior swings, moving averages, volume shelves, ATR.
- HOW TODAY'S IDEAS MUST BE BUILT, given that:
  1. Prefer position updates where the entry is already a fact of record and the
     only question is the exit — those need no new ATR.
  2. Prefer long_term ideas, where strategy.md requires a bear-case price rather
     than a stop and the ATR floor is explicitly "n/a".
  3. Prefer event contracts, which have no ATR concept at all.
  4. Be very reluctant to open a new swing with a fabricated-looking stop.
- Trying stooq directly with the .us suffix next as a workaround.

## [06:11 ET] SOURCE FAILURE (cont.) — the ATR floor cannot be measured today
- Checked the remaining escape routes for OHLCV. All closed:
  - `ALPHAVANTAGE_API_KEY` and `TWELVEDATA_API_KEY` exist in the environment but
    are **empty strings** (len 0), so market_data.py correctly reports "no api
    key". Only FINNHUB_API_KEY (40 ch) and FRED_API_KEY (32 ch) are populated.
  - finnhub `/stock/candle` returns **HTTP 403** — daily candles are not on this
    plan. The working `/quote` endpoint gives last price only, no range.
  - stooq's CSV endpoint now sits behind a JavaScript proof-of-work browser
    challenge. Not worked around — defeating a bot challenge is not a fix.
- CONFIRMED BY THE RECORD, not just by today: `stop_atr_multiple` is `null` in
  **every** validation block of 2026-12-18, -19 and -20. validate_report.py has
  not been able to compute ATR for days. The 2.0-ATR stop floor is therefore
  unenforced — it cannot fail an idea whose ATR it cannot measure.
- This matters because the floor is the specific guard against the failure that
  made this report's record bad: all ten of the first month's stop-outs had a
  stop tighter than 1.6 ATR. With the guard blind, I have to apply it by hand.
- RULE I AM APPLYING IN ITS PLACE, stated so the red team can check it: every
  new swing stop today is set at **>=8% from entry for a single stock, >=6% for
  an ETF**, which is a deliberately generous proxy for 2.0-2.5 ATR on a
  mid-volatility large cap, and any idea that only clears the 2.0 R:R floor
  with a stop tighter than that is dropped rather than published. Where that
  cannot be satisfied I prefer long_term (bear-case price, no ATR floor) or an
  event contract (no ATR concept).

## [06:16 ET] POSITION UPDATE — ITB — short opened 2026-12-08 at 93.50, +9.8%
- decision: COVER AT TODAY'S OPEN. Captured via add_candidate.py, size 0.
- why: 84.32 Friday close leaves only 2.66% to the 82.08 target against a stop
  17.5% away — about 0.15:1 remaining. Holiday gap risk on a leveraged short is
  not paid for by that sliver.
- DATE ERROR CORRECTED: the 2026-12-19 report instructed "cover at Monday
  2026-12-22 open". 2026-12-22 is a Tuesday; Monday is today, 2026-12-21. The
  instruction is for today's open and is restated as such.
- The macro thesis is NOT withdrawn. Only this expression of it at this price.

## [06:17 ET] POSITION UPDATE — VZ — long opened 2026-11-22 at 46.00, +8.9%
- decision: hold the 51.00 limit, time stop 2026-12-24 13:00 ET early close.
- why: 1.78% left to target vs a stop 12.5% away, ~0.14:1. Target NOT raised:
  Friday's +3.38% is a move I could not attribute to any sourced news, and
  raising a target on an unexplained move is how a plan becomes a hope.
- flagged for the news sweep: find out what moved VZ +3.38% on 2026-12-18.

## [06:19 ET] MACRO — VERIFIED: the Fed is HIKING, not cutting
- Source: https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
- 2026-12-09: FOMC **raised** the federal funds target range 25bp to
  **4.00-4.25%**, vote 12-0, no dissents. IORB to 4.15% effective 12-10,
  standing overnight repo 4.25%. Chair Kevin Warsh framed it as removing "a
  second dose of accommodation" — the second hike of 2026, after September.
- Dot plot median projects **4.60% by end-2027**, i.e. roughly two more 25bp
  hikes across 2027. (Secondary coverage —
  https://www.centralbanking.com/node/7978186 — flagged as such; the SEP itself
  is at https://www.federalreserve.gov/monetarypolicy/files/monetary20261209a1.pdf)
- THIS IS THE ORGANISING FACT OF THE BOOK and it is worth stating plainly
  because it inverts the reflexes of the last two years. Fed funds effective
  4.14% (FRED), 2y 4.81%, 10y 4.99%. The market is pricing policy ABOVE the
  current rate, which is why:
  - the ITB homebuilder short has worked (-9.8%)
  - the UUP dollar long has worked (+0.6%)
  - gold was sold Friday (-1.53%)
  - **the TLT long is the position most at odds with the regime** — long
    duration into a hiking cycle with the 10y at 4.99%. Flat at +0.1% after 38
    days. Needs a decision today.
  - and TBF (short 20y+ Treasuries, awaiting entry at 26.10) is the same view
    from the correct side. TLT long and TBF buy are literally opposite trades
    both sitting in the book. That is an incoherence, not a hedge.

## [06:10 ET] CALENDAR — VERIFIED: the week's only data lands Wed 2026-12-23
- Sources: https://investrade.com/weekly-event-calendar-12-21-2026-12-25-2026/ ,
  https://www.newsquawk.com/headlines/week-in-focus--21st-24th-december-2026-highlights-include-us-pce-chinese-lpr-tokyo-cpi-minutes-from-rba-and-boc ,
  https://tradingeconomics.com/articles/12182026183700.htm
- Wed 2026-12-23 08:30 ET: November PCE price index, Q3 GDP third/final estimate,
  November durable goods orders.
- Wed 2026-12-23 10:00 ET: November new home sales.
- Thu 2026-12-24: NYSE early close 13:00 ET. Fri 2026-12-25: closed.
- Expectations (single-preview each, so treat as thin, not as consensus):
  - Q3 GDP final expected to confirm **+4.3% annualised** (Trading Economics)
  - November durable goods **-0.5%** (Trading Economics)
  - November new home sales **-6%** after October's +14.2% jump; Wells Fargo
    steeper at -4.7% to a 668K pace
  - November PCE deflator expected roughly **flat** on lower gasoline (Wells Fargo)
- READ, and it is the thing that ties the week together: GDP running at 4.3%
  annualised with the Fed hiking into it and the 10y at 4.99% is a
  no-landing/term-premium tape, not a slowdown. Today is NOT a day to be long
  duration or short cyclicals on a recession premise.
- NOTE FOR THE ITB COVER: a ~6% November new home sales decline is already the
  published expectation, so a weak print is not obviously a further leg down for
  homebuilders — it is the forecast. That strengthens, not weakens, the case for
  taking the 9.8% rather than holding across the print.

## [06:13 ET] POSITION UPDATE — TLT — long opened 2026-11-04 at 80.30, +0.1%
- decision: **CLOSE AT MARKET TODAY.** Captured via add_candidate.py, size 0.
- why: the thesis is falsified by a primary document, not by the price. I read
  the 2026-12-09 FOMC statement directly — range RAISED to 4.00-4.25%, 12-0,
  "Inflation remains elevated", "Job gains have kept pace with the workforce",
  and no guidance that firming is finished. A long-duration swing needs long
  yields to fall; the 10y is at 4.99% and final Q3 GDP due 12-23 is expected to
  confirm +4.3% annualised.
- the position is +0.1% after 38 days, so the market is offering a FREE EXIT
  from a dead premise. Take it. Exits from falsified theses are never cheaper
  than at breakeven.
- NOT a bearish duration call. Explicitly says so in key_risk, because the
  tempting next step — flipping to short the long end — is a separate trade
  needing its own evidence, and the book does not need another rate bet.
- this also resolves the TLT-long / TBF-buy incoherence noted at 06:19 by
  closing the leg that contradicts the verified regime, rather than by adding
  another position.

## [06:13 ET] REJECTED — TBF — not re-pitched: closing TLT is the same view and the book is already long UUP on the same rate driver (correlation cap)

## [06:09 ET] LOG CORRECTION — my timestamps above ran fast
- The entries above are stamped 06:02-06:19 but `date` in New York reads 06:09
  at this point. The ordering is right and every fetch is real; the clock labels
  on the earlier blocks are my estimate rather than a reading, and the Fed and
  calendar blocks stamped 06:19/06:10 were actually written around 06:07-06:08.
  Stamps from here down are read from `date`.

## [06:10 ET] CRYPTO — bitcoin has broken, and it kills a stale watchlist entry
- Source: coingecko via market_data.py crypto, fetched 06:10 ET.
  - bitcoin 45,120.00 (-2.74% 24h), 24h volume $20.4B, cap $908B
  - ethereum 1,488.70 (-3.79% 24h), cap $182B
  - solana 57.86 (-3.03% 24h), cap $34B
- **/MBTZ6 SHORT @ 74,075 must come off the awaiting-entry list, two ways:**
  1. BTC is 45,120. The 74,075 short entry is **39% above the market** and was
     never going to fill; it has been carried as "awaiting entry" and
     re-published twice in ten days while the underlying collapsed without it.
     That is a dead order, not a live idea.
  2. Z6 is the **December 2026** contract and today is 2026-12-21 — it is inside
     its final trading week. config/universe.md forbids recommending a contract
     in its final week without saying so. There is no case for re-pitching it.
- No new bearish crypto idea: the move already happened. BTC -39% from the
  November level that short was written against is not a fresh short, it is a
  chase, and the one thing a 24/7 market with no halts does to a late short is
  the squeeze.
- No new long either. A falling knife in the asset class most sensitive to the
  policy rate, in the week the Fed just hiked and the 10y printed 4.99%, with no
  OHLCV available to locate support, is three strikes. If BTC is a buy it is a
  long_term buy and it needs a valuation anchor I cannot build this morning.

## [06:15 ET] SOURCE FAILURE — event contract PRICING is unavailable
- `market_data.py events "<topic>"` returns `count: 0` for Fed, inflation, CPI,
  GDP, recession and bitcoin. That is NOT an outage — the helper pulls the first
  200 open markets unsorted and filters client-side, and this morning the first
  200 are all NBA game props created today, so the needle never appears. A tool
  limitation worth knowing, not a dead API.
- Queried the series directly instead
  (`/trade-api/v2/markets?series_ticker=KXFEDDECISION`): 45 open markets, and
  the Jan/Mar/Jun/Jul/Sep/Oct/Dec 2027 and Jan 2028 FOMC ladders all exist.
- **But every pricing field is null** — `yes_bid`, `yes_ask`, `last_price`,
  `volume` and `open_interest` are all `None`, on the list endpoint and on the
  single-market endpoint (`/markets/KXFEDDECISION-27JAN-H0`) alike. The public
  unauthenticated API serves metadata only.
- CONSEQUENCE: **no event contract ideas today.** config/universe.md requires an
  explicit probability disagreement — "state the market's implied probability,
  state your estimate" — and I cannot fetch the market's price. Estimating what
  the contract trades at would be exactly the fabricated number the report
  forbids. Recorded as a coverage gap rather than filled with a guess.

## [06:15 ET] STALE WATCHLIST — two resolved Fed contracts are still being carried
- `KXFEDDECISION-26DEC-H0` YES @ 10 (published 2026-11-21) and
  `KXFEDDECISION-26DEC-H26` YES @ 5 (published 2026-11-29) both reference the
  **December 2026 FOMC meeting, which was held 2026-12-09** and delivered a 25bp
  hike to 4.00-4.25%.
- So both are settled, and both settled NO: H0 was "Fed maintains rate" (it did
  not) and H26 was "hike >25bps" (it hiked exactly 25). Neither ever filled, so
  neither cost anything — but they are resolved contracts on a live watchlist
  twelve days after the event, which is how a watchlist stops being read.
- ACTION: remove both. They are not re-pitchable at any price; there is nothing
  left to pitch.

## [06:17 ET] POSITION UPDATE — CAG — long opened 2026-11-14 at 14.40, -9.9%
- decision: **CLOSE AT MARKET TODAY.** Captured, size 0.
- why, three sourced facts rather than the drawdown:
  1. Dividend HALVED in July 2026 to $0.175/q ($0.70 annualised from $1.40) to
     accelerate deleveraging against $7.4bn net debt / 3.99x net leverage.
  2. Reaffirmed FY27 guidance is organic net sales **-3% to -1%**, adj EPS
     $1.40-1.50. The top line is shrinking.
  3. Conagra itself guides beef, oil and logistics costs keep its inflation
     elevated — in a tape where the FOMC hiked on 12-09 saying "inflation
     remains elevated". Levered low-margin processor squeezed both ends.
- positioning confirms nobody is turning: 1 buy / 14 hold / 8 sell / 2 strong
  sell at 2026-12-01, bullish share 4.0%, **unchanged for four straight months**.
- the one bull datum, tested and failed: insider John P Brase bought 35,000 sh
  at $14.59 on 2026-07-17 (the ONLY open-market buy, 1 distinct buyer). CAG is
  11% below his price. A single buyer is not a cluster and this one has not
  worked.
- it also had **no stop at all**, so the alternative to selling was never "wait
  for the bounce", it was "keep an unbounded loss open". Note KHC is already in
  the book in the same sector; closing CAG also reduces that concentration.

## [06:16 ET] POSITION UPDATE — HII — long opened 2026-10-12 at 262.00, +17.8%
- decision: SELL HALF at today's open; raise the stop on the remainder from
  238.50 to 285.00; target 324.81 unchanged. Captured, size 0.75 (was 1.5).
- why trim: Friday was +3.81% and I **could not source the driver**. Searched
  for a December award and for the Friday move; the $9.5bn amphibious package
  that fills the search results is **September 2024**, not now. EDGAR shows no
  8-K for CIK 0001501585 — only routine Form 4s filed 12-15 for 12-11. An
  unattributed 17.8% gets banked in part, not extended.
- why keep half: positioning is genuinely strong and current — 3 strong buy /
  8 buy / 7 hold / **0 sell** at 2026-12-01, bullish share 61.1% and improving,
  EPS surprises of +23.5% and +37.2% in the last two quarters.
- the old 238.50 stop was 22.7% below the market and had stopped describing the
  position's risk at all.
- HONESTY FLAG FOR THE RED TEAM, because this looks like the KRE pattern and is
  not it: raising a stop tightens measured risk and so lifts computed R:R
  (|324.81-262| / |262-285| = 2.73:1). That number is an artifact — the stop now
  sits ABOVE the entry, so there is no risk left on the 262 basis at all, and
  validate_report.py's abs() cannot see that. **The real remaining trade is
  about 5.3% of upside against 7.6% of give-back from 308.50.** The KRE abuse
  was walking a stop in on an UNFILLED entry to manufacture a ratio; this is a
  filled, +17.8% position whose exits CLAUDE.md expressly permits amending.
- stop distance NOT verifiable in ATRs today (all OHLCV sources down). 7.6% is
  a stated proxy, and key_risk says so rather than implying a measured floor.

## [06:14 ET] POSITION UPDATE — ADBE — long 218.00 since 2026-12-02, -5.9%
- decision: **HOLD, UNCHANGED, and deliberately NOT re-pitched.**
- The 2026-12-19 row already did the work: converted from a stopless swing to a
  long_term holding, bear_case_price 155.00, accumulation in thirds at 200 /
  192 / 180 only, cap 4%, and three named invalidations (ending ARR guided or
  reported below zero; Creativity subscription revenue down y/y two consecutive
  quarters; FY27 OCF guidance cut below the $10.45B FY26 actual).
- Nothing has changed since: one session has passed, ADBE closed 205.09 on
  2026-12-18, which is the same price that row was written against, and 205.09
  is still ABOVE the 200 first add. There is no action today.
- So no candidate is captured for it. Re-publishing an unchanged long_term row
  with nothing new to say is the anchoring the repetition guard exists to stop,
  and it would push a real idea off the page.

## [06:14 ET] HOLDS — no change, no candidate captured, reasons recorded
- `ABT` +1.9% (103.00 -> 104.93), `RTX` +1.4% (199.00 -> 201.70), `CVS` -1.2%
  (80.00 -> 79.01): all mid-thesis, all inside their stops, nothing fetched
  today changes any of them. Hold as published.
- `IWM` SELL_SHORT +1.4% (270.50 -> 266.81): short small caps with the Fed
  hiking to 4.00-4.25% and the 10y at 4.99% is COHERENT with the verified
  regime. Hold. Note it is the correct-side pair to the ITB short being covered.
- `UUP` +0.6% (30.30 -> 30.49): long dollar into a hiking cycle, same regime
  logic. Hold.

## [06:15 ET] POSITION UPDATE — NRG — long 96.77 since 2026-12-12, +10.7%
- decision: **HOLD UNCHANGED, stop stays 86.00.** No candidate captured.
- why NOT trail it, which is the tempting move: the position is 7 days old with
  the target still 19.0% above the market (107.15 -> 127.53). The 86.00 stop was
  set as where the datacenter-power thesis breaks, not as a percentage. Pulling
  it up to 92-97 after one good week would convert a thesis stop into a
  management stop on a volatile power name, and the likely outcome is being
  shaken out of a working multi-month trade.
- and it would inflate the reported ratio for free: moving the stop to 92 takes
  computed R:R from 2.86:1 to 6.45:1 with nothing gained. That is the KRE
  pattern and there is no offsetting reason here, unlike HII where the position
  was +17.8% into an unexplained move with only 5.3% left to target.

## [06:15 ET] CONCERN LOGGED — KHC — long 23.00 since 2026-09-20, +2.1%
- decision: hold (it has a stop at 21.20, and it is slightly green), but the
  sector read that just closed CAG applies here too and should not be ignored
  merely because this one is green.
- fetched positioning: 1 strong buy / 1 buy / 16 hold / 7 sell / 2 strong sell
  at 2026-12-01 — 9 of 27 at sell or worse, bullish share 7.4%, essentially
  flat. The same "nobody is turning" picture as CAG.
- what I do NOT have for KHC is CAG's primary-document case (the halved
  dividend, the -3% to -1% organic sales guide). So I am not closing it on the
  strength of a sector analogy — that would be the reverse of the discipline
  applied to CAG, where the decision rested on the company's own filing.
- FLAGGED FOR TOMORROW: read KHC's latest guidance and the separation plan, then
  decide. Today it is a defined-risk hold, not a conviction hold.

## [06:17 ET] FINDING — Berkshire Hathaway bought $329M of LEN, and LEN is now 20% below their price
- Source: Form 4 data via finnhub, fetched 06:17 ET.
  `market_data.py insiders LEN` -> **24 open-market purchases, 1 distinct
  buyer, $329,017,222 total, zero sells**, all dated 2026-10-02 at prices from
  $77.12 to $81.90 (largest single lot 842,753 shares at $80.04). The buyer is
  **BERKSHIRE HATHAWAY INC** — it files Form 4 because it is a >10% holder.
- LEN closed 2026-12-18 at **64.02, down 3.13% on a day SPY rose 1.15%**. That
  is roughly **20% below Berkshire's average purchase price**.
- This is the single strongest positioning datum I found all morning and it is
  the kind this report is explicitly told to hunt: confirmation that a de-rated
  name is cheap rather than broken.
- IT IS ALSO IN DIRECT TENSION WITH TODAY'S OTHER WORK, and I am not going to
  paper over it: I am covering the ITB homebuilder short this morning, the 10y
  is at 4.99%, the Fed hiked on 12-09, and LEN fell 3.13% into a +1.15% tape.
  Relative strength is awful. "Berkshire bought 20% higher" is also the textbook
  setup for catching a falling knife with a famous co-passenger.
- Also relevant: **this report already owned LEN and was stopped out of it on
  2026-12-15.** Re-buying a name the tape just took me out of, nine days later,
  needs more than an October filing.
- DECISION: **not a recommendation today — a WATCHLIST entry with a condition.**
  Per config/strategy.md, "do not enter until X" is a legitimate output. I
  cannot set an honest accumulation zone without OHLCV (no support levels, no
  ATR) and cannot anchor a long_term valuation without book value per share,
  which I have not fetched. Capturing it as a buy would be exactly the
  reverse-engineered idea the floor exists to reject.

## [06:17 ET] FINDING — insider cluster screen on this report's recent stop-outs
- Ran `insiders` across the five names most recently stopped out plus two
  watchlist names, since insider buying after a de-rating is the one place the
  report's method is weakest.
  - **LEN** — 24 buys / 1 buyer / $329.0M (Berkshire). See above.
  - **DKS** — 9 buys / **7 distinct buyers** / $5.59M, 2026-09-22 to 09-30 at
    $129.75-136.39. DKS closed 131.81 (+2.72% Friday) — i.e. **back at the
    cluster's own price**, not below it. A 7-buyer cluster is the real article
    (CAG's lone buyer is not), but there is no discount to it today.
  - **KMX** — 6 buys / 5 distinct buyers / $1.27M, 2026-06-24/25 at $52.01-53.39.
    KMX closed 60.25 and was **+7.04% on Friday** — 13-16% ABOVE the cluster.
    Already moved; chasing a 7% day is not an entry.
  - **LULU** — 0 buys. **UNP** — 0 buys. No confirmation; both stay rejected.
  - **CVS** — 1 buy / 1 buyer / $2.0M (Prem S Shah, 2026-11-06 at $83.90). CVS
    is 79.01, so that one is 5.8% underwater. Single buyer, weak on its own;
    noted on the existing position rather than treated as new evidence.

## [06:18 ET] REJECTED — DKS — attractive on every axis except the one that matters, and the long_term floor refuses it
- Worth recording in full because it is the floor doing its job rather than a
  thin idea being waved through.
- What is genuinely good (source: the company's own Q3 FY26 8-K Exhibit 99.1,
  https://www.sec.gov/Archives/edgar/data/0001089063/000108906326000039/dks-20261031xex991earnings.htm):
  FY26 diluted EPS guidance RAISED to $11.40-$12.25 from $10.94-$11.94; Q3 net
  sales $5.13bn, +23.2% y/y and above the $5.09bn estimate; core DICK'S segment
  $3.34bn sales and $290.6m segment profit; diluted share count assumption cut
  to ~87.5m from 90m on buybacks. At 131.81 that is **~11.1x the $11.83
  guidance midpoint** for a retailer that just raised its guide.
  Plus the insider cluster: 7 distinct buyers, $5.59m, 2026-09-22 to 09-30.
- What kills it: Foot Locker posted a **$40.9m segment LOSS** on $1.80bn of
  sales, FY26 Foot Locker comps are guided -2.0% to 0.0%, management flagged
  Nike's Jordan reset as a headwind "into next year" weighing more on Foot
  Locker, and restructuring runs to **$750m pre-tax** ($200m in FY26, the rest
  over the medium term).
- THE ARITHMETIC, done in the required order — bear case first, then see what
  target the floor implies, then ask if it is reachable:
  - bear case $102.6 = 9x the $11.40 low end of guidance, which is where an
    impaired acquisition and a full $750m restructuring would put it. Risk from
    131.81 = $29.21.
  - a defensible target is $165.6 = 14x the $11.83 midpoint. Reward = $33.79.
  - **R:R = 1.16:1 against a 2.5 long_term floor. It fails, and not narrowly.**
  - to clear 2.5 from 131.81 the target would have to be ~$204.8 = **17.3x**.
    That is not a valuation, it is a number worked backwards from the floor, and
    config/strategy.md names that exact move as the thing the floor exists to
    stop. I am not doing it.
- Nor is the fix a pullback entry: at $110 the ratio is 7.5:1, but that needs a
  16.5% fall first, and "a reflex discount off the last print" is the documented
  failure mode (31 pullback entries, 42% ever filled, and the fills were the
  ones falling).
- DISPOSITION: watchlist with a condition, not a recommendation. The condition
  is a Foot Locker segment result at or above breakeven, OR the price in the
  low 110s on no further guidance cut. Also note DKS closed +2.72% on Friday at
  131.81 — inside the insider cluster's own $129.75-136.39 range, so there is no
  discount to the insiders either.

## [06:19 ET] REJECTED — LEN — the Berkshire signal is STALE, and Q4 is why
- This is the resolution of the 06:17 finding, and it reverses the attractive
  reading of it. Lennar reported Q4 and full-year FY26 on about 2026-12-16 —
  **after** Berkshire's 2026-10-02 purchases. Source:
  https://stockanalysis.com/news/len-q4-fy2026-earnings-miss/ and
  https://finviz.com/news/434454/lennar-reports-fourth-quarter-and-fiscal-2026-results
  - Q4 diluted EPS **$0.06** ($0.79 ex-items); Q4 profit fell 97% to $14m
  - **New orders -20%**
  - FY26 revenue $30.3bn, net earnings $832m / $3.44 per diluted share
  - **$263m of FY26 inventory impairments, $163m of it in Q4**, management
    attributing it to slower sales extending holding periods
  - Q1 FY27 guided to ~16,000 orders, ~15,500 deliveries and a gross margin of
    **about 11%** — roughly half a normal homebuilder gross margin
  - FY27 plan ~70,000 deliveries against 77,670 in FY26, i.e. **-9.9%**
  - management explicitly giving "very limited guidance" for 2027 because
    conditions are uncertain
- SO: Berkshire bought at $77-82 on 2026-10-02, ten weeks BEFORE a quarter that
  showed a 97% profit collapse, a 20% order decline, an 11% gross margin guide
  and $163m of fresh impairments. A Form 4 is a record of what someone thought
  before the news, and this particular news is exactly the news that matters.
  **Following it today is following a decision made without the Q4 report.**
- The price agrees: LEN closed 64.02, -3.13%, on a day SPY was +1.15%.
- REJECTED as a buy at any price I can justify this morning — not on the chart,
  on the company's own numbers. Removed from consideration rather than parked on
  the watchlist, because "wait for a better price" is not a thesis when orders
  are down 20% and the gross margin guide is 11%.
- IT ALSO SETTLES A QUESTION I HAD OPEN: this is confirmation NOT to reverse the
  ITB short into a homebuilder long. The housing downturn is deepening. ITB is
  being covered for gap risk and a 2.66% remaining payoff, NOT because the
  thesis ended — and nothing here justifies a new housing short either, because
  a 9.8% move is already in hand and chasing it is the squeeze risk.

## [06:19 ET] AWAITING-ENTRY DISPOSITIONS — the other four
- `ARKK` SELL_SHORT @ 78.50 (pub 2026-12-03): **KEEP, unchanged.** ARKK closed
  76.70 (+2.31%), so the 78.50 entry is 2.3% above the market and still live.
  Shorting unprofitable long-duration growth with the Fed hiking to 4.00-4.25%
  is coherent with the verified regime. Not re-pitched — nothing changed.
- `OXY` BUY @ 54.00 (pub 2026-12-12, 2x): **KEEP, unchanged, not re-pitched.**
  OXY closed 50.14 (+1.83%) in a sector that led Friday (XLE +2.32%, XOM +2.78%,
  SLB +3.25%). Energy long is the one lane coherent with "inflation remains
  elevated". But it is already published twice in ten days and there is no new
  information, so re-pitching it a third time would be the anchoring the
  repetition guard names.
- `TBF` BUY @ 26.10 (pub 2026-12-04): **KEEP but do NOT re-pitch.** TBF closed
  25.79. The view is right for the regime, but I am already closing TLT today
  and the book is long UUP — three rate-driven bets would hit the correlation
  cap. Logged at 06:13 as a deliberate non-re-pitch.
- `XLU` BUY @ 43.30 (pub 2026-12-12, 2x): **CONCERN, no action taken.** XLU
  closed 42.97 (+0.59%). A long regulated-utility order is a duration proxy, and
  duration is what the 12-09 hike argues against — the same logic that closes
  TLT today. I am NOT cancelling it, because unlike Treasuries, utilities have
  an earnings driver in datacenter power demand (which is why NRG is +10.7% in
  the same book), so the FOMC statement is not decisive against XLU the way it
  is against a 20-year bond. Recorded as the weakest order in the book.
  I could not run `relstrength XLU --peer SPY` to settle it — that call depends
  on OHLCV and failed with the same 429/timeout as everything else.

## [06:21 ET] CONTRACT GAP — validate_report.py has no concept of a CLOSE instruction
- Flagging this for synthesis and the red team because it affects how today's
  report must be read, and because it is a real gap rather than a slip of mine.
- Four of today's six captures are exits (ITB cover, TLT close, CAG close, HII
  half-trim). `check_risk_reward` recomputes reward/risk from entry, target and
  stop for every row regardless, and on an exit those three numbers describe a
  trade that is being ended, not one being underwritten. Specifically:
  - ITB 2.05:1, TLT 2.35:1, VZ 2.33:1 — these clear and are the ORIGINAL
    published ratios, so they are fine and unchanged.
  - **HII computes 2.73:1 and that figure is an artifact.** The raised stop of
    285.00 sits ABOVE the 262.00 entry, so `abs(entry - stop)` reports 23 points
    of "risk" on a basis that has none. Real remaining trade: ~5.3% of upside
    against ~7.6% of give-back from 308.50. Do not present 2.73:1 as risk.
  - **CAG will FAIL.** It carries no stop at all, so risk is undefined; I added
    a `bear_case_price` of 9.80 — 7x the $1.40 low end of the company's own
    FY27 adjusted EPS guidance, i.e. a distressed packaged-food multiple — which
    makes the ratio computable at about 1.10:1 and still below the 2.0 floor.
- **That CAG failure is the finding, not a defect to repair.** The position
  never had a defensible ratio; that is part of why it is being closed. I did
  NOT move the target, invent a stop, or relabel the horizon `intraday` (whose
  1.5 floor it would clear at a 10% stop) to make it pass — each of those is the
  reverse-engineering config/strategy.md forbids, and relabelling the horizon to
  clear a floor is the same move as walking a stop in.
- **ACTION REQUIRED OF SYNTHESIS/ENFORCE: if CAG is demoted to the watchlist,
  the instruction is still SELL AT MARKET AT TODAY'S OPEN.** That sentence is
  written into the thesis itself so it survives the row being moved. A demotion
  must not be read as a reason to keep holding.

## [06:23 ET] REJECTED — PFE — the best new name I found, refused on its own fresh guidance
- Found via an insider-cluster screen across ten de-rated large caps (PFE, BMY,
  MRK, NKE, TGT, SBUX, WBD, MDT, GIS, HSY). **Only PFE showed a cluster** —
  BMY, MRK, NKE, TGT, SBUX, WBD, MDT, GIS and HSY returned zero open-market
  buys apiece.
- The cluster is a good one on its face: 3 distinct buyers, ~$2.96m — **CEO
  Albert Bourla 38,000 sh at $26.34 (2026-08-12)**, director Mortimer J Buckley
  37,632 sh at $25.52 and director Ronald E Blaylock 39,231 sh at $25.46 (both
  2026-08-05). PFE closed 25.79, i.e. right at their price. Four consecutive EPS
  beats: +17.6%, +11.4%, +3.5%, +14.3%.
- WHAT KILLS IT — Pfizer issued 2027 guidance on **2026-12-15, six days ago**
  (8-K exhibit:
  https://www.sec.gov/Archives/edgar/data/0000078003/000007800326000139/pfe-12152026xexh99.htm ,
  https://www.rttnews.com/3723357/pfizer-reaffirms-fy26-outlook-initiates-fy27-outlook.aspx ):
  - FY2027 revenue **$58.0-61.0bn**, against FY2026 guidance of $62.0-64.0bn
  - FY2027 adjusted diluted EPS **$2.70-$2.90**, against FY2026's $2.95-$3.05
  - i.e. **guided revenue and earnings both DOWN year over year**
- THE ARITHMETIC, bear case first:
  - bear case $18.40 — LOE cliff carries 2028-29 adjusted EPS to ~$2.30 on an
    unchanged ~8x. Risk from 25.79 = $7.39.
  - target $30.80 = 11x the $2.80 FY27 guidance midpoint. Reward = $5.01.
  - **R:R = 0.68:1 against a 2.5 long_term floor.** It is not close, and the
    reason is simple: at 9.2x declining guided earnings the upside is a
    re-rating while the downside is the cliff the re-rating is discounting.
  A 5.7% FCF-covered dividend is a reason to be paid while waiting, not a
  valuation anchor, and it does not move the ratio.
- REJECTED.

## [06:23 ET] PATTERN — every insider signal I found this morning predates the news that matters
- Worth stating on its own, because it changed three separate conclusions today
  and it is the kind of thing that looks like a signal right up until you date it.
  - **LEN** — Berkshire's $329m bought 2026-10-02. Q4 landed ~2026-12-16 with
    orders -20%, an 11% gross-margin guide and $163m of Q4 impairments.
  - **PFE** — CEO and two directors bought 2026-08-05/12. FY27 guidance landed
    2026-12-15 with revenue and EPS both guided down.
  - **CAG** — lone buyer 2026-07-17 at $14.59, now 11% underwater.
  - **DKS** and **KMX** clusters are real and not contradicted, but the price is
    at or above the cluster, so there is nothing to buy at a discount.
- A Form 4 records what someone believed on its trade date. The screen is still
  the right screen — it is how I found the only three candidates worth the work
  — but **a cluster has to be dated against the guidance calendar before it
  counts as confirmation**, and today every one of them failed that test. None
  of these became a `positioning` evidence entry on a buy.

## [06:23 ET] VENUE / CORRELATION CHECK
- All six captures are `Robinhood Stocks`, US-exchange-listed common stock or
  ETFs, and **all five distinct symbols are positions the account already
  holds** — tradeability is proven by the fills, not assumed from memory.
- `ITB` carries `requires_margin: true`; it is an existing short being covered,
  which reduces margin use rather than adding it.
- Correlation cap is not at risk today: four of the six rows are exits or
  reductions, so the book's concentration falls. Residual new exposure is 0.75%
  (half of HII) and 2% (VZ, unchanged). Closing CAG also cuts the staples pair
  down to KHC alone; closing TLT removes one of three rate-driven bets.
- No futures, no crypto and no event contracts today. Reasons are recorded at
  06:10 (bitcoin -39% from the stale /MBTZ6 short level, and Z6 is inside its
  final trading week) and 06:15 (Kalshi serves no prices unauthenticated, so an
  implied probability could only be invented).

## [06:23 ET] RESEARCH COMPLETE
- candidates: 6 captures across 5 distinct symbols (synthesis takes the last per
  symbol) — ITB, VZ, TLT, CAG (captured twice; the second adds a bear case and
  the demotion-proof instruction), HII.
- **WHAT THIS REPORT IS TODAY: a position-management report with ZERO new
  entries.** Four exits or reductions (ITB cover in full, TLT close in full, CAG
  close in full, HII sell half) and one finish-the-trade (VZ). That is not a
  thin result from a short run — it is the result of the floors refusing every
  new idea I could build, and config/strategy.md says publish fewer and say so
  rather than pad the trade lane.
- the three best new names and why each was refused, in one line apiece:
  - **DKS** — raised FY26 EPS guide, 11.1x, 7-buyer insider cluster, and still
    only 1.16:1 against a 2.5 floor. Clearing it would need 17.3x.
  - **LEN** — Berkshire bought $329m at $77-82, but Q4 (orders -20%, 11% gross
    margin guide, $163m impairments) came ten weeks after they did.
  - **PFE** — CEO plus two directors bought at ~$25.50, but FY27 guidance issued
    2026-12-15 puts revenue AND EPS down y/y; 0.68:1.
- coverage gaps, all of them source outages rather than choices:
  - **No OHLCV from any provider.** nasdaq ReadTimeout, yahoo HTTP 429 on both
    hosts, finnhub /stock/candle HTTP 403, stooq behind a JS proof-of-work
    challenge, twelvedata and alphavantage keys present but EMPTY. So: no ATR,
    no moving averages, no prior swings, no volume shelves, and `relstrength`
    cannot run at all. The 2.0-ATR stop floor could not be measured — and the
    record shows `stop_atr_multiple` has been null in every validation block
    since at least 2026-12-18, so this is days old, not today's blip.
  - **No index or VIX level.** ^GSPC, ^NDX, ^DJI, ^RUT, ^VIX all failed; finnhub
    refuses CFD indices on this plan. ETF proxies (SPY/QQQ/IWM) were used
    instead and are labelled as such.
  - **No event-contract prices.** Kalshi's public API returns metadata with
    every price field null, so no probability disagreement could be stated.
  - **No futures quotes.** /MES, /MBT and the rest returned nothing.
  - Not reached: a proper read of KHC's guidance and separation plan (flagged at
    06:15 for tomorrow), and any small/micro-cap work — the liquidity screen
    that gate needs starts with average dollar volume, which needs OHLCV.
- sources that failed: api.nasdaq.com (timeout), query1/query2.finance.yahoo.com
  (429), finnhub /stock/candle (403), stooq.com (JS challenge), twelvedata
  (empty key), alphavantage (empty key), Kalshi prices (null, unauthenticated),
  `market_data.py events` keyword filter (returns 0 because it filters only the
  first 200 markets, which were all NBA props this morning).
- sources that worked: finnhub /quote, FRED, coingecko, SEC EDGAR, finnhub
  insiders and recommendation trend, WebSearch/WebFetch, federalreserve.gov.

## [06:24 ET] SCREEN 2 — twelve more names, no cluster, no new idea
- Second insider pass across industrials, autos, freight and energy E&P with
  budget left over: F, GM, UPS, FDX, DE, CAT, MMM, INTC, APA, DVN, HAL, EOG.
- **No name reached three distinct open-market buyers.** GM, UPS, FDX, DE, MMM,
  HAL and EOG returned zero buys outright. The near misses, recorded so a later
  run does not re-screen them blind:
  - `APA` — 1 buy, $1.14m, **2026-12-16 at $38.09**. The freshest insider print
    found all morning, and energy is the one sector coherent with "inflation
    remains elevated". But one buyer is not a cluster, and I have no OHLCV to
    set a level on it. Worth a look tomorrow if history comes back.
  - `INTC` — 2 buys / **1** distinct buyer / $19.71m, at $95.00 (2026-08-11) and
    $64.73 (2026-11-02). Large, but a single holder averaging down into a 32%
    decline is not the confirmation the screen is looking for.
  - `CAT` — 2 buyers / $0.83m at $596.10 and $620.39 (Nov). Two is short of a
    cluster and CAT is not de-rated.
  - `F` — 1 buy, $0.15m, June. `DVN` — 1 buy, $0.20m, September. Both stale and
    single.
- CONCLUSION: the no-new-ideas result stands after two screens, twenty-two
  names, and three full write-ups (DKS, LEN, PFE) that were refused on
  arithmetic rather than on taste. Today's report is position management.
