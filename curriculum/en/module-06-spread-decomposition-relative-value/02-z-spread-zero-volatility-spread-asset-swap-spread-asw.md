# Z-Spread (Zero-Volatility Spread) & Asset Swap Spread (ASW)

**Module 06:** Spread Decomposition & Relative Value  
**Level:** Desk Quant · **Estimated Time:** 9 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Term-structure-consistent discounting and synthetic floating-rate asset swaps.

---

Z-Spread is the constant spread z added to EVERY point on the sovereign/swap zero-coupon spot curve such that the discounted present value of all bond cashflows exactly equals the bond's Dirty Price.

When the yield curve is steep or the bond amortizes (MBS/ABS/sinkers), Z-Spread is far more accurate than G-Spread because early coupons are discounted at short spot rates rather than the long-maturity yield.

Asset Swap Spread (ASW) represents the floating spread over SOFR/€STR an investor receives by buying the fixed-rate bond and entering a par asset swap paying the bond's fixed coupons.

## Key Institutional Formula

```text
P_dirty = Σ [ CF_i / (1 + (s(t_i) + Z) / f)^(f · t_i) ]
```

## Worked Desk Example

On a steep curve, a high-coupon corporate bond has earlier weighted cashflows discounted at lower front-end spot rates, so its Z-Spread (+63 bps) exceeds its G-Spread (+57 bps).

## Mastery Check

**Q:** Why is Z-Spread preferred over G-Spread when pricing amortizing bonds or bonds on a steeply sloped curve?

- **A.** Z-Spread ignores accrued interest
- **B.** Z-Spread discounts every individual cashflow along the full spot curve
- **C.** Z-Spread removes embedded call options
- **D.** Z-Spread only uses the 10Y benchmark

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** Z-Spread discounts every individual cashflow along the full spot curve

Z-Spread shifts the entire zero-coupon curve uniformly so each cashflow reflects its true maturity discount rate.

</details>
