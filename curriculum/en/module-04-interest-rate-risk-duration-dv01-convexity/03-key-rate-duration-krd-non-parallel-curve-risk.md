# Key-Rate Duration (KRD) & Non-Parallel Curve Risk

**Module 04:** Interest Rate Risk: Duration, DV01 & Convexity  
**Level:** Desk Quant · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `RISK`](https://bondy.aulenor.com/app/)

> Decomposing portfolio DV01 into 2Y, 5Y, 10Y, 20Y, and 30Y curve buckets.

---

Parallel shifts rarely happen in real markets. Central bank hikes move the 2Y front end violently while 30Y long-end yields anchor to long-run inflation expectations.

Key-Rate Duration (KRD) shocks one benchmark tenor (e.g., 2Y, 5Y, 10Y, 20Y, or 30Y) while holding all other tenors fixed, revealing exactly where your portfolio's interest-rate sensitivity sits along the curve.

The sum of a portfolio's key-rate DV01s equals its total effective DV01. Two portfolios with identical 7-year duration (a 7Y bullet vs. a 2Y/30Y barbell) behave dramatically differently in a 2s10s bear steepener.

## Key Institutional Formula

```text
Σ KRD_tenor = Effective Duration  |  ΔP ≈ −Σ (KR_DV01_k × Δy_k)
```

## Worked Desk Example

Barbell with $400/bp at 2Y and $400/bp at 30Y vs. Bullet with $800/bp at 10Y: in a Bull Steepener (2Y −30bp, 10Y −10bp, 30Y +5bp), Barbell earns +$10,000 while Bullet earns +$8,000.

## Mastery Check

**Q:** Which risk metric exposes whether a 7-year duration book is concentrated in a 7Y bullet vs. a 2Y/30Y barbell?

- **A.** Current Yield
- **B.** Macaulay Duration
- **C.** Key-Rate DV01 (KRD)
- **D.** Accrued Interest

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** Key-Rate DV01 (KRD)

Key-Rate DV01 maps sensitivity into distinct maturity buckets (2Y, 5Y, 10Y, 20Y, 30Y), revealing barbell vs. bullet exposure.

</details>
