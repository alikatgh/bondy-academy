# Exact Discounted Cashflow Pricing & The Price-Yield Inverse Law

**Module 03:** Bond Pricing & Yield Measures (YTM, YTC, YTW)  
**Level:** Core Math · **Estimated Time:** 9 min · **Interactive Lab:** [Bondy `CALC`](https://bondy.aulenor.com/app/)

> Discounting every scheduled coupon and principal flow at periodic yield y/f.

---

The fair Dirty Price of an option-free bond equals the present value of every remaining coupon and final principal payment discounted at the periodic Yield to Maturity (y/f) over exact fractional periods t_i.

Because cashflows are fixed in the numerator while yield sits in the denominator, bond prices move strictly inversely to yields. A bond trading below par (discount) has YTM > Coupon; above par (premium) has YTM < Coupon; at par has YTM = Coupon.

Crucially, the price-yield relationship is curved (convex), not linear: price gains when yields fall exceed price losses for an equal basis-point rise in yields.

## Key Institutional Formula

```text
P_dirty = Σ [ CF_i / (1 + y / f)^(f · t_i) ]  for i = 1..N
```

## Worked Desk Example

2-year 5% semi-annual bond priced at 6% YTM (3% per period): PV = 25/1.03 + 25/1.03² + 25/1.03³ + 1025/1.03⁴ = $981.41 (98.141% of par).

## Mastery Check

**Q:** A 4.00% coupon bond trades at a clean price of 95.50% of par. What must be true of its YTM?

- **A.** YTM < 4.00%
- **B.** YTM = 4.00%
- **C.** YTM > 4.00%
- **D.** Cannot be determined

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** YTM > 4.00%

A discount bond (price < 100) delivers capital appreciation to par at maturity in addition to its 4% coupon, so YTM > 4.00%.

</details>
