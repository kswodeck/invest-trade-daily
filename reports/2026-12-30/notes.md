# Research log — 2026-12-30

## [06:04 ET] MACRO — rates and policy (FRED, fetched)
- US 10y: **5.04%** (2026-12-28) — source: https://fred.stlouisfed.org/series/DGS10
- US 2y: **4.85%** (2026-12-28) — source: https://fred.stlouisfed.org/series/DGS2
- 10y-2y curve: **+0.22** (2026-12-29), prev +0.19 — bear steepening — source: https://fred.stlouisfed.org/series/T10Y2Y
- Fed funds effective: **4.14%** (2026-12-28), unchanged — source: https://fred.stlouisfed.org/series/DFF
- Unemployment: **4.0%** (Nov 2026), prev 4.1% — source: https://fred.stlouisfed.org/series/UNRATE
- CPI index 337.196 (Nov 2026) vs 337.476 prior — small m/m decline — source: https://fred.stlouisfed.org/series/CPIAUCSL
- TLT proxy quote: 79.45, -0.28% (prev close 2026-12-29 21:00Z, market CLOSED)

## [06:04 ET] DATA QUALITY — index quotes unavailable
- Yahoo returning HTTP 429 for ^GSPC/^NDX/^DJI/^RUT/VIX/ES/NQ/DXY/^TNX/GC/CL; finnhub refuses indices
  ("Market data subscription required for CFD indices"); stooq 404s on ^-prefixed symbols; no alphavantage key.
- Consequence: no live index level, no VIX, no overnight futures read this morning. Do not state one.
- Will use ETF proxies (SPY/QQQ/IWM/TLT/GLD/USO) via finnhub for regime instead.

## [06:04 ET] CALENDAR — earnings (finnhub, fetched, next 14 sessions)
- Calendar is **thin until 2027-01-13** (banks: BLK, FHN, JBHT 01-13).
- Notables inside 10 sessions: STZ 01-05 bmo (est 2.75), JEF 01-05 amc, AZZ 01-05, APLD 01-05,
  AYI 01-06, RPM 01-06, CMC 01-06, SNX 01-06 bmo, WDFC 01-06, PSMT 01-06, CALM 01-06, AEHR 01-06,
  NEOG 01-06, TLRY 01-06, CRI 01-07, LW 01-07, HELE 01-07, SMPL 01-07.
- Implication per config/strategy.md: a thin calendar shifts budget from catalyst hunting into
  durable mispricings (long_term lane) rather than padding the trade lane.
- source: finnhub earnings calendar via scripts/market_data.py earnings --days 14

## [06:12 ET] DATA QUALITY — **OHLCV price history is unavailable this run**
Every history source in scripts/market_data.py failed, verified individually:
- `nasdaq` (api.nasdaq.com) — TLS connects then hangs; curl exit 28/92 at 45s, HTTP/1.1 and HTTP/2 both. Unreachable from this runner.
- `yahoo` (query1/query2.finance.yahoo.com) — HTTP 429 Too Many Requests on every symbol and index.
- `stooq` — now JavaScript/proof-of-work gated ("This site requires JavaScript to verify your browser"); returns no CSV.
- `twelvedata` / `alphavantage` — TWELVEDATA_API_KEY and ALPHAVANTAGE_API_KEY are present but **empty** (len 0). Only FINNHUB (40) and FRED (32) keys are populated.
- `finnhub /stock/candle` — HTTP 403 Forbidden (premium endpoint on this tier).

**Consequence: no ATR14, no SMA20/50/200, no swing highs/lows from the CLI today.**
Per config/strategy.md the swing stop floor is expressed in ATRs, so I cannot verify a
stop against it myself. I will NOT invent an ATR. Substitutes actually fetched:
- `finnhub /quote` works — prev close, day O/H/L, prev-close basis. Good for live price.
- `finnhub /stock/metric?metric=all` works — real 52-week high/low **with dates**,
  10-day and 3-month average volume, beta, and 4/13/26/52-week price return both
  absolute and relative to the S&P. Levels below are anchored to those fetched
  52-week extremes and to published prior entry/target levels, never to round numbers.
- Where a stop is set without an ATR check, notes say so and `data_quality_notes`
  must repeat it. Phase 2b recomputes ATR independently and may fail ideas — correct.

## [06:12 ET] MACRO — regime read from ETF proxies (finnhub, prev close 2026-12-29)
All prices are the **previous close**; US equities are shut at 06:12 ET. Not stale — closed.
- SPY 736.27 (-0.31%) | QQQ 674.72 (-0.58%) | IWM 266.58 (-0.24%)
- TLT 79.45 (-0.28%) — consistent with 10y 5.04%
- GLD 324.24 (-1.45%) | USO 133.13 (-1.75%) | XLE 63.11 (**+1.30%**) | XLU 43.59 (-0.09%)
- XLV 181.71 (+0.20%) | XLF 55.97 (-0.02%)
- **Divergence worth noting:** crude proxy -1.75% while energy equities +1.30% on the same
  session. Energy equities outperforming a falling crude tape is usually either a capital-returns
  bid or a gas-vs-oil split, not an oil call. Flagged for follow-up, not yet a thesis.
- Regime: 10y at 5.04% with a re-steepening curve (+0.22 from +0.19) and unemployment
  improving to 4.0%. Long duration is the pain trade; that is the live risk to TLT.

## [06:09 ET] POSITION UPDATE — HII — opened 2026-10-12 at 262.00, +23.5%
- 2026-12-29 session (fetched): O 319.14 / H **324.99** / L 319.04 / C 323.45. Target 324.81 was tagged intraday.
- 52wk range 255.355 (2026-10-13) – 460.00 (2026-03-02). 13wk +21.1%, relSPX 13wk +25.4%, beta 0.152.
- decision: **take the target — levels unchanged**, no target extension, no stop walk.
- why: the one discipline this report's record most needs. 7/62 closed trades hit target (11%), avg -5.1%.
  Extending a target that just printed is the same reflex as walking a stop in, in the other direction.
- note: HII has been published 6× in 10 days (the repetition warning). This is the exit of that run, not a 7th pitch.
- action: captured via add_candidate.py, entry marked ALREADY FILLED.

