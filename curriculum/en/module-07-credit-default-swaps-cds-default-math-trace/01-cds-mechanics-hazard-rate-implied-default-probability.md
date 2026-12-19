# CDS Mechanics, Hazard Rate (λ) & Implied Default Probability

**Module 07:** Credit Default Swaps (CDS), Default Math & TRACE  
**Level:** Desk Quant · **Estimated Time:** 9 min · **Interactive Lab:** [Bondy `CDS`](https://bondy.aulenor.com/app/)

> Extracting market-implied cumulative default probabilities from CDS spreads.

---

A Credit Default Swap (CDS) is an OTC insurance contract where the protection buyer pays a running quarterly spread (standardized at 100 bps for IG or 500 bps for HY, plus upfront points) and receives (100% − Recovery) if the reference entity suffers a credit event.

Under the standard reduced-form credit triangle, the annual hazard rate (instantaneous default intensity λ) approximates Spread / (1 − Recovery). Standard corporate recovery assumption is R = 40% (Loss Given Default = 60%).

Cumulative T-year survival probability is S(T) = exp(−λ · T), and cumulative T-year implied default probability is PD(T) = 1 − exp(−λ · T).

## Key Institutional Formula

```text
λ ≈ s / (1 − R)  |  Cumulative PD(T) = 1 − exp(−λ · T)
```

## Worked Desk Example

5Y CDS = 100 bps (0.01), Recovery R = 40%: λ = 0.01 / 0.60 = 1.667%/yr. 5-year cumulative PD = 1 − exp(−0.01667 × 5) = 8.00%.

## Mastery Check

**Q:** An issuer's 5Y CDS trades at 120 bps with a 40% assumed recovery rate. What is its approximate annual hazard rate λ?

- **A.** 1.20%
- **B.** 2.00%
- **C.** 3.00%
- **D.** 0.48%

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** 2.00%

λ = 0.0120 / (1 − 0.40) = 0.0120 / 0.60 = 2.00% per year.

</details>
