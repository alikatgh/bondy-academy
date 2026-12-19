# Par, Spot (Zero-Coupon) & Forward Curves

**Module 05:** Sovereign Yield Curves & Curve Geometry  
**Level:** Desk Quant · **Estimated Time:** 9 min · **Interactive Lab:** [Bondy `GC`](https://bondy.aulenor.com/app/)

> Bootstrapping arbitrage-free zero rates and implied forward rates.

---

Three distinct curves describe the same sovereign market: the Par Curve (YTMs of coupon bonds trading at 100), the Spot/Zero Curve (discount rates for single cashflows at each maturity), and the Forward Curve (future borrowing rates implied today by no-arbitrage).

Bootstrapping extracts spot rates iteratively from short to long maturities: knowing the 6M and 1Y zero rates lets you solve algebraically for the 1.5Y zero rate from the 1.5Y par coupon bond.

When the yield curve is upward-sloping, Spot rates lie ABOVE Par rates, and Forward rates lie ABOVE Spot rates.

## Key Institutional Formula

```text
(1 + s_2)² = (1 + s_1) × (1 + f_{1,1})  ⇒  f_{1,1} = (1 + s_2)² / (1 + s_1) − 1
```

## Worked Desk Example

If 1Y spot s_1 = 4.00% and 2Y spot s_2 = 4.50%, the implied 1Y forward rate 1 year from now is (1.045² / 1.040) − 1 = 5.002%.

## Mastery Check

**Q:** On a normal upward-sloping sovereign curve, what is the ordering of Par, Spot, and Forward rates at the 10Y point?

- **A.** Par > Spot > Forward
- **B.** Forward > Spot > Par
- **C.** Spot > Par > Forward
- **D.** All three are always equal

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** Forward > Spot > Par

When yields rise with maturity, marginal forward rates pull spot rates above par coupon yields: Forward > Spot > Par.

</details>
