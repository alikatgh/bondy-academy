# Inflation-Linked Bonds (TIPS, Bundei, UK Linkers) & Breakeven Inflation

**Module 09:** Specialized & Embedded-Option Fixed Income  
**Level:** Core Math · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `SECF`](https://bondy.aulenor.com/app/)

> Real yields, CPI index ratios, deflation floors, and 10Y breakeven inflation.

---

Treasury Inflation-Protected Securities (TIPS) quote in REAL yields. Their principal scales daily with an index ratio tied to CPI (with a 3-month lag), so both coupon cashflows and final principal grow with realized inflation — while a deflation floor guarantees at least 100% of original par at maturity.

Breakeven Inflation = Nominal Treasury Yield − TIPS Real Yield. If actual realized CPI averages higher than the breakeven rate over the bond's life, TIPS outperform nominal Treasuries.

Because TIPS coupons are smaller than nominal coupons, TIPS typically carry slightly longer real duration than identical-maturity nominals.

## Key Institutional Formula

```text
10Y Breakeven Inflation = Nominal 10Y UST Yield − 10Y TIPS Real Yield
```

## Worked Desk Example

Nominal 10Y UST = 4.46%, 10Y TIPS Real Yield = 2.12% ⇒ 10Y Breakeven Inflation = 2.34%.

## Mastery Check

**Q:** If 10Y Nominal UST yields 4.50% and 10Y TIPS yields 2.10% real, when will TIPS outperform nominal Treasuries over 10 years?

- **A.** If realized CPI averages above 2.40%
- **B.** If realized CPI averages below 2.40%
- **C.** Only if inflation is negative
- **D.** Always, regardless of CPI

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** If realized CPI averages above 2.40%

Breakeven inflation is 4.50% − 2.10% = 2.40%; realized inflation above 2.40% makes TIPS outperform.

</details>
