# Research log — 2027-01-01

## [06:03 ET] SETUP — market status and the bar for today
- **2027-01-01 is New Year's Day: NYSE, Nasdaq and CME equity/metals/energy pits are closed.**
  No US equity session today. Any equity/ETF idea is pre-positioning for the next
  open, **Monday 2027-01-04**, and must be marked `swing` per config/strategy.md
  weekend/holiday behavior. Crypto (24/7) and event contracts are the only
  genuinely live venues this morning.
- Freshest honest equity price this morning = **2026-12-31 close** (a closed
  market, not stale data).
- Track record read (63 closed, above the ~15 noise floor, so this is signal):
  - Overall 8/63 hit target (13%), avg -4.9%. **The report publishes too many ideas
    and they lose.** Today's bar is raised, not met with volume.
  - stock 4/45 (9%), avg -6.3% vs etf 4/18 (22%), avg -1.3%. Single names are the
    losing lane.
  - conviction 2: 0/8, avg -9.4% (n=10). Strategy permits a 2; the record says it has
    never worked here. I will publish a 2 only with a genuine asymmetry and 0.5-1% size.
  - conviction 4: 4/17 (24%), avg -1.2% — the only tier that is close to working.
  - long_term 0/5, avg -16.3% (n=6) — but n=6 is noise AND the lane is structurally
    under-served. Not a reason to skip it; a reason to demand a real valuation anchor.
  - Last 5 stop-outs were conviction 4,4,4,2,3 — i.e. conviction did not protect them.
    Common thread: all long single-name equities entered into a down tape.
- 17 open positions + 6 awaiting entry = 23 live rows. That is a lot of correlated
  long-equity exposure already (HII, LMT, RTX = defense x3; ELV, CVS = managed care x2;
  OXY, NRG, XLU = power/energy x3). **Correlation cap argues against adding more
  long US equity beta today.** Priority: manage the open book, then look for
  non-correlated live markets (crypto, event contracts).

## [06:07 ET] MACRO — the regime is a long-end rate shock plus a crypto bear market
Source: `scripts/market_data.py macro` + `crypto` (FRED, CoinGecko), fetched 11:01-11:06 UTC.

**Rates (FRED, official):**
- US 10y **5.06%** (2026-12-30) — source: https://fred.stlouisfed.org/series/DGS10
- US 2y **4.83%** (2026-12-30) — https://fred.stlouisfed.org/series/DGS2
- Fed funds effective **4.14%** (2026-12-30) — https://fred.stlouisfed.org/series/DFF
- 10y-2y curve **+0.23** (2026-12-31) — https://fred.stlouisfed.org/series/T10Y2Y
- Unemployment **4.0%** (2026-11) — https://fred.stlouisfed.org/series/UNRATE
- CPI index 337.196 (2026-11) — https://fred.stlouisfed.org/series/CPIAUCSL
- **Read: the 10y at 5.06% sits 92bp ABOVE effective fed funds at 4.14%.** That is a
  term-premium / long-end supply problem, not a growth problem — the Fed has cut (funds
  4.14 vs 2y 4.83 says the market prices NO further near-term cuts, even a hike risk)
  while the long end sells off. Bear steepener. This is the single most important
  fact for today's book: it is hostile to long duration (TLT), hostile to rate-sensitive
  equity (XLU, ITB, REITs), and it is the mechanism behind the crypto drawdown.

**Crypto (CoinGecko, live, 24/7 market — the only venue actually open today):**
- BTC **$49,542**, -2.54% 24h, mcap $997B, 24h vol $22.3B
- ETH **$1,618.80**, -0.78% 24h, mcap $198B
- SOL **$60.95**, +0.40% 24h, mcap $36.4B
- DOGE **$0.04668**, -2.31% 24h
- **Read: BTC has lost the $100k handle entirely and trades with a sub-$1T market cap.
  ETH at $1,619 and SOL at $61 are down far more than BTC in percentage terms.** This is
  a full liquidity-withdrawal bear market consistent with a 5% long bond. Do not
  bottom-fish it on "it's cheap". Note: Robinhood Crypto cannot short — a bearish
  crypto view must be /MBT or /MET futures per config/universe.md.

**DATA QUALITY — significant gap:** Yahoo Finance returned HTTP 429 (rate limited) on
every index and single-name quote; Finnhub refuses indices without a CFD subscription;
stooq 404s on `^`-prefixed symbols; no AlphaVantage key. So SPX, NDX, DJI, RUT, VIX,
/ES, /NQ, DXY, 10y quote, gold and WTI are all **unavailable** this run. I have FRED
(rates), CoinGecko (crypto) and whatever single-name quotes recover. Index level and
VIX are therefore `unknown` — I will not state one.

## [06:10 ET] DATA QUALITY — two whole lanes are unpriceable today. This constrains the report.

**1. Equity/ETF OHLCV history is completely unavailable.** Every source in
`market_data.py history` failed for every symbol tried (TLT, and the failure is
source-level not symbol-level):
- yahoo: HTTP 429 Too Many Requests on both query1 and query2 hosts
- nasdaq: ReadTimeout (20s) on both the stocks and etf endpoints
- stooq: now behind a JavaScript proof-of-work browser challenge (fetched the raw
  endpoint directly to confirm — it returns a SHA-256 PoW script, not CSV)
- twelvedata / alphavantage: no API key configured
**Consequence: I cannot compute ATR for any equity or ETF.** Per
config/strategy.md a swing stop must clear 2.0 ATR (1.8 for an ETF) and I have no
honest way to measure that. I will NOT invent an ATR to clear the floor — that is
precisely the reverse-engineering the rule exists to stop. So I am not publishing
any *new* equity or ETF swing idea with a stop I cannot justify volatility-wise.
Single-name *quotes* DO work (finnhub, prior close), so position marks are reliable.

