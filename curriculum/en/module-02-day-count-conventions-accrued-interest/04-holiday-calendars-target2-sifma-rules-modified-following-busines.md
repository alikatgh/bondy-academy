# Holiday Calendars, TARGET2/SIFMA Rules & Modified Following Business-Day Adjustments

**Module 02:** Day-Count Conventions & Accrued Interest  
**Level:** Core Math · **Estimated Time:** 18 min · **Interactive Lab:** [Bondy `CALC`](https://bondy.aulenor.com/app/)

> Distinguishes payment-date adjustment from accrual-period adjustment across TARGET2 and SIFMA calendars, contrasting Unadjusted Following fixed bonds against Adjusted Modified Following FRNs.

---

Every cash-flow generation engine in institutional fixed income requires two orthogonal schedule specifications: a Business-Day Convention governing how non-business dates shift, and an Accrual Period Adjustment flag (Adjusted versus Unadjusted) determining whether shifted dates alter coupon day counts. A date qualifies as a good business day only when all contractually specified financial centers and payment rails are open. Cross-currency or Eurobond prospectuses frequently specify joint calendars—such as TARGET2 plus London, or New York plus London—meaning the intersection of open days applies and the union of holidays closes settlement or payment.

In EUR markets, the Eurosystem's T2 (formerly TARGET2) real-time gross settlement calendar exhibits remarkably few weekday closures: New Year's Day (1 January), Good Friday, Easter Monday, Labour Day (1 May), Christmas Day (25 December), and 26 December, alongside Saturdays and Sundays. Consequently, national bank holidays such as Bastille Day or German Unity Day remain valid T2 payment days unless a local center is co-specified. In USD fixed income, the SIFMA US Government Securities holiday calendar governs Treasury, Agency, and corporate debt settlement, closing on ten federal holidays plus Good Friday and recommending 2:00 p.m. ET early closes ahead of major holidays.

Four canonical business-day roll rules dominate bond and swap term sheets: Following rolls a weekend or holiday forward to the next good business day; Preceding rolls backward to the immediately prior business day; Modified Following rolls forward to the next good business day unless doing so crosses into a new calendar month, in which case it rolls backward to the preceding business day; and End-of-Month (EOM) forces subsequent rolls onto the final business day of each scheduled month whenever the anchor date starts at month-end. Modified Following prevents money-market cash flows from spilling across monthly accounting and liquidity-reporting boundaries.

Crucially, shifting a cash-payment date does not automatically shift the underlying accrual interval. Fixed-rate sovereign and corporate bonds (including US Treasuries, Bunds, Gilts, and ICMA Eurobonds) almost universally combine Unadjusted accrual periods with the Following payment convention. When a fixed coupon date falls on a Sunday, the issuer pays the exact unadjusted semi-annual or annual coupon on Monday without compensating the bondholder for the extra weekend delay; using Modified Following on an unadjusted fixed bond would force the issuer to disburse cash on Friday before the coupon legally finished accruing.

By contrast, Floating-Rate Notes (FRNs) and overnight-indexed or IBOR interest rate swaps typically apply Adjusted accrual periods paired with the Modified Following convention on Act/360 or Act/365F day counts. Under Adjusted Modified Following, shifting a period-end date from Saturday, 31 October backward to Friday, 30 October shortens the current coupon accrual count by one day while simultaneously advancing the start date of the next coupon period to Friday, 30 October. That contiguous boundary linkage prevents double-counted or orphaned days across sequential floating resets and aligns bond cash flows seamlessly with asset-swap hedges.

## Key Institutional Formula

```text
Following(d) = min{ b ≥ d : b ∈ B } | Preceding(d) = max{ b ≤ d : b ∈ B } | ModFollowing(d) = Following(d) if Month(Following(d)) = Month(d), else Preceding(d) | Adjusted FRN Coupon = Par × r_reset × ActDays(Adj(T_{i−1}), Adj(T_i)) / 360 | Unadjusted Fixed Coupon = Par × (c / f) [paid on Following(T_i)]
```

## Worked Desk Example

Desk Scenario: Compare coupon cash flows and settlement dates on EUR 50,000,000 par for a quarterly FRN paying 3M EURIBOR + 65 bps (all-in reset rate 3.600%, Act/360, T2 calendar, Adjusted Modified Following) over the period starting Friday, 31 July 2026 and scheduled to roll on Saturday, 31 October 2026.
1. Calendar & Roll Analysis: Friday, 31 July 2026 is an open T2 business day (Adj(T_0) = 31 Jul 2026). Scheduled roll T_1 = Saturday, 31 October 2026 is a weekend. Under Following, 31 October 2026 would advance to Monday, 2 November 2026. Because November ≠ October, Modified Following reverses direction and rolls backward to Friday, 30 October 2026 (an open T2 day).
2. Exact Actual Day Count (31 July 2026 to 30 October 2026): 0 remaining days after 31 July + 31 (Aug) + 30 (Sep) + 30 (Oct) = 91 actual days.
3. Adjusted Modified Following FRN Cash Flow (paid Friday, 30 October 2026): EUR 50,000,000 × 0.0360 × (91 / 360) = EUR 455,000.00. The subsequent coupon period begins immediately on 30 October 2026.
4. Desk Comparison Errors: Applying Adjusted Following (2 November 2026, 94 days) would produce EUR 50,000,000 × 0.0360 × (94 / 360) = EUR 470,000.00 (+EUR 15,000.00 error), while Unadjusted accrual (31 July to 31 October, 92 days) would yield EUR 460,000.00.

## Mastery Check

**Q:** A USD $80,000,000 floating-rate note pays an annualized coupon of 4.50% on an Act/360, Adjusted Modified Following basis under the SIFMA US Government Securities calendar. The accrual period begins on Thursday, 30 April 2026 and is scheduled to roll on Sunday, 31 May 2026. What is the exact coupon payment date and dollar interest paid?

- **A.** Monday, 1 June 2026; $320,000.00
- **B.** Sunday, 31 May 2026; $310,000.00
- **C.** Friday, 29 May 2026; $300,000.00
- **D.** Friday, 29 May 2026; $290,000.00

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **D.** Friday, 29 May 2026; $290,000.00

Thursday, 30 April 2026 is a regular SIFMA business day. Scheduled roll date Sunday, 31 May 2026 would roll forward under Following to Monday, 1 June 2026, which crosses into a new calendar month. Modified Following therefore rolls backward to Friday, 29 May 2026 (Memorial Day in 2026 falls earlier on Monday, 25 May 2026, so 29 May is an open SIFMA business day). Under Adjusted Act/360 accrual, the actual day count from 30 April 2026 to 29 May 2026 is 29 days, producing $80,000,000 × 0.0450 × (29 / 360) = $10,000.00 × 29 = $290,000.00.

</details>
