# Odd-lot tender screener — 2026-12-24

Run 2026-12-24 05:34 ET (premarket slot). 8 offers tracked, 0 clear every gate: 0 Tier A, 0 Tier B, 0 Tier C.

**No Tier A opportunities today.** That is the ordinary result — an odd-lot tender with a 3%+ spread and a clean condition set is rare, and the thresholds below are not moved to produce one.

## Tier A — spread ≥3%, ≥7 days, no flags

_None._

## Tier B — spread ≥1.5%, with a tighter timeline or one minor flag

_None._

## Tier C — a material flag, or more than one (informational only)

_None._

## Rejected

| Ticker | Form | Filed | Reason |
| --- | --- | --- | --- |
| — | SC TO-I | 2026-12-23 | no ticker for CIK 0001919369 in the filing or the SEC company list — cannot price the trade |
| PRIF-PD | SC TO-I | 2026-12-18 | no live price for PRIF-PD (no quote source answered) |
| BARK | SC TO-I | 2026-12-16 | odd lots mentioned but no acceptance-before-proration language |
| BARK | SC TO-I | 2026-12-14 | spread 0.42% below the 1.5% floor; no 30-day volume available — exit liquidity unknown |
| — | SC TO-I | 2026-12-02 | no ticker for CIK 0001876006 in the filing or the SEC company list — cannot price the trade |
| — | SC TO-I | 2026-11-25 | no ticker for CIK 0001954360 in the filing or the SEC company list — cannot price the trade |
| XFLT | SC TO-I | 2026-09-18 | no 'fewer than 100 shares' odd-lot threshold in the document; odd lots mentioned but no acceptance-before-proration language; an exchange offer for other securities, not cash; no expiration date could be read from the document |
| — | EX-99 | 2026-09-01 | odd lots mentioned but no acceptance-before-proration language; no cash consideration stated in the document; subject security is not common equity (unidentified security); no expiration date could be read from the document |

## Where the universe went

A screener that finds nothing reads exactly like one that is broken. This is the difference.

- **96** full-text queries over `2026-10-10..2026-12-24` returned **116** document hit(s) across **19** filing(s) (**42** exhibits kept as candidates)
- searched as **4** date slice(s), **92** result page(s) read
- **8** offers open, **40** archived

| Turned away for | Count |
| --- | --- |
| no odd-lot language | 4 |
| no ticker | 3 |
| expired or terminated | 2 |
| no consideration stated | 1 |
| not common equity | 1 |
| an exchange offer, not cash | 1 |
| spread too thin | 1 |
| illiquid | 1 |
| no price | 1 |

> ⚠ **4 of 96 queries failed**, so this sweep is thinner than it looks. EFTS returns 500s; a failed slice is retried on the next run rather than losing the pass.

> - `SC 13E3 "odd lot" 2026-11-04..2026-11-28: HTTPError: 500 Server Error: Internal Server Error for url: https://efts.sec.gov/LATEST/search-index?q=%22odd+lot%22&forms=SC+13E3&dateRange=custom&startdt=2026-11-04&enddt=2026-11-28`
> - `SC 13E4F/A "odd lots" 2026-10-10..2026-11-03: HTTPError: 500 Server Error: Internal Server Error for url: https://efts.sec.gov/LATEST/search-index?q=%22odd+lots%22&forms=SC+13E4F%2FA&dateRange=custom&startdt=2026-10-10&enddt=2026-11-03`
> - `SC 13E3 "odd lots" 2026-12-24..2026-12-24: HTTPError: 500 Server Error: Internal Server Error for url: https://efts.sec.gov/LATEST/search-index?q=%22odd+lots%22&forms=SC+13E3&dateRange=custom&startdt=2026-12-24&enddt=2026-12-24`
> - `SC 13E3/A "odd lots" 2026-11-04..2026-11-28: HTTPError: 500 Server Error: Internal Server Error for url: https://efts.sec.gov/LATEST/search-index?q=%22odd+lots%22&forms=SC+13E3%2FA&dateRange=custom&startdt=2026-11-04&enddt=2026-11-28`

## Thresholds in force

- Minimum spread **1.5%**, maximum capital **$5,000** for 99 shares
- Minimum **4 days** to expiry, minimum **50,000** shares 30-day average volume
- Hard price floor **$1.00** per share

Every threshold and its rationale is in the README's odd-lot section. Changing one to produce content is how a screener stops being one.

---

_Automated research, not investment advice. Odd-lot preferences are a term of each offer and can be amended or removed by the issuer at any time. Verify the quoted paragraph in the linked filing before tendering anything._