**2. Event contracts cannot be priced.** Kalshi's API is reachable and the markets
exist, but `yes_bid`, `yes_ask`, `last_price`, `volume` and `open_interest` are
**null on every market**, on both the list endpoint and individual market fetches.
Verified directly against api.elections.kalshi.com for KXU3-26DEC-T4.0/4.1/4.2,
KXFED-27MAR-T4.50/T5.00. Separately, `market_data.py events "<topic>"` returns
count 0 for Fed/CPI/inflation/GDP/unemployment/Bitcoin/S&P — not because the markets
are absent but because the endpoint pulls one unsorted 200-market page which on
Jan 1 is entirely NBA/NFL spread parlays; querying by `series_ticker` finds them all
(KXFEDDECISION, KXFED, KXCPI, KXCPIYOY, KXU3, KXGDP, KXBTC are all live).
**Consequence: no event-contract candidate today.** config/universe.md requires an
explicit probability disagreement — "state the market's implied probability, state
your estimate". With no price there is no disagreement to state, only a guess.
Flagging the `events` search bug as a real defect worth fixing: it reports `ok: true,
count: 0`, which reads as "no such market" when the truth is "wrong page".

Sources: https://api.elections.kalshi.com/trade-api/v2/markets , https://fred.stlouisfed.org/series/DGS10

## [06:11 ET] POSITION UPDATE — TLT — BUY opened 2026-11-04, entry 80.30, stop 78.60 — **STOPPED OUT**
- TLT last **77.79** as of 2026-12-31 21:00 UTC (finnhub), -1.74% on the day. That is
  **below the 78.60 stop**, so the position is closed by its own rule, not by a new view.
- Why it broke: the thesis was long duration. The 10y went to 5.06% while effective
  fed funds sits at 4.14% — a bear steepener. Duration was the wrong side of that.
- decision: **closed, do not re-pitch.** Grading marks this from the bar that traded
  through 78.60; no candidate needed and emitting one would be re-pitching a loser.
- TLT has been recommended 2x in the last 10 days. Stop recommending it.

## [06:16 ET] CAPTURED — C — position update, conviction 3
- C last 109.70 (2026-12-31 close, finnhub), entry 111.68 filled 2026-12-30, -1.8%.
- Levels UNCHANGED (target 133.50, stop 103.58). Entry stays 111.68: the position is
  filled and a filled entry is a price that was paid, not a level to re-pick.
- New information: Q4 earnings confirmed 2027-01-14 on the fetched calendar (with JPM,
  MS, WFC); analyst revisions improving (bullish share 83.3%, +4.7pp over 4 months,
  zero sells); 4 straight EPS beats +5.1/+12.7/+13.3/+6.0%.
  source: https://finnhub.io/api/v1/stock/recommendation
- R:R recomputed by hand = (133.50-111.68)/(111.68-103.58) = 21.82/8.10 = **2.69** vs the
  2.0 swing floor. Baseline win prob 1/(1+2.69) = 27.1%; I claim 40%, a 13pp edge.
- **ATR check will come back unavailable** (no equity history today, see 06:10). I am
  NOT asserting the stop clears 2.0 ATR. It is an already-published stop on a filled
  position, not a stop chosen today to clear a ratio.

## [06:19 ET] OPEN BOOK marked to 2026-12-31 close (finnhub). Only TLT breached.
| sym | last | entry | tgt | stop | vs entry | stop dist | note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| HII | 319.66 | 262.00 | 324.81 | 238.50 | +22.0% | 25.4% | **1.6% from target — TRIM** |
| ABT | 110.01 | 103.00 | 117.34 | 96.80 | +6.8% | 12.0% | hold |
| NRG | 104.87 | 96.77 | 127.53 | 86.00 | +8.4% | 18.0% | hold |
| KHC | 24.07 | 23.00 | 28.09 | 21.20 | +4.7% | 11.9% | hold |
| RTX | 207.66 | 199.00 | 226.50 | 186.00 | +4.4% | 10.4% | hold |
| IWM(short) | 259.94 | 270.50 | 238.69 | 284.50 | +3.9% | 9.4% | hold — the one short, and the hedge |
| OXY | 53.13 | 51.93 | 62.00 | 49.00 | +2.3% | 7.8% | hold |
| LMT | 628.87 | 620.56 | 692.00 | 587.00 | +1.3% | 6.7% | hold |
| ELV | 391.07 | 387.53 | 450.69 | 367.71 | +0.9% | 6.0% | hold |
| CVS | 79.63 | 80.00 | 101.50 | 75.28 | -0.5% | 5.5% | hold |
| TRV | 383.08 | 385.98 | 418.00 | 372.00 | -0.8% | **2.9%** | tightest stop in the book — at risk on any gap |
| BMY | 55.30 | 56.41 | 65.54 | 52.58 | -2.0% | 4.9% | hold |
| CAG | 13.45 | 14.40 | 19.48 | 12.00 | -6.6% | 10.8% | hold, but the 19.48 target is +35% and stale-looking |
| ADBE | 202.20 | 218.00 | 309.10 | 187.70 | -7.2% | 7.2% | worst open position; 309.10 target is +42% from entry |
| TLT | 77.79 | 80.30 | 84.30 | 78.60 | -3.1% | — | **STOPPED OUT** (see 06:11) |
| XLU | 42.62 | 43.30 | 46.60 | 41.80 | -1.6% | 1.9% | hold; rate-sensitive and the long end is against it |
- XLU's stop is only 1.9% away and a 5.06% 10y is the exact macro that kills a utility
  basket. Flagging it as the next most likely stop-out after TLT. Not closing it — the
  stop is doing its job and is close enough that the market will decide within days.

## [06:20 ET] CAPTURED — HII — TRIM, conviction 3
- +22.0% and 1.6% from the 324.81 target. Recommendation is harvest, not buy.
- Insiders: **-$4.49M net, 2 sales, 0 open-market buys, 0 distinct buyers, 6 months.**
  source: https://finnhub.io/api/v1/stock/insider-transactions
- Analysts only 61.1% bullish, 7 of 18 still Hold, +2.3pp in 4 months — the sell-side
  did not chase a 22% move. EPS surprises +37.2% and +23.5% the last two quarters, so
  the run was earned; it is just finished.
- R:R (324.81-262)/(262-238.50) = 2.67. win_prob set 0.80 vs a 0.272 baseline — the
  1/(1+R:R) baseline **does not apply to a position already 98.4% of the way to target**;
  said so explicitly in the thesis rather than letting a 53pp "edge" read as a claim.
- HII has now been published 8x in 10 days. That is the anchoring pattern prior_context
  warns about — which is itself a reason this entry is an exit instruction.

## [06:20 ET] PIPELINE DEFECT worth fixing (not a trade)
`check_direction` in validate_report.py FAILS any long whose downside is >= entry, so a
**trailing stop above the entry on a winning position cannot be expressed in the `stop`
field at all.** HII is the live case: the correct risk action is a stop at ~295 against a
262 fill, and the schema can only hold 238.50. I put the trail in `exit.scale_plan` so it
reaches the reader, but the Sheet's stop column will keep showing a stop 25% below market.