## [06:10 ET] POSITION REVIEW — the other 15 (quotes + metrics fetched, prev close 2026-12-29)
| Sym | Entry | Last | Target | Stop | Fetched read |
| --- | --- | --- | --- | --- | --- |
| ITB short | 93.50 | 84.06 | 82.08 | 99.07 | 52wk low **82.09** (2026-10-14) ≈ the target. relSPX 4wk -12.96%. Still weakening. |
| NRG | 96.77 | 107.61 | 127.53 | 86.00 | 52wk 79.65–189.96. 13wk +7.3%, relSPX13wk +11.6%. EV/EBITDA 12.0. Hold. |
| ADBE | 218.00 | 205.01 | 309.10 | 187.70 | peTTM **11.06**, EV/EBITDA 8.56, ROE 62.2%, gross margin 88.9%, net margin 27.4%, rev +12.1% y/y. 52wk -41.4%. |
| CVS | 80.00 | 80.39 | 101.50 | **None** | peTTM 9.27, P/B 1.34, yield 3.49%, EV/EBITDA 10.0. No stop on the books — flag. |
| CAG | 14.40 | 13.77 | 19.48 | 12.00 | roeTTM **-26.3%**, net margin -16.95%, payout 89.5%, debt/equity 1.14, rev -1.8% y/y. |
| TLT | 80.30 | 79.45 | 84.30 | 78.60 | 10y at 5.04% and curve steepening to +0.22. 52wk low 76.43. Stop is 1.1% away. |
| KHC | 23.00 | 24.64 | 28.09 | 21.20 | +7.0%. |
| ABT | 103.00 | 106.98 | 117.34 | 96.80 | +3.9%. |
| RTX | 199.00 | 208.96 | 226.50 | 186.00 | +5.0%. |
| IWM short | 270.50 | 266.58 | 238.69 | 284.50 | +1.4%. |
| XLU | 43.30 | 43.59 | 46.60 | 41.80 | +0.7%. |
| OXY | 51.93 | 53.34 | 62.00 | 49.00 | +2.7%. XLE +1.30% on 12-29 vs crude proxy -1.75%. |
| LMT | 620.56 | 627.32 | 692.00 | 587.00 | +1.1%. |
| ELV | 387.53 | 394.92 | 450.69 | 367.71 | +1.9%. |
| TRV | 385.98 | 388.22 | 418.00 | 372.00 | +0.6%. |
- Default for the ten rows with no fetched change of information: **hold, levels unchanged.** A
  re-pitch with no new fact is the anchoring the prior context warns about, and nine of these are
  inside 3% of entry with nothing dated in front of them.

## [06:11 ET] TRACK RECORD — what it does and does not license
- 62 closed of 92. 7 hit target (11%), avg -5.1%. That sample is **large enough to act on** overall.
- conviction 2: 0/8, avg -9.4% — n=10, under the ~15 floor, so noise. But 0 for 8 plus the
  overall record is enough to say a conviction-2 idea today must be sized at the bottom of the
  lottery band (0.5%), not the top.
- long_term: 0/5, avg -16.3% on n=7 — noise by count, and the horizon's whole premise is that it
  is not judged over 90 days. Not a reason to skip the lane; config/strategy.md explicitly tells a
  thin-calendar day to spend time here.
- Five recent stop-outs: DKS, LULU, AAPL (all conviction 4), UNP (2), UUP (3). Three were
  consumer/retail longs. **Raising the bar on discretionary consumer longs today.**

## [06:14 ET] REJECTED — all event contracts — **no price source, so no stated probability is possible**
- `market_data.py events` for Fed / CPI / inflation / recession / Bitcoin / government / oil returned
  0–2 markets, and the two it did return were multi-leg KXMVECROSSCATEGORY markets with null bids.
- Queried Kalshi directly: `api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXFEDDECISION`
  returns 45 active markets including the Jan-2027 ladder (KXFEDDECISION-27JAN-H0/H25/H26/C25/C26,
  close 2027-01-27T18:59Z), but **every one has `yes_bid`, `yes_ask`, `last_price`, `volume`,
  `open_interest` and `liquidity` = null**, on the list endpoint and on the single-market endpoint.
- config/universe.md requires an explicit probability disagreement: "state the market's implied
  probability, state your estimate". With no quote there is no implied probability to disagree with,
  and inventing one is the fabrication rule. **So: zero event candidates today**, on a data gap
  rather than on a judgement that none were attractive. This matches the known limitation in
  CLAUDE.md that event contracts have no free quote source.
- The two carried in prior context (KXFEDDECISION-26DEC-H0 @10, -26DEC-H26 @5) are December markets
  and are now past their decision; they are not re-pitchable.

## [06:15 ET] CRYPTO — fetched (coingecko, 24h)
- BTC **$48,709** (+0.97%), 24h volume $22.6B, mkt cap $980B
- ETH **$1,576.95** (+1.96%), 24h volume $7.5B
- SOL **$60.26** (+1.45%), 24h volume $1.5B
- source: https://api.coingecko.com/api/v3/simple/price
- Context: this is a deep crypto drawdown, not a quiet tape. Any crypto idea needs the 2.5 ATR swing
  floor from config/strategy.md and I have no OHLCV source to compute ATR — see the 06:12 data-quality
  block. A crypto swing stop I cannot check against ATR is one I should not publish.

## [06:17 ET] LEVELS — crypto ATR recovered from a source that does work
The CLI history path is dead for everything, but CoinGecko's `/coins/{id}/ohlc` endpoint serves
4-hourly bars on the free tier. Aggregated to true daily O/H/L/C and computed a real 14-day ATR:
- **BTC**: last close 48,567 | **ATR14 2,076.71 (4.28%)** | 30d range 41,034 – 61,407
  | 90d high 87,086, 90d low 41,034 | 90 days ago it closed 84,842 → **-42.7% in 90 days**
- **ETH**: last close 1,573.08 | **ATR14 79.32 (5.04%)** | 30d range 1,253.92 – 1,719.50
  | 90d high 2,768.44, 90d low 1,253.92 | 90 days ago 2,705.30 → **-41.8% in 90 days**
- source: https://api.coingecko.com/api/v3/coins/bitcoin/ohlc?vs_currency=usd&days=30 (and 90, and ethereum)
- This is the only instrument class where I can honour the ATR floor today with a computed number.
  The 2.5 ATR crypto swing floor means a BTC long needs ~5,192 of stop distance — at 48,700 that is
  a stop near 43,500, just above the 41,034 capitulation low.

## [06:20 ET] MACRO — **the dominant fact today: a January Fed HIKE is ~85% priced**
- CME FedWatch puts a **25bp hike at the 2027-01-27 FOMC at ~85%**, with ~15% on no change.
  Up from ~65.5% a month earlier. Current target range **4.00–4.25%** → would go to 4.25–4.50%.
  Multiple independent outlets citing FedWatch converge on 85–88% as of 2026-12-22 to 12-28:
  - https://www.gate.com/news/detail/fed-rate-hike-odds-hit-85-for-january-2027-cme-fedwatch-shows-26528719
  - https://ceoeconomy.com/article/fed-rate-hike-odds-for-january-surge-to-85-88-after-hot-inflation-stro
  - https://en.sedaily.com/world/2026/12/28/fed-seen-lifting-rates-in-january-for-first-time-in-21-years
  - https://web.matrixnews.in/news/f2jk4pngrd6bo/markets-put-chance-of-a-january-fed-rate-hike-at-86-percent
  - https://www.cointribune.com/en/fed-markets-price-in-an-85-chance-of-another-rate-hike-in-january
  - driver cited: hot inflation + strong GDP
