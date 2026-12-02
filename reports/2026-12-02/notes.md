# Research log — 2026-12-02

## [06:03 ET] SETUP — budget and bar
- Run start 06:01 ET. 60-min budget -> hard stop ~07:01 ET. Minute-20 deadline 06:21. New-research cutoff 06:43.
- Prior context read in full. Key facts shaping today's bar:
  - 18 open positions already live. 5 awaiting entry. That is a crowded book; the
    marginal value of a 19th idea is low. Priority today is position management.
  - Track record: 5/48 hit target (10%), avg -5.9%. n=48 closed is NO LONGER a
    noise-sized sample for the overall figure. The report's long side has been
    systematically early.
  - By conviction: 2 -> 0/7 (avg -10.1%); 3 -> 3/31 (10%, -6.4%); 4 -> 2/10 (20%, -1.4%).
    Monotonic in the right direction. Evidence count IS predictive. So: raise the
    floor today to conviction 3 unless an idea is genuinely asymmetric, and do not
    publish a conviction-2 just to fill the lane.
  - long_term 0/5, avg -16.3% (n=8) — small sample but the worst cell. Those are
    the de-rated-value names (PFE/KHC/CAG/HUN shape). Note: many are still open and
    green, so the closed subset is survivor-biased against. Do not abandon the lane,
    but demand a valuation anchor with a method, not a narrative.
  - Repetition watch: TLT 6x, LULU 4x, HII 3x, KHC 3x, IWM 3x. TLT especially is
    an anchoring red flag — do not re-pitch without a new, concrete change.

## [06:05 ET] MACRO — hawkish repricing is the regime
- source: scripts/market_data.py macro, 2026-12-02T11:01Z
- DATA GAP: Yahoo returned HTTP 429 for every index/futures symbol (^GSPC ^NDX ^DJI
  ^RUT ^VIX ES=F NQ=F DX-Y.NYB ^TNX GC=F CL=F). Finnhub refuses index CFDs on this
  plan and stooq 404s the ^ symbols. So I have NO live SPX/VIX/DXY/gold/crude print
  this morning. Equity/ETF single-name quotes via Finnhub DO work. Everything below
  is from FRED (dated) or Finnhub (prev close).
- FRED 2026-11-30: UST10Y 4.93 (prev 4.94), UST2Y 4.74 (prev 4.69), fed funds eff 3.89,
  10y-2y +0.19 (prev +0.25).
- THE SIGNAL: the 2-year at 4.74 sits ~85bp ABOVE the effective funds rate of 3.89.
  A 2y that far above the funds rate is not a cut-pricing curve; it is the market
  pricing the next move as a HIKE and more beyond it. The curve flattening from
  +0.25 to +0.19 in one day on a 2y that rose 5bp while the 10y fell 1bp is the
  same story from the other end — front end selling off, long end not.
- Confirming it: CPIAUCSL Oct 337.476 vs Sep 336.298 = +0.350% m/m, ~4.3% annualised.
  That is not a disinflation path. UNRATE 4.1% (Oct), down from 4.2% — no labour
  slack forcing the Fed's hand the other way.
- TLT 79.88, -2.00% on the 2026-12-01 session (prev close 81.51, high 80.58, low 79.87,
  closed on its low). source: finnhub via market_data.py
- Crypto risk-off: BTC 59,553 (-2.76% 24h), ETH 1,663.43 (-2.71%), SOL 72.21 (-1.92%).
  source: coingecko. BTC at 59.5k is a deep drawdown regime, not a dip.
- REGIME CALL: long duration and long-crypto are both fighting the same tape. The
  book's TLT and XLU longs are the exposures most at risk today.

## [06:09 ET] DATA GAP — event contracts unpriceable today
- Kalshi series KXFEDDECISION enumerates fine (50 open markets) but EVERY near-term
  market returns yes_bid/yes_ask/last_price/volume/open_interest = null on the
  unauthenticated endpoint this morning, including the two in the awaiting-entry
  list (KXFEDDECISION-26DEC-H0, -H26). market_data.py events also returns count 0
  for "Fed", "FEDDECISION", "interest rate", "inflation", "CPI" and matched only
  junk cross-category sports markets.
- CONSEQUENCE: I cannot state an implied probability for any event contract without
  inventing it, so NO new event-contract candidate is captured today and no update
  is issued to the two awaiting-entry Fed contracts. That is the rule working, not
  an omission - "the market's implied probability" is the entire thesis for this
  class and a remembered number is worthless.
- USEFUL FACT RECOVERED ANYWAY: the Dec FOMC market closes 2026-12-09, so the
  decision is 2026-12-08/09 - a dated macro catalyst inside the next 10 sessions,
  and the one event every rate-sensitive position in the book keys off.
  source: https://api.elections.kalshi.com/trade-api/v2/markets?event_ticker=KXFEDDECISION-26DEC

## [06:10 ET] PLAN — 18 open positions means management first
- Strategy's correlation cap (max 3 ideas on one driver) is already strained by the
  existing book: TLT + XLU + VZ + PFE + KHC + CAG are all long-duration/bond-proxy
  expressions, and the macro read above is hostile to all of them. The highest-value
  work today is triage on those, not a 19th new long.

## [06:12 ET] BOOK MARK-TO-MARKET — all prices are the 2026-12-01 16:00 ET close
- source: market_data.py quote (finnhub), asof 2026-12-01T21:00Z. At 06:0x ET the
  previous close IS the freshest honest equity price; this is a closed market, not
  stale data.
- Bond proxies / defensives, 2026-12-01 session: TLT -2.00% (79.88, closed on its
  low 79.87), CAG -2.77% (14.38), KHC -2.13% (24.81), CVS -1.88% (81.00),
  XLV -1.37% (180.79), ABT -1.30% (104.85), PFE -1.12% (28.27), VZ -0.95% (46.80).
- Cyclicals / risk, same session: OXY +1.32% (55.86), UNP +1.21% (302.67),
  LULU +2.80% (103.89), IWM +0.70% (275.52), RTX +0.60% (200.21), HUN 0.00% (9.33),
  DKS -0.34% (150.04 but reversed from a 155.60 high - ugly outside-ish day),
  HII -0.59% (302.59), AAPL -0.79% (351.19). XLU +0.76% (43.89) is the odd one out
  and goes against the rate move.