## [06:24 ET] CAPTURED — ADBE — position update, conviction 4 — the best-evidenced idea today
Primary source READ (not a story about it): 8-K 2026-12-09 + Exhibit 99.1
https://www.sec.gov/Archives/edgar/data/796343/000079634326000177/adbeex991q426.htm
- FY26 (ended 2026-11-27): revenue **$26.64B +12%**, Q4 $6.87B +11%
- FY26 non-GAAP diluted EPS **$24.52**, GAAP **$18.27**
- Operating cash flow **$10.45B** (Q4 $2.80B)
- **RPO $23.36B**, cRPO 66%; **total ARR $28.10B, +9.5% YoY**
- **AI-first revenue more than tripled YoY to over $450M**
- **FY27 guidance: revenue $27.90-28.10B; non-GAAP EPS $28.00-28.20; GAAP $21.25-21.45**
- Q1 FY27 guide: revenue $7.30-7.35B, non-GAAP EPS $7.30-7.35
- $44M restructuring to "realign the sales organization"; 8-K signed by Steven Day,
  **Interim** CFO — a governance flag worth naming.
- Market cap $78.54B on 389.2M shares (finnhub profile).

**Valuation arithmetic, done from the guide, not from a chart:**
- 202.20 / 28.10 (FY27 non-GAAP mid) = **7.2x forward**
- 202.20 / 21.35 (FY27 GAAP mid) = **9.5x forward GAAP**
- $10.45B OCF / $78.54B cap = **13.3% operating cash flow yield**
- 12x FY27 non-GAAP = $337 | 16x FY27 GAAP = $342 → two methods converge ~$340
- The standing 309.10 target is **11.0x forward non-GAAP** — it needs no peer re-rating.
- R:R (309.10-218)/(218-187.70) = 91.10/30.30 = **3.01** vs 2.0 floor. Baseline win prob
  1/(1+3.01)=24.9%; claimed 42% = +17pp edge, inside the 20pp "large claim" line.

**I did NOT convert this to long_term, and that is deliberate.** The tempting move on a
losing position is to relabel it a multi-year hold and delete the stop. I priced it:
locked at the 218 filled entry (CLAUDE.md — a filled entry is a price that was paid),
with a genuine bear case of $145 (EPS eroding to ~$18 on seat loss, held at ~8x),
long_term R:R = (340-218)/(218-145) = 122/73 = **1.67, which FAILS the 2.5 floor.**
So the long-term relabel does not qualify on its own numbers and I am not using it as a
way to remove the stop. Kept as a swing, stop intact at 187.70.

**Positioning is against this and is NOT counted as evidence:** revisions deteriorating,
bullish share 33.3% (-5.8pp), 23 Hold / 6 Sell / 1 Strong Sell (the strong sell is new in
Dec), EPS missed two quarters running (-1.26%, -1.16%), insiders -$51.3M over 23 sales
with 0 open-market buys. Conviction is therefore 4 on three bullish kinds
(primary_document, valuation_anchor, counter_argument_answered), not 5.
- `short ADBE` FAILED: nasdaq ReadTimeout. Short interest unknown today.

## [06:26 ET] CRYPTO — real levels from Coinbase daily candles (the one market open today)
Source: https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=86400
(350 daily candles, fetched with the project's own UA. CoinGecko cross-checks the spot:
BTC 49,542 / ETH 1,618.80 / SOL 60.95.)

| coin | last (2027-01-01) | ATR14 | ATR14 % | 30d low | 30d high | 90d high | off 90d high |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BTC | 49,576 | 2,093 | 4.22% | 40,788 | 59,565 | 86,996 | **-43%** |
| ETH | 1,615.51 | 70.96 | 4.39% | 1,240.75 | 1,668.96 | 2,739.00 | **-41%** |
| SOL | 60.89 | 2.83 | 4.64% | 52.10 | 71.45 | 122.26 | **-50%** |

All three crashed together and are basing together — that is **one driver, not three ideas**
(correlation cap: max 3 on a driver, and I would rather take zero than three of the same bet).
BTC's last 8 daily lows: 49,054 / 48,620 / 48,890 / 47,646 / 47,676 / 47,640 / 48,800 / 49,020.
The higher-low sequence off the 40,788 low **flattened into a sideways range** about
47,640-51,657 over the last eight sessions. That is a range, not a trend.

## [06:27 ET] REJECTED — BTC long breakout — fails the 2.0 swing floor on honest levels, by a wide margin
- Trigger would be a close above the 2026-12-31 swing high **51,656.60** → entry 51,800.
- Crypto swing stop floor is 2.5 ATR = 2.5 x 2,093 = **5,233**, so the stop must sit at or
  below 46,567. The real level under the range is the 46,073 swing low → stop **45,900**,
  distance 5,900 = **2.82 ATR**, which clears.
- Nearest real resistance above is the 30d high **59,565**. R:R = (59,565-51,800)/5,900 =
  7,765/5,900 = **1.32. Fails the 2.0 floor.**
- To clear 2.0 the target would have to be 63,600+, which sits **inside the crash gap with
  no shelf under it** — between 59,565 and the 60d high of 81,131 there is no price
  structure at all. Picking 63,600 would be choosing a number to pass the test, which is
  the exact failure mode CLAUDE.md records. **Rejected rather than retro-fitted.**

## [06:27 ET] REJECTED — ETH long breakout — clears the floor arithmetically, rejected on the edge claim
- Entry on a break of the 30d high 1,668.96 → 1,675. Stop 1,435 (below the 1,444 swing
  low), distance 240 = **3.38 ATR**, clears the 2.5 crypto floor. Target 2,448.26 (the 60d
  high, a genuine prior swing) → R:R = 773/240 = **3.22**, clears 2.0.
- **But** the baseline win probability at 3.22:1 is 1/(1+3.22) = **23.7%**, and the target
  is +46% from entry and requires a near-full retrace of a 41% crash. I cannot honestly
  claim much above ~28% with a 5.06% 10y withdrawing liquidity, which is a ~4pp edge on a
  coin-flip-plus. That is not an edge, it is a rounding error with a good-looking ratio.
