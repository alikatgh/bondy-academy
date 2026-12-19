# Bond Ladders, Barbells & Bullets: Choosing Your Maturity Structure

**Module 10:** Portfolio Construction, Laddering & Risk Execution  
**Level:** Portfolio · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `LAD`](https://bondy.aulenor.com/app/)

> Balancing reinvestment risk, liquidity, and convexity across maturity buckets.

---

A Bond Ladder spaces equal maturities across consecutive years (e.g., 1Y–10Y). As each short rung matures, proceeds reinvest at the long end of the ladder — smoothing interest-rate timing risk and providing predictable annual liquidity.

A Barbell combines short-dated T-Bills/2Y notes with long-dated 20Y–30Y bonds. Barbells maximize positive convexity and outperform Bullets during curve flatteners or large volatility spikes, while Bullets (concentrated around 5Y–10Y) outperform during steepeners.

Use Bondy's [LAD] Ladder module to detect empty maturity gaps across multi-currency portfolios.

## Key Institutional Formula

```text
Portfolio Weighted ModDur = Σ (Weight_i × ModDur_i)  |  Portfolio DV01 = Σ DV01_i
```

## Worked Desk Example

Equal 5-rung ladder across 2Y, 4Y, 6Y, 8Y, 10Y yields ~5.4y average ModDur with 20% of principal naturally unlocking every 24 months.

## Mastery Check

**Q:** Which maturity structure maximizes positive convexity for a given target portfolio duration?

- **A.** Bullet
- **B.** Barbell
- **C.** Cash-only
- **D.** Single floating-rate note

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** Barbell

Because convexity grows roughly with maturity squared, combining short + very long bonds (Barbell) yields higher convexity than a same-duration Bullet.

</details>
