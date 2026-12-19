# Callable, Make-Whole & Convertible Bonds

**Module 09:** Specialized & Embedded-Option Fixed Income  
**Level:** Desk Quant · **Estimated Time:** 7 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Understanding call protection, make-whole premiums, and equity-linked convexity.

---

Standard corporate callable bonds include call protection (e.g., '10NC5' = 10-year maturity, non-callable for 5 years). By contrast, a 'Make-Whole Call' forces the issuer to pay the present value of all remaining cashflows discounted at Treasury + 15–25 bps — protecting investors from refinance loss.

Convertible bonds combine a straight corporate bond floor with an embedded equity call option, delivering asymmetric upside when the issuer's stock rallies while preserving bond principal protection on the downside.

Never confuse bond floor protection with zero risk: if an issuer's credit deteriorates sharply alongside its stock, both conversion value and straight-bond floor fall together.

## Key Institutional Formula

```text
Convertible Parity = (Stock Price × Conversion Ratio) / Par × 100
```

## Worked Desk Example

Convertible bond with conversion ratio 20 shares per $1,000 par when stock trades at $48: Parity = $960 (96% of par).

## Mastery Check

**Q:** What does the bond shorthand '10NC5' mean?

- **A.** 10% coupon, non-convertible for 5 years
- **B.** 10-year maturity, non-callable for the first 5 years
- **C.** 5-year maturity, callable 10 times
- **D.** 10-year maturity with 5% call premium

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** 10-year maturity, non-callable for the first 5 years

10NC5 stands for a 10-year maturity bond that is Non-Callable for the first 5 years.

</details>