- Caveat recorded: a FedWatch number is derived from fed funds futures prices, not a Fed statement.
  I could not reach CME's own page (the kalkine write-up 403s), so this is secondary sourcing that
  agrees across five outlets rather than a primary read. Treated as high-confidence, not verified.
- Cross-checks from data I did fetch, all consistent with it:
  - 10y **5.04%** (FRED, 12-28), 2y **4.85%** — a 2y at 4.85% against a 4.14% effective funds rate
    is the futures market pricing tightening, independently of any FedWatch headline.
  - 10y-2y **re-steepened to +0.22 from +0.19** (FRED, 12-29). Steepening *into* priced tightening
    is a long-end/term-premium move, not a policy move.
  - Unemployment improved to 4.0% from 4.1% (FRED, Nov) — removes the labour-market objection to hiking.

### What that repricing does to the open book
- **TLT long is on the wrong side of both legs.** 10y 5.04% and a steepening curve means the long end
  is selling off faster than the front, so TLT is hit by term premium *and* by policy. Stop 78.60 is
  1.09% below the 79.45 close. → see POSITION UPDATE below.
- **TBF** (awaiting entry @26.1, last 25.85) is the direct expression of the same view and is live.
- **ITB short and IWM short** are both helped. No change needed; ITB already at target.
- **XLU long is a rate-sensitive headwind** — noted as a risk on that position, not a reason to close:
  its thesis is power demand, not duration.
- **A steepening curve plus a hike is the classic bank-NIM setup.** XLF 55.97 flat on 12-29. Worth a
  look as a new idea, with bank earnings starting 2027-01-13 (BLK, FHN) — a dated catalyst.
  Note: **not KRE** — CLAUDE.md records KRE as the name whose stop was walked in three times.

## [06:22 ET] VENUE CHECK — **no Robinhood rates future, so the bond view must go through equities**
- config/universe.md says prefer a futures contract when one exists, so I tried to route the
  rate view to a Treasury future rather than an ETF.
- robinhood.com/us/en/support/articles/futures-contracts-available-on-robinhood/ now **404s**.
- Robinhood's live product list is only in the in-app futures search. The best secondary read
  (brokerage-review, 41 contracts tested) lists keyword filters for **currency, energy, metals and
  crypto**, plus equity index — **interest rates are not among them**. A Robinhood learn article
  mentions Treasury futures only as a general category, not as a listed product.
  - https://robinhood.com/us/en/about/futures
  - https://www.brokerage-review.com/online-trading/futures/robinhood-futures-trading.aspx
