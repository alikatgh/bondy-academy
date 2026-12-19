# Anatomy of a Bond Contract & Cashflow Structure

> **Module 01:** Bond Anatomy & Global Fixed-Income Markets · **Level:** Foundations · **Est. Reading:** 22 min · **Bondy Lab:** `[YAS]`

_Face value, coupon rate, payment frequency, maturity, seniority, and indentures._

A fixed-income security is fundamentally a bilateral or multilateral legal contract—an indenture in corporate credit or an offering circular and statutory authorization in sovereign debt—that obligates an issuer to deliver a deterministic or state-contingent sequence of cashflows on specified calendar dates. On an institutional rates or credit trading desk, a bond is not treated as a monolithic asset with a single headline yield, but rather as a stripped portfolio of zero-coupon cashflow claims packaged with embedded legal covenants, priority-of-claim rankings, and settlement mechanics. Misreading a single contractual clause—whether governing law, cross-default thresholds, make-whole call schedules, or day-count accrual rules—translates directly into mispriced invoice proceeds, flawed duration hedges, and uncompensated basis risk across funding and derivatives books. Precision in cashflow mapping forms the foundation upon which yield curve construction, swap-spread arbitrage, and credit valuation rest.

Every contractual cashflow schedule is governed by four interlocking operational parameters: coupon frequency, day-count basis, business-day roll convention, and accrual adjustment rules. US Treasuries, UK Gilts, and Japanese Government Bonds (JGBs) pay semiannual coupons, whereas German Bunds, French OATs, and modern Swiss Confederation bonds pay annual coupons. Day-count conventions further partition global markets: US Treasuries, Bunds, Gilts, and Swiss Confederations accrue under Actual/Actual (ICMA), JGBs utilize Actual/365 (Fixed) conventions, and US investment-grade (IG) and high-yield (HY) corporate bonds predominantly accrue under 30/360 (US), while Euro-denominated IG corporates follow Actual/Actual (ICMA). Crucially, fixed-rate sovereign and corporate bonds typically pair an 'Unadjusted' accrual schedule with a 'Following' business-day payment rule: if a coupon date lands on a weekend or holiday, cash receipt shifts to the next business day without accruing extra interest, unlike floating-rate notes using 'Modified Following Adjusted' periods.

Mathematically, let C denote the annual coupon rate per unit of par N, m represent coupon frequency per year, and t₁ < t₂ < ... < tₙ represent exact scheduled cashflow dates. Each periodic coupon payment equals (C ÷ m) × N during regular periods, while maturity n returns both the final coupon and principal N × [1 + (C ÷ m)]. Between coupon dates t₀ and t₁, accrued interest AI(t) grows linearly with the day-count fraction α(t₀, t) = Days(t₀, t) ÷ [m × Days(t₀, t₁)] under Actual/Actual (ICMA), or Days₃₀/₃₆₀(t₀, t) ÷ 360 × C × N under 30/360. Because calendar months contain 28 to 31 days, α(t₀, t) advances at subtly different daily velocities across sovereign and corporate markets. Consequently, discounting a bond accurately requires mapping each cashflow to its actual payment date while computing coupon amounts strictly over contractual accrual intervals.

The primacy of contractual anatomy became starkly visible during the March 2012 Greek Private Sector Involvement (PSI) sovereign restructuring covering roughly EUR 205.6 billion of eligible debt. Two otherwise similar Greek government bonds trading on neighboring sovereign runs carried radically different recovery outcomes solely because of governing-law clauses buried in their offering circulars. On EUR 177 billion of domestic Greek-law bonds, Parliament retroactively legislated Collective Action Clauses (CACs), forcing minority holders into a deep haircut exceeding 53.5% of face value and approximately 75% in net present value terms. Conversely, across roughly EUR 28.6 billion of foreign-law bonds—principally English-law issues and state-guaranteed railway obligations—indentures required bondholder supermajorities issue-by-issue, enabling holdout credit funds over EUR 6 billion of par to block restructuring and continue receiving scheduled principal and coupon cashflows in full. Legal contract structure proved more decisive than macroeconomic models.

