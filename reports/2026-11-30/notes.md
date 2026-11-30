# Research log — 2026-11-30

## [06:03 ET] MACRO — Monday 2026-11-30, pre-open. Equity market OPEN today (post-Thanksgiving week start).
- Rates (FRED, 2026-11-25): US10Y **4.85%** (prev 4.91), US2Y **4.61%** (prev 4.63), fed funds effective **3.88%** (2026-11-26). 10y2y curve **+0.25** (2026-11-27). — source: https://fred.stlouisfed.org/series/DGS10
- **10y at 4.85% vs 3.88% funds = ~97bp of positive term spread over policy.** Long end is pricing term premium / fiscal supply, not cuts. This is the single most important macro fact today: a Fed cutting into a rising long end.
- Unemployment **4.1%** (Oct 2026, prev 4.2% — improving). CPIAUCSL index 337.476 (Oct) vs 336.298 (Sep) = **+0.35% MoM**, ~4.3% annualized. Inflation is NOT cooling. — source: https://fred.stlouisfed.org/series/CPIAUCSL
- Crypto (CoinGecko, live): BTC **$59,648** (+1.78% 24h), ETH **$1,664.20** (+2.72%), SOL **$71.68** (+2.97%). BTC has roughly halved from cycle highs; this is a deep bear-market tape, bouncing.
- TLT **$81.27**, -1.18% (finnhub, pre-session). Bonds sold off.
- DATA GAP: Yahoo Finance returning **HTTP 429** on every index/ETF chart request — ^GSPC, ^NDX, ^DJI, ^RUT, ^VIX, DX-Y, ^TNX, GC=F, CL=F all `ok:false`. No index levels, no VIX. Stooq 404s on ^-prefixed symbols. Finnhub refuses indices ("subscription required for CFD indices"). Macro framing below is from FRED + crypto only.
- Regime read: hot-ish inflation (+0.35% MoM), firm labor (4.1%), long yields high and policy below them, crypto in deep drawdown. That combination argues **against** duration longs and against high-multiple growth, and **for** cash-generative value and real assets.

## [06:06 ET] DATA QUALITY — what works and what does not today
- `quote` via **finnhub** works; all timestamps are **2026-11-27T21:00Z = Friday's close**. Friday 2026-11-27 was a **13:00 ET early close** (post-Thanksgiving). At 06:00 ET Monday the previous close is the freshest honest equity price. Market is CLOSED, not stale.
- `history` via **nasdaq** works; last bar is **2026-11-25**, so ATR/SMA are computed through Wednesday and exclude Friday's half session. Noted on every level below.
- `macro` market block: **total failure** (Yahoo 429 on all, finnhub refuses indices, stooq 404s `^` symbols). No SPX/NDX/RUT/VIX/DXY/gold/WTI levels today.
- `implied`: **401 Unauthorized** from yahoo-options on every symbol tried. **No options-implied move available today for any idea.** This removes one of the six evidence kinds from the whole report.
- `short`: nasdaq **ReadTimeout** on first try (LULU). Retried below where it mattered.
- `insiders`, `analysts`, `earnings`, `filings`, `crypto`, `fred` all working.

## [06:07 ET] TRACK RECORD — reading it honestly, because the sample is no longer noise
- 48 closed trades: **5/48 hit target (10%), avg -5.9%**. That is past the ~15-trade noise threshold. This is a systematically losing book, not a bad week.
- Worst lane: **stock 2/34 (6%), avg -7.5%**. Best: **etf 3/14 (21%), avg -1.9%**. long_term **0/5, avg -16.3%**.
- Conviction is monotonic the right way (2: 0/7, 3: 3/31, 4: 2/10 avg -1.4%), which says the evidence count IS carrying information now.
- **The structural diagnosis is in CLAUDE.md and matches: 31 pullback entries against 1 breakout, 42% ever filled, and the ones that filled were the ones falling.** A reflex discount off the last print selects for failing trades.
- **Rule for today, applied to every new idea below: the entry sits at or above the last close unless there is a named support level I can point to in the price history.** Where I use a pullback entry I state the level and why it is real.
- Secondary rule: raise the bar on single-name equity longs; prefer ETFs, futures and event contracts where the view is macro rather than company-specific.

## [06:08 ET] POSITION REVIEW — all 17 open, decided
Prices are Friday 2026-11-27 closes (finnhub); ATR14/SMA are through 2026-11-25 (nasdaq).