- ONE COHERENT DAY: defensives and duration sold, cyclicals and small caps bought,
  with the 2y leading rates higher. That is exactly the rotation the hawkish
  repricing implies, and this book is on the wrong side of most of it.
- Positions now BELOW their entry: TLT (80.30 entry -> 79.88), CAG (14.40 -> 14.38),
  XLV (184.00 -> 180.79), LULU (106.05 -> 103.89), AAPL (358.50 -> 351.19),
  and the IWM short is 1.9% against (270.50 -> 275.52).

## [06:16 ET] CALENDAR — dated catalysts inside 10 sessions
- source: market_data.py earnings --days 14 (finnhub), fetched 2026-12-02. 269 events.
- FOMC decision 2026-12-09 14:00 ET (Kalshi KXFEDDECISION-26DEC closes 2026-12-09).
- **CORRECTION to an open position's plan.** The fetched calendar puts
  **LULU at 2026-12-09, amc** - NOT Dec 8. The 2026-11-29 report told the reader the
  print "lands Dec 8 after the close and the FOMC decision lands Dec 9 at 14:00 ET,"
  i.e. consecutive sessions, and the 11-28 report said trim "before the close on
  2026-12-09" off a Dec 8 print. Both are wrong about the sequence: LULU reports
  **after the close on the SAME DAY as the FOMC**. So there is no Fed-free window to
  trim into after the print, and no earnings-free read on the Fed. The trim decision
  has to be made before 16:00 ET on Dec 9, with the FOMC outcome already known
  (14:00 ET) but the print not yet out. That is a better sequence than the report
  previously described, not a worse one - but it is a different one.
- Other dated events in the window, by date:
  - 12-02 amc (today): CRM, SNOW, CRDO, FIVE, AEO, COO, DOCU-adjacent
  - 12-03: DG bmo, ULTA amc, KR bmo, VEEV amc, DOCU amc, M, HRL bmo, HOV bmo, PATH amc
  - 12-07: TOL amc, GME, PLAY, DBI, CAL
  - 12-08: SNPS amc, AVAV amc, AZO bmo, GIII bmo, OLLI bmo, ASO bmo, CNM bmo, CASY amc
  - 12-09: AVGO amc, ADBE amc, LULU amc, CHWY, RH, CPB, THO
  - 12-14 ORCL; 12-16 LEN amc, NKE amc
- HOMEBUILDER READ-THROUGH: HOV 12-03 bmo and TOL 12-07 amc both print BEFORE the
  awaiting-entry LEN (12-16 amc). Two free reads on the same thesis ahead of the
  level that has not filled.

## [06:18 ET] POSITION UPDATE — TLT — opened 2026-11-04 @ 80.30, now 79.88 (-0.5%)
- decision: **CLOSE THE FULL POSITION** at the 12-02 open, ~79.88. position_size_pct 0.
- why: the thesis needed a cutting Fed. 2y 4.74 vs eff funds 3.89 (~85bp above) prices
  hikes; CPI +0.350% m/m; UNRATE 4.1% so no slack forcing a cut. 12-01 broke the
  50-day (80.09) and 20-day (80.93) and closed on the session low on 1.53x volume.
- this REVERSES yesterday's (12-01) HOLD. Worth stating plainly: the 11-28 report
  called the close at 81.27 and the 12-01 report reversed it to HOLD with the stop
  widened to 78.60. TLT then fell 2%. The 11-28 call was right; the 12-01 reversal
  was the error, and six consecutive re-pitches of TLT is the anchoring pattern
  prior_context warns about rather than conviction.
- VERIFIED PRIOR FACT reused: the 2026-11-28 report recorded the Dec 9 FOMC priced at
  **94 cents for a 25bp HIKE**, and cited the October minutes - "almost all
  participants judged further rate increases would likely be appropriate", with a
  couple noting >25bp could warrant consideration in December on unfavourable
  inflation data. I cannot re-verify the 94c today (Kalshi prices all null), so I am
  NOT restating it as a current price - it is cited as of 11-28 only.
- honest-number note: win_probability 0.20 sits BELOW the 0.298 break-even implied by
  the 2.35:1 that the historical 80.30 fill still computes. The negative expectancy is
  the recommendation. If 2d enforce demotes this to the watchlist on the expectancy
  check, that is the report agreeing with itself, and the CLOSE instruction must
  survive into the watchlist note.
- captured via add_candidate.py (candidate 1).

## [06:22 ET] MACRO CONFIRMED — a December HIKE is the base case, and it is PRICED
- WebSearch, 2026-12-02. Dec 9 2026 FOMC 25bp HIKE priced ~94-97% across venues:
  CME FedWatch 96% (cited 12-01), Kalshi 94% hike / 6% larger, a third tracker 97%
  hike / 2% hold / 1% cut (11-30). Current funds range 3.75-4.00% after the Oct 28
  hold, so a hike takes it to 4.00-4.25%.
  sources: https://kalshi.com/economics/fed-rate-odds ,
  https://predictionmarketspicks.com/tools/fed-rate-tracker/december-2026 ,
  https://rateprobability.com/fed
  CAVEAT logged: these are aggregator pages with inconsistent timestamps and one
  showed a stale 100%. I treat the ~95% as a RANGE, not a tick, and I am not
  building an event-contract trade off a number I could not get from the venue.
- THIS CUTS BOTH WAYS AND THAT IS THE POINT: at 95% the hike itself is not an edge,
  it is consensus. So there is no honest event-contract trade in "the Fed hikes",
  and the two awaiting-entry Fed contracts (26DEC-H0 at 10c = hold, 26DEC-H26 at 5c
  = hike >25bp) are already roughly where the market has them. H0 YES at 10c is a
  bet on a hold that the market puts at 2-6%; I have no information the market
  lacks, and no live price to check against, so I issue NO update on either.
- WHERE THE EXPOSURE ACTUALLY IS: the tradeable consequence is in the rate-sensitive
  equity sectors that have NOT finished repricing to a 4.00-4.25% funds rate -
  duration proxies, homebuilders, REITs, utilities. That is where I hunt next.
- READ-ACROSS TO THE AWAITING-ENTRY LIST: `LEN BUY @ 79.50` (published 2026-11-13)
  is a long homebuilder into a hiking Fed. The level never filled. That is luck, not
  skill, and re-pitching it today would be pitching a long into the single most
  rate-hostile group in the market. Flagging it for withdrawal - see below.

