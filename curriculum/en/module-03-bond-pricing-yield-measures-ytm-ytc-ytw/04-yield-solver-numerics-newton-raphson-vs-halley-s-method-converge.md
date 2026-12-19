# Yield Solver Numerics: Newton-Raphson vs. Halley's Method Convergence & Distressed/Deep-Discount Edge Cases

**Module 03:** Bond Pricing & Yield Measures (YTM, YTC, YTW)  
**Level:** Desk Quant · **Estimated Time:** 18 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Compares quadratic Newton-Raphson and cubic Halley root-finding algorithms for yield-to-maturity extraction, addressing convexity curvature traps and distressed deep-discount divergence.

---

Extracting Yield-to-Maturity (YTM) from a dirty market price P_dirty requires solving the non-linear polynomial equation f(y) = P_model(y) - P_dirty = 0, which lacks a closed-form analytical inverse for bonds with three or more remaining cash flows. Institutional pricing libraries standardize on iterative gradient solvers where the objective residual is driven below a machine tolerance threshold, typically 1e-10 in yield terms (0.000001 bps). Because real-time electronic market-making engines re-solve yields across tens of thousands of CUSIPs per tick, minimizing solver iterations while guaranteeing global convergence across par, high-premium, and defaulted/distressed price regimes is a foundational quantitative engineering requirement.

The workhorse algorithm is Newton-Raphson (NR), which linearizes the price-yield function at iteration k using its first derivative f'(y_k) = dP/dy, which equals negative dollar duration (-D_dollar). While NR exhibits local quadratic convergence—roughly doubling accurate significant digits per step near the root—it ignores positive bond convexity. When initialized far to the left of the true yield (e.g., seeding y_0 = 5% for a distressed bond trading at 22 cents on the dollar whose true yield exceeds 45%), the steep tangent line at y_0 overshoots violently into extreme positive yield territory, where f'(y) flattens asymptotically toward zero and subsequent steps can diverge or oscillate.

Halley's Method resolves convexity-induced overshoot by incorporating the second derivative f''(y_k) = d²P/dy² (dollar convexity) via a Padé-type rational approximation of the Taylor series. By adjusting the denominator with a curvature correction factor, Halley's update step bends along the hyperbolic price-yield curve rather than projecting along a straight tangent. This achieves cubic convergence (tripling accurate digits per step) and typically reaches 1e-12 precision in 2 to 3 iterations even on ultra-long 50-year ultra-convex strips or deep-discount distressed credits, at the modest computational cost of accumulating t*(t+1/m) weights during the cash-flow loop alongside duration weights.

Edge cases emerge in distressed credit and odd-cash-flow structures. First, as y approaches -m (e.g., -200% for semi-annual compounding where 1 + y/2 approaches 0), discount factors blow up toward a vertical pole singularity; an unguarded NR step that crosses y <= -m triggers complex roots or division-by-zero exceptions. Second, restructured bonds with negative cash flows (such as capital call features or step-down clawbacks) violate Descartes' Rule of Signs, creating multiple real internal rates of return. Production engines therefore wrap Halley's method inside a safeguarded Brent-Dekker bracket [y_min, y_max], falling back to bisection whenever a proposed step exits the valid monotonic domain.

Initialization heuristics further eliminate wasted cycles before the first derivative loop executes. Rather than hard-coding a static seed like y_0 = 0.05, institutional solvers compute an explicit current-yield plus pull-to-par approximation—such as y_0 = [C + (100 - P_clean)/T] / [(100 + P_clean)/2]—or for deep-discount bonds (P_dirty < 40), a zero-coupon log-approximation blended with coupon recovery value. Combined with fused single-pass accumulation of P(y), P'(y), and P''(y) via Horner's polynomial scheme on the discount factor v = (1 + y/m)^(-1), safeguarded Halley solvers achieve deterministic sub-microsecond execution across all fixed-income asset classes.

## Key Institutional Formula