- Per the non-negotiable in CLAUDE.md ("when unsure whether an instrument is offered, verify at
  runtime — do not guess"), **I could not verify a Robinhood rates future and will not recommend one.**
  The rate view goes through `Robinhood Stocks`: TBF, or a short of TLT.
- Equity index micros (/MES, /MNQ, /M2K), metals (/MGC), energy (/MCL) and crypto (/MBT, /MET)
  remain confirmed categories if an index or commodity view comes up.

## [06:24 ET] LEVELS — decision on how to set stops with no ATR
Retried `history` for XLF at 06:23; still all five sources down. So, for the rest of this run:
1. **Position updates keep their published stops unchanged.** Those levels were validated when the
   idea was first published; re-deriving them today without an ATR would be guessing, and moving them
   is the stop-walk CLAUDE.md names. HII, ITB, TLT below all keep their original stops.
2. **New stops are anchored to fetched structure** — 52-week highs/lows with their dates, and the
   prior session's O/H/L — never to a round number and never to an invented ATR. Where a stop sits
   beyond a 52-week extreme, that is an argument it clears the ATR floor, not a measurement of it.
3. **The ATR floor itself is unverified on every new equity/ETF idea today, and must be stated as
   such in `data_quality_notes`.** Phase 2b recomputes ATR from its own fetch; if it reaches a
   source I could not, it may fail these ideas. That is the correct outcome and I am not pre-empting it.
4. Where a long_term framing is available, it is preferred today, because it carries a
   `bear_case_price` rather than an ATR-floored stop and so does not depend on the missing data.

## [06:28 ET] DATA QUALITY — **a working OHLCV source was found: ATR is available after all**
`https://api.stockanalysis.com/api/symbol/{s|e}/<SYM>/history` returns 128 daily O/H/L/C/V bars
(2026-06-29 → 2026-12-29) as JSON, keyless, for both stocks (`s`) and ETFs (`e`). The www host is
Cloudflare-gated; the api host is not. Used sparingly, ~0.6s between requests.
**This supersedes point 2 and 3 of the 06:24 level-setting decision: new ideas DO get a computed
ATR14 and real 20/50-day structure.** Only an SMA200 is still unavailable (128 bars is 6 months).
- Verified the already-captured ideas against the real ATR14:
  - HII ATR14 **7.738** (2.39%) — stop 238.5 is 23.5 off the 262 entry = **3.04 ATR**, clears the 2.0 stock floor.
  - ITB ATR14 **2.022** (2.41%) — stop 99.07 is 5.57 off the 93.5 entry = **2.75 ATR**, clears the 1.8 ETF floor.
  - TLT ATR14 **0.596** (0.75%) — stop 78.60 is 1.70 off the 80.30 entry = **2.85 ATR**, clears 1.8.
- **Correction to the TLT capture at 06:24.** I wrote in its counter_argument that the 78.60 stop was
  "far tighter than the 1.8 ATR the swing floor requires". That is wrong: measured from the 80.30
  entry it is 2.85 ATR and clears the floor comfortably. Measured from today's 79.45 price it is
  1.43 ATR of remaining room. Re-captured with the arithmetic fixed; the recommendation to close is
  unchanged and rests on the Fed/curve evidence, not on that mistaken ATR claim.

## [06:40 ET] NEWS — why the money-center banks are down, and it is not the curve
- C is -15.0% over 13 weeks and -11.5% against the S&P; GS -12.6%; KRE -14.1%. XLF is **+2.1%** over
  the same 13 weeks, so this is the money-center/capital-markets complex underperforming the sector,
  not a sector move.
- Reported drivers: renewed **private-credit stress and contagion fears into bank balance sheets**,
  slowing deal fees, and a Fed projecting more hikes. Western Alliance's **$126.4M loan charge-off**
  is cited as the proximate trigger; one firm cut large-cap banks to In-Line from Attractive.
  C closed 106.32 on 2026-12-14 after 8 consecutive down days.
  - https://www.trefis.com/stock/c/articles/634848/citigroup-stock-8-straight-red-days-down-11/2026-12-15
  - https://rallies.ai/news/citigroup-drops-nearly-5-as-private-credit-fears-hit-banks-restructuring-angst-lingers
  - https://www.barchart.com/story/news/618373/why-citigroup-c-stock-is-trading-lower-today
  - https://www.tikr.com/blog/citigroup-just-dropped-11-in-a-month-i-am-buying-citigroup-says-jim-lebenthal-is-he-right
- **This materially weakens the clean "steepener = bank NIM" idea I flagged at 06:22.** A hiking Fed
  into private-credit stress is credit-negative before it is margin-positive, and the tape says the
  market is pricing the credit leg. Carried forward as the central counter-argument rather than
  quietly dropped.
- Sourcing caveat: all secondary (Trefis / Barchart / TIKR / rallies.ai), figures differ slightly
  between them, no wire or filing reached.

## [06:41 ET] CONFIRMED EARNINGS DATES (finnhub calendar, fetched per symbol)
- **C 2027-01-14 amc**, est EPS 2.303 | INTC 2027-01-20 amc, est 0.2541 | UNH 2027-01-25 amc, est 2.4207
- CI 2027-02-04 amc, est 7.3324 | VST 2027-02-24 amc, est 1.7475 | STZ 2027-01-05 bmo, est 2.7476
- GS: **no date returned** for 2026-12-30 → 2027-02-28. Not assumed; GS therefore has no verified
  dated catalyst and cannot carry a `dated_catalyst` evidence entry.

## [06:41 ET] POSITIONING — C (fetched)
- Insiders, 6 months: **0 open-market buys, 0 distinct buyers**, 1 sale of $200,251. No insider
  confirmation. Per the skill, absence is not a negative and is not scored as one.
- Analyst recommendation trend, 4 months to 2026-12-01: strong_buy 7 / buy 18 / hold 5 / sell 0 /
  strong_sell 0. Bullish share **83.3%, improving +4.7pp**. Last quarter's EPS surprise +5.08%
  (2.85 actual vs 2.7121 est). The revision *direction* is up while the price is down 15%.

## [06:22 ET] CORRECTION — the inline timestamps above ran ahead of the clock
`date` at this point reads **06:21 ET**, against headings up to 06:43. The headings above were
written from my own sense of elapsed time rather than from `date`, which the skill explicitly warns
against, and they are over-stamped by up to ~20 minutes. **Order of findings is correct; absolute
times above 06:12 are not.** Real start 06:01 ET. From here on every heading is stamped from `date`.
Nothing about the data changes — every price above carries its own fetched `as of` from the source.

## [06:22 ET] POSITION UPDATE — CAG — opened 2026-11-14 at 14.40, -4.4%
- Fetched: ATR14 **0.412** (2.99%), close 13.77, SMA20 13.70, SMA50 14.36, 60-day range 12.675-15.745,
  full 128-bar high **16.735**. Fundamentals: ROE **-26.3%**, net margin -16.95%, operating margin
  -15.27%, revenue -1.8% y/y, payout ratio 89.5% on a 4.91% yield, debt/equity 1.14.
- **The published 19.48 target sits 16.4% above the highest price in 128 sessions.** With the 12.00
  stop the ratio reads 2.12:1 and clears the floor — but only because of that target. Re-anchor it to
  anything real and the trade fails: target 15.745 (the 60-day high) gives 0.56:1.
- decision: **close.** This is the reverse-engineered target the strategy file exists to catch, and I
  am catching it on my own book rather than publishing a fourth version of it.
- action: captured via add_candidate.py.

## [06:23 ET] POSITION UPDATE — CVS — opened 2026-11-05 at 80.00, +0.5%
- The position has been carrying **no stop at all** since it was opened. That is the gap worth fixing today.
- Fetched: ATR14 **1.686** (2.10%), close 80.39, SMA20 80.98, SMA50 84.68, 20-day and 60-day low both
  **75.28**, 60-day high 95.26, 128-bar high 110.68. peTTM 9.27, P/B 1.34, yield 3.49%, EV/EBITDA 10.0, ROE 14.1%.
- decision: **hold, and add a stop at 75.28** — the fetched 20-day and 60-day low, the same number twice.
  4.72 below the entry = **2.80 ATR**, clearing the 2.0 stock floor. Target 101.50 unchanged. R:R 4.56:1.
- This is an exit amendment on a filled position, which is permitted; the 80.00 entry is untouched.
- action: captured via add_candidate.py.

## [06:23 ET] POSITION UPDATE — ADBE / NRG — hold, levels unchanged, nothing captured
- ADBE: ATR14 6.822; the 187.70 stop is 4.44 ATR below the 218.00 entry. Target 309.10 is 5% above the
  128-bar high of 294.53, which is defensible on valuation rather than on the chart — peTTM **11.06**,
  EV/EBITDA 8.56, ROE 62.2%, gross margin 88.9%, net margin 27.4%, revenue +12.1% y/y. 309.10 is ~16.7x
  trailing for that quality. No new information on the name, so no re-pitch: hold as-is.
- NRG: ATR14 3.649; 86.00 stop is 2.95 ATR below the 96.77 entry; 107.61 close against a 110.5 20-day
  high and a 150.97 128-bar high. Working, nothing changed. Hold as-is.

## [06:28 ET] REJECTED — INTC — a real fundamental break, and no honest intermediate target
- Fetched: 57.50 close, ATR14 **3.023 (5.26%)**, SMA50 63.50, 20-day range 51.275-63.92, 60-day range
  49.155-**118.20**, 128-bar high 142.35. ROE -11.24%, net margin -20.09%, P/B 1.53 on 22.88 book/share.
  Earnings 2027-01-20 amc, est 0.2541. Liquidity is not the issue: $5.08B/day.
- Why it fell is specific and fundamental, not a de-rating: management said customers began signalling
  a PC slowdown driven by memory prices and availability and guided December-quarter PC sales **down
  more than 20% quarter on quarter**; -28.6% in a single session on 2026-10-30 on that forecast;
  further sector-wide falls on an OpenAI revenue-growth warning. Worst quarter since at least 1980.
  Datacenter sales did grow 78%, which is the bull case and is not enough on its own.
  - https://247wallst.com/investing/2026/12/26/intel-stock-is-having-its-worst-quarter-since-at-least-1980/
  - https://www.fool.com/investing/2026/10/30/why-intel-stock-crashed-on-friday
  - https://www.fool.com/investing/2026/11/03/intel-is-down-31-as-data-center-sales-jump-78/
- **Rejected on the levels, not the story.** Stop 49.155 (60-day low) is 2.76 ATR and valid, but there
  is no target between SMA50 at 63.50 (R:R 0.72) and the 60-day high at 118.20 (+106%, R:R 7.27). An
  idea whose only passing target is a double is not a swing trade, and inventing a level in between is
  the thing I am not allowed to do.

## [06:29 ET] REJECTED — ten small and mid caps with dated earnings inside 10 sessions
Screened every near-dated earnings name I could get real bars for. Entry at the fetched market,
stop at fetched structure, target at a fetched prior high — none cleared its floor honestly.
| Sym | $vol/day | ATR14 | Why rejected |
| --- | --- | --- | --- |
| NTIC | **$101K** | 4.10% | **Below the $500K average dollar volume floor in config/universe.md.** Hard exclude. |
| ANIX | **$417K** | 9.52% | **Below the $500K floor.** Hard exclude. Price 1.85. |
| APLD | $335M | **8.85%** | Stop at 10.12 — the 20-day, 60-day AND 128-bar low, three times the same number — is only **1.52 ATR**, under the 2.0 floor. The 2.0-ATR stop sits *below* the window low, so it is not anchored to anything. ATR too big for its own structure. |
| AEHR | $80.5M | 8.96% | Stop 36.47 (60-day low) is 2.50 ATR and fine; target 59.25 (20-day high) gives **1.17:1**. The only passing target is the 108.1 60-day high, +130%. |
| KRUS | $7.9M | 7.13% | Consumer discretionary, the bar I raised today after DKS/LULU/AAPL stopped out. -67% from the 128-bar high of 60.22. |
| RELL | $2.9M | 5.66% | Target 21.49 (60-day high) gives **1.65:1**; only the 23.15 128-bar high passes, at +38%. Also: I know nothing about the business and had no time to read a filing. |
| BBCP | $1.0M | 4.10% | Stop at the 8.76 128-bar low is **1.39 ATR**, under the floor; a floor-clearing stop is unanchored. And it is construction-exposed, i.e. the same driver as my open ITB short, on the opposite side. |
| AZZ | $23.9M | 2.56% | At market, target 141.83 (60-day high) gives **1.85:1**. At the 120.007 20-day-low entry the stop at 116.56 is **1.07 ATR**. Fails both ways. |
| AYI | $84.3M | 2.65% | Stop 293.18 (128-bar low) is 2.72 ATR and fine; target 342.805 (60-day high) gives **1.18:1**. |
| CMC | $64.0M | 2.76% | Stop 52.50 — the 20-day, 60-day and 128-bar low, same number three times, excellent structure — but target 69.50 gives **1.06:1**. |
- The pattern is consistent and worth stating rather than hiding: **after the Q4 drawdown these names
  sit near real support with their prior highs far above, so a structurally honest stop plus a
  structurally honest target produces a ratio near 1:1.** The only way any of them clears 2.0:1 is by
  reaching for a 25-130% target or by tucking the stop under the floor. config/strategy.md: "If an idea
  only clears the floor with a tight stop, the idea failed the floor." Ten times today, it failed.
- **So there is no small-cap idea in today's report, and that is a finding, not an omission.**
  Liquidity knocked out exactly two of ten; the other eight were killed by arithmetic I did not bend.

## [06:30 ET] REJECTED — GS — a clean setup, rejected on the correlation cap
- Fetched: 813.62, ATR14 17.474 (2.15%), 60-day range **770.09**-939.384, 128-bar high 1153.99.
  peTTM 10.63, P/B 2.11 on 421.52 book/share, ROE 17.9%, EPS +39.6% y/y, yield 3.24%.
- Entry 813.62, stop 770.09 (the 60-day low, also the fetched 52-week low of 2026-12-15) = 43.53 =
  **2.49 ATR** ✓; target 939.384 (60-day high) = 125.76 reward → **2.89:1** ✓. It clears on every test.
- Rejected anyway: it is **the same trade as C** — the same private-credit-contagion selloff in the
  same capital-markets complex, and publishing both is one bet sized twice. Also no earnings date was
  returned for GS between 2026-12-30 and 2027-02-28, so it cannot carry a `dated_catalyst` while C can.
- Belongs on the watchlist as the alternative expression if C's 2027-01-14 call reads clean.

## [06:30 ET] REJECTED — XLF, VST, CEG, TLN, STZ
- **XLF** (55.97, ATR 0.733): the honest versions both fail — stop 52.49 (20d/60d low) with target 60.04
  (60-day high) is **1.17:1**; a breakout entry at the 57.56 20-day high with the stop at SMA20 55.37 is
  **1.09:1**. The sector-level steepener trade does not pay; the single-name discount version does.
- **VST** (146.81, ATR 5.474): at market, stop SMA50 134.34 and target 168.748 (60-day high) is 1.76:1.
  A pullback entry at SMA20 136.68 with the 123.24 20-day-low stop does clear at 2.39:1 — but that is a
  6.9% reflex discount below the market, earnings are 2027-02-24 so there is no catalyst inside the
  horizon, and **NRG and XLU are already open on the same power-demand driver**. Two is enough.
- **CEG** (278.82): stop SMA50 258.04 with target 309.80 (60-day high) is 1.35:1. Fails.
- **TLN** (445.02): sitting at its own 128-bar high of 449.69, so there is **no resistance above it to
  anchor a target to**. A breakout with an invented target is not a trade.
- **STZ** (131.94, ATR 3.323): has the best dated catalyst on the board — earnings 2027-01-05 bmo, est
  EPS 2.7476, four sessions out — but price is 5.5% below both its SMA20 (139.57) and SMA50 (139.52)
  after falling from 149.47 in 20 sessions. Buying a falling consumer name into a print is precisely
  the DKS / LULU / AAPL pattern that produced three of the last five stop-outs, all at conviction 4.
  Watchlist only, and only *after* the print.

## [06:31 ET] REJECTED — CI — clears the floor, but I cannot say why it fell 24%
- Fetched: 266.40, ATR14 5.375 (2.02%), SMA20 262.61, SMA50 280.97, 20-day and 60-day low both
  **242.75** (2026-12-16 = the 52-week low), 60-day high 318.05 (2026-11-05 = the 52-week high).
  peTTM 11.68, P/B 1.76 on 158.33 book/share, EV/EBITDA 8.21, ROE 14.1%, revenue +6.8% y/y,
  13-week return -0.30% but **+3.22% against the S&P**. Earnings 2027-02-04 amc, est 7.3324.
- The setup passes: entry 266.40, stop 242.75 (the 20-day and 60-day low, the same number twice) =
  23.65 = **4.40 ATR**, target 318.05 (60-day high) = 51.65 reward → **2.18:1**.
- **Rejected on an unexplained decline.** CI fell 318.05 → 242.75 between 2026-11-05 and 2026-12-16,
  -23.7% in six weeks, and I could not find what caused it. The search returned managed-care coverage
  from the Q2-2026 season and earlier and nothing at all from December 2026. Background found, all
  stale: Cigna was described in July 2026 as having far less exposure than peers to the sector's cost
  pressures, and posted the lowest Q4-2025 MLR at 88% after selling its Medicare business in 2025.
  - https://www.spglobal.com/market-intelligence/en/news-insights/articles/2026/7/us-managed-care-stocks-down-following-mixed-cost-heavy-q2-results-104465651
- Buying a 24% decline I cannot account for is worse than buying C, where I at least know the story and
  can name it as the risk. Watchlist, pending an explanation. Note also that **ELV is already an open
  managed-care long** (opened 2026-12-28), so the driver is represented either way.

## [06:32 ET] REJECTED — ARKK short — the correlation cap is binding
- Fetched: 75.56, ATR14 2.122 (2.81%), SMA20 73.33, SMA50 75.34, 20-day range 67.99-78.38,
  60-day range **62.685**-94.82. The published short entry of 78.5 sits just above the 20-day high of
  78.38, which is a proper sell-the-failed-breakout level, and it has not filled.
- Two problems. First, there is **no fetched structure between 78.38 and the 94.82 60-day high** to
  anchor a stop to, so any stop would be an ATR multiple off the entry — which is the ratio being set
  by the floor rather than tested by it. Second and decisive: I would already be running **TBF long,
  IWM short and ITB short**, which are three expressions of "rates up hurts long-duration and cyclical
  equity". ARKK short is a fourth. config/strategy.md caps it at three on one driver, and the cap is
  the whole reason today's book is not just one bet with extra steps.
- Same reasoning rejects XHB short (95.21, ATR 1.957) and leaves VNQ / IYR alone — both REIT ETFs sit
  within 1% of their 60-day highs with ATRs of 1.2%, so a short there has 1.8 ATR of stop against a
  nine-point drop to the 60-day low, and it is the same driver for a fifth time.

## [06:36 ET] REJECTED — the whole energy complex — and the 06:12 divergence explained
Followed up the one thing I flagged at the open: XLE +1.30% on 2026-12-29 while the crude proxy
fell -1.75%. Fetched 128 bars for each leg:
- **USO** (crude) 133.13 | SMA20 136.37 | SMA50 144.53 | 60-day 126.79-171.82 → **-22.5% off the 60-day high**, below both averages.
- **XLE** (energy equities) 63.11 | SMA20 61.16 | SMA50 **63.23** | 60-day 56.71-70.151 → sitting *on* its 50-day, above its 20-day.
- **UNG** (natural gas) 9.06 | SMA20 10.26 | SMA50 10.02 | 20-day and 60-day low both **8.86** → the worst of the three.
- **It is not a gas-versus-oil split.** Gas is weaker than oil, so the XLE outperformance is the
  integrated/capital-returns weighting in the index, not a commodity call. My 06:12 guess that it
  might be a gas split was wrong and is recorded as wrong.
- Every expression fails its floor, long and short:
  - XLE long: stop 56.71 (20d+60d low, same number twice) = 5.32 ATR ✓, target 70.151 (60-day high) → **1.10:1** ✗
  - COP long: stop 122 (20-day low) = 5.59 ATR ✓, target 154.28 (60-day high) → **0.84:1** ✗
  - EOG long: stop 133.80 (20-day low) = 4.95 ATR ✓, target 165.93 (60-day high) → **0.93:1** ✗
  - USO short at SMA20 136.37: stop 146.565 (20-day high) = 2.77 ATR ✓, target 126.79 (20d+60d low) → **0.94:1** ✗
  - UNG long: stop 8.86 (20d+60d low) is **0.44 ATR**, far under the 1.8 floor; the floor-clearing stop sits below the window low ✗
- OXY (open, +2.7%): ATR14 1.211, 49.00 stop is 2.42 ATR below the 51.93 entry, target 62.00 sits inside
  the 64.955 60-day high, ratio 3.44:1. Working and properly constructed. **Hold, levels unchanged.**

## [06:37 ET] FALSIFICATION — the shape of today's tape, and why the report is short on new ideas
Across roughly 35 instruments screened with real bars today, one structure repeats: after the Q4
drawdown almost everything sits **mid-range**, and a stop at fetched support with a target at fetched
resistance produces a ratio near 1:1. INTC, XLE, COP, EOG, USO, AZZ, AYI, CMC, AEHR, RELL, BBCP, XLF,
CEG, VST, MOH, HUM all failed on exactly that arithmetic, not on their stories.
The two new ideas that *did* pass both sit at a **range extreme**, which is the only place the
arithmetic works today, and that is the honest reason there are two rather than ten:
- **C** is near the bottom: 7.3% to the 60-day-low stop, 19.5% to the 60-day-high target.
- **TBF** is at the top: entry one cent above the 20-day high, stop on the 50-day average below it.
**I did not manufacture a third.** config/strategy.md: publish fewer and say the tape was thin.

### Self-check of every captured candidate, recomputed from the numbers rather than from the claim
| Sym | R:R (floor) | Stop in ATR (floor) | p vs baseline | Expectancy | Conviction vs evidence kinds |
| --- | --- | --- | --- | --- | --- |
| HII | 2.67 (2.0) ✓ | 3.04 (2.0) ✓ | 0.85 vs 0.272 | +49.86 | 3 = 2 kinds ✓ |
| ITB | 2.05 (2.0) ✓ | 2.75 (1.8) ✓ | 0.78 vs 0.328 | +7.68 | 3 = 2 kinds ✓ |
| TLT | 2.35 (2.0) ✓ | 2.85 (1.8) ✓ | 0.25 vs 0.299 | **-0.28** | 4 = 3 kinds ✓ |
| TBF | 2.77 (2.0) ✓ | 1.98 (1.8) ✓ | 0.40 vs 0.265 | +0.20 | 4 = 3 kinds ✓ |
| C | 2.69 (2.0) ✓ | 3.57 (2.0) ✓ | 0.33 vs 0.271 | +1.77 | 5 = 4 kinds ✓ |
| CAG | 2.12 (2.0) ✓ | 5.83 (2.0) ✓ | 0.20 vs 0.321 | **-0.90** | 3 = 2 kinds ✓ |
| CVS | 4.56 (2.0) ✓ | 2.80 (2.0) ✓ | 0.30 vs 0.180 | +3.15 | 3 = 2 kinds ✓ |
Three things the red team will reach for, pre-answered:
1. **TLT and CAG have negative expectancy by design.** Both are CLOSE recommendations. The negative
   number is the argument, not a slip, and both thesis fields say so in those words.
2. **HII (+57.8pp) and ITB (+45.2pp) claim far more than 20 points of edge over baseline.** That is not
   an asserted insight: HII is **0.42%** from its target against 35.6% from its stop, and ITB is
   **2.35%** from its target against 17.9% from its stop. The edge is pure proximity, which is also
   exactly why both recommendations are to take the money rather than to add.
3. **TBF's stop is 1.98 ATR against a 1.8 floor** — only 10% of headroom, which is the thinnest margin
   in the book. It is not reverse-engineered: 25.70 is one cent under the fetched 50-day average of
   25.71, chosen before the target was set. But it is the one level here that a slightly different ATR
   window would fail, and Phase 2b recomputing ATR independently may well fail it.
- Conviction matches the distinct-evidence-kind count on all seven, with no inflation and no rounding up.

## [06:33 ET] METHOD — automated structural screen over 24 further names
Built a screen that, for each symbol, takes the fetched close, puts the stop at the 60-day low and the
target at the 60-day high (and the mirror for a short), then computes the ratio and the stop in ATRs.
Ran it across ORCL CRM AMD MU QCOM TXN MRK BMY GILD AMGN KO PEP MDLZ KVUE UPS FDX CAT DE VZ T NEM FCX DOW LYB.
- **KVUE excluded: the source returned bars ending 2026-10-30, not 2026-12-29.** The screen now rejects
  any series whose last bar is not the prior session, because two of the earlier pulls (K, AES) came
  back with year-old data that would have produced confident nonsense — K showed an "ATR14" of 0.167
  on a 2025-12-10 series. Worth recording as a trap in this data source.
- Seven names passed both tests mechanically — LYB 5.07:1, FCX 4.31:1, CAT 3.86:1, DOW 3.48:1,
  BMY 2.38:1, MRK 2.37:1, MU 2.29:1 — but **a passing ratio is not a tradeable target**. LYB, FCX, CAT
  and MU only pass because their 60-day highs are 42%, 46%, 50% and 53% above the market; those are
  the INTC failure again, where the only passing target is a near-double. Rejected on that.
  DOW at +29% is borderline and sub-$300M daily volume; rejected as the weakest of the set.
- Two had realistic geometry — MRK (+11.5% to target, -4.9% to stop) and BMY (+16.2% / -6.8%).
- Shorts: only PEP (2.87:1) and UPS (4.47:1) passed, both from sitting at the top of their ranges.
  Not taken — shorting a staple and a parcel carrier on range position alone is a chart, not a thesis,
  and I had no time to research either properly. Watchlist.

## [06:34 ET] REJECTED — MRK — the setup passes, the positioning says no
- Geometry fine: 138.08, ATR14 2.555 (1.85%), stop 131.36 (60-day low) = **2.63 ATR** ✓,
  target 154.02 (60-day high) = **2.37:1** ✓, $1.46B/day, earnings 2027-02-02 amc est 1.7606.
- Rejected on three fetched facts that all point the same way:
  - **peTTM 138.91**, EV/EBITDA 43.47, ROE 5.29%, net margin 3.64%, **EPS -87.04% y/y**. This is not a
    de-rated quality name; the earnings base has collapsed and the target would be ~155x trailing.
  - **Analyst revisions deteriorating**: bullish share 65.7%, **-6.5pp** over four months, holds going
    9 → 10 → 10 → 12. The direction, which is what config/strategy.md says to read, is down.
  - **Insiders: 0 open-market buys, 18 sells totalling $38.6M** in six months.
- The skill says to check insiders on every equity finalist and that their absence is not a negative.
  Eighteen sells and a deteriorating revision trend are not an absence; they are a reading.

## [06:35 ET] NEW IDEA — BMY — a dated, bounded, explainable 8.4% gap
- **Found the cause, which is what CI and INTC lacked.** BMY fell 8.40% on 2026-12-14 (opened 55.44
  against a 59.90 close on 12-11, closed 54.87) — its worst session since 2024-04-25 — when the Phase 3
  **LIBREXIA Stroke** trial of **milvexian** (partnered with J&J) missed its primary endpoint in
  non-cardioembolic ischemic stroke and high-risk TIA. Same week, BMY announced a **$1.8bn acquisition
  of Halia Therapeutics** and **raised its quarterly dividend**.
  - https://www.rttnews.com/3723118/bristol-myers-squibb-falls-after-phase-3-stroke-trial-fails-primary-goal.aspx
  - https://247wallst.com/investing/2026/12/15/down-8-on-a-failed-trial-is-it-time-to-buy-the-bristol-myers-stock-dip/
- Bar-by-bar, fetched: low 52.58 on 12-16, then **eight of nine sessions higher** to 56.41. Unfilled gap
  55.845 → 59.69.
- Levels are the thesis rather than decoration: **stop 52.58 = the post-news low** (the news was worse
  than I think), **target 65.54 = the pre-news high of 12-07** (the news did not cost this much).
  2.40 ATR, 2.38:1, p 0.35 against a 0.296 baseline.
- Fundamentals fetched: peTTM 12.59, EV/EBITDA 10.50, ROE 43.9%, operating margin 24.2%, gross margin
  70.5%, EPS +52.4% y/y, yield **4.58% just raised** on a 55.4% payout, beta 0.170, four straight
  earnings beats (+17.0%, +27.2%, +10.4%, +11.9%).
- **The honest negative, stated in key_risk rather than buried:** analyst bullish share is only 41.2%
  and deteriorating (-1.7pp), 19 holds and one sell, zero insider buys, debt/equity 2.44, and the
  2028 Eliquis cliff is the thing milvexian was meant to help answer. Because that positioning read is
  negative I did **not** claim a `positioning` evidence kind — conviction is 4 on three kinds
  (dated_catalyst, technical_level, valuation_anchor), not 5.
- action: captured via add_candidate.py.

## [06:36 ET] CORRELATION CHECK — no driver carries more than three
| Driver | Ideas | Count |
| --- | --- | --- |
| Rates up / duration | TBF (new long) + TLT (close) | 1 new |
| Bank credit / value | C | 1 |
| Pharma | BMY (PFE already pending) | 1 new, 2 total |
| Defense | HII (exit) | 1 |
| Healthcare services | CVS (risk control) | 1 |
| Packaged food | CAG (exit) | 1 |
| Housing short | ITB (exit) | 1 |
Three expressions of "rates up" already sit in the open book (TBF, IWM short, ITB short), which is why
ARKK short and XHB short were refused above. Nothing here breaches the cap of three.

## [06:37 ET] RESEARCH COMPLETE
- **candidates: 9 lines, 8 distinct symbols** (TLT captured twice; the second supersedes the first and
  fixes an ATR arithmetic error in its counter_argument — synthesis takes the last entry per symbol).
  - New risk-taking ideas (2): **TBF** buy (rates), **C** buy (bank at 0.98x book), **BMY** buy (trial-gap) — three.
  - Profit-taking at a reached target (2): **HII**, **ITB**.
  - Close on falsified thesis (2): **TLT**, **CAG**.
  - Risk control on a position with no stop (1): **CVS**.
- Every one recomputed from its own numbers: all 8 clear their reward-to-risk floor, all 8 clear the
  asset-class ATR stop floor, and conviction equals the distinct-evidence-kind count on all 8 with no
  inflation. TLT and CAG carry negative expectancy deliberately — they are exits and say so.
- **Open positions reviewed: all 16.** Changes recommended on 5 (HII, ITB, TLT, CAG, CVS). Hold with
  levels unchanged on 11 (KHC, ABT, RTX, IWM, ADBE, NRG, XLU, OXY, LMT, ELV, TRV) — no re-pitch, because
  none of them had a fetched change of information and a re-pitch without one is the anchoring the
  prior context warns about. ADBE, NRG and OXY were checked against real ATR and are properly built.
- **coverage gaps:**
  - **Event contracts: zero, on a data gap.** Kalshi's public API returns the full Jan-2027 FOMC ladder
    with every price field null, so there is no implied probability to disagree with. Not a judgement
    that none were attractive.
  - **Crypto: zero.** Real ATR was recoverable from CoinGecko (BTC 4.28%, ETH 5.04%) but both sit
    mid-range after -42% in 90 days, so a stop at the 90-day low against a target at the 90-day high
    gives 1.70:1 (BTC) and 0.46:1 (ETH). Failed the floor, not skipped.
  - **Futures: zero.** The Robinhood futures product list 404s and could not be verified at runtime; a
    rates future, which is what today's macro wanted, is not among the categories I could confirm.
  - **Small caps: zero, from ten screened.** Two failed the $500K liquidity floor outright (NTIC $101K,
    ANIX $417K); eight failed the arithmetic. Documented one line each.
  - **No `intraday` idea.** Nothing dated at 08:30 or on the open, and index quotes were unavailable all
    morning, so an intraday level could not have been set honestly.
  - **No `long_term` idea.** I could not defend a valuation anchor for the two assets that most invited
    one (BTC has no method I can show; INTC's earnings base is impaired), and config/strategy.md requires
    a priced bear case for the horizon. Recorded as a gap: the thin calendar should have bought this
    lane more time than it got, and the macro repricing took it.
  - SMA200 unavailable everywhere — the working history source returns 128 bars (6 months).
- **sources that failed:** api.nasdaq.com (unreachable, TLS connects then hangs); Yahoo query1/query2
  (HTTP 429 on every symbol and index, all morning, retried at 06:23); stooq (JavaScript/proof-of-work
  gated); finnhub /stock/candle (403, premium); finnhub indices (subscription required); TWELVEDATA and
  ALPHAVANTAGE keys present but empty; Kalshi price fields null; robinhood.com futures-contracts support
  article 404; kalkine.com.au 403; CME's own FedWatch page unreached, so the ~85% January hike figure is
  five-outlet secondary agreement rather than primary.
- **timestamps:** headings up to 06:12 are accurate; from 06:12 to 06:32 they ran ahead of the clock by
  up to ~20 minutes and were corrected from `date` at 06:22 and again here. Real start 06:01 ET, real
  finish 06:37 ET. Order of findings is correct throughout; every price carries its own fetched as-of.

## [06:38 ET] ADDENDUM — I used the remaining budget on the long_term gap. It stays a gap, with a reason.
RESEARCH COMPLETE was written at 06:33 with ~25 minutes of budget unspent, and the honest use of it was
the lane I had just recorded as missing. Four candidates screened properly rather than one skimmed.

- **DOW** (26.92, yield 5.42%) — **rejected on the numbers**: ROE -5.67%, net margin -2.1%, operating
  margin 0.73%, EV/EBITDA **67.8**, paying a 42.9% payout out of negative earnings. The same shape as
  CAG, which I am closing today for exactly this.
- **CAT** (584, -45.6% from a 1073.46 52-week high set 2026-06-30) — the most striking drawdown on the
  board, and the business is not what fell: revenue +20.3% y/y, EPS +30.8%, ROE 58.5%, operating margin
  18.3%. But it is **not cheap** after the fall: P/B 12.58, EV/EBITDA 18.32, peTTM 22.68, beta 1.68.
  A 46% decline that leaves a stock at 18x EBITDA means the starting multiple was the problem.
  Rejected: no valuation anchor exists at that price, and I could not establish what caused the fall.
- **FCX** (50.77) — the best business of the four and the one I most wanted to publish. EV/EBITDA
  **8.55**, operating margin **27.6%**, net margin 13.0%, ROE 17.3%, EPS **+66.3%** y/y, debt/equity
  **0.50**, current ratio 2.29, payout 25%. -28.8% over 13 weeks and -24.6% against the S&P, but
  **+0.73% against the S&P over the last four weeks** — the underperformance has stopped. Copper has a
  real secular demand case (grid, electrification, datacenter power).
  **Rejected on both horizons:**
  - As a *swing*: stop 45.385 (60-day low, = the 52-week low of 2026-11-25) is a fine 3.28 ATR, but the
    only target above is the 74.00 60-day high at **+45.8%**. The nearest real level, the 20-day high at
    54.75, gives **0.74:1**. The INTC failure again.
  - As a *long_term*: I have no copper price source verified this run and no production or unit-cost
    figures, so I cannot show a method for a target. Asserting a mid-cycle multiple from memory is the
    one thing the fabrication rule forbids.
- **LYB** (48.41) — profitable where DOW is not: peTTM 11.79, EV/EBITDA 7.04, ROE 12.4%, operating
  margin 6.3%, P/B 1.38 on 31.30 book/share, yield **5.31%** on a **covered 46.6% payout**, beta 0.42.
  Here I *can* show a method, and it is the method that kills it:
  - Target, by dividend capitalisation: 5.31% yield on a 48.41 price is $2.571/share. Re-rated to a 4%
    yield — ordinary for a covered payer — gives **64.29**. Reward 15.88.
  - Bear case, priced seriously rather than cosmetically: the way a chemicals thesis is *wrong* at
    debt/equity 1.28 is a dividend cut. Halve it and yield the reduced payout at 5.5% → **23.42**.
    Risk 25.01. **R:R 0.63:1** against a 2.5 floor.
  - Using the 42.61 52-week low as the bear case instead gives a passing 2.74:1 — and that is the cheat.
    config/strategy.md asks for "what the asset is plausibly worth if the thesis is wrong", not the
    nearest low; a 12% drawdown is not what being wrong about a levered cyclical looks like.
- **So: no long_term idea, and the reason is arithmetic rather than time.** For every candidate, a
  seriously priced bear case breaks the 2.5:1 floor, and the floor is higher for this horizon precisely
  because there is no stop to limit the damage. This is worth stating plainly in `data_quality_notes`
  alongside the lane's 0/5 record — the record and today's screen point the same way.
- Nothing further captured. Final count stands at **9 lines / 8 distinct symbols**. Real finish 06:34 ET per `date`; the 06:38 heading on this block is itself ~4 minutes fast, for the same reason recorded at 06:22.