- The general point, which the ratio hides: **a high R:R built on a deep-retrace target in
  a downtrend is the cheapest way to manufacture a passing number.** Declining it.
- Net: **no crypto recommendation today.** Macro is hostile (long end at 5.06%, 2y 4.83%
  above effective funds 4.14% = the market prices tightening, not easing, which is the
  exact liquidity condition that caused the 40-50% drawdowns), and the price structure is
  a range offering no directional edge. BTC/ETH/SOL go to the **watchlist** with the
  triggers above, not to the recommendation list.
- Note for the bearish side: Robinhood Crypto cannot short, so a bear view would have to be
  /MBT or /MET futures. I am not taking it — shorting after a 43% decline into an
  eight-session range is the mirror image of the mistake above.

## [06:30 ET] WATCHLIST not recommendation — STZ — cheap and catalysed, but I cannot price the downside
- STZ **$127.32** (2026-12-31 close), mcap $21.68B on 169.22M shares (finnhub profile).
- TTM diluted EPS from the four reported actuals = 3.74+3.43+1.90+3.06 = **$12.13**
  → **10.5x trailing earnings** for the US Modelo/Corona/Pacifico franchise.
- Beat EPS four quarters running: +4.0%, +6.1%, +9.5%, +15.0%.
- **Q3 FY27 earnings 2027-01-05** — confirmed on the fetched finnhub calendar, 4 days out.
- Analysts 60.0% bullish but **deteriorating** (-2.1pp); 11 Holds and 1 Sell of 30.
- The de-rating has real causes, not imaginary ones: GLP-1 drugs reducing alcohol
  consumption, Hispanic consumer softness, and aluminium/Mexico tariff exposure.
- **Why it is not a recommendation today:** I could not reach a 10-Q or 10-K. The SEC
  filings feed returns only Form 4s and 144s for STZ in its window, `data.sec.gov`
  companyconcept 404s and the EDGAR browse endpoint 400s. STZ carries meaningful
  leverage from the Mexican beer acquisitions and **without the balance sheet I cannot
  put a defensible price on the bear case** — and config/strategy.md is explicit that a
  long-term idea whose downside you cannot price is not researched enough to publish.
  A guessed bear case of ~$81 gives R:R (182-127.32)/(127.32-81) = **1.18**, failing the
  2.5 long-term floor, but that 81 is a number I made up and I will not publish either
  the number or a trade resting on it.
- Also: no ATR today, so it cannot be published as a swing with a stop either.
- **Action: watchlist, revisit after the 2027-01-05 print**, when a fresh 8-K will carry
  both the earnings and the balance sheet.

## [06:31 ET] REJECTED — LW (Lamb Weston) — no valuation case at this multiple
- LW $49.09, mcap $6.88B / 137.78M shares. TTM EPS 0.75+0.87+0.72+0.69 = $3.03 → **16.2x**.
- Beats are large and consistent (+23.9%, +35.0%, +14.1%, +3.0%) and it reports 2027-01-07,
  but 16x is not a de-rating, analyst revisions are deteriorating (45.5% bullish, -2.1pp,
  12 Holds of 22), and there is no dislocation to exploit. Nothing here clears the bar.

## [06:33 ET] AWAITING-ENTRY REVIEW — marked against 2026-12-31 closes
| idea | pending entry | last | gap | verdict |
| --- | --- | --- | --- | --- |
| `TBF` BUY @ 26.10 (pub 2026-12-04) | 26.10 | **26.33** | +0.9% above | thesis confirmed, never filled |
| `PFE` BUY @ 26.00 (pub 2026-12-22) | 26.00 | **26.41** | +1.6% above | plausible, unchanged |
| `ARKK` SHORT @ 78.50 (pub 2026-12-03) | 78.50 | **74.07** | -5.6% below | needs a +6.0% rally to fill |
| `ITB` SHORT @ 93.50 (pub 2026-12-31) | 93.50 | **80.91** | **-13.5% below** | needs a +15.6% rally to fill |
| `KXFEDDECISION-26DEC-H0/H26` YES | 10 / 5 | unpriceable | — | December meeting has passed; these are dead rows |

- **ITB is a published defect, not a trade.** A short entry 13.5% above the market,
  published *yesterday*, cannot fill without a 15.6% rally in homebuilders. ITB has been
  published **6x in 10 days** — the single most-repeated symbol in the book — and the
  entry has been unreachable throughout. This is the pullback/breakout entry-placement
  problem config/strategy.md describes, in its most extreme form: an entry that selects
  for the thesis being wrong before it can pay.
- The two `KXFEDDECISION-26DEC-*` rows reference the **December 2026** meeting, which has
  already happened. They should be resolved or expired, not carried as pending.
- **TBF: thesis confirmed, deliberately not re-pitched.** The bear steepener that this
  idea was built on is now fact — TBT (2x inverse 20y+) closed **+3.35%** on 2026-12-31,
  TBF +1.62%, the 10y is 5.06%, and our TLT long just stopped out. But I am not chasing it
  0.9% above an unfilled entry, for three reasons stated rather than implied: (1) no ATR
  today, so I cannot restate a defensible target or stop and prior_context does not carry
  the original ones; (2) TBF is an unlevered inverse Treasury fund and pays away the
  coupon — negative carry makes it a poor instrument to hold waiting; (3) flipping to
  short duration immediately after being stopped out of long duration, after the 10y has
  already travelled to 5.06%, is the textbook whipsaw. Entry stays 26.10, unchanged.

## [06:34 ET] CAPTURED — XLU — CLOSE EARLY, conviction 3
- XLU 42.62 vs 43.30 entry (-1.6%), stop 41.80 just **1.9%** below the market.
- The finding that makes this a call rather than a shrug: **NRG +8.4% vs XLU -1.6% from the
  same 2026-12-12 entry date on the same power-demand theme.** The theme is working; the
  regulated-utility basket is the wrong vehicle for it at a 5.06% 10y, because a regulated
  utility is both a yield competitor to Treasuries and a capital-intensive rate-taker.
- Same mechanism already closed TLT this week. Recommending exit on the 2027-01-04 open
  rather than holding for 1.9% of optionality on an inverted mechanism.
- Levels left **unchanged on purpose**. The tempting move was to walk the stop in to 42.40,
  which would have printed R:R 3.67 instead of 2.20 — that is precisely the KRE
  stop-walking anti-pattern in CLAUDE.md, and it makes the trade strictly worse. Refused.