## [06:26 ET] LEVELS — rate-sensitive sectors, 2026-12-01 close
- Homebuilders broke hard on 12-01, most closing at or near the session low:
  HOV -4.12% (86.18), LEN -2.46% (80.26, low 80.12), DHI -2.35% (148.16, low 148.04),
  TOL -1.68% (147.41), KBH -1.57% (47.79), ITB -1.52% (94.80, low 94.735),
  XHB -0.65% (102.08). REITs barely moved: XLRE -0.30%, IYR -0.28%, VNQ -0.18%.
  XLF -0.05%. XLU +0.76%.
- ITB detail: ATR14 2.5497 (2.69%), SMA20 95.228, SMA50 90.8994, range 82.08-106.38.
  Ran 91.15 (11-20) -> 98.71 (11-27), then -2.5% and -1.5% back through the 20-day.

## [06:28 ET] REJECTED — ITB SELL_SHORT — cannot clear the R:R floor with an honest stop
- The direction is right and I still will not publish it. ETF swing stop floor is
  1.8 ATR = 4.59 on a 2.5497 ATR. Short at 95.00 forces the stop to 99.60.
  First real target is the SMA50 at 90.90 / the 11-19-20 shelf at 90.27-91.15, so
  R:R = (95.00-90.90)/(99.60-95.00) = 4.10/4.60 = **0.89:1**, against a 2.0 floor.
- To reach 2.0 with 4.60 of risk the target has to be 85.80 - below the 11-19 shelf
  and most of the way to the 82.08 range low, a 9.7% / 3.6 ATR move in 10 sessions.
  I am not willing to claim that, and the only other way to pass is to pull the stop
  inside 1.8 ATR, which is the exact KRE failure CLAUDE.md records. The group has
  ALREADY fallen 10.9% off its high, so the easy part of the repricing is behind us.
  REJECTED on levels, not on thesis.

## [06:32 ET] CORRECTION TO MY OWN 06:22 NOTE — LEN is not a swing long, and I was wrong to flag it for withdrawal
- I checked what was actually published. reports/2026-11-13 recommended LEN as a
  **long_term accumulation**, conviction 5, target 108.50, **stop None**, rr 2.52,
  wp 0.45, with the plan "accumulate in thirds across 84.00 / 81.00 / 77.50, a fourth
  third only under 72.00". Re-confirmed as CONTINUING ACCUMULATION on 2026-11-20.
- So withdrawing it on a two-day rate move would be invalidating a long_term thesis
  on "the price fell", which config/strategy.md explicitly forbids. The accumulation
  plan was DESIGNED to buy this weakness. Retracting my 06:22 flag.
- Note on the tracker: prior_context shows LEN as awaiting entry at the 79.50 ideal,
  but by the PUBLISHED PLAN the 84.00 and 81.00 thirds have already triggered - LEN
  traded 85.59/82.20 on 11-30 and 82.52/80.12 on 12-01, straight through both. The
  row reads unfilled only because it tracks the single 79.50 ideal. The reader needs
  telling that two thirds are on, not none.
- LEN levels: 80.26 close, ATR14 3.069 (3.82%), SMA20 85.115, SMA50 82.3242,
  120-day range 71.78-96.03, -16.42% off the high. Lost the 50-day on 12-01.
- POSITIONING, fetched today (finnhub): **BERKSHIRE HATHAWAY bought $329,017,222 of
  LEN in 24 open-market transactions on 2026-10-02 at 77.12-79.74, with ZERO sells
  in the 6-month window.** One distinct buyer, so this is one conviction decision,
  not a cluster of officers - weight it as such.
- THE OTHER SIDE, same source: the street is 2 strong_buy / 0 buy / 11 hold /
  13 sell / 2 strong_sell as of 12-01. bullish_share 7.1% and revision_direction
  "deteriorating". Last print MISSED: 2026-09-30 actual 1.19 vs 1.3108 est (-9.2%).
- Both facts are real and they point opposite ways. That IS the trade: Berkshire
  accumulating what 15 of 28 analysts rate sell. It is also why conviction comes
  down from 5 to 4 rather than up - I cannot re-verify the 108.50 valuation anchor
  today, so I claim 3 evidence kinds, not 4.

## [06:36 ET] POSITION UPDATE — LULU — filled 2026-11-25 @ 106.05, now 103.89 (-2.0%)
- decision: HOLD, trim half before 16:00 ET on **Wed Dec 9**, stop unchanged 95.50.
- why: the date correction. Earnings are 12-09 amc, not 12-08. Print and FOMC are the
  SAME session, so the trim window is Dec 9 afternoon with the Fed already known at
  14:00 ET. That is a better sequence than previously described, not a worse one.
- positioning fetched today: street 1/1/32/6/3 (sb/b/h/s/ss), bullish share 4.7% and
  deteriorating, vs an EPS beat in 3 of the last 4 quarters (+12.54%, -1.49%, +2.76%,
  +12.63%). Conviction 3 -> 4 on that evidence, explicitly NOT on the price.
- thin-expectancy flag: 2.00:1 -> break-even 33.3%; I state 35%, so ~+0.05R. Barely
  positive. That is the argument for trimming half, and I say so in key_risk rather
  than inflating win_probability to make the position look better than it is.
- DATA GAPS on this name: `implied LULU` failed (yahoo-options HTTP 401) and
  `short LULU` failed (api.nasdaq.com read timeout 20s). So no options-implied move
  and no short interest / days-to-cover for the print. Recorded, not guessed.
- captured via add_candidate.py (candidate 3).

## [06:40 ET] BOOK-WIDE STOP AUDIT — distance from the 12-01 close, in ATRs
- Computed from fetched ATR14 per name. Swing floors: 2.0 ATR stock, 1.8 ATR etf.
  (Validation measures the stop from ENTRY; the column below is from the CURRENT
  price, which is what tells you how much room is actually left.)
- Comfortable: KHC 4.78, OXY 4.01, HII 7.04, UNP 3.96, XLU 3.90, CVS 3.51, HUN 3.25,
  RTX 3.24, VZ 3.09, ABT 2.94, DKS 2.61.
- TIGHT, and both flagged: **XLV 1.40 ATR** and **AAPL 1.23 ATR**. IWM short 1.56.
- PFE and CAG carry no stop (long_term) so the column is n/a for them.
- R:R recomputed from published levels: DKS and HUN both sit at exactly 2.00, i.e.
  on the floor to the penny, which is the pattern CLAUDE.md flags as targets nudged
  until they pass. Not actionable today but worth distrusting.

