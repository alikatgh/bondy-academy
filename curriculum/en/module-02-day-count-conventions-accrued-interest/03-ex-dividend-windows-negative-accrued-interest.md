# Ex-Dividend Windows & Negative Accrued Interest

> **Module 02:** Day-Count Conventions & Accrued Interest · **Level:** Core Math · **Est. Reading:** 20 min · **Bondy Lab:** `[CALC]`

_How UK Gilts and select sovereigns trade ex-dividend right before a coupon date._

In select sovereign and registered corporate debt markets, a bond enters an 'ex-dividend' (or 'ex-coupon') window several days prior to each scheduled coupon payment, severing ownership of the imminent coupon from ownership of the underlying principal. During standard 'cum-dividend' trading, a buyer settling prior to or on the ex-dividend cutoff acquires registered entitlement to the next full coupon and reimburses the seller with positive accrued interest. Once settlement crosses past the ex-dividend date, however, the central securities depository freezes the holder-of-record register for that upcoming distribution: the seller retains the right to receive 100% of the imminent coupon directly from the issuer on payment day, while the buyer takes delivery of the bond stripped of its near-term cashflow. To maintain arbitrage-free valuation, accrued interest flips strictly negative, pulling the dirty invoice price below the clean quoted price.

Ex-dividend mechanics vary markedly across major fixed-income jurisdictions, making settlement-calendar awareness mandatory on global macro desks. In the UK Gilt market, governed by the UK Debt Management Office (DMO) and settled T+1 through Euroclear UK & International (CREST), conventional and index-linked gilts carry a 7-business-day ex-dividend window: trades settling on or before the ex-dividend date trade cum-dividend, whereas trades settling after the ex-dividend date and up to the day prior to coupon payment trade ex-dividend (final maturity redemptions have no ex-dividend window). Australian Commonwealth Government Bonds (ACGBs) settled via Austraclear enforce a 7-calendar-day ex-interest window prior to coupon payment, and select Nordic sovereigns and legacy registered sterling Eurobonds apply similar record-date cutoffs. By contrast, US Treasuries, German Bunds, French OATs, and JGBs operate without secondary-market ex-dividend trading windows, transferring coupon rights continuously up to coupon day.

Mathematically, negative accrued interest compensates the ex-dividend buyer for surrendering a portion of the coupon period that occurs after the buyer has already wired purchase funds. Let D_ref denote actual calendar days in the active coupon period, t_acc denote elapsed days from the prior coupon to settlement, and t_rem = D_ref − t_acc denote calendar days remaining from settlement to the upcoming coupon date. Under cum-dividend settlement (t_settle ≤ t_ex), AI_cum = +(C ÷ m) × (t_acc ÷ D_ref) ≥ 0. Immediately upon crossing into ex-dividend settlement (t_ex < t_settle < t_coup), accrual jumps down by the full periodic coupon C ÷ m: AI_ex = AI_cum − (C ÷ m) = −(C ÷ m) × (t_rem ÷ D_ref) < 0, reaching zero on the coupon date itself. Because P_dirty also drops by the detached coupon's present value, P_clean = P_dirty − AI_ex remains continuous across the boundary.

Ex-dividend invoice mechanics compounded collateral stress during the September–October 2022 UK Gilt Liability-Driven Investment (LDI) crisis following the UK 'mini-budget' announcement. As 30-year gilt yields surged by more than 140 basis points within days before the Bank of England intervened on September 28, leveraged pension LDI funds faced urgent variation margin and repo haircut calls across long-dated conventional and index-linked gilts, several of which had September and October coupon cycles. When gilts pledged under GMRA repo agreements rolled past their 7-business-day ex-dividend cutoffs, their dirty collateral market values dropped instantaneously by nearly a full semi-annual coupon—shifting from cum-dividend positive accrual to ex-dividend negative accrual—triggering automatic collateral deficit notices even before accounting for intraday yield moves. Operations teams unprepared for simultaneous clean-price crashes, negative-accrued collateral resets, and manufactured-dividend obligations struggled to reconcile intraday liquidity demands.

Institutional desks navigate four recurring edge cases around ex-dividend windows. First, when a gilt or ACGB is financed in bilateral repo across its ex-dividend record date, legal title sits temporarily with the repo lender; under GMRA terms, the repo lender must remit a 'manufactured dividend' (manufactured coupon) back to the cash borrower on the coupon payment date to preserve economic neutrality. Second, public holidays stretch business-day windows in calendar terms: across UK Easter or late-August bank holidays, a 7-business-day gilt ex-dividend period expands to 10 or 11 calendar days, magnifying maximum negative accrued interest. Third, withholding-tax differentials between domestic and offshore holders historically incentivized 'coupon washing' trades across ex-dividend dates, prompting strict anti-avoidance rules on manufactured payments. Fourth, because UK Gilts abolish the ex-dividend window on a bond's final maturity coupon, hard-coded calendars must suppress negative accrual in the final period.