## [06:37 ET] CAPTURED — CAG — CLOSE, conviction 4 — the 10-Q inverts the thesis
Primary source READ: 10-Q, thirteen weeks ended 2026-08-30
https://www.sec.gov/Archives/edgar/data/23217/000110465926112354/tmb-20260830x10q.htm
- Total debt **$7,760.1M** (notes payable 32.5 + current LTD 787.5 + senior LTD 6,940.1)
- Cash **$371.6M** → **net debt ~$7,389M vs a $6,354M market cap = 116% of equity value**
- Net sales $2,595.9M vs $2,632.6M = **-1.4% YoY**
- Operating profit **$268.4M vs $347.4M = -22.7% YoY**
- **Cash from operations NEGATIVE $4.2M** while paying **$167.5M of dividends** in the
  same quarter. The dividend was funded from the balance sheet, not the business.
- Diluted EPS $0.36; stockholders' equity $6,404.9M
- Revolver covenants: funded net debt/EBITDA **≤4.5x**, EBITDA/interest ≥3.0x, stated
  compliant at 2026-08-30 — but the EBITDA denominator is falling 22.7% against a fixed cap.
- **Refrigerated & Frozen reporting unit and certain indefinite-lived intangibles were
  written down to fair value at FY2026 year end, leaving ZERO excess fair value** — the
  largest segment has no impairment cushion left.
- Positioning is the worst in the book: **bullish share 4.0%** — 0 strong buy, 1 buy,
  14 hold, 8 sell, 2 strong sell. Ten sell ratings against one buy, flat over four months.
- **Verdict: value trap, not cheap staple. CLOSE.** The 7.8x trailing P/E prices only the
  thin equity slice sitting behind $7.4B of net debt. The standing 19.48 target (+35% from
  entry, 11.3x trailing EPS) is not defensible on a business shrinking operating profit
  at 22.7%.
- **Deliberate honesty flag for synthesis and the red team:** I set `win_probability` 0.20
  against a 1/(1+2.12) = **0.321 break-even**, so this idea carries NEGATIVE expectancy by
  construction and `check_expectancy` should hard-fail it. That is the point — the
  recommendation is to exit, and I would rather the validator agree the position no longer
  clears the bar than dress an exit up as a hold that passes. If enforcement demotes this
  to the watchlist, **the CLOSE instruction must still reach the reader.**

## [06:41 ET] POSITION SWEEP — analyst/surprise read across the whole open book
One call per name (finnhub recommendation trend + surprise record), 2026-12-01 snapshot.
| sym | bullish% | chg | revisions | sells/total | beats | last 4 surprises |
| --- | --- | --- | --- | --- | --- | --- |
| NRG | 85.7 | +4.7 | improving | 0/21 | 2/4 | +39.1, -13.1, -17.6, +6.5 |
| CVS | 84.8 | 0.0 | flat | 0/33 | 4/4 | **+25.2, +38.0, +15.8, +8.8** |
| ABT | 75.8 | 0.0 | flat | 0/33 | 1/4 | -0.7, +1.4, -0.5, -0.7 |
| ELV | 71.4 | **+5.9** | improving | 0/28 | 4/4 | +47.8, +18.9, +15.1, +6.5 |
| RTX | 65.6 | -1.1 | deteriorating | 1/32 | 4/4 | +0.3, +12.6, +16.1, +4.6 |
| LMT | 59.4 | **+13.0** | improving | 1/32 | 3/4 | +6.2, +10.5, -5.2, +29.0 |
| OXY | 48.5 | +3.7 | improving | 0/33 | 4/4 | +29.3, +29.2, +77.5, +68.2 |
| BMY | 41.2 | -1.7 | deteriorating | 1/34 | 4/4 | +17.0, +27.2, +10.4, +11.9 |
| TRV | 25.7 | 0.0 | flat | 5/35 | 4/4 | +22.5, +83.4, +7.9, +24.6 |
| **KHC** | **7.4** | +0.3 | improving | **9/27** | 4/4 | +23.8, +4.8, +14.2, +8.6 |
| **CAG** | **4.0** | 0.0 | flat | **10/25** | 4/4 | +43.9, +1.8, -3.6, +2.1 |
Reads worth keeping:
- **CVS is the best-supported position in the book and needs no change** — 84.8% bullish,
  zero sells of 33, four beats averaging +22%. Its +27% target is well underwritten.
  Not re-pitching it: nothing changed, it has been published 4x in 10 days, and a hold
  with no new information does not need a row.
- **LMT +13.0pp is the largest revision improvement in the book.** Supports the hold.
- **ELV and OXY** both improving with zero sells and four beats — holds, no change.
- **ABT is the one quiet disappointment**: beat only 1 of 4 and the misses are small but
  persistent (-0.7, +1.4, -0.5, -0.7). Still 75.8% bullish with no sells. Hold, watch.
- **TRV is hated (25.7%, 5 sells) but beats hard** (+83.4% one quarter). Its stop is the
  tightest in the book at 2.9%. Hold, but it is the next most likely stop-out after XLU.
- The two sub-10% names are the two packaged-food longs, and they are **not the same
  trade** — see CAG (closing) vs KHC (holding) below.

## [06:42 ET] CAPTURED — KHC — HOLD to target, conviction 4
Primary source READ: 10-Q, quarter ended 2026-09-26
https://www.sec.gov/Archives/edgar/data/1637459/000163745926000081/khc-20260926.htm
- Total debt **$18,003M**, cash $1,888M → net debt **$16,115M = 57% of the $28.39B cap**
- Equity $35,975M → 0.79x book, **but** goodwill $19,649M + intangibles $32,328M =
  $51,977M, so **tangible book ≈ NEGATIVE $16,002M**. The "discount to book" is a
  discount to brand carrying value.
- **Nine-month impairments: goodwill $2,510M + intangibles $4,927M = $7,437M.** The
  brands are being written down every quarter — erosion in the accounts, not in a story.
- Net sales $6,115M vs $6,237M (-2.0%); operating income $875M vs $1,025M (-14.6%);
  diluted EPS $0.46 vs $0.52.
- **The 10-Q discloses "the current pause on work related to the separation"** into two
  public companies. The sum-of-the-parts catalyst this position was waiting for is
  SUSPENDED. That is the single most important new fact on KHC and it is why the target
  should be taken rather than extended.