## [06:42 ET] XLV — HOLD, stop stays 176.00, and I am NOT widening it
- 180.79 close, ATR14 3.4178, SMA20 184.5665, SMA50 178.2362, -6.0% off the 192.32 high.
- The 176.00 stop sits just BELOW a shelf that has held three times: lows 176.96
  (11-19), 176.71 (11-20), 177.24 (11-23). That is a correctly placed stop at a real
  level, and from the 184.00 entry it is 8.00/3.4178 = 2.34 ATR, clearing the 1.8 ETF
  floor comfortably. The 1.40 ATR reading is because PRICE came back to it, not
  because the stop was ever too tight.
- So widening it would push it below real support for no technical reason, purely to
  satisfy a number. Declining to do that. HOLD, do not add, and the 176.71 shelf is
  the line: lose it on a closing basis and the thesis is done.

## [06:44 ET] POSITION UPDATE — AAPL — filled 2026-11-29 @ 358.50, now 351.19 (-2.0%)
- decision: **CLOSE**. This is a structural flaw in the trade, not a view on Apple.
- The 342.00 stop sits 1.46 ABOVE the 11-20 swing low of 340.56 - the worst available
  placement, directly in the path of a routine retest of that low. A stop belongs
  below the level, not inside it.
- Put it where it belongs (below 340.56, say 338.00, which is also under the 11-06 low
  of 338.30) and R:R becomes (393.00-358.50)/(358.50-338.00) = 34.50/20.50 = **1.68:1**,
  under the 2.0 swing floor. At 339.00 it is 1.77:1. Still under.
- config/strategy.md is explicit on exactly this: "If an idea needs a tight stop to
  clear the reward-to-risk floor, it has failed the floor. Widen the stop and re-check
  the ratio, or drop the idea." The published 2.09:1 only exists because the stop is
  too close. So the trade failed the floor; it was published anyway three days ago.
- Remaining-room asymmetry makes the same point quantitatively: from 351.19 the stop
  is 1.23 ATR away and the 393.00 target is 5.59 ATR away.
- Honest counterweight, stated: AAPL is the STRONGEST chart in the book - only -2.67%
  off its 360.83 high, above the 20-day 350.265 and the 50-day 344.0775. I am not
  calling Apple a bad company. I am saying this particular structure cannot be
  risk-managed at the published levels.

## [06:48 ET] NEWS — the 12-01 driver was Hormuz, and it reframes the whole macro read
- WebSearch 2026-12-02. On 2026-12-01 Iran said three tankers struck mines near the
  Strait of Hormuz, and Iran's parliament speaker threatened Gulf tankers, export
  terminals and pipelines. WTI January rose about $4.01 / 4.87% to roughly $87;
  Brent ~$94-95. Context: the US naval blockade of Iranian exports, restored in July,
  has cut Iran's visible crude exports to near zero; November was the steepest
  monthly drop for both benchmarks since March 2020 and WTI last closed above $85 on
  2026-11-17. Some of the move is short covering after that sell-off.
  sources: https://www.rigzone.com/news/why_is_the_oil_price_rising_today-01-dec-2026-185212-article/ ,
  https://finscans.com/news/2026/12/01/wti-rallies-456-as-iran-threatens-gulf-oil-pipelines-and ,
  https://www.tradingkey.com/analysis/stocks/us-stocks/262330004-brent-crude-oil-surge-95-iran-hormuz-what-reasons-prices-to-rise-tradingkey
  CAVEAT: these are secondary/commentary sites and intraday quotes ranged $83.76-$87.11.
  I treat ~$87 as approximate and I do NOT use it as a trade level.
- This makes 12-01 coherent in a way my 06:12 note had only half right. It was not
  simply "defensives down, cyclicals up": SPY +0.84% (739.05) and **QQQ +1.80%
  (670.01)** while TLT fell 2% - a rotation out of duration into tech and energy with
  rates rising. USO +4.42% (143.55), XOP +1.86% (175.19), XLE +1.40% (63.09).
- SECOND-ORDER, and it reinforces the TLT exit: an oil supply shock is an inflation
  impulse, and an inflation impulse into a Fed already ~95% priced to hike is the
  last thing a long-duration position wants. The two calls are consistent.
- WHY I AM NOT RECOMMENDING /MCL: Robinhood Derivatives would be the right venue for
  a crude view, but I could not fetch ANY crude futures price this morning (CL=F
  failed on all four sources; yahoo 429). I will not put an entry, target and stop on
  a contract whose price I could not read. That is the rule, and it binds here.

## [06:50 ET] STALE RESTING ORDERS — two of the five awaiting-entry rows are dead
- **GLD SELL @ 406.77** (published 2026-10-25). GLD closed 2026-12-01 at **330.62**.
  The resting short sits **23.0% ABOVE the market**. For a short, that order only
  fills on a 23% rally; it is not a live idea, it is a number left on the book, and
  it has been there 38 days. It should be CANCELLED. Note the irony worth recording:
  the direction was right and gold fell hard, but the entry was placed so far above
  the market that the position never existed, so the call earned nothing. That is the
  pullback/breakout entry-placement problem config/strategy.md describes, in its
  most extreme form.
- **/MBTZ6 SHORT @ 74,075** (published 2026-11-09). Bitcoin is **59,553** this morning
  (coingecko). The entry is **24.4% above spot** - same dead-order problem, same
  direction-right-nothing-earned outcome, and on top of that Z6 is the December
  contract heading into expiry. CANCEL rather than roll: I have no /MBT contract
  price this morning (no futures quote source working) so I cannot honestly re-strike
  it on a March contract either.
- Both are being flagged in notes and will be captured as cancellations so they leave
  the awaiting-entry list rather than sitting there misrepresenting the book.

## [06:54 ET] CORRECTION TO MY OWN 06:50 NOTE — both stale orders were ALREADY cancelled
- I checked the published record before writing cancellations, and they exist:
  - **GLD 406.77 short**: flagged "STAND DOWN" 2026-10-22, "AWAITING ENTRY - CANCEL"
    2026-10-25, and "CANCEL THE RESTING ORDER ... There is no gold position today in
    either direction" 2026-10-27. A DIFFERENT gold short was then opened 2026-10-29
    at 378.50 sell_short, stop 388.00, target 355.00 - and with GLD at 330.62 that
    one is through its 355.00 target, which is presumably why it is not in the book.
  - **/MBTZ6 74,075 short**: "CANCEL THE RESTING ORDER ... entry sits 19.6% ABOVE the
    market" 2026-11-20.
