# Solving YTM Numerically: Newton-Raphson & Bond Equivalent Yield

**Module 03:** Bond Pricing & Yield Measures (YTM, YTC, YTW)  
**Level:** Core Math · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Why YTM has no closed-form algebraic formula and how Bondy solves it to 1e-10 precision.

---

For any bond with more than 2 periods, solving P(y) = P_dirty for y is a high-degree polynomial root problem with no general closed-form solution. Institutional engines use Newton-Raphson iteration guarded by bisection bracketing.

Each iteration updates y_{n+1} = y_n − (P(y_n) − P_target) / P'(y_n), where P'(y) is the exact analytical derivative (related to dollar duration). Convergence to 10⁻¹⁰ accuracy takes only 4–6 iterations.

When comparing an annual-pay German Bund (f = 1) to a semi-annual US Treasury (f = 2), always convert to a common compounding basis (Bond Equivalent Yield or Effective Annual Rate).

## Key Institutional Formula

```text
EAR = (1 + YTM_semi / 2)² − 1  |  BEY = 2 × [(1 + YTM_annual)^(1/2) − 1]
```

## Worked Desk Example

A 4.50% semi-annual US Treasury has an Effective Annual Rate of (1 + 0.0225)² − 1 = 4.5506%. An annual Bund yielding 4.5506% has an identical semi-annual BEY of 4.50%.

## Mastery Check

**Q:** Which has a higher Effective Annual Rate (EAR): a 6.00% annual-pay bond or a 6.00% semi-annual-pay bond?

- **A.** The 6.00% annual-pay bond
- **B.** The 6.00% semi-annual-pay bond (6.09% EAR)
- **C.** They are identical
- **D.** Depends on day-count only

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** The 6.00% semi-annual-pay bond (6.09% EAR)

Semi-annual compounding at 3% twice per year yields (1.03)² − 1 = 6.09% EAR > 6.00%.

</details>
