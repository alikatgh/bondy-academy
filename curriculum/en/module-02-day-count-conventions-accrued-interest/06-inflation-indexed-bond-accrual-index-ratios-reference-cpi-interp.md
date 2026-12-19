# Inflation-Indexed Bond Accrual: Index Ratios, Reference CPI Interpolation & Real vs. Nominal Accrued

**Module 02:** Day-Count Conventions & Accrued Interest  
**Level:** Desk Quant · **Estimated Time:** 20 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Details the Canadian-model 3-month lag linear CPI interpolation, 5-decimal Reference CPI and Index Ratio rounding rules, nominal invoice scaling, and deflation floor payoffs for TIPS and Euro Linkers.

---

Modern sovereign inflation-linked bonds—including US TIPS, French OATi/OAT€i, German Bundei, Italian BTP€i, Japanese JGBi, and post-2005 3-month-lag UK Linkers—follow the Canadian Index Ratio architecture first introduced by Canada's Real Return Bonds. Under this design, the bond carries a fixed real coupon rate and a real clean market price quoted in real percentage-of-par terms, while principal and coupon cash flows scale dynamically by an Index Ratio measuring cumulative consumer price inflation between the issue's base date and the settlement date.

Because official monthly consumer price indices—non-seasonally adjusted US CPI-U for TIPS, or Eurozone HICP excluding tobacco for EUR sovereign linkers—publish with a reporting delay of roughly two to three weeks after month-end, daily settlement requires a deterministic lookback lag. Under the standard 3-month lag rule (31 CFR 356 Appendix B), the Reference CPI assigned to the 1st calendar day of month M equals the official unrevised index level for calendar month M − 3. For any intermediate day d within month M containing D_M actual calendar days, Reference CPI is linearly interpolated between Ref CPI(M, 1) and Ref CPI(M + 1, 1).

Institutional precision hinges on strict two-stage regulatory rounding rules. Under US Treasury and Eurozone sovereign linker specifications, the interpolated daily Reference CPI is first rounded to five decimal places (0.00001, rounding half up at the sixth decimal place). Next, the settlement date's Index Ratio is computed by dividing the 5-decimal Reference CPI for settlement by the security's Base Reference CPI at original dated date, and that quotient is independently rounded to five decimal places. Failing to enforce intermediate 5-decimal rounding routinely triggers DVP cash-matching breaks on institutional block tickets.

Secondary-market quotation and settlement separate real valuation from nominal cash invoicing. Dealers quote a linker's clean price P_real_clean and real yield in constant-purchasing-power space, and compute real accrued interest AI_real across the coupon period via standard Act/Act ICMA day counts. To generate the wire-transfer DVP settlement amount, both real clean value and real accrued interest multiply by the settlement date's 5-decimal Index Ratio: Nominal Clean Proceeds = Par_real × (P_real_clean / 100) × IR_settle, and Nominal Accrued = AI_real × IR_settle. Consequently, daily mark-to-market P&L reflects both real-yield duration moves and daily deterministic Index Ratio carry.

Deflation behavior distinguishes coupon payments from final principal redemption across sovereign jurisdictions. During periods of negative month-over-month CPI prints, the Index Ratio declines and interim semi-annual or annual nominal coupons scale downward without a floor—even below original real par if cumulative deflation drives the Index Ratio below 1.00000. At final maturity, however, US TIPS, Eurozone sovereign linkers, and JGBi embed a par deflation floor paying max(Par_real, Par_real × IR_maturity), whereas UK Index-Linked Gilts lack a maturity principal floor. Reopened issues with elevated season-adjusted Index Ratios carry proportionally less embedded deflation-option value than newly minted par-indexed benchmarks.

## Key Institutional Formula