- **LULU** +1.9% (108.01 vs 106.05). **AMENDED — captured.** Q3 earnings now dated **2026-12-09 AMC** on the fetched calendar (EPS est 1.126, rev est $2.361B). Levels unchanged; plan is to trim half into the print. ATR 4.77, stop 95.50 = 2.21 ATR.
- **DKS** +13.8% (164.41 vs 144.50). **HOLD, no change — and the reason matters.** The instinct is to trail the stop up from 129. ATR14 is 7.43, so the 2.0 ATR swing floor puts the tightest publishable stop at 129.64; the existing 129.00 is already AT the floor. Tightening it would be exactly the KRE mistake in CLAUDE.md — improving the printed ratio by making the trade worse. Target 175.50 stands (150-day range high 244.38). Note it is extended: 164.41 is **14% above its 20-day (144.19)**.
- **HII** +16.2% (304.48 vs 262.00). **HOLD, no change.** ATR 10.58 → floor stop 283 at best; existing 238.50 = 2.22 ATR. Same arithmetic as DKS. Target 324.81 is 6.7% away; 150-day high 371.31.
- **KHC** +15.2% (26.49 vs 23.00). **HOLD, no change.** ATR 0.75; stop 21.20 = 2.4 ATR. Note the target **28.09 is exactly the 150-day range high** — it is 6.0% away and the stock is only 5.6% off that high. The trade is nearly done; do not raise the target to keep it alive.
- **CVS** +3.3% (82.61 vs 80.00). **HOLD.** Still 26.8% off its high, below the 20-day (85.33) and 50-day (87.62). Stop 71.50 = 2.87 ATR. No new information over the holiday.
- **RTX** -0.3% (198.48 vs 199.00). **HOLD.** Sitting on its 20-day (197.03) above a rising 50-day (192.39). Stop 186.00 = 2.5 ATR.
- **ABT** +4.9% (108.07 vs 103.00). **HOLD.** Target 117.34 **is the 150-day range high**. Stop 96.80 = 2.15 ATR.
- **UNP** +3.2% (297.89 vs 288.60). **HOLD.** Target 315.99 **is the 150-day range high**; price is 5.6% off it, on the 20-day (298.85). Stop 277.40 = 1.59 ATR — **under the 2.0 swing floor.** Pre-existing, cannot be fixed by widening (that would change a live position's risk after the fact in the wrong direction); flagging it rather than touching it.
- **VZ** +3.4% (47.54 vs 46.00). **HOLD.** Above both the 20-day (46.00) and 50-day (45.60). Stop 43.90 = 2.19 ATR.
- **XLV** +0.1% (184.20 vs 184.00). **HOLD.** Only 4.5% off its 150-day high, on the 20-day (184.83). Stop 176.00 = 2.21 ATR (ETF floor 1.8).
- **XLU** +1.0% (43.73 vs 43.30). **HOLD.** ATR 0.60; stop 41.80 = 2.5 ATR.
- **OXY** +0.3% (54.17 vs 54.00). **HOLD.** Below the 20-day (57.03) and 50-day (58.68) — weakest technical of the book. Stop 50.15 = 2.38 ATR. No new information; the energy thesis is a crude call I cannot price today because the WTI feed failed.
- **HUN** +5.3% (9.48 vs 9.00). **HOLD.** ATR 0.40, stop 8.09 = 2.28 ATR. 42.2% off its 150-day high. $27M/day dollar volume clears the $500K floor but this is the thinnest name in the book.
- **CAG** +7.8% (15.52 vs 14.40). **HOLD.** Above the 20-day (14.92) and 50-day (14.45), 6.4% off its high. **No stop on record** — it was published as an invalidation-condition idea; leaving it that way.
- **PFE** +3.3% (28.52 vs 27.60). **HOLD.** 75 days open, below the 20-day (29.08) and 50-day (28.85). **No stop on record.** Target 42.00 is a valuation anchor, not a chart level.
- **TLT** +1.2% (81.27 vs 80.30). **HOLD, no change, but the thesis is weakening and that should be said.** 10y fell to 4.85% from 4.91% (FRED 2026-11-25) which helped, but **CPIAUCSL rose +0.35% MoM in October (~4.3% annualized)** and TLT fell -1.18% on Friday. A duration long into re-accelerating inflation with the 10y 97bp above effective fed funds is the wrong side of the macro I just read. Stop 78.80 = 1.88 ATR (ETF floor 1.8, clears narrowly). **Recommended 6x in 10 days — I am not re-pitching it.** Target 84.30 stands; if the next CPI is hot this is a close-early candidate.
- **IWM SELL_SHORT** -1.2% (273.79 vs 270.50). **HOLD, no change.** Thesis intact and strengthened by today's macro: small caps carry floating-rate debt against a 4.85% 10y and +0.35% MoM CPI. Price is below both the 20-day (274.39) and 50-day (277.16); Friday's +1.83% half-session bounce is a rally into resistance, not a break. Stop 284.50 = 2.24 ATR. R:R (270.50-238.69)/14.00 = 2.27. **Recommended 5x in 10 days — not re-pitching.**

### Awaiting entry (6) — decided
- **LEN** BUY @ 79.50 (pub 11-13). **Live, and there is now a dated catalyst for it: TOL reports 2026-12-07 AMC** (rev est $3.552B). A homebuilder read-through inside the window. Working below.
- **GLD** SELL @ 406.77 (pub 10-25). **Drop — cannot price it.** The gold feed failed today (Yahoo 429). I will not carry a short on an asset whose level I could not fetch.
- **/MBTZ6** SHORT @ 74075 (pub 11-09). **Dead level.** BTC is $59,648; a short entry 24% above the market is not an order, it is a wish. Reworking the bitcoin view below at a tradeable level.
- **KXFEDDECISION-26DEC-H0** YES @ 10 and **-H26** YES @ 5 (pub 11-21, 11-29). Fed December decision markets. Re-checking the live prices below.
- **AAPL** BUY @ 358.5 (pub 11-29). Published yesterday, level unchanged, nothing new in one holiday session. No action.

## [06:12 ET] MACRO — THE HEADLINE: the market prices a 25bp Fed HIKE on 2026-12-09 at 94-95%
Fetched the Kalshi `KXFEDDECISION-26DEC` event directly (the `market_data.py events`
search is useless — it pulls 200 unfiltered open markets then greps client-side, so
"Fed", "CPI" and "FEDDECISION" all returned 0 or tennis markets. Queried
`/trade-api/v2/markets/<ticker>` per outcome instead; prices arrive in `*_dollars` fields).

| Outcome | yes_bid | yes_ask | last | prev | open interest |
| --- | --- | --- | --- | --- | --- |
| Hike 25bps (`-H25`) | 0.94 | 0.95 | 0.94 | 0.94 | 3,608,442 |
| Hike >25bps (`-H26`) | 0.02 | 0.03 | 0.03 | 0.02 | 4,960,013 |
| **Fed maintains** (`-H0`) | 0.03 | 0.04 | 0.04 | 0.05 | 6,261,862 |
| Cut 25bps (`-C25`) | 0.00 | 0.01 | 0.01 | 0.01 | 1,589,543 |
| Cut >25bps (`-C26`) | 0.00 | 0.01 | 0.01 | 0.01 | 1,029,145 |

- Market closes **2026-12-09T18:59Z = 13:59 ET**, FOMC decision that day. Rules read from `rules_primary`: outcomes are mutually exclusive. — source: https://api.elections.kalshi.com/trade-api/v2/markets/KXFEDDECISION-26DEC-H25
- **This is a hiking cycle restarting, 97% priced (H25 + H26), and it reframes the entire report.** Effective fed funds is 3.88% today; the market is ~certain it is 4.13% after 2026-12-09.
- It is coherent with everything else fetched: CPIAUCSL **+0.35% MoM** in October (~4.3% annualized), unemployment **improving** to 4.1% from 4.2%, 10y at **4.85%** sitting 97bp above effective funds. Inflation re-accelerating into a tightening labour market is the one configuration that makes a Fed hike into a 4%-unemployment economy rational.
- **Wrong side of this**: long duration (TLT), utilities (XLU), homebuilders (LEN), small caps with floating-rate debt, long crypto, high-multiple growth.
- **Right side of this**: short rates-sensitives, short crypto, the dollar, cash-generative value already owned.

## [06:14 ET] REJECTED — all five Fed December event contracts. The probabilities are right; the prices are not tradeable.
- **`-H0` YES @ 4c (awaiting-entry at 10c from 11-21)**: risk 4 to win 96 = 24:1, so break-even is exactly 4%. The market says 4%. I would need to claim ~7-8% — nearly double the market — on the strength of one payroll report (Nov jobs, ~2026-12-04) standing between now and the meeting. That is a real argument but it is not a 2x-the-market argument. **DROP the awaiting-entry order.**
- **`-H26` YES @ 3c (awaiting-entry at 5c from 11-29)**: a 50bp move when the Fed's own convention is 25 and unemployment is 4.1%. 3c looks roughly fair, possibly a touch cheap. No stated disagreement I can defend. **DROP the awaiting-entry order.**
- **`-H25` YES @ 95c**: expectancy at the market's own 94% is 0.94x5 - 0.06x95 = **-1.0 cents**. Negative. The classic near-certainty trap.
- **`-H0` NO @ 97c**: expectancy = 0.96x3 - 0.04x97 = **-1.0 cents**. Also negative, and the mirror image of the same trap.
- Conclusion: **being right about the Fed is worth nothing in these contracts because the market is already right.** The value of this finding is as macro evidence for the price-path trades, which is where I am spending it.

## [06:15 ET] REJECTED — LEN BUY @ 79.50 (awaiting entry since 2026-11-13)
- A homebuilder long is the single worst-positioned trade in the book against a 97%-priced hike on 2026-12-09 and a 4.85% 10y. The awaiting-entry order should be **cancelled, not re-pitched**. TOL reporting 2026-12-07 does not fix the rate backdrop; it is more likely to confirm it.

## [06:15 ET] THE ARITHMETIC THAT EXPLAINS THE TRACK RECORD — and where to hunt because of it
The two floors in `config/strategy.md` multiply, and nobody has written down what
the product is:

- stop must be **>= 2.0 ATR** from entry (1.8 ETF, 2.5 crypto/futures)
- reward must be **>= 2.0x** the stop distance

Together: **every publishable swing idea needs a target at least 4.0 ATR away**
(3.6 for an ETF, 5.0 for crypto/futures). As a percentage move that is
`4 x ATR%`:

| ATR% | Required move to publish | Realistic inside a 2-6 week swing? |
| --- | --- | --- |
| 0.5% (UUP) | **2.0%** | easily |
| 1.7-2.0% (COST, XLF, XLV) | **6.8-8.0%** | yes |
| 2.9% (DG) | **11.7%** | only on a catalyst |
| 4.4% (CRM, LULU) | **17.6%** | rarely |
| 7.7% (AVGO) | **30.8%** | essentially never |

**This is the mechanical explanation for `etf 3/14 (21%), avg -1.9%` versus
`stock 2/34 (6%), avg -7.5%`.** It is not that ETFs are better instruments. It is
that on a low-ATR instrument a 4-ATR target is a move that actually happens,
while on a 4.5%-ATR single stock a 4-ATR target is an 18% move that a swing
horizon almost never delivers — so the idea either fails honestly or gets a
reverse-engineered stop, which is the KRE failure in CLAUDE.md.
**So today I hunt low-ATR instruments deliberately, and I require a named reason
(an earnings gap history, a catalyst) before accepting any idea needing >10%.**

## [06:16 ET] REJECTED — AVGO (both directions). The ATR floor refuses it and that is correct.
- 312.34 Friday (+3.82%), 300.86 close 11-25. **-39.2% off the 150-day high of 495.00**; 500-day range 138.10-495.00. Below the 200-day (367.31). ATR14 **23.14 = 7.69%**. Earnings 2026-12-09 AMC, rev est $35.59B. $8.7B/day.
- The bear case is the interesting one and it is real: **94.7% of 57 analysts are still bullish (17 strong buy, 37 buy, 3 hold, zero sells) and the share is still IMPROVING (+3.6pp) while the stock has fallen 39%.** The street has not capitulated, so the downgrades are still to come. Plus **68 insider sales netting -$523.7M** against one $373.6K purchase, and only 2 beats in the last 4.
- But it cannot be published either way: a 2.0 ATR stop is **46.27 wide**, so the 2:1 floor demands a 92.5-point target = a **31% move**. Short target would be 213 (below the 150-day low of 278); long target would be 405. Both are fantasy inside a swing. Using the 150-day low 278.00 as the short target gives **R:R 0.69**.
- Worth stating plainly: **a 7.7% ATR instrument is unpublishable under these rules no matter how good the thesis.** That is the floors working, not a gap in the research.

## [06:17 ET] REJECTED — CRM, and it is the best idea I had to turn down
- 198.21 Friday, 197.21 close 11-25, **sitting exactly on its 200-day SMA (197.75)**. 500-day range 146.32-369.00, so **-46.6% off the high**. ATR 8.67 = 4.40%. Earnings **2026-12-02 AMC**, rev est $11.571B, EPS est 3.47.
- The tension is genuine: CRM has **beaten consensus 4 of 4 quarters by +78.4%, +23.2%, +23.9%, +12.6%** and the stock has halved. One open-market insider buy of **$999,451** (David Blair Kirk, 4,176 sh @ $239.33, 2026-09-18) against just $173K of net selling.
- Real levels from the bars: **-10% gap down 2026-11-17** (214.83 -> 194.52 on 13.4M shares, 2x normal), capitulation low **179.915 on 11-20**, then four up days to 197.21. The pre-gap shelf at **214-218** is the obvious gap-fill target.
- Why it fails: an honest stop goes below the 11-20 capitulation low at 178.50 = 19.70 = **2.27 ATR**. The gap-fill target of 214.50 gives **R:R 0.83**. To reach 2:1 the target must be **237.60**, which is above the entire 60-day range high (234.62). I will not nudge it there. **Rejected on the floor, not on the thesis.**
- Carried to the watchlist instead: if CRM pulls back to the 185-188 shelf pre-print, the same 178.50 stop becomes 2.0 ATR against a 214.50 gap-fill and the ratio works. That is a condition, not an order.

## [06:18 ET] REJECTED — AZO, COST, KR (the rest of the defensive-retail earnings cluster)
- **AZO** 3399.21, earnings 2026-12-08. Above the 200-day (3225.83), 81.8% bullish and improving, 3/4 beats. But ATR 72.59 forces a 145-point stop, and the 150-day high 3729.82 gives only **R:R 1.83**; it clears 2:1 only with the stop at 3250, which is *above* the 200-day and sits on no level at all. Plus **20 insider sales, net -$26.9M**. Reject — the ratio only works by putting the stop where there is nothing.
- **COST** 1097.81 (+1.01% Friday), earnings 2026-12-10, 1.71% ATR so the arithmetic is friendly. **Rejected on the earnings record: 1 beat in 4, having missed three straight (-0.84%, -1.90%, -1.54%).** An earnings-catalyst long on a name that has missed three in a row is a bet against the only evidence I have.
- **KR** 69.36, earnings 2026-12-03 BMO. Best revision improvement on the screen (+6.0pp to 63.6% bullish) and a strong uptrend (8% above the 50-day). **Same rejection: 1 beat in 4** (-0.12%, -3.64%, +3.52%, -1.33%).
- The cluster also runs into the correlation cap — DG, AZO, COST and KR are one bet on the defensive consumer. Only DG survives on merit anyway.

## [06:19 ET] REJECTED — bitcoin, both directions, and the data would not support it either
- BTC **$59,663** live (CoinGecko 4h bar 11-30 08:00Z); spot quote $59,648 +1.78% 24h. 30-day high **81,004**, 30-day low **55,298** — a **-31.7% crash in a month**, now 7.9% off the low. 90-day range 55,298-87,330.
- IBIT as the listed proxy: 33.86 Friday, 34.07 close 11-25, **-31.0% off its 150-day high of 49.39** and only 5.3% above the low. Below the 20-day (39.60) and 50-day (44.00).
- Macro says short (97%-priced Fed hike 2026-12-09 is the reason it fell). **Positioning says the short is late**: selling 8% off the low of a 32% monthly crash is selling the capitulation.
- And I could not get clean daily bars to set a 2.5-ATR crypto stop: `history BTC-USD`, `ETH-USD` and `bitcoin` all fail (nasdaq no rows, Yahoo 429), and CoinGecko's `ohlc?days=90` returns **4-day bars, not daily** (23 bars for 90 days) — its "ATR14" of 5,218 is a 4-day range and using it as a daily ATR would overstate the stop by ~2x. Observed recent daily ranges are ~1,100-2,550.
- **The awaiting-entry `/MBTZ6` SHORT @ 74,075 is 24% above the market and should be cancelled.** No replacement: no defensible level, no daily ATR, late positioning.

## [06:20 ET] THE TAPE — this is a liquidity-withdrawal drawdown, and it is wide
Friday 2026-11-27 closes (finnhub), % off 150-day high from nasdaq history:

| Broken | off high | | Leading | off high |
| --- | --- | --- | --- | --- |
| SLV 39.40 | **-54.1%** | | UUP 29.72 | **-0.8%** |
| SMH 422.46 | **-37.1%** | | XLP 92.68 | **-1.3%** |
| bitcoin 59,663 | **-32%** (30d) | | KIE 66.29 | **-1.7%** |
| GLD 334.40 | -25.1% | | XLY 119.97 | -4.4% |
| XLK 155.79 | -23.4% | | COST 1097.81 | -3.3% |
| EEM 56.40 | -21.2% | | DG 138.84 | -3.7% |
| ITA 68.77 | -19.6% | | KR 69.36 | -2.8% |
| QQQ 650.99 | -16.9% | | XLRE 44.14 | -5.6% |
| XLI 162.95 | -13.4% | | XLB 52.15 | -6.3% |
| XLE 60.90 | -13.2% | | SPY 728.32 | -8.3% |

- Gold -25%, silver -54%, semis -37%, crypto -32%, EM -21% **all at once** is not a sector story. It is the price of money going up: a Fed that is 97% certain to hike on 2026-12-09 has withdrawn the bid from every long-duration asset simultaneously.
- Leadership is the dollar, staples and insurance — the three things that get *better* as rates rise. That is a coherent, textbook tightening-cycle rotation, and it is already well advanced.
- **Friday was a half-session relief bounce**, and a broad one: SPY +1.62%, QQQ +2.69%, XLY +2.11%, XLB +1.84%, SLV +6.20%, GLD +2.12%, AVGO +3.82%, IWM +1.83%. Anything short gets to sell into strength this morning; anything long is chasing a bounce.

## [06:22 ET] VENUE CHECK — the dollar trade exists, is the best idea on the board, and CANNOT be published
- **UUP** was mechanically the cleanest candidate I found all morning. ATR14 **0.1436 = 0.49%**, so the 1.8 ATR ETF floor is only 0.26 wide: entry 29.72, stop **29.28** (below the 20-day 29.32 and below the 11-11/11-12 shelf at 29.32-29.44) = 0.44 = **3.06 ATR**, target **30.69** (the 600-day high, window from 2024-07-09) = **R:R 2.20** on a required move of just **+3.26%**. Relative strength fetched and unambiguous: **UUP vs SPY +8.53pp over 1m, +12.69pp over 3m, +11.88pp over 6m, outperforming on all three.**
- **It fails the venue rule.** UUP is a commodity pool that issues **units** and K-1s, not 1940-Act shares (SEC 10-K: Invesco Capital Management is "managing owner, commodity pool operator and commodity trading advisor"). The Robinhood policy I could find — a notice effective **2021-01-11** — says customers may no longer buy closed-end funds, **limited partnerships**, royalty trusts, tracking stocks, New York registry shares, **or units**, and I could not find a current Robinhood page confirming either way. Robinhood's own MLP article says it does not issue K-1s to customers.
- Substitute #1, FX futures: **also unverifiable.** Robinhood's futures page names Micro S&P 500, E-mini and Micro Nasdaq 100, Micro Dow and Micro Russell 2000 by name; a third-party review says 41 contracts filterable by "currency", but **no source names M6E/M6A/M6B/MJY or any contract month**, and universe.md requires the contract month stated explicitly.
- Substitute #2, /DX (ICE US Dollar Index): ICE, not CME. Robinhood offers CME products. No.
- **Verdict: no dollar idea in today's report.** Per the non-negotiable, an unverifiable venue is a drop, not a guess. Writing it up here so the next run can settle it: if someone confirms UUP or a micro FX contract in the app, this is a ready-made 2.2:1 at a 3.3% required move.
- **Confirmed tradeable** from Robinhood's own futures page: Micro S&P 500, E-mini Nasdaq 100, Micro Nasdaq 100, Micro Dow, Micro Russell 2000. — source: https://robinhood.com/us/en/about/futures

## [06:24 ET] REJECTED — /MES and /MNQ short, on a data failure rather than a view
- The macro view (hike into a 97% certainty, equities -8% to -17%) argues for a short index future, and /MES is confirmed tradeable.
- **I cannot price it.** `macro` returned `ok:false` for `spx`, `ndx`, `es_futures` and `nq_futures` — finnhub refuses indices ("Market data subscription required for CFD indices"), Yahoo is 429 on all of them, stooq 404s `^`-prefixed symbols. I have SPY 728.32 but **SPY is not ES**, and deriving an ES level by multiplying SPY by ten and stating it as a futures entry would be fabricating a price. Per the non-negotiable: no fetched number, no recommendation.

## [06:26 ET] REJECTED — CRM as a long_term holding. Cheap, and still not cheap enough.
- Read the actual cash flows from SEC XBRL 10-K data (CIK 1108524, `NetCashProvidedByUsedInOperatingActivities`): FY2023 **$7.11B**, FY2024 **$10.23B**, FY2025 **$13.09B**, FY2026 (ended 2026-01-31) **$15.00B**. Growth +44%, +28%, +15% — still compounding.
- Market cap **$163.1B** (823M shares at 198.21). **Operating cash flow yield 9.2%**; with capex at 2-3% of revenue, FCF yield ~8.5%. For a business still growing cash flow 15% that is objectively cheap — CRM has historically traded at a 3-4% FCF yield.
- **But the bear case is not close, and that is what kills it.** If the thesis is wrong — AI agents genuinely displace seat-based SaaS — FCF stops growing and then shrinks, and the multiple applies to a falling number. $150/share is $123.5B, an 8.2x OCF multiple, entirely plausible in a tape that has already taken SMH down 37%.
- The arithmetic on defensible numbers: entry 198.21, target **$243** (a 7% FCF yield, still cheap), bear **$150** → **R:R 0.93**. Even at a $283 target (6% FCF yield) it is **1.76**. To clear the 2.5 long_term floor the target must exceed **$319**, a 4.4% FCF yield on a company with live disruption risk. **I will not move either number to make it pass.**
- This is the honest shape of the whole long_term lane today (0/5, avg -16.3%): the drawdown is big enough that everything looks cheap, and the bear cases are correspondingly far away, so the 2.5 floor refuses nearly all of it. The floor is right.

## [06:28 ET] EARNINGS SCREEN — 38 names in the next 10 sessions, scored on the record rather than the story
Ran `analysts` across every liquid name on the fetched 2026-12-01..2026-12-10
calendar and sorted on beat count then revision change. 8 of 38 failed to return
(CHWY, CPB, THO, RH, KFY, JBL, CIEN, BIRK). The 4-of-4 beaters, by revision change:

| Sym | beats | bull% | chg | dir | surprises |
| --- | --- | --- | --- | --- | --- |
| SAIC | 4 | 41.2 | **+29.4** | improving | +27.8 +39.0 +32.9 +17.9 |
| SNPS | 4 | 93.3 | +15.2 | improving | +4.6 +4.1 +3.9 +2.4 |
| CASY | 4 | 77.8 | +7.4 | improving | +7.0 +30.0 +14.5 +4.9 |
| DG | 4 | 50.0 | +5.0 | improving | +7.8 +3.0 +13.7 +31.4 |
| OKTA | 4 | 80.4 | +3.5 | improving | +6.4 +4.7 +4.2 +6.4 |
| DOCU | 4 | 34.5 | +3.5 | improving | +4.7 +7.8 +4.6 +8.2 |
| PVH | 4 | 58.8 | +3.2 | improving | +19.1 +6.2 +14.5 +9.6 |
| M | 4 | 42.1 | +2.1 | improving | +5.9 +392.4 +6.7 +162.7 |
| VEEV | 4 | 74.3 | +2.1 | improving | +3.7 +3.0 +4.5 +2.6 |
| FIVE | 4 | 70.6 | +0.9 | improving | +18.4 +23.9 +5.5 +174.3 |
| CRDO | 4 | 93.1 | +0.2 | improving | +0.7 +10.5 +9.8 +33.5 |
| MDB, HRL | 4 | 80.9 / 40.0 | 0.0 | flat | — |
| SNOW ZS NTAP IOT CNM SIG COO | 4 | — | negative | deteriorating | — |

**Only DG survived level-setting.** Every other 4-of-4 name failed the 4-ATR
arithmetic, and the failures split into exactly two shapes:

- **No headroom** — the required move puts the target above the 600-day high with
  no level under it. **SAIC** 151.22 (+1.90% Fri), ATR 3.42%, above all MAs, 600-day
  range 81.08-156.34 — needs +13.9% against a high only 3.3% away; a stop at 139.00
  (below the 50-day 139.57) is a clean 2.36 ATR and the 2:1 target of 175.66 is 12%
  past the high. Same for **PVH** 96.94 (high 100.75, needs 15.0%), **DOCU** 80.71
  (high 85.90, needs 15.3%), **M** 24.12 (high 26.59, needs 19.3%).
- **ATR too wide** — **OKTA** 201.77 at **7.23% ATR** needs 28.9%, the AVGO problem exactly.
  **SNPS** 420.07 at 4.97% needs 19.9% and is below both its 20-day (446.61) and 50-day
  (450.83) while **93.3% of the street is still bullish** — the un-capitulated-sell-side
  setup, so if anything a short, and the arithmetic refuses that too.
- **CASY was the closest miss and worth recording.** 715.02 Friday (+2.40%), ATR 18.43,
  -24.7% off a 927.85 600-day high so the headroom is real, above the 20-day (691.61) and
  50-day (661.51), 4/4 beats, +7.4pp revisions, earnings 2026-12-08. An honest stop at
  **674.50** sits just under the tested 675.64 (11-09) / 677.99 (11-23) shelf = 2.20 ATR.
  But the only real level above is the **200-day at 747.48**, worth 55.87 of reward =
  **R:R 1.38**, and a 2:1 needs 796 where nothing has traded. Rejected rather than nudged.
- **FIVE** 215.14, ATR 4.88%, -17.4% off high so headroom exists, but below both MAs and the
  2:1 lands at 264.50 against a 263.88 high — i.e. it clears only by rounding. Reject.

## [06:30 ET] REJECTED — XLY both ways, and my first read of it was wrong
- I had XLY pencilled as a short: consumer discretionary 4.4% off its high while QQQ is -16.9%, into a hike and a +0.35% MoM CPI. **The relative-strength fetch killed it.** XLY vs SPY is **+8.65pp over 1m, +8.44pp over 3m, +1.28pp over 6m** — it is *outperforming* the index, it is above its 20-day (118.15), 50-day (114.52) and 200-day (115.34), and it already took its drawdown: 112.025 low on 2026-11-20, -10.4% from the 125.01 high, then four sessions back up to 119.97. It has repriced; it just did not stay down. Shorting a sector above all three MAs and leading the index is fighting the tape.
- The long fails the arithmetic: the 600-day high 125.01 is 4.2% away and a 2:1 needs 136.31.
- (XLY does lag **XLP** by -4.14pp/-7.10pp/-13.06pp over 1m/3m/6m, which is the defensive rotation showing up — but a pair trade is not an instrument this report can publish.)

## [06:31 ET] EVENT CONTRACTS — the January Fed meeting is the mispricing of the day. CAPTURED.
- Fetched `KXFEDDECISION-27JAN-*` directly: **Hike 25bps 53/54** (last 54, prev 55, OI 130,417), **Fed maintains 40/41** (last 41, prev 43, OI 89,194), Hike >25bps 2/3, Cut 25bps 1/2. Closes 2027-01-27.
- So the market is **97% sure of a December hike and only 56% sure of a January one, with 40-41% on an immediate pause.**
- My disagreement, with the method shown: effective funds 3.88% -> ~4.13% post-December, against CPI running +0.35% MoM (~4.3% annualized). **The real policy rate is still negative after the hike**, and unemployment *fell* to 4.1%. A Fed with 4% inflation, a tightening labour market and a negative real rate does not hike once and stop. I make it ~64% against 56%.
- **Venue verified**: Robinhood's prediction-markets page lists an Economics category (69 markets) and shows **"Fed rate decision in December 2026 — Hike 25bps at 93%, closing Dec 9"**, which matches my fetched Kalshi 94/95 to within a cent. January is the next instance of that same listed series. — source: https://robinhood.com/us/en/prediction-markets/
- Two further confirmations off that same page, both now in the macro case: **"Number of rate cuts in 2026: Exactly 0 cuts — 98%"**, and **"Inflation in November 2026 (CPI YoY): Above 3.0% — 99%"**, closing 2026-12-10.
- **Honest caveat recorded in the candidate**: held to resolution this is 0.85:1 (risk 54 to win 46) at a claimed 64%, which is +10.0 cents of expectancy but cannot clear a 2.0 R:R floor by construction. The published 2.25:1 is an **early-exit plan** — take 90, stop 38 — and 38 is a real decision level, being below the current 40-41 on "Fed maintains": if the hold contract trades above the hike contract the thesis is dead.

## [06:33 ET] REJECTED — "Recession in 2027", and the reason is a resolution rule, not a price
This is the one where checking the venue changed my answer, so it is worth the detail.
- I found `KXRECSSNBER-27` on Kalshi at **25/26** (last 25, prev 26, OI 468,056, vol 1,159,053, close 2028-01-31) and had it written up as a buy: a Fed restarting hikes into 4%+ inflation, NBER recession in a given year ~15-20% unconditionally, so ~36% against 26% looked like 10 points of edge at a natural **2.85:1**.
- **Robinhood's contract is not the NBER one.** Verified on Robinhood's own page: "Recession in 2027" resolves Yes only on **two consecutive quarters of negative real GDP growth (BEA Advance Estimate) between Q4 2026 and Q4 2027**, closing 8:25 AM ET the morning the Q4-2027 advance estimate is released. Live price there, fetched from the venue: **bid 25c / ask 26c, Buy Yes 26c**. — source: https://robinhood.com/us/en/prediction-markets/economics/events/recession-in-2027-apr-24-2026/
- Two consecutive negative GDP prints is a materially harder bar than NBER dating (2001 was an NBER recession without them; 2022 had them without an NBER recession), so my 36% was computed against the wrong question. Re-deriving it against the right one:
  - **Unemployment is FALLING, not rising** — 4.1% in October from 4.2%, and the `KXU3-26NOV` ladder (closes 2026-12-04) prices 4.0%-or-above at 72/74, 4.1%+ at 39/41, 4.2%+ at 11/12, 4.3%+ at 1/2 — i.e. the modal November print is **4.0%**, a further improvement.
  - **The curve is positively sloped at +25bp (T10Y2Y, 2026-11-27)**, not inverted. Inversion normally leads a contraction by 12-18 months.
  - **The tightening has not started yet.** A hiking cycle beginning 2026-12-09 bites in 2028, not inside a window that ends Q4 2027.
- **26c is roughly fair, possibly rich. Rejected.** Falsification earning its keep — and a reminder that a Kalshi ticker and the Robinhood market of the same name are not interchangeable.

## [06:34 ET] REJECTED — bitcoin year-end event contracts
- `KXBTCMAXY-26DEC31-99999.99` ("above $99,999.99" by 2026-12-31) at **1/2 cents**, and the $109,999.99 strike at 0/2. BTC is 59,663, so $100k by 31 December needs **+68% in 31 days**. 1-2 cents is correct pricing, and the only way to express the right view is buying NO at 98-99 to win 1-2 — expectancy ~0.99x1.5 - 0.01x98.5 = **-0.5 cents**. The near-certainty trap again. Reject.

## [06:35 ET] POSITION UPDATE — TLT — opened 2026-11-04, +1.2% (81.27 vs 80.30). CAPTURED.
- **decision: trim half at market; this amends my 06:08 "hold, no change" above, which I wrote before pricing the Fed path.**
- why: the position was opened on an easing premise that no longer exists. The market is 94-95% certain of a **hike** on 2026-12-09, prices **zero 2026 cuts at 98%**, prices November CPI YoY **above 3.0% at 99%**, and the 10y sits at 4.85%, 97bp above effective funds. TLT fell -1.18% on Friday.
- levels unchanged — entry stays the 80.30 fill, target 84.30, stop 78.80 (1.88 ATR, barely clear of the 1.8 ETF floor). I am not moving a level to make the trade look better; I am reducing the position.
- the honest number is in the candidate: **win probability 0.30 against a 0.273 break-even.** Almost no edge left. That is the argument for trimming rather than a reason to hide it.
- action: captured via add_candidate.py as a de-risk instruction, explicitly marked "do NOT add".
- **This is TLT's 7th appearance in ten days.** It is here to tell the reader to reduce, not to buy — which is the one version of a repeat that is not anchoring.

## [06:38 ET] SMALL-CAP HUNT — 18 names off the same earnings calendar. One survived.
Screened every sub-$900M-revenue name on the 2026-12-01..2026-12-10 calendar for
liquidity, ATR and a level in the trade's direction. The class is uniformly
wrecked — 16 of 18 are below their 20-day, average drawdown from the 150-day high
is **-33%**, and ATRs run 3-10%:

- **Too thin to publish** (under ~$5M/day, against the $500K floor but not against a real exit): HOFT $1M, LAKE $1M, SY $0.4M, ESOA $1M, JOUT $2M, LOVE $3M, DBI $3M, GCO $4M.
- **ATR too wide for the 4-ATR arithmetic**: PL **10.15% ATR** (and -79.5% off its high, 51.76 -> 10.61), PLAY 8.55%, SY 8.11%, MITK 6.40%, GCO 6.10%.
- **Below both MAs with no catalyst-independent support**: BRC 77.04 (-22.4%), WLY 47.00 (-18.2%), BLBD 56.61 (-32.1%), CAL 11.83, NX 19.40.
- **SCHL 38.63 rejected on positioning, and it is a striking read**: **0.0% bullish** — literally zero buy ratings against 3 hold, 1 sell, 2 strong sell — plus **7 insider sales netting -$13.9M**, 2 beats of 4, market cap $0.71B. The arithmetic actually worked (ATR 3.11%, 150-day high 48.07 is +24% away). Nobody who knows the company is buying it. Reject.

**GIII — CAPTURED, conviction 4.** The one name where every check pointed the same way: **Chairman/CEO Morris Goldfarb bought 40,000 shares on the open market at $27.94 on 2026-09-14 ($1,117,600) with zero insider sales in six months**; price 31.67 above the 20-day (31.51) and 8% above a rising 50-day (29.32); $12M/day dollar volume at a $1.36B cap (24x the floor); earnings 2026-12-08 with a +35.9% surprise last quarter; stop 29.10 below the 50-day = **2.68 ATR**, target 37.54 = the 150-day high, **R:R 2.28** on levels I did not have to move. The purchase came *after* the -49.9% March miss, which is the answer to the obvious objection.

## [06:40 ET] CORRELATION CHECK — at the cap on both drivers, deliberately
Strategy allows 3 ideas per driver. Counting honestly, including open positions:
- **Fed tightening / rate path (3 — AT CAP, closed)**: `IWM` short (open, unchanged), `KXFEDDECISION-27JAN-H25` yes (new), `TLT` trim (new, and it reduces rather than adds). This is why I did not add a /MES short, a dollar trade or the recession contract even where the arithmetic worked.
- **US discretionary consumer + own earnings print (3 — AT CAP, closed)**: `DG` (12-03), `GIII` (12-08), `LULU` (12-09, open position). Three different dates and three different businesses, but one macro driver. This is why AZO, COST, KR, FIVE, PVH and M were not added even before the arithmetic rejected them.
- Everything else in the book (HII, RTX, UNP, ABT, XLV, CVS, PFE, VZ, XLU, OXY, HUN, CAG, KHC, DKS) is held unchanged and not re-pitched.

## [06:41 ET] RESEARCH COMPLETE
- **candidates: 5** — 3 new (`DG`, `GIII`, `KXFEDDECISION-27JAN-H25`), 2 amendments to open positions (`LULU` earnings now dated, `TLT` de-risk).
- **The report is deliberately short and that is the finding, not a shortfall.** I level-set roughly 45 instruments. Five cleared. The reason is arithmetic, written up at 06:15: the 2.0 ATR stop floor and the 2.0 reward-to-risk floor jointly demand a target **4 ATR away**, and in a drawdown tape the leaders sit at their highs with no overhead level while the broken assets carry 5-8% ATRs. Nearly everything fails one or the other. Padding it would mean reverse-engineering stops, which is the documented way this report has lost money.
- **headline macro**: the market prices a **25bp Fed HIKE on 2026-12-09 at 94-95%**, zero 2026 cuts at 98%, and November CPI YoY above 3.0% at 99%. Gold -25%, silver -54%, semis -37%, bitcoin -32%, EM -21%, QQQ -17%; the dollar, staples and insurance lead. One driver, priced.
- **coverage gaps**:
  - No index level for SPX, NDX, DJI, RUT, VIX, DXY, 10y price, gold or WTI futures all morning — so **no /MES, /MNQ, /M2K, /MGC or /MCL idea could be priced**, and the futures lane is empty for a data reason, not a view.
  - **No options-implied move for any idea** (`implied` 401s on every symbol), so the "is my target inside what the market prices" check in strategy.md could not be run once today.
  - **No short interest for any name** (`short` ReadTimeout on all 12 attempts), so no crowded-short reads in either direction.
  - 8 of 38 earnings names returned no analyst data: CHWY, CPB, THO, RH, KFY, JBL, CIEN, BIRK. CHWY (12-09) and JBL (12-10) are the two I would most want back.
  - No long_term idea published. CRM was the best candidate and failed the 2.5 floor honestly at 0.93-1.76:1; the lane's record is 0/5, avg -16.3%, and I did not force one.
  - Did not reach: FDA calendars, index rebalances, lockup expiries, court dates.
- **sources that failed**: Yahoo Finance (HTTP 429 on all chart endpoints, 401 on all options endpoints), finnhub indices (subscription required for CFD indices), stooq (404 on `^`-prefixed symbols), nasdaq short-interest API (ReadTimeout), `market_data.py events` (returns 200 unfiltered open markets then greps client-side, so it found 0 Fed markets — **worked around by querying `api.elections.kalshi.com/trade-api/v2/markets/<ticker>` directly and reading the `*_dollars` fields; worth fixing in the CLI**).
- **orders to CANCEL, all four argued above**: `LEN` BUY 79.50 (homebuilder long into a 97%-priced hike), `/MBTZ6` SHORT 74,075 (24% above a $59,663 market), `KXFEDDECISION-26DEC-H0` YES 10 (now 4c, break-even is exactly 4%), `KXFEDDECISION-26DEC-H26` YES 5 (now 3c, roughly fair). `GLD` SELL 406.77 is also dead — gold is 334.40, so the entry is 22% above the market.
- **watchlist condition worth carrying**: CRM into its 2026-12-02 print — if it pulls back to the 185-188 shelf the 178.50 stop becomes 2.0 ATR against a 214.50 gap-fill and the ratio works. A condition, not an order.

## [06:44 ET] FALSIFICATION PASS — all five candidates re-checked against the validator's own arithmetic
Budget remained after RESEARCH COMPLETE, so I recomputed every number rather than
trusting what I wrote. `risk = |entry - stop|`, `reward = |target - entry|`,
baseline win rate `1/(1+R:R)`, stop in ATRs, target in ATRs against the 6.0 swing guide:

| Idea | risk | reward | R:R | stop ATR | floor | target ATR | baseline | claimed | edge |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LULU buy | 10.55 | 21.10 | **2.00** | 2.21 | 2.0 | 4.42 | 0.333 | 0.42 | +8.7 |
| DG buy | 9.20 | 22.03 | **2.39** | 2.26 | 2.0 | 5.41 | 0.295 | 0.40 | +10.5 |
| Fed-27JAN yes | 16 | 36 | **2.25** | n/a | n/a | n/a | 0.308 | 0.50 | +19.2 |
| TLT buy | 1.50 | 4.00 | **2.67** | 1.88 | 1.8 | 5.00 | 0.273 | 0.30 | +2.7 |
| GIII buy | 2.57 | 5.87 | **2.28** | 2.68 | 2.0 | **6.11** | 0.305 | 0.38 | +7.5 |

Three things this pass found, all left in rather than tidied away:
- **GIII's target is 6.11 ATR away, past the 6.0 swing guide, and will flag `target_feasibility`.** It is 37.54, the 150-day high, and the only level that makes the idea exist: the nearest shelf below gives R:R 1.30, which fails. Trimming it to 37.43 would dodge the warning by eleven cents and tell the reader nothing true. The warning is correct — +18.5% in 15 sessions is a stretch — and it is already the first sentence of `key_risk`, sized at 1.5% as a speculative position.
- **LULU is exactly 2.00:1, at the floor to two decimals.** It is an amendment to a filled position whose entry cannot be changed, so the ratio is what it is rather than something I chose.
- **The Fed contract claims +19.2 points of edge over baseline, just inside the 20-point line** strategy.md calls a large claim. It is 64% against the market's 56% on the terminal question, and the 0.50 is the path question — reaching 90c before 38c — which is the harder of the two. If the red team wants one number lowered in this report, that is the one.
- **TLT carries +2.7 points of edge and that is the point of the idea**, not a defect: a position with almost no expectancy left at its own numbers is a position to trim, which is what the recommendation says.

Earnings dates re-checked against the fetched calendar one final time, since a wrong
one positions for the wrong day: **LULU 2026-12-09** (claimed 12-09), **DG 2026-12-03**
(claimed 12-03), **GIII 2026-12-08** (claimed 12-08). All three match.

## [06:46 ET] FOR TOMORROW — the three things that would most improve the next run
1. **Fix `market_data.py events`.** It fetches 200 unfiltered open Kalshi markets and greps client-side, so searching "Fed", "CPI" or "FEDDECISION" returns tennis or nothing. It should pass `series_ticker` to the API and read the `*_dollars` price fields, which is what I did by hand today and is where the best idea in this report came from.
2. **Settle the UUP question in the app.** A 2.20:1 at a 3.26% required move with 3.06 ATR of stop room and +8.5pp/+12.7pp/+11.9pp of relative strength was the cleanest setup I found all morning, and it was dropped purely because Robinhood's 2021 notice on "units" could not be confirmed either way. If UUP is buyable, this is a ready-made idea; if not, a confirmed micro FX contract code would do the same job.
3. **A second price source for indices.** Yahoo 429s, finnhub refuses indices, stooq 404s `^` symbols — so SPX, NDX, RUT, VIX, DXY, gold and WTI were all unavailable, which emptied the entire futures lane on a day when the macro view was the strongest part of the report.

## [06:48 ET] WATCHLIST — researched rejections with the condition that would make each publishable
Not recommendations. Each failed one named test today; each has a specific,
checkable trigger. Levels and figures are the fetched ones from above. Synthesis
can lift these straight into the watchlist.

1. **CRM** — 198.21, on its 200-day (197.75). Failed R:R (gap-fill 214.50 gives 0.83:1 against an honest 178.50 stop). **Condition:** a pullback into the 185-188 shelf before the 2026-12-02 AMC print makes the same 178.50 stop 2.0 ATR against the 214.50 gap-fill and the ratio works. Earnings is the risk, not the trigger — 4 of 4 beats at +78.4%, +23.2%, +23.9%, +12.6%, one $999,451 insider buy, OCF $15.00B on a $163.1B cap.
2. **CASY** — 715.02, 4/4 beats, +7.4pp revisions, earnings 2026-12-08. Failed R:R: the only level above is the 200-day at 747.48, worth 1.38:1 against a 674.50 stop. **Condition:** a close above 747.48 after the print turns the 927.85 600-day high into the next real level and the arithmetic clears easily.
3. **UUP** — 29.72. Failed the venue rule, not the numbers (2.20:1, 3.06 ATR stop at 29.28, target 30.69, +3.26% required). **Condition:** confirm in the Robinhood app that UUP is buyable, or supply a confirmed micro FX contract code and month.
4. **SAIC** — 151.22, **+29.4pp revision improvement**, the largest on the whole calendar, 4/4 beats at +27.8/+39.0/+32.9/+17.9, above all MAs. Failed for no headroom: the 600-day high 156.34 is 3.3% away and a 2:1 needs 175.66. **Condition:** a break and hold above 156.34 creates the room; stop 139.00 below the 50-day is already a clean 2.36 ATR. Earnings 2026-12-03 BMO is the near-term risk.
5. **AVGO** — 312.34, -39.2% off a 495.00 high, earnings 2026-12-09 AMC. Unpublishable at a 7.69% ATR (2:1 demands a 31% move). **Condition:** it becomes tradeable only if ATR compresses toward 4%, but the *observation* is worth carrying either way — **94.7% of 57 analysts still bullish and still improving (+3.6pp) after a 39% fall, with 68 insider sales netting -$523.7M.** That is downgrade risk that has not happened yet.
6. **SNPS** — 420.07, -24.9% off high, below its 20-day (446.61) and 50-day (450.83), **93.3% bullish**, 4/4 beats, earnings 2026-12-08. Same un-capitulated-street shape as AVGO at half the ATR (4.97%). **Condition:** a short needs a level 19.9% below 420 and there is none above the 362.55 150-day low; if that low breaks, the setup becomes real.
7. **Fed December contracts** — `-H0` at 3/4c and `-H26` at 2/3c. Both correctly priced; no trade. **Condition:** a soft November payroll on 2026-12-04 (the `KXU3-26NOV` ladder prices a 4.0% modal print, 4.1%+ at only 39/41) would make `-H0` genuinely cheap at 4c against a 4% break-even. That is the one scheduled event that could reprice it.
8. **"Recession in 2027"** (Robinhood, BEA two-negative-quarters rule) — 25/26c. Fair at 26c today with unemployment *falling* and the curve at +25bp. **Condition:** a 10y2y inversion, or two consecutive rises in the unemployment rate, would make 26c cheap.