```text
f(y) = Σ_{i=1..N} CF_i · (1 + y/m)^(-m·t_i) - P_dirty = 0  |  Newton: y_{k+1} = y_k - f(y_k)/f'(y_k)  |  Halley: y_{k+1} = y_k - [2·f(y_k)·f'(y_k)] / [2·(f'(y_k))² - f(y_k)·f''(y_k)]
```

## Worked Desk Example

Consider a distressed 2-year annual-pay corporate bond (m = 1, Par = 100, Coupon C = 6.00) trading at a dirty price P_dirty = 50.00 on a coupon date (t_1 = 1, t_2 = 2). Exact root check at y = 50% (0.50): P(0.50) = 6/(1.50) + 106/(1.50)² = 4.00 + 106/2.25 = 4.00 + 47.111111 = 51.111111. Let us run 1 step from seed y_0 = 0.50 for both solvers. At y_0 = 0.50: f(0.50) = 51.111111 - 50.00 = +1.111111. First derivative f'(y) = -6/(1+y)² - 2·106/(1+y)³; at y_0 = 0.50, f'(0.50) = -6/2.25 - 212/3.375 = -2.666667 - 62.814815 = -65.481481. Second derivative f''(y) = +12/(1+y)³ + 6·106/(1+y)⁴; at y_0 = 0.50, f''(0.50) = 12/3.375 + 636/5.0625 = 3.555556 + 125.629630 = +129.185185. Newton-Raphson Step 1: y_1_NR = 0.50 - (1.111111 / -65.481481) = 0.50 + 0.01696833 = 0.51696833 (51.696833%). Halley Step 1: Numerator = 2 · (1.111111) · (-65.481481) = -145.514403; Denominator = 2 · (-65.481481)² - (1.111111) · (129.185185) = 8575.648834 - 143.539095 = 8432.109739; y_1_Halley = 0.50 - (-145.514403 / 8432.109739) = 0.50 + 0.01725718 = 0.51725718 (51.725718%). Evaluating exact price at y_true = 0.51726192 gives P = 6/1.51726192 + 106/(1.51726192)² = 3.954492 + 46.045508 = 50.000000. After just one step, NR error is 2.94 bps (0.029359%), whereas Halley error is 0.05 bps (0.000474%)—more than 60x closer on a $10,000,000 notional trade where 2.94 bps equals $1,879.50 of pricing error.

## Mastery Check

**Q:** A 2-year zero-coupon bond (Par = 100, annual compounding m = 1) trades at P_dirty = 64.00 (exact YTM = 25.00%). Initialized at seed y_0 = 0.00 (0%), what yield y_1 does a single iteration of Halley's Method produce compared to Newton-Raphson?

- **A.** Newton-Raphson gives y_1 = 18.00%; Halley's Method gives y_1 = 24.3243%
- **B.** Newton-Raphson gives y_1 = 18.00%; Halley's Method gives y_1 = 25.0000%
- **C.** Newton-Raphson gives y_1 = 22.50%; Halley's Method gives y_1 = 24.8521%
- **D.** Newton-Raphson gives y_1 = 36.00%; Halley's Method gives y_1 = 24.3243%

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** Newton-Raphson gives y_1 = 18.00%; Halley's Method gives y_1 = 24.3243%

For a 2-year annual-compounding zero-coupon bond, P(y) = 100·(1+y)^(-2). At y_0 = 0: f(0) = 100 - 64 = 36; f'(0) = -200·(1)^(-3) = -200; f''(0) = +600·(1)^(-4) = 600. Newton-Raphson gives y_1 = 0 - 36/(-200) = +0.1800 (18.00%), undershooting by 700 bps due to neglected convexity. Halley's Method gives y_1 = 0 - [2·(36)·(-200)] / [2·(-200)² - (36)·(600)] = -[-14,400] / [80,000 - 21,600] = 14,400 / 58,400 = 18 / 74 = 0.24324324 (24.3243%), reducing first-step error from 700 bps to 67.57 bps.

</details>