```text
Ref CPI(M, 1) = CPI_{M−3} | Ref CPI(M, d) = round_5( Ref CPI(M, 1) + ((d − 1) / D_M) × [Ref CPI(M+1, 1) − Ref CPI(M, 1)] ) | IR_settle = round_5( Ref CPI_settle / Ref CPI_base ) | AI_real = Par_real × (c_real / f) × (d_acc / d_period) | Nominal Invoice = [ Par_real × (P_real_clean / 100) + AI_real ] × IR_settle | Maturity Redemption = Par_real × max(1, IR_maturity)
```

## Worked Desk Example

Desk Scenario: Compute the exact USD DVP settlement invoice for $25,000,000 original real par of a 1.750% US TIPS (semi-annual coupons on 15 January and 15 July, Base Reference CPI = 307.50000) traded at a real clean price of 98.40000 for settlement on Thursday, 22 October 2026. Official non-seasonally adjusted CPI-U prints are CPI_July_2026 = 323.640 and CPI_August_2026 = 324.260.
1. Daily Reference CPI for 22 October 2026 (D_Oct = 31 days, d − 1 = 21):
   Ref CPI(1 Oct 2026) = CPI_July_2026 = 323.64000; Ref CPI(1 Nov 2026) = CPI_August_2026 = 324.26000.
   Ref CPI(22 Oct 2026) = 323.64000 + (21 / 31) × (324.26000 − 323.64000) = 323.64000 + (21 / 31) × 0.62000 = 323.64000 + 0.42000 = 324.06000.
2. Settlement Index Ratio (rounded to 5 decimal places):
   IR_settle = round_5(324.06000 / 307.50000) = round_5(1.05385366...) = 1.05385.
   Inflation-Adjusted Principal = $25,000,000 × 1.05385 = $26,346,250.00.
3. Nominal Clean Principal Proceeds:
   $25,000,000 × 0.9840000 × 1.05385 = $24,600,000.00 × 1.05385 = $25,924,710.00.
4. Real vs. Nominal Accrued Interest (15 July 2026 to 22 October 2026 inside 15 Jul 2026–15 Jan 2027):
   Coupon period days = 16 + 31 + 30 + 31 + 30 + 31 + 15 = 184 days. Elapsed days = 16 (Jul) + 31 (Aug) + 30 (Sep) + 22 (Oct) = 99 days.
   Unrounded Real Accrued = $25,000,000 × (0.0175 / 2) × (99 / 184) = $117,697.01087 ($117,697.01 real).
   Nominal Accrued Interest = $117,697.01087 × 1.05385 = $124,034.99.
5. Total Nominal DVP Settlement Invoice: $25,924,710.00 + $124,034.99 = $26,048,744.99.

## Mastery Check

**Q:** A Eurozone inflation-linked sovereign bond (3-month lag Canadian-model convention, 5-decimal rounding) settles on Thursday, 16 April 2026. If unrevised Eurozone HICP ex-tobacco is 125.40 for January 2026 and 126.00 for February 2026, and the bond's Base Reference Index is 120.00000, what are the exact settlement Reference Index and Index Ratio?

- **A.** Ref Index 125.72000; Index Ratio 1.04767
- **B.** Ref Index 125.69032; Index Ratio 1.04742
- **C.** Ref Index 125.70000; Index Ratio 1.04750
- **D.** Ref Index 125.68000; Index Ratio 1.04733

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** Ref Index 125.70000; Index Ratio 1.04750

Under the 3-month lag rule, Ref Index(1 April 2026) = HICP_Jan_2026 = 125.40000 and Ref Index(1 May 2026) = HICP_Feb_2026 = 126.00000. April has D_Apr = 30 calendar days, and for d = 16 April the interpolation numerator is (d − 1) = 15. Thus Ref Index(16 April 2026) = 125.40000 + (15 / 30) × (126.00000 − 125.40000) = 125.40000 + 0.30000 = 125.70000. Dividing by the Base Reference Index of 120.00000 gives Index Ratio = 125.70000 / 120.00000 = 1.04750 (1.04767 uses d/30 instead of (d−1)/30, and 1.04742 uses 31 days instead of 30).

</details>