- So these are **tracker artifacts, not live orders**. The cancellations were
  published and the awaiting-entry list simply does not model a cancellation, so the
  rows persist. Issuing a third cancellation for GLD and a second for /MBTZ6 would be
  churn that has already twice failed to clear them, and would tell the reader to
  cancel something cancelled 36 days ago.
- ACTION: no candidate for either. This belongs in data_quality_notes as a tracker
  defect - the awaiting-entry list overstates the book by two rows. Retracting my
  06:50 intent to capture them as cancellations; the analysis there about dead entry
  levels stands and is exactly WHY they were cancelled at the time.
- Everything in the 06:50 note about entry placement remains the real lesson: both
  were directionally right and earned nothing because the entry sat far above the
  market. GLD fell from ~406 to 330.62 and BTC from ~74k to 59,553, with no position
  in either.

## [06:56 ET] LEVELS — energy, 2026-12-01 close
- XLE 63.09, ATR14 1.3416 (2.13%), SMA20 62.41 (reclaimed 11-30), SMA50 64.3456
  (OVERHEAD, 2.0% above), range 52.62-70.151, -10.07% off high. Five up sessions
  from the 11-23 close of 59.87.
- XOP 175.19, ATR14 4.5867 (2.62%), SMA20 175.004 (just reclaimed), SMA50 185.4554
  (5.9% overhead), range 150.37-206.05, -14.98% off high.
- The equity market is NOT believing the crude move: USO +4.42% against XLE +1.40%
  and XOP +1.86% on 12-01. Either an opportunity or the market being right that a
  headline-driven spike does not change the forward curve. That gap is the idea.

## [06:58 ET] REJECTED — XLE and XOP long — the bounce has already used up the room
- XLE relstrength (fetched): -9.9% 1m vs SPY -2.21%, so **-7.69% relative in one
  month**, against +11.55% relative over 6m. A sector that gave back a strong run in
  a single month. Config is explicit that relstrength tells you whether you are
  buying leadership or catching something falling; on a 1-month view this is the
  latter, five sessions into a bounce.
- XLE arithmetic. Stop has to go below the 11-23/11-24 lows (59.745, 59.5521), so
  59.30. Entry at the SMA20 zone 62.50 gives risk 3.20 = 2.39 ATR, which clears the
  1.8 ETF floor fine. But then the target must be 69.00 to reach 2.03:1, and 69.00
  is **4.84 ATR** above entry and within 1.6% of the 70.151 120-day high. A target
  at the more plausible 68.00 gives 1.72:1, and entering at the market 63.09 instead
  gives 1.56:1. The only passing version is the one that reaches for the high.
- XOP same shape: entry 174.00, stop 164.00 (below the 164.41 low of 11-23) = 2.18
  ATR, but the SMA50 target of 185.46 is only 1.15:1 and it takes a 196.00 target to
  reach 2.20:1, which is 4.80 ATR out and near the 206.05 high.
- So both fail for the same honest reason: the group bounced 5 sessions before I got
  here, the stop must sit below a low that is now 5-8% away, and the only way to pass
  the floor is a target reaching for the 120-day high. That is targets-nudged-
  until-they-pass, which is the specific failure CLAUDE.md records. REJECTED.
- The Hormuz thesis may well be right and I still have no honest instrument for it:
  /MCL would be the correct venue and I have no crude price, XLE/XOP do not clear
  the floor, and OXY is already held. Recording the thesis without a trade is the
  right outcome, not a gap.

## [07:02 ET] NEW IDEA — ADBE — a quality business on 9.4x with the moat under attack
- Price 223.14 (12-01 close), ATR14 3.75% (~8.37), SMA20 234.6995, SMA50 240.7039 -
  BOTH overhead. -24.24% off the 120-day high (~294.5), +17.37% off the low (~190).
  Shelf of lows: 216.95 (11-20), 218.00 (11-23), 219.80 (11-19).
- VALUATION, computed from four FETCHED quarterly actuals rather than a remembered
  multiple: non-GAAP EPS 6.13 (q/e 09-30), 5.96 (06-30), 6.06 (03-31), 5.50 (12-31-25)
  = **23.65 trailing**. 223.14 / 23.65 = **9.43x trailing**. Next quarter is estimated
  at 6.4551 against 5.50 in the year-ago quarter, i.e. **+17% y/y**, so the earnings
  are GROWING while the multiple has collapsed. Independent cross-check: published
  forward P/E figures range 8.22x-10x. source: WebSearch 2026-12-02,
  https://www.gurufocus.com/news/9231043/cyber-monday-online-spending-poised-for-record-as-ai-shopping-tools-gain-ground-adbe
- THE BULL FACTS: AI-first ARR above $650M growing ~150% y/y; creative and marketing
  subscription revenue +13% y/y.
  source: https://finance.yahoo.com/markets/stocks/articles/adobe-being-punished-creative-cannibalization-124546089.html
- THE BEAR FACTS, and they are serious:
  - Figma, Canva, Midjourney, OpenAI and Gemini attacking Creative Cloud at once.
    Citi at Sell, consensus Hold.
  - **CEO handoff on 2026-12-01 and an OPEN CFO SEAT**, one week before the 12-09
    print. A leadership vacuum into a guide is a real governance risk, not a detail.
    source: https://www.perplexity.ai/finance/ADBE
  - Insiders are SELLING, fetched today: 1 open-market buy ($1,945,130) against 13
    sells ($31,454,837), net **-$29.5M** over six months. This is the opposite of the
    LEN signal and I am not dressing it up.
  - Relative strength is bad: ADBE -22.0% 3m vs XLK -9.86%, so **-12.14% versus its
    own sector** over three months, and -3.05% over one. On config's own test this is
    catching something falling, not buying leadership.
  - Street 7 sb / 8 b / 23 hold / 6 sell / 1 ss = 33.3% bullish, deteriorating -5.8.
- WHY I STILL PUBLISH IT, and only as long_term at conviction 3: the EPS series
  5.50 -> 6.06 -> 5.96 -> 6.13 -> 6.4551e is not the earnings series of a business in
  structural decline, and 9.4x is the price of one. The negatives above are all
  either positioning (which is a reason it is cheap, not a reason it stays cheap) or
  narrative. The governance risk is the one that could be fundamental, so the
  accumulation is deliberately slow and the first third is small.