Bondy's workstation automates ex-dividend pricing and operational risk controls across sovereign portfolios so traders avoid mispricing record-date transitions. Inside the Ex-Dividend Calendar & Cashflow Inspector, analysts view holiday-adjusted record dates for every UK Gilt, ACGB, and registered corporate issue, complete with alerts when UK bank holidays expand the 7-business-day window into double-digit calendar days. Entering a trade inside the ex-coupon window in Bondy YAS Pricer automatically flags ex-dividend status, flips accrued interest negative via Global Day-Count Engine rules, and solves for true ex-coupon yield without artificial jump distortions around the record date. Finally, opening Clean/Dirty Invoice Decomposition verifies that total wire cash sits properly below clean principal while flagging GMRA manufactured-coupon cashflows for repo collateral desks ahead of coupon payment day.

## Key Institutional Formula

```text
AI_cum = +(C ÷ m) × (t_acc ÷ D_ref) [for t_settle ≤ t_ex] | AI_ex = −(C ÷ m) × (t_rem ÷ D_ref) [for t_ex < t_settle ≤ t_coup] | P_dirty(ex-div) = P_clean + AI_ex = P_clean − [(C ÷ m) × (t_rem ÷ D_ref)]
```

## Worked Desk Example

Desk Scenario: A London rates desk buys £50,000,000 nominal of UK Treasury Gilt 4.50% due January 22, 2035 at a clean quote of 99.250000 for T+1 settlement on Monday, January 18, 2027 (semi-annual coupons pay July 22 and January 22, ACT/ACT ICMA). 1. Ex-Dividend Window Check: Counting backward 7 UK business days from coupon date Friday, January 22, 2027 sets the ex-dividend cutoff at Wednesday, January 13, 2027; settling Monday, January 18, 2027 places the trade ex-dividend with t_rem = 22 − 18 = 4 calendar days remaining in a D_ref = 184-day period (July 22, 2026 to January 22, 2027). 2. Negative Accrued Interest: Semi-annual coupon = 4.50 ÷ 2 = £2.25 per £100 par (£1,125,000.00 total); AI_ex = −£2.25 × (4 ÷ 184) ≈ −£0.048913 per £100 par, or −£1,125,000.00 × (4 ÷ 184) = −£24,456.52 on £50,000,000 nominal. 3. Dirty Price & Settlement Wire: P_dirty = 99.250000 − 0.048913 = 99.201087 per £100 par (dirty sits below clean); Clean Principal = £49,625,000.00 minus £24,456.52 rebate = £49,600,543.48 Total Settlement Cash wired by buyer, while seller receives the full £1,125,000.00 coupon from the UK DMO on January 22. 4. Desk Takeaway: Crossing the January 13 ex-dividend cutoff dropped dirty collateral value by roughly 2.25 points (£1.125 million on £50 million par), requiring repo margin desks to pre-fund the collateral drop even when clean gilt prices stay unchanged.

## Did You Know?

Prior to the Bank of England's 1996–1997 Gilt repo and CREST market reforms, conventional UK Gilts traded with a 37-calendar-day standard ex-dividend window plus a 21-day 'special ex-dividend' facility. High-tax individual investors routinely used that three-to-five-week window for 'bond washing'—selling gilts cum-dividend to tax-exempt pension funds to convert taxable coupon income into tax-free capital gains before buying the bonds back ex-dividend.

## Key Takeaways

- Settling a bond after its ex-dividend cutoff leaves the upcoming coupon with the seller of record, flipping accrued interest negative so the dirty invoice price drops below the clean price.
- UK Gilts apply a 7-business-day ex-dividend window (stretching to 9–11 calendar days across weekends and bank holidays, with zero window on final redemption), whereas Australian Commonwealth Government Bonds apply a 7-calendar-day window.
- At the ex-dividend settlement boundary, dirty price and accrued interest both jump downward by the periodic coupon C ÷ m, keeping the clean price smooth and continuous.
- Financing bonds in repo across an ex-dividend record date triggers both a sharp step-down in dirty collateral margin value and a contractual GMRA manufactured-coupon obligation from the repo buyer back to the seller.

## Mastery Check

**Q:** When a UK Gilt trades during its 7-business-day ex-dividend window, what is true of its Dirty Price?

- A. Dirty Price is greater than Clean Price
- B. Dirty Price is less than Clean Price
- C. Dirty Price equals Par
- D. Coupon is forfeited to the Bank of England

<details><summary>Show Answer & Explanation</summary>

**Answer:** B — Because the seller receives the upcoming coupon, accrued interest is negative and Dirty Price < Clean Price.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
