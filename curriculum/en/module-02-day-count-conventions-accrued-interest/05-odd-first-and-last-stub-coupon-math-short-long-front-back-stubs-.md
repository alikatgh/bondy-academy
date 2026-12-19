# Odd First and Last Stub Coupon Math (Short/Long Front & Back Stubs, ICMA vs US Treasury)

**Module 02:** Day-Count Conventions & Accrued Interest  
**Level:** Desk Quant · **Estimated Time:** 22 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Derives exact quasi-coupon notional period decomposition for short and long front/back stubs under ICMA Rule 251 and US Treasury 31 CFR 356, preventing common reference-period direction errors.

---

Syndicated sovereign and corporate bond offerings rarely settle exactly one regular coupon interval prior to their desired semi-annual or annual payment cycle. When an issuer launches a deal on 15 July but targets an anchor coupon schedule of 15 March and 15 September, the initial interval from the Dated Date (interest accrual commencement date) to the First Coupon Date forms an odd front stub: a Short First Coupon if shorter than one regular period (15 July to 15 September), or a Long First Coupon if extended across a skipped payment date (15 July to the following 15 March).

Under both ICMA Rule 251 (Act/Act ICMA) and US Treasury 31 CFR 356 Appendix B, odd stub accrual never divides stub days by a generic 365-day year or by the stub's own arbitrary length. Instead, the desk constructs notional quasi-coupon periods matching the bond's regular frequency f. Crucially, the stepping direction depends on stub location: for an odd Front (First) Stub, quasi-coupon dates step strictly backward from the First Coupon Date in regular intervals of 12/f months; for an odd Back (Last) Stub prior to maturity, quasi-coupon dates step strictly forward from the final regular coupon date.

In a Short Front Stub where Dated Date D_0 lies between the first backward quasi-coupon date Q_0 and the First Coupon Date C_1, the full stub coupon equals Par × (c / f) × (Act(D_0, C_1) / Act(Q_0, C_1)), and any mid-stub settlement S accrues Act(D_0, S) / Act(Q_0, C_1). Notice why stepping direction matters quantitatively: in a non-leap year, a semi-annual period spanning February contains 181 or 182 days whereas the adjacent August-to-February period contains 184 days. Stepping forward instead of backward picks the wrong denominator and introduces a multi-thousand-dollar DVP invoice mismatch.

A Long Front Stub spans one full notional quasi-coupon period plus one partial preceding quasi-coupon period (Q_0 < D_0 < Q_1 < C_1). Both ICMA Rule 251 and US Treasury rules partition the long stub additively across its constituent notional periods rather than treating it as a single block. Each notional sub-period uses its own exact actual day count in the denominator: N_A = Act(Q_0, Q_1) for the partial leading segment and N_B = Act(Q_1, C_1) for the subsequent segment. When settling mid-stub at S, accrual sums the completed or partial fraction within period A plus any elapsed fraction within period B.

While ICMA Rule 251 and US Treasury conventions agree on cash coupon and accrued-interest partitioning across quasi-coupon sub-periods, desks must carefully track yield-to-maturity discounting conventions across odd stubs. Under ICMA Rule 251, every cash flow—even within a short stub or final period—is discounted via true compound discounting (1 + y / f)^(−τ), where τ measures remaining fractional quasi-coupon periods from settlement to each payment date (for example, τ_1 = (Act(Q_0, Q_1) − Act(Q_0, S)) / N_A + 1 when S < Q_1 in a long front stub). US Treasury street convention uses compound quasi-period exponents across multi-coupon cash flows while switching to simple-interest discounting during a bond's final unexpired coupon period.

## Key Institutional Formula