- **Why KHC is a hold and CAG is a close** — the distinction is cash, checked not assumed:
  KHC generated **$2,960M** of nine-month operating cash flow against **$1,423M** of
  dividends (≈2.1x covered); CAG generated **NEGATIVE $4.2M** in a quarter while paying
  $167.5M. Net debt 57% of cap vs 116%. Both are eroding; only one funds itself while it
  erodes. Owning two melting packaged-food longs was the risk worth resolving today.
- R:R (28.09-23.00)/(23.00-21.20) = 5.09/1.80 = **2.83**; baseline 26.1%, claimed 32%.

## [06:44 ET] INSIDER SCREEN — one real cluster, and it is PFE
`market_data.py insiders` across the book and watchlist, 6-month window, Code P only:
| sym | open-market buys | distinct buyers | buy $ | sells | sell $ |
| --- | --- | --- | --- | --- | --- |
| **PFE** | **3** | **3** | **$2,960,110** | 1 | $83,261 |
| ELV | 4 | 2 | $1,752,140 | 14 | $5,230,357 |
| CVS | 1 | 1 | $2,001,315 | 0 | $0 |
| TRV | 0 | 0 | 0 | 28 | **$99,098,786** |
| OXY / KHC | 0 | 0 | 0 | 0 | $0 |
| BMY | 0 | 0 | 0 | 3 | $677,826 |
| C | 0 | 0 | 0 | 1 | $200,252 |
| HII | 0 | 0 | 0 | 2 | $4,487,583 |
| ADBE | 0 | 0 | 0 | 23 | $51,300,312 |
- **PFE is the one genuine cluster**: three distinct buyers inside eight days, ~$1M each —
  CEO **Albert Bourla** 38,000 sh @ $26.34 (2026-08-12), director **Mortimer J. Buckley**
  (ex-Vanguard CEO) 37,632 @ $25.52 (2026-08-05), director **Ronald E. Blaylock** 39,231
  @ $25.46 (2026-08-05). They bought at **$25.46-26.34 — straddling the pending 26.00
  entry**, which independently validates that level.
- **CVS:** President Prem Shah bought 23,855 sh @ $83.895 (2026-11-06) and the stock is
  **79.63, below where he paid.** Supports the existing CVS hold; no change needed.
- **TRV: $99.1M of insider selling across 28 transactions, zero buys.** Weak evidence
  alone, but it is the largest sell figure in the book and TRV also has the tightest stop
  (2.9%) and only 25.7% analyst bullishness. Worth naming; not acting on by itself.

## [06:46 ET] WATCHLIST not recommendation — PFE — the cluster is real, the risk/reward is not
Primary source READ: 10-Q, quarter ended 2026-09-27
https://www.sec.gov/Archives/edgar/data/78003/000007800326000127/pfe-20260927.htm
- Total debt **$62,671M** ($2,674 ST + $59,997 LT); cash + short-term investments
  **$14,272M** → net debt **$48,399M = 32% of the $151.33B market cap**. Manageable.
- Equity $89,001M → **1.70x book**. Q revenue $16,583M (-0.4% YoY); 9M $46,067M (+2.3%).
- **9M operating cash flow $8,825M vs $6,356M — up 39% YoY.** Annualises to ~$11.8B =
  **7.8% operating cash flow yield.**
- **9M dividends paid $7,347M — covered only ~1.2x by 9M OCF.** Thin. This is the real risk.
- 9M GAAP diluted EPS **$0.99 vs $1.65** — depressed by restructuring, and the programs are
  large and ongoing: "Realigning Our Cost Base" ~$7.3B through 2027 ($5.7B already
  incurred) plus ~$2.0B more through 2029; "Manufacturing Optimization" ~$5.4B ($1.2B
  incurred), next phase ~$4.0B through 2029, ~60% non-cash.
- **Care with the multiple:** TTM EPS of $3.05 (0.87+0.77+0.75+0.66) giving 8.7x is an
  ADJUSTED number. On 9M GAAP EPS annualised (~$1.32) the stock is ~20x. Both are true and
  quoting only the first would be misleading. Beat 4/4: +17.6, +11.4, +3.5, +14.3%.
- **Why it is not a recommendation today, with the arithmetic shown:**
  - Target, two methods: 12x adjusted EPS $3.05 = $36.60; dividend ~$1.72 at a normalised
    5.25% yield (vs a 5.06% 10y) = $32.76. Anchor **$34.00**.
  - Honest bear case: the 2026-2030 loss-of-exclusivity block (Eliquis, Prevnar, Ibrance,
    Xeljanz, Vyndaqel) is not replaced, adjusted EPS falls to ~$2.20 and the market keeps
    paying ~9x → **$19.50**. A dividend cut gets to a similar place.
  - Long-term R:R from the pending 26.00 entry = (34.00-26.00)/(26.00-19.50) = 8.00/6.50 =
    **1.23 — fails the 2.5 long-term floor.** Even crediting two years of dividends
    (~$3.44) it is only 1.76.
  - To clear 2.5 the target would need to be **$42.25** = 13.9x adjusted EPS and a 4.1%
    yield, i.e. a full re-rating that requires the pipeline to replace the entire cliff.
    **I do not believe that number, so I will not publish it to make the ratio work.**
  - It cannot be published as a swing instead, because there is no ATR today to justify a
    stop (see 06:10).
- **Action: leave the 26.00 pending entry standing, unchanged, and keep PFE on the
  watchlist.** The insider cluster is the best single piece of evidence I found today and
  it is why this is a watchlist entry rather than a rejection — but a 6.5% dividend and
  three insider buys do not by themselves clear a 2.5:1 bar, and the honest reading is
  that PFE is a reasonable income holding rather than a 2.5:1 long-term trade.