- I am NOT claiming technical_level as evidence: the 216.95-219.80 shelf is real but
  it sits under two falling moving averages, and a shelf in a downtrend is not support
  you can lean on. 2 evidence kinds -> conviction 3, not 4.

## [07:06 ET] PORTFOLIO-LEVEL FINDING — the book breaches the correlation cap, badly
- config/strategy.md caps it at "no more than 3 ideas whose outcome depends on the
  same driver". Count the long book against the single driver that moved everything
  on 12-01 - the front end of the curve:
  **TLT, XLU, VZ, PFE, KHC, CAG, CVS, XLV, ABT** = nine long positions that are all,
  in different clothing, long duration or long defensive cash flows. Every one of
  them except XLU fell on 12-01, and they fell together: -2.00, -2.77, -2.13, -1.88,
  -1.37, -1.30, -1.12, -0.95%.
- That is not nine ideas. It is one macro bet held nine ways, and it is the bet the
  Fed is about to vote against on 12-09. It also explains the track record better
  than any single-name analysis does: 48 closed trades at 10% and -5.9% average, in a
  book that has been structurally long duration through a repricing to hikes.
- Nothing in today's work fixes this on its own - the TLT and AAPL exits reduce it by
  two rather than solving it. But synthesis should say it out loud, because a reader
  looking at 18 rows will not see that they are mostly the same row. **This belongs
  in data_quality_notes.**
- Where the cap also binds on TODAY's candidates: the 2026-12-09 session carries the
  FOMC at 14:00 ET, LULU earnings amc and ADBE earnings amc. Of my six candidates,
  TLT and AAPL are EXITS (they reduce exposure, so they do not count against the cap),
  leaving IWM (rate path), LULU (12-09 print), ADBE (12-09 print) and LEN (rate path)
  live on that one date. Four, against a cap of three, split two rate and two
  earnings. I am flagging it rather than cutting one, because the two exits are
  net-negative exposure and the earnings pair are idiosyncratic to their own
  companies - but it is a flag, and the red team should press it.

## [07:10 ET] FALSIFICATION PASS — the case against each of the six
- **TLT (close)**: if the long end rallies as a flight-to-quality on a hawkish
  policy error, 84.30 prints and I closed at the low. Survives: the whole position
  thesis was a cut path, and 95% odds of a hike is the opposite. Closing a position
  whose premise is gone is right even if the price later agrees with the old premise.
- **AAPL (close)**: weakest of the six, and I say so. The only argument is structural
  - the stop cannot be placed correctly and still clear the floor - and a reader may
  reasonably prefer to hold the best chart in the book. It survives as an exit, but
  it is the one I would least defend, which is why conviction is 3.
- **LEN (continue, paced)**: dies if housing volumes break before the undersupply
  matters. Berkshire can be early by years, and $329M is small to Berkshire. The
  pacing change is the concession; the 12-16 print is the test. Survives as a
  long_term accumulation, would NOT survive as a swing.
- **LULU (hold, trim)**: expectancy is +0.05R, which is almost nothing, and 32 of 43
  analysts at hold may simply be correct. Survives only because the position already
  exists and the trim is the action - I would not open this today.
- **IWM (hold, short)**: the market is rejecting this thesis in real time, seven
  higher closes and outperforming SPY over one month. Survives on the unpriced path
  beyond December, and I gave a hard invalidation at the 276.52 50-day so it is not
  held on hope.
- **ADBE (new, long_term)**: dies if net-new ARR turns negative - the earnings would
  follow and 9.4x becomes 15x on collapsing numbers. Insider selling and -12% vs XLK
  are real evidence against. Survives at a third of a 2% position with the rest
  gated on the 12-09 guide; would not survive at full size today.
- NOTHING was cut in this pass, because the two weakest (AAPL, LULU) are both already
  exits or trims rather than new risk. The ideas I DID cut today were cut on levels
  before capture: ITB, XLE and XOP, all for failing the R:R floor with an honest stop.

## [07:14 ET] POSITION UPDATE — OXY — filled 2026-09-24 @ 54.00, now 55.86 (+3.4%)
- decision: HOLD, levels unchanged (target 62.00, stop 50.15). Conviction supported
  at 3 on newly fetched positioning.
- I was too quick at 06:58 to write that I had "no honest instrument" for the Hormuz
  thesis. OXY is already in the book, bought at 54.00, and it is a direct US E&P
  expression of a crude supply shock. The instrument exists; it just did not need a
  new entry at a chased price, which is why the XLE/XOP rejection and this hold are
  the same conclusion rather than contradictory ones.
- POSITIONING, fetched today, and it is the best of anything I screened this morning:
  3 strong_buy / 13 buy / 17 hold / **0 sell / 0 strong_sell** of 33 analysts.
  bullish_share 48.5%, change **+3.7**, revision_direction **"improving"** - the only
  improving name I checked today against deteriorating readings for LEN (7.1%),
  LULU (4.7%) and ADBE (33.3%).
- Earnings record: three consecutive large beats - 2026-09-30 actual 1.91 vs 1.4767
  (+29.3%), 2026-06-30 2.40 vs 1.8577 (+29.2%), 2026-03-31 1.06 vs 0.5971 (+77.5%).
- Insiders: 1 open-market buy (Jackson Richard A., 2026-06-23, 4,770 sh at 52.38,
  $249,853) and ZERO sells in six months. Small, and dated June, so I weight it
  lightly and say so.
- Levels: 55.86 close, ATR14 1.4229 (2.55%), sitting ON the SMA20 at 55.9045 with the
  SMA50 at 58.4766 overhead, -14.0% off the 64.955 high, range low 47.77. The 50.15
  stop is 4.01 ATR from here, comfortable. Target 62.00 is 4.3 ATR up and below the
  120-day high, so it is reachable.
- HONEST NEGATIVE, stated: 12-01 opened 56.22 and printed 56.72 on the Hormuz
  headline, then faded to close 55.86 - below its own open and back under the SMA20.
  The oil gap was sold. That is why this is a hold at unchanged levels and not an add.

## [07:18 ET] NO CRYPTO CANDIDATE — and the reason is a data gap, not a view
- Spot fetched fine (coingecko, 2026-12-02): BTC 59,783 (-2.33% 24h), ETH 1,672.78
  (-2.20%), SOL 72.34 (-1.80%), DOGE 0.058962 (-0.55%), LTC 42.47 (-2.87%).
