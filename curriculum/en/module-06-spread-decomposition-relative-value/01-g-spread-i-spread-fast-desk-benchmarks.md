# G-Spread & I-Spread: Fast Desk Benchmarks

**Module 06:** Spread Decomposition & Relative Value  
**Level:** Core Math · **Estimated Time:** 7 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Measuring corporate excess yield over interpolated sovereign and swap curves.

---

G-Spread (Government Spread) subtracts the linearly interpolated sovereign yield at the exact maturity of a corporate bond from the bond's YTM. It is the universal quick yardstick for US corporate bonds.

I-Spread (Interpolated Swap Spread) subtracts the interpolated interest-rate swap rate (SOFR swap in USD, Euribor/€STR swap in EUR). European corporate desks primarily quote relative to swaps.

Limitation: both G-Spread and I-Spread compare a single scalar YTM against one point on the benchmark curve, ignoring the shape of the curve across intermediate coupon dates.

## Key Institutional Formula

```text
G-Spread (bps) = (YTM_bond − Interpolated Sovereign Yield) × 100
```

## Worked Desk Example

AAPL 4.30% 2033 (6.4y maturity) yields 4.88%. Interpolated 6.4y US Treasury curve = 4.31%. G-Spread = (4.88 − 4.31) × 100 = +57 bps.

## Mastery Check

**Q:** A 7-year corporate bond yields 5.15%. Interpolated 7Y UST is 4.35%. What is its G-Spread?

- **A.** +50 bps
- **B.** +80 bps
- **C.** +115 bps
- **D.** -80 bps

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** +80 bps

(5.15% − 4.35%) × 100 = +80 bps.

</details>
