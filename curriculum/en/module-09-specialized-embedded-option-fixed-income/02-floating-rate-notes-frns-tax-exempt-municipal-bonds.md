# Floating-Rate Notes (FRNs) & Tax-Exempt Municipal Bonds

**Module 09:** Specialized & Embedded-Option Fixed Income  
**Level:** Core Math · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `SECF`](https://bondy.aulenor.com/app/)

> Near-zero rate duration on FRNs and Tax-Equivalent Yield (TEY) on US Munis.

---

Floating-Rate Notes reset their coupon every quarter (e.g., SOFR + 85 bps). Because coupons reset to market rates, FRN interest-rate duration is tiny (~0.1–0.25 years), though credit spread duration remains close to maturity.

US Municipal bonds pay interest exempt from federal income tax (and often state/local tax for in-state residents). Always evaluate munis on a Tax-Equivalent Yield (TEY) basis and inspect the Muni/Treasury yield ratio.

A Muni/UST ratio above 70–75% at the 10Y point historically signals compelling after-tax relative value for high-bracket USD investors.

## Key Institutional Formula

```text
Tax-Equivalent Yield (TEY) = Tax-Exempt Muni Yield / (1 − Marginal Tax Rate)
```

## Worked Desk Example

AAA 10Y Muni yielding 3.15% for an investor in the 40.8% combined federal + NIIT bracket: TEY = 3.15% / (1 − 0.408) = 5.32% vs. 4.46% UST (+86 bp after-tax edge!).

## Mastery Check

**Q:** An investor in the 37% marginal tax bracket buys a tax-exempt municipal bond yielding 3.15%. What is its Tax-Equivalent Yield?

- **A.** 3.15%
- **B.** 4.32%
- **C.** 5.00%
- **D.** 6.30%

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** 5.00%

TEY = 3.15% / (1 − 0.37) = 3.15% / 0.63 = 5.00%.

</details>