## [06:48 ET] REJECTED — the January bank/reporter cluster — cheap, but consensus and uncorroborated
Screened the 2027-01-11..01-15 reporters on price / TTM EPS from reported actuals:
| sym | px | TTM EPS | P/E | bullish% | revisions | beats | reports |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FHN | 20.04 | 2.12 | **9.5** | 42.3 | deteriorating | 3/4 | 01-13 |
| USB | 51.65 | 5.13 | **10.1** | 65.5 | improving | 3/4 | 01-15 |
| CFG | 54.69 | 4.97 | **11.0** | 88.0 | improving | 4/4 | 01-15 |
| STT | 153.56 | 13.15 | 11.7 | 66.7 | flat | 3/4 | 01-15 |
| DAL | 81.71 | 4.56 | 17.9 | 93.3 | improving | 3/4 | 01-11 |
| BLK | 1104.59 | 55.53 | 19.9 | 92.0 | improving | 4/4 | 01-13 |
| JBHT | 223.49 | 7.12 | 31.4 | 64.5 | improving | 3/4 | 01-13 |
- The bank cluster at 9.5-11.7x with improving revisions is the steepener thesis showing
  up in the screen, and it is **consistent with holding C rather than a reason to add**.
  CFG is the pick of them (11.0x, 88.0% bullish, 4/4 beats) but 88% bullish is a consensus
  long, not a dislocation, and the correlation cap allows 3 names on one driver — I would
  rather hold one bank with a read filing than three on a screen.
- **Decisive blocker for all of them: no ATR today**, so none can be published as a swing
  with a defensible stop, and none has a bear case I have read a balance sheet to support.
  Rejected on process, not on dislike.

## [06:50 ET] FALSIFICATION PASS — the two negative-expectancy rows are deliberate
Recomputed every captured idea by hand against `1/(1+R:R)`:
| sym | R:R | baseline | claimed | edge | note |
| --- | --- | --- | --- | --- | --- |
| ADBE | 3.01 | 24.9% | 42% | +17.0pp | inside the 20pp line |
| C | 2.69 | 27.1% | 40% | +12.9pp | fine |
| KHC | 2.83 | 26.1% | 32% | +5.9pp | thin on purpose — a hold, not a conviction buy |
| HII | 2.67 | 27.2% | 80% | **+52.8pp** | baseline is meaningless here; see below |
| XLU | 2.20 | 31.2% | 30% | **-1.2pp** | NEGATIVE BY DESIGN — this is a CLOSE |
| CAG | 2.12 | 32.1% | 20% | **-12.1pp** | NEGATIVE BY DESIGN — this is a CLOSE |
- **HII's +52.8pp is an artifact, not a claim.** `1/(1+R:R)` measures the odds from the
  *entry*; HII is 98.4% of the way to its target and 25% from its stop, so the formula's
  premise is gone. Stated in the thesis rather than hidden.
- **XLU and CAG are supposed to fail `check_expectancy`.** Both are exit recommendations,
  and an exit that passed a "should I hold this" test would be incoherent. If 2d
  enforcement demotes either to the watchlist, **the CLOSE instruction must survive the
  demotion** — the reader needs the action, not just the row.
- Conviction audit: distinct evidence kinds are 2,2,3,2,3,3 for C/HII/ADBE/XLU/CAG/KHC,
  mapping to 3,3,4,3,4,4 on the config/strategy.md table. **Every score matches its
  evidence count exactly; none is inflated.** ADBE is deliberately held at 4 rather than 5
  because its positioning evidence points against the trade and I refuse to count an
  adverse confirmation as support.

## [06:52 ET] RESEARCH COMPLETE
- **candidates captured: 6** (C, HII, ADBE, XLU, CAG, KHC) — all 6 are **position updates
  on the existing book**, and that is the honest shape of today, not a shortfall:
  - **CLOSE: XLU, CAG** (and TLT is already stopped out at 78.60 — do not re-pitch it)
  - **TRIM: HII** (+22.0%, 1.6% from target)
  - **HOLD with new primary information: ADBE, C, KHC**
- **Zero new ideas, deliberately.** Three independent reasons, each documented above with
  the arithmetic: US markets are closed (holiday); equity/ETF OHLCV is 100% unavailable so
  **no ATR exists to justify any new swing stop**; and the book already carries 15 long
  positions, so padding it with a stop-less long would breach both the correlation cap and
  the lesson of an 8/63 (13%) hit rate. Every new idea I worked was priced and then
  declined on its own numbers — BTC (R:R 1.32), ETH (23.7% baseline vs a ~28% honest
  estimate), PFE (R:R 1.23), STZ (no balance sheet to price a bear case), LW, and the
  January bank cluster. **None was dropped for lack of time.**
- **Watchlist for synthesis:** PFE @ 26.00 (3-buyer insider cluster incl. CEO — best single
  piece of evidence found today), STZ (10.5x, reports 2027-01-05), BTC/ETH/SOL with the
  breakout triggers at 51,657 / 1,668.96 / 71.45, CVS (best-supported hold in the book,
  President bought at 83.895 vs 79.63 now), TBF @ 26.10 unchanged.
- **Coverage gaps — what I could not check:**
  - **ATR, SMAs, relative strength and price history for every equity and ETF.** The single
    biggest gap; it is why there are no new swing ideas.
  - **Event contracts entirely** — Kalshi serves null bid/ask/volume on every market, so no
    probability disagreement could be stated. A whole wanted lane is dark today.
  - Index levels, VIX, DXY, gold, WTI, /ES, /NQ — all unavailable, so I have **no read on
    equity-market volatility or the dollar** and did not assert one.
  - Short interest / days to cover (nasdaq ReadTimeout) — unavailable for every name.
  - Options-implied move (`implied`) — not run; it depends on the same dead history path.
  - STZ and the 01-11..01-15 reporters: no 10-Q/10-K reachable, so no bear case.
  - Futures: no contract month verified and no quote obtainable, so nothing in
    `Robinhood Derivatives` today — including the /MBT and /MET routes a bearish crypto
    view would have required.
- **Sources that failed:** yahoo (HTTP 429, both hosts, every symbol), nasdaq api
  (ReadTimeout 20s — history and short interest), stooq (now a JS proof-of-work wall),
  twelvedata + alphavantage (env vars present but **empty**, so genuinely no key),
  finnhub `stock/candle` and `crypto/candle` (HTTP 403, premium), Kalshi (reachable, prices
  null), `market_data.py events` (returns ok:true count:0 — a paging bug, not absence),
  `data.sec.gov` companyconcept (404), EDGAR browse-edgar (400), `relstrength` and
  `implied` (blocked by the history outage).
- **Sources that worked:** finnhub quote/profile/analysts/insiders/earnings, FRED,
  CoinGecko, Coinbase daily candles, SEC EDGAR Archives documents (read 3 filings:
  ADBE 8-K + Ex-99.1, CAG 10-Q, KHC 10-Q, PFE 10-Q — 4).