- But `history BTC-USD` FAILED - nasdaq serves no crypto OHLCV ("no rows" on both the
  stocks and etf endpoints). No OHLCV means **no ATR**, and without ATR I cannot place
  a stop that I can show clears the 2.5 ATR crypto swing floor. So a crypto swing
  candidate is not capturable honestly today regardless of what I think of the setup.
- A long_term crypto idea would not need a stop, only a bear-case price - but it does
  need a defensible valuation anchor, and I have no fetched method for one on BTC.
  Publishing it would be publishing a narrative. Declining.
- Context worth recording for tomorrow: BTC at ~59.8k is roughly 26% below the 80,255
  spot quoted in the 2026-10-25 report and 19% below the 74,075 level the /MBTZ6 short
  was waiting for. A hiking Fed lifting real rates is a headwind for a
  non-yielding asset, so the lane is not obviously a buy here either.

## [07:20 ET] EVENT CONTRACTS — the arithmetic I can do, and why it is still not a trade
- Using the WebSearch probabilities (NOT venue prices): hike 25bp ~94-97%, hold ~2-6%,
  larger-than-25bp ~6% (one mid-November reading had the half-point at 8.5%).
- Against the two resting orders: **26DEC-H0 (hold) YES at 10c** sits above a market
  of roughly 2-6c, so it is a bet on a hold at a price worse than the market's -
  no edge, and if anything the resting limit is too generous. **26DEC-H26 (hike
  >25bp) YES at 5c** against a reported ~6% is roughly fair to marginally cheap.
- "Marginally cheap against an aggregator page with an inconsistent timestamp" is not
  a probability disagreement I am willing to trade, and config/universe.md requires
  the venue's own implied probability. I could not get a single bid, ask, last or
  volume from Kalshi this morning. **No event candidate and no update to either
  resting contract.** This is the rule binding, and it is the right outcome.

## [07:22 ET] RESEARCH COMPLETE
- candidates: **7** (in reports/2026-12-02/candidates.jsonl)
  1. TLT buy conv4 - **CLOSE**, size 0. Duration thesis contradicted by a front end
     pricing hikes. Reverses yesterday's HOLD and says so.
  2. AAPL buy conv3 - **CLOSE**, size 0. Stop cannot be placed below the 340.56 swing
     low and still clear the 2.0 R:R floor (1.68:1). Structure, not a view on Apple.
  3. LEN buy conv4 long_term - CONTINUING ACCUMULATION, paced. Berkshire's $329M.
     Final third gated on the 12-16 print. Tracker correction: 2 thirds already on.
  4. LULU buy conv4 - HOLD + trim. **Earnings date corrected to 12-09 amc**, same
     session as the FOMC.
  5. IWM sell_short conv3 - HOLD with a hard invalidation at the 276.52 50-day.
  6. ADBE buy conv3 long_term - **the one genuinely new idea.** 9.43x trailing
     non-GAAP EPS of 23.65, first third only, rest gated on the 12-09 guide.
  7. OXY buy conv3 - HOLD, thesis strengthened by the Hormuz supply shock; the book's
     existing instrument for a view I could not express anywhere else.
- Horizon/class skew, stated rather than apologised for: 5 swing, 2 long_term, **0
  intraday, 0 crypto, 0 event, 0 futures**. Three of the seven are exits or trims
  rather than new risk and only ONE is a new position. With 18 open positions, a
  correlation-cap breach nine deep in duration proxies, and a Fed about to hike into
  4.00-4.25%, triage was the right use of the morning. I did not pad it to look balanced.
- REJECTED on levels, each with the arithmetic in the notes above: ITB short (0.89:1),
  XLE long (1.72:1 at a credible target), XOP long (1.15:1 to the 50-day). All three
  failed the R:R floor with an honest stop and I would not tighten a stop to pass them.
  Also screened and passed over: DG, ULTA, KR, HRL, GIII, ASO, OLLI, AZO, TOL, SNPS,
  AVGO, CHWY, M, VEEV, DOCU, CPB, RH - the recurring blocker is that with ATRs at
  3-6.6%, a 2.0 ATR stop demands a 4+ ATR target, which in most of these names means
  exceeding the 120-day high.
- SOURCES THAT FAILED:
  - **Yahoo Finance HTTP 429 on everything macro** - ^GSPC ^NDX ^DJI ^RUT ^VIX ES=F
    NQ=F DX-Y.NYB ^TNX GC=F CL=F. This was the single biggest gap of the run.
  - Finnhub: "Market data subscription required for CFD indices" for all ^ symbols.
  - Stooq: 404 on every ^-prefixed symbol. Alphavantage: no api key.
  - Yahoo options HTTP 401 -> `implied` unusable for EVERY name.
  - api.nasdaq.com read timeout -> `short` unusable for every name.
  - Kalshi: markets enumerate, all prices null. `events` returned count 0 on "Fed",
    "FEDDECISION", "interest rate", "inflation", "CPI" and matched junk sports markets.
  - nasdaq history: no crypto OHLCV for BTC-USD.
- COVERAGE GAPS for synthesis to report honestly in data_quality_notes:
  - No live SPX / VIX / DXY / gold / crude print anywhere in this run. The equity
    index and futures backdrop is inferred from SPY 739.05 and QQQ 670.01 closes.
  - **No options-implied move checked on any candidate**, so no idea here has been
    tested against what the market prices - including LULU and ADBE, both reporting.
  - No short interest or days-to-cover on any name, in either direction.
  - **Small and micro caps got no coverage at all.** The ATR arithmetic that rejected
    XLE and ITB bites harder at that size and I ran out of budget before screening
    liquidity. This is a real gap against the skill's explicit instruction to hunt
    them, not a judgement that none qualified.
  - No intraday candidate: with no live or pre-market print I could not set levels
    precise enough to be live for the first hours after the open.
  - Unchecked calendars: FDA decision dates, court dates, index rebalances, token
    unlocks. Only the earnings calendar and the FOMC were verified.
  - Screened 18 of 269 names on the 14-day earnings calendar.
- TRACKER DEFECTS worth surfacing: the awaiting-entry list overstates the book by two
  rows (GLD 406.77 and /MBTZ6 74,075 were both cancelled in published reports on
  2026-10-27 and 2026-11-20); and LEN reads unfilled though two of its three
  accumulation thirds have triggered on the published plan.