Institutional desks routinely navigate subtle cashflow edge cases that trip up simplified pricing formulas. First, newly issued corporate bonds frequently feature short or long first coupon 'stubs' to align subsequent payments with standard seasonal cycles; pricing engines must partition a long stub into a quasi-coupon period plus a fractional stub period under ICMA rules to compute accurate yields. Second, US Treasuries observe the End-of-Month (EOM) rule: a note maturing on February 28 in a non-leap year pays coupons on February 28 and August 31, not August 28, altering six-month day counts. Third, weekend payment shifts silently erode effective carry on large leveraged positions: when a Sunday coupon pays on Monday unadjusted, a repo-financed desk funds its dirty purchase balance over the weekend at overnight SOFR while earning zero offsetting bond coupon accrual for that extra calendar day.

Inside the Bondy workstation, cashflow verification begins before a trader sends an Axe or executes an RFQ. Loading a CUSIP or ISIN into the Cashflow Schedule Inspector displays the dual-date grid separating contractual unadjusted accrual boundaries from holiday-shifted settlement dates across Target2, Fedwire, CHAPS, SIX, and BOJ calendars. Linking that schedule directly into the Bondy YAS Pricer lets an analyst toggle between 30/360 and ACT/ACT (ICMA) when structuring a US IG corporate spread trade against a benchmark Treasury hedge, isolating pure day-count carry drift from credit OAS. Finally, feeding exact cashflow vectors into Curve Lab and the Portfolio Risk Ledger maps every coupon and principal flow onto granular key-rate buckets, surfacing cash reinvestment gaps and weekend funding drag across multi-currency sovereign and credit books.

## Key Institutional Formula

```text
Dirty Value P_dirty = ∑ [CF_i ÷ (1 + y ÷ m)^(m × τ_i)] | Accrued Interest AI = N × (C ÷ m) × [Days_accrued ÷ Days_period]
```

## Worked Desk Example

Desk Scenario: Compare accrued interest on $100,000,000 par of two 5.000% semiannual bonds (paying Feb 15 and Aug 15)—a US Treasury Note (ACT/ACT ICMA) versus a US IG Corporate Bond (30/360)—settling Monday, March 30, 2026. 1. UST Period & Accrual Days: From Feb 15, 2026 to Aug 15, 2026 (non-leap year) spans 13 + 31 + 30 + 31 + 30 + 31 + 15 = 181 actual days; Feb 15 to Mar 30 spans 13 + 30 = 43 actual days. 2. UST Accrued Cash: Semiannual coupon is $2,500,000.00, yielding $2,500,000 × (43 ÷ 181) = $593,922.65 (0.593923 per $100 par). 3. Corporate 30/360 Accrued Cash: 30/360 elapsed days equal 30 × (3 − 2) + (30 − 15) = 45 days out of 180, yielding $2,500,000 × (45 ÷ 180) = $625,000.00 exact (0.625000 per $100 par). 4. Desk Takeaway: February's 28-day calendar creates a $31,077.35 invoice cash divergence (~1/32nd of par) at identical clean prices, requiring explicit cash-neutral repo sizing on spread trades.

## Did You Know?

Until the late 1980s, physical bearer Eurobonds required investors to clip paper interest coupons with scissors and present them at paying-agent banks in Luxembourg, Zurich, or London to collect cash. The street expression 'clipping the coupon' persists today on electronic trading desks to describe earning passive carry relative to funding costs.

## Key Takeaways

- Treat every bond as a legal indenture plus a deterministic cashflow vector whose day-count, EOM rule, and governing-law clauses directly affect valuation.
- Distinguish contractual accrual dates (typically Unadjusted in fixed-rate bonds) from cash payment dates (typically shifted via Following business-day calendars).
- Reconcile ACT/ACT (ICMA) sovereign accrual against 30/360 corporate accrual when hedging credit spreads, particularly across February and 31-day months.
- Account for odd first-coupon stubs and weekend unadjusted payment delays when calculating overnight repo carry on leveraged cash positions.

## Mastery Check

**Q:** A €100,000 notional German Bund carries a 2.50% annual coupon (f = 1). What is each scheduled coupon payment?

- A. €1,250
- B. €2,500
- C. €250
- D. €5,000

<details><summary>Show Answer & Explanation</summary>

**Answer:** B — German Bunds pay annually (f = 1), so €100,000 × 2.50% / 1 = €2,500 per year.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