- **Defects surfaced for the repo, not trades:** (1) `market_data.py events` pages through
  one unsorted 200-market block and silently reports `count: 0`; (2) `check_direction`
  cannot represent a trailing stop above entry on a winning position (HII); (3) the
  `ITB` pending short sits 13.5% **above** market and cannot fill; (4) two
  `KXFEDDECISION-26DEC-*` pending rows reference a meeting that has already happened.
- Clock: started 06:01 ET, complete 06:52 ET. **Not truncated.**

## [06:55 ET] ADDENDUM — broad value screen on de-rated large caps (price / TTM EPS from reported actuals)
| sym | px | TTM EPS | P/E | bullish% | revisions | beats |
| --- | --- | --- | --- | --- | --- | --- |
| MU | 680.03 | 110.66 | **6.1** | 91.2 | deteriorating | 4/4 |
| GM | 90.31 | 13.48 | **6.7** | 85.3 | improving | 3/4 |
| F | 12.39 | 1.70 | **7.3** | 48.3 | improving | 3/4 |
| **CRM** | 152.53 | 17.73 | **8.6** | 73.2 | deteriorating | 4/4 |
| PYPL | 54.48 | 5.40 | 10.1 | 24.5 | deteriorating | 3/4 |
| INTU | 274.99 | 23.89 | 11.5 | 55.0 | deteriorating | 3/4 |
| ORCL | 111.04 | 7.78 | 14.3 | 85.1 | improving | 4/4 |
| EBAY | 95.55 | 6.18 | 15.5 | 43.6 | flat | 4/4 |
| WDAY | 167.44 | 10.70 | 15.6 | 51.0 | deteriorating | 4/4 |
| IBM | 279.22 | 12.31 | 22.7 | 51.6 | flat | 3/4 |
| CSCO | 134.31 | 4.72 | 28.5 | 71.4 | improving | 3/4 |
| INTC | 55.52 | 1.38 | 40.2 | 31.5 | deteriorating | 4/4 |

## [06:57 ET] WATCHLIST not recommendation — CRM — arguably better than ADBE, and still fails the floor
Primary source READ: 8-K 2026-12-02 Ex-99.1, Q3 FY27 (quarter ended 2026-10-31)
https://www.sec.gov/Archives/edgar/data/1108524/000110852426000258/crm-q3fy27xexhibit991.htm
- Q3 revenue **$11,630M, +13% YoY**; non-GAAP diluted EPS **$4.14, +27% YoY**; GAAP $2.47
- Non-GAAP operating margin **36.4%** (GAAP 22.8%)
- **RPO $65.3B (+10%); cRPO $33.6B (+14%, +15% cc)**
- **FY27 guidance: revenue $46.25-46.40B (+11-12%); non-GAAP EPS $17.31-17.33; GAAP
  $10.63-10.65**
- Retired **133M shares — 14% of shares outstanding** — on final settlement of a $25B ASR;
  $27,334M of repurchases over nine months
- **Flag: Q3 operating cash flow $1,634M, DOWN 29% YoY** against +13% revenue and +27%
  non-GAAP EPS. That divergence is the thing I would need to resolve before owning this.
- At $152.53 on 796.0M shares ($121.75B cap): **8.81x forward FY27 non-GAAP EPS**, 14.3x
  forward GAAP. **On growth this is a better business than ADBE at a similar multiple** —
  CRM guides +11-12% revenue where ADBE guides ~+5%.
- **Why it is still not a recommendation:**
  - Target, two methods: 12x FY27 non-GAAP $17.32 = $207.84; 18x FY27 GAAP $10.64 =
    $191.52. Anchor **$200**.
  - Honest bear case: AI erodes seats, growth stalls, non-GAAP EPS plateaus near $17 and
    the multiple compresses to ~6x → **$105**.
  - Long-term R:R = (200-152.53)/(152.53-105) = 47.47/47.53 = **1.00. Fails 2.5.**
    Even on a milder $120 bear it is 1.46.
  - No ATR today, so it cannot be published as a swing either.
  - And the correlation point: ADBE is already held on the identical "market is wrong
    about AI killing application software" driver, and that position is -7.2%. A second
    name on an unproven thesis while the first is underwater is doubling down, not
    diversifying.

## [06:58 ET] REJECTED — MU — 6.1x is a cycle peak, not a discount
- MU $680.03 on TTM EPS $110.66 = **6.1x, the cheapest multiple on the screen**, with 4/4
  beats and 91.2% analyst bullishness — and **revisions deteriorating**. That combination
  is the signature of a memory cycle rolling over at peak earnings, where a low P/E is the
  warning rather than the opportunity, because the E is about to fall. Not touching it, and
  noting it precisely because the screen ranks it first.

## [07:00 ET] SYNTHESIS NOTE — why today produced no new long_term idea, stated as a finding
Four names were worked to a full valuation today and **three failed the 2.5 long-term floor
on honest numbers**: PFE 1.23, CRM 1.00, STZ unpriceable, against ADBE which only clears as
a *swing* at 3.01. The pattern is not bad luck and is worth recording:
a "cheap multiple" idea is close to symmetric, because the bull case is *the multiple
normalises* and the bear case is *the multiple stays cheap while earnings fall* — and those
two are similar in magnitude. A 2.5:1 long-term idea needs an asymmetry the multiple alone
does not provide: a hard asset floor, a catalyst that forces the re-rating, or earnings that
grow through the bear case. **The floor is working as designed — it is rejecting value
traps dressed as value.** Reporting this rather than lowering a bear case until something
passed.

## [07:02 ET] COVERAGE GAP — the small/micro-cap lane could not be hunted at all today
config/universe.md names small and micro caps as explicitly wanted, and the obligations it
attaches are exactly the ones today's outage makes impossible:
- "**Check liquidity before anything else. Average daily dollar volume must clear $500K**"
  — average dollar volume needs daily volume history. The only working quote source
  (finnhub `/quote`) returns price and change only, with no volume field, and every OHLCV
  source is down. **I cannot measure dollar volume for any symbol today.**
- "**Widen the stop to the instrument's actual volatility**" — needs ATR, also unavailable,
  and it matters most here: a micro cap with a 9% ATR stopped at 4% is noise, not risk
  control.
Publishing a small cap today would mean asserting a liquidity floor I did not measure and a
stop I could not size — on the least liquid, most gap-prone instruments in the universe.
**The lane is closed today, not skipped.** It should be the first priority on the next run
with working price history.