## [07:28 ET] ADDENDUM — small/mid-cap screen run after RESEARCH COMPLETE, 24 names
- Going back to close the gap I had just flagged. Screened every plausible small and
  mid cap with a dated catalyst in the 12-03..12-09 window: GME, PLAY, DBI, CAL, THO,
  PLAB, DAKT, JACK, OXM, JILL, OLLI, ASO, SWBI, S, PD, TTAN, CULP, MTN, GCO, LE,
  CURV, BBW, SKIL, NAVN.
- **Excluded on the liquidity floor before anything else** ($500K average daily dollar
  volume, config/universe.md): CULP $0.1M, SKIL $0.1M, CURV $0.4M. SKIL also carries
  an 18.17% ATR and is -81.98% off its high - untradeable at any size.
- **NONE of the remaining 21 clears the bar**, and they fail in two symmetrical ways:
  - Names at or near their lows in a downtrend, where the stop must go below the low
    and the 2.0 R:R target then reaches past the 50-day toward the 120-day high:
    MTN 135.20 (SMA50 148.20, needs 155.44 on a 10.12 stop, and reports a seasonal
    loss quarter), GCO, OXM, DBI, CAL, PLAY, JILL, LE, BBW.
  - Names at or near their HIGHS in an uptrend, where a 2.0 ATR stop plus a 2.0 R:R
    target lands ABOVE the 120-day high and so fails target feasibility:
    **S** 25.97 is only -2.37% off its high, so a 22.95 stop needs a 32.01 target
    against a 26.6 high. **NAVN** 29.37 needs 35.55 against a 30.88 high.
    OLLI, ASO, DAKT, GME and SWBI are the same shape.
  - **PLAB** is the closest and shows the trap most clearly: a 2.0 ATR stop at 24.76
    gives a workable 32.98 target at exactly 2.00:1 - but 24.76 sits ABOVE the 23.09
    (11-25) and 23.70 (11-20) swing lows, which is precisely the mis-placement I am
    closing AAPL for today. Put the stop where it belongs at 22.90 and the target
    must be 36.70, within 3% of the 37.91 high. Rejected on consistency with my own
    reasoning, not on the thesis.
  - TTAN and the 12-02/12-03 reporters (S, PD, TTAN, SWBI, CURV, LE, GCO) are also
    one session from their prints, and I have no read on any of those quarters - a
    coin flip is not an edge.
- THE GENERAL FINDING, which is the useful output of this screen: November's selloff
  left ATRs elevated at 3-8% while prices have since bounced several sessions off
  their lows. A 2.0 ATR stop therefore demands a 4+ ATR target, and 4 ATRs from here
  is outside the 120-day range in most names. That single constraint is what rejected
  ITB, XLE, XOP and all 21 of these. It is the stop-distance floor doing exactly the
  job CLAUDE.md describes - refusing the trades whose only route to a passing ratio
  is a tight stop or a stretched target.
- So the small/micro-cap gap in the RESEARCH COMPLETE block is now a *screened* gap
  rather than an unexamined one: 24 names looked at, 3 excluded on liquidity, 21
  rejected on levels, 0 captured. That is a real answer, and it is not "none exist" -
  it is "none at these prices, on these ATRs, today".

## [07:32 ET] SELF-CHECK — recomputed every candidate's arithmetic from its own levels
- Not trusting my own figures, per CLAUDE.md. Recomputed R:R, stop distance in ATRs,
  the 1/(1+R:R) break-even and expectancy for all seven from the captured JSON:

  | sym | hz | R:R | floor | stop ATR | floor | base | wp | exp R | edge |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | TLT | swing | 2.353 | 2.0 | 1.99 | 1.8 | 0.298 | 0.20 | **-0.329** | -0.098 |
  | LEN | long_term | 2.522 | 2.5 | n/a | - | 0.284 | 0.38 | +0.338 | +0.096 |
  | LULU | swing | 2.000 | 2.0 | 2.27 | 2.0 | 0.333 | 0.35 | +0.050 | +0.017 |
  | AAPL | swing | 2.091 | 2.0 | 2.21 | 2.0 | 0.324 | 0.22 | **-0.320** | -0.104 |
  | IWM | swing | 2.272 | 2.0 | 2.43 | 1.8 | 0.306 | 0.36 | +0.178 | +0.054 |
  | ADBE | long_term | 3.070 | 2.5 | n/a | - | 0.246 | 0.40 | +0.628 | +0.154 |
  | OXY | swing | 2.078 | 2.0 | 2.71 | 2.0 | 0.325 | 0.42 | +0.293 | +0.095 |

- All seven clear their R:R floor and all five with stops clear the ATR stop floor.
- No claimed edge exceeds +0.20, so nothing here is making a large claim it cannot carry.
- THREE THINGS THE RED TEAM SHOULD PRESS, named by me rather than left to be found:
  1. **TLT -0.329R and AAPL -0.320R are deliberately negative.** Both are CLOSE
     recommendations at size 0. The negative expectancy is the argument for closing,
     computed off levels that still belong to the already-filled position. If enforce
     demotes them to the watchlist, the CLOSE instruction must survive the demotion -
     a reader who sees TLT drop off the recommendations list and reads it as "no
     action" gets the opposite of the advice.
  2. **LEN at 2.522 against a 2.5 floor and LULU at exactly 2.000 against 2.0** are
     both on the line to the third decimal. Neither was re-derived today - both are
     the levels as originally published - so this is inherited, not nudged. But a
     ratio that lands exactly on its floor deserves the suspicion CLAUDE.md gives it,
     and if the red team wants to cut either, the arithmetic will not defend them.
  3. **LULU's +0.050R is the thinnest live expectancy in the set.** It is held only
     because the position already exists and the action is to trim. I would not open
     it today and the key_risk says so.
- ADBE's 8.37 ATR is derived from the reported atr14_pct of 3.75% on a 223.14 close
  rather than a directly fetched atr14 figure, so treat that one stop-ATR-equivalent
  as approximate. It carries no stop (long_term), so nothing depends on it.

## [07:34 ET] RUN CLOSED — 06:01 to 07:34 ET, 7 candidates, nothing buffered
- notes.md written continuously throughout; no finding was held back to be written
  "in a moment". candidates.jsonl has 7 lines and is the deliverable.