```text
Short Front Stub (Q_0 < D_0 ≤ S < C_1): AI(S) = Par × (c / f) × [ Act(D_0, S) / Act(Q_0, C_1) ], Coupon_1 = Par × (c / f) × [ Act(D_0, C_1) / Act(Q_0, C_1) ] | Long Front Stub (Q_0 < D_0 < Q_1 < C_1): Coupon_1 = Par × (c / f) × [ Act(D_0, Q_1) / Act(Q_0, Q_1) + Act(Q_1, C_1) / Act(Q_1, C_1) ]; Mid-Stub AI(S) for Q_1 ≤ S < C_1 = Par × (c / f) × [ Act(D_0, Q_1) / Act(Q_0, Q_1) + Act(Q_1, S) / Act(Q_1, C_1) ]
```

## Worked Desk Example

Desk Scenario: A newly issued semi-annual (f = 2) USD bond with a 4.500% annual coupon ($10,000,000 par, Act/Act ICMA) carries Dated Date D_0 = 15 July 2026 and a Long First Coupon Date C_1 = 15 March 2027, followed by regular coupons on 15 September and 15 March. Compute both the full Long First Coupon paid on 15 March 2027 and exact accrued interest for secondary settlement on S = 15 October 2026.
1. Backward Quasi-Coupon Dates from C_1 = 15 March 2027: Q_1 = 15 September 2026 and Q_0 = 15 March 2026.
2. Sub-Period A (Q_0 = 15 Mar 2026 to Q_1 = 15 Sep 2026): N_A = 16 (Mar) + 30 (Apr) + 31 (May) + 30 (Jun) + 31 (Jul) + 31 (Aug) + 15 (Sep) = 184 days. Active days from D_0 (15 Jul 2026) to Q_1 (15 Sep 2026): d_A = 16 (Jul) + 31 (Aug) + 15 (Sep) = 62 days.
3. Sub-Period B (Q_1 = 15 Sep 2026 to C_1 = 15 Mar 2027, non-leap Feb 2027): N_B = 15 (Sep) + 31 (Oct) + 30 (Nov) + 31 (Dec) + 31 (Jan) + 28 (Feb) + 15 (Mar) = 181 days.
4. Full Long First Coupon on 15 March 2027: $10,000,000 × (0.045 / 2) × [ (62 / 184) + (181 / 181) ] = $225,000 × (1 + 31 / 92) = $225,000 × (123 / 92) = $300,815.22.
5. Secondary Settlement Accrued on S = 15 October 2026: Sub-period A is complete (62 / 184 = 31 / 92), plus elapsed days in Sub-period B from 15 Sep 2026 to 15 Oct 2026 = 15 + 15 = 30 days out of N_B = 181. AI(15 Oct 2026) = $225,000 × [ (62 / 184) + (30 / 181) ] = $225,000 × (8,371 / 16,652) = $113,108.04 (whereas a naive 92 / 182.5 street approximation misstates accrued at $113,424.66).

## Mastery Check

**Q:** A newly issued semi-annual (f = 2) sovereign bond with a 5.000% annual coupon ($20,000,000 par, Act/Act ICMA) has Dated Date 15 May 2026 and a Short First Coupon Date of 15 August 2026, followed by regular coupons every 15 February and 15 August. What exact cash coupon is paid on 15 August 2026?

- **A.** $250,000.00
- **B.** $254,143.65
- **C.** $252,054.79
- **D.** $255,555.56

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** $254,143.65

For a Short Front Stub under Act/Act ICMA (and US Treasury rules), step backward 6 months from First Coupon Date 15 August 2026 to establish quasi-coupon start date Q_0 = 15 February 2026. Because 2026 is not a leap year (28 days in February), the notional reference period Act(15 Feb 2026, 15 Aug 2026) contains 13 + 31 + 30 + 31 + 30 + 31 + 15 = 181 days. Actual stub days Act(15 May 2026, 15 Aug 2026) equal 16 + 30 + 31 + 15 = 92 days. With a regular semi-annual coupon of $20,000,000 × 0.025 = $500,000.00, the short first coupon is $500,000.00 × (92 / 181) = $254,143.65 ($250,000.00 results from erroneously stepping forward into the 184-day Aug-Feb period).

</details>
