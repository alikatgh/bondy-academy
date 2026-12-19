# 2s5s10s Butterfly Construction: DV01-Neutral, Regression-Weighted & PCA-Weighted Curvature Trades

**Module 05:** Sovereign Yield Curves & Curve Geometry  
**Level:** Portfolio · **Estimated Time:** 20 min · **Interactive Lab:** [Bondy `RISK`](https://bondy.aulenor.com/app/)

> Construct institutional 2s5s10s curvature trades across 50:50 DV01-neutral, OLS beta-weighted, and Principal Component Analysis (PC1/PC2-neutral) weighting schemes to isolate pure PC3 butterfly risk.

---

A 2s5s10s butterfly combines a position in the 5-year 'belly' against opposite positions in the 2-year and 10-year 'wings'—conventionally quoted in yield space as Fly = 2·y₅ - y₂ - y₁₀, which equals the spread difference (y₅ - y₂) - (y₁₀ - y₅). Buying the belly (long 5Y cash/receiving 5Y swap, short 2Y and 10Y wings) profits when the 5-year sector richens relative to the wings, causing 2·y₅ - y₂ - y₁₀ to fall. Unlike outright duration or 2s10s steepeners, institutional butterfly trades aim to strip out macro directional and curve-slope volatility to monetize supply auctions, Fed path convexity, or carry-and-rolldown.

The naive 50:50 DV01-neutral butterfly sets total wing dollar duration equal and opposite to the belly while splitting risk equally across wings: D₂ = -0.50·D₅ and D₁₀ = -0.50·D₅, where Dᵢ denotes signed dollar DV01 (+$ for long bond). Although strictly immune to a textbook parallel shift (Δy₂ = Δy₅ = Δy₁₀), a 50:50 fly carries substantial directional bias in real G10 markets. During central-bank tightening or easing cycles, front-end and belly yields exhibit systematically higher empirical yield volatility than the 10-year sector, causing a 50:50 long-belly fly to behave like a hidden bullish-duration and bull-steepener trade when rates rally.

Regression-weighted butterflies eliminate first-order directional or slope leakage by estimating rolling ordinary least squares (OLS) relationships on daily yield changes, typically over a 60-to-120-trading-day window. Desks either regress the 5s10s spread directly on 2s5s—Δ(y₁₀ - y₅) = α + β·Δ(y₅ - y₂) + ε—setting wing DV01 weights to w₂ = β/(1 + β) and w₁₀ = 1/(1 + β), or regress belly yield changes on both wings jointly while constraining total risk. Because empirical β is typically between 0.65 and 0.85, regression weighting shifts DV01 from the 10Y wing toward the 2Y wing, neutralizing directional bleed at the cost of regime-dependent hedge drift.

Principal Component Analysis (PCA) generalizes curve hedging by orthogonalizing the empirical covariance matrix Σ of daily yield changes across the entire term structure: Σ = V·Λ·Vᵀ. Across G10 sovereign and OIS curves, the first three eigenvectors reliably explain over 98% of yield variance: PC1 (Level, ~80–88%, positively loaded with gentle front-belly hump), PC2 (Slope, ~10–16%, negative front-end vs. positive long-end loadings), and PC3 (Curvature, ~1–3%, negative wings vs. positive belly). Enforcing simultaneous orthogonality to PC1 and PC2 via two linear equations uniquely determines the wing DV01 vector (D₂, D₁₀) for any chosen belly exposure D₅, isolating pure PC3 exposure.

Notice that a PC1- and PC2-neutral butterfly does not necessarily sum to zero raw unweighted DV01 (D₂ + D₅ + D₁₀ ≠ 0), because raw DV01 neutrality assumes a flat [1, 1, 1] shift rather than the empirical PC1 eigenvector [v₂^(1), v₅^(1), v₁₀^(1)]. Furthermore, every butterfly carries positive or negative net convexity: shorting wings and buying the belly exhibits negative portfolio convexity because squared maturity (τ²) is convex across tenor (0.5·2² + 0.5·10² = 52 > 5² = 25). Desks must weigh a long-belly fly's attractive carry and roll-down against this structural short-gamma exposure during large macro yield shocks.

## Key Institutional Formula

```text
50:50 Fly: D₂ = -0.5·D₅, D₁₀ = -0.5·D₅  |  Regression Fly (Δ5s10s = β·Δ2s5s): D₂ = -[β/(1+β)]·D₅, D₁₀ = -[1/(1+β)]·D₅  |  PCA Level & Slope Neutrality: v₂^(1)·D₂ + v₅^(1)·D₅ + v₁₀^(1)·D₁₀ = 0  and  v₂^(2)·D₂ + v₅^(2)·D₅ + v₁₀^(2)·D₁₀ = 0
```

## Worked Desk Example

A G10 rates strategist structures a long-belly 2s5s10s US Treasury butterfly sized at D₅ = +$100,000/bp belly DV01. Cash bond DV01s per $1,000,000 par are: 2Y = $200/bp, 5Y = $400/bp, and 10Y = $800/bp (belly size = $100,000 / $400 = +$250.00M par long 5Y). Compare 50:50 DV01-neutral par notionals against a PCA-weighted fly given eigenvectors v^(1) = [1.20, 1.00, 0.80] (Level) and v^(2) = [-0.50, -0.04, +0.50] (Slope) for (2Y, 5Y, 10Y). Step 1 (50:50 DV01-Neutral): D₂ = -$50,000/bp (-$50,000 / $200 = -$250.00M par short 2Y) and D₁₀ = -$50,000/bp (-$50,000 / $800 = -$62.50M par short 10Y). Step 2 (PCA System Setup): PC1 neutrality requires 1.20·D₂ + 1.00·(100,000) + 0.80·D₁₀ = 0 => 1.20·D₂ + 0.80·D₁₀ = -100,000. PC2 neutrality requires -0.50·D₂ - 0.04·(100,000) + 0.50·D₁₀ = 0 => -0.50·D₂ + 0.50·D₁₀ = +4,000 => D₁₀ = D₂ + 8,000. Step 3 (Solve exact wing DV01s): Substitute D₁₀ into PC1: 1.20·D₂ + 0.80·(D₂ + 8,000) = -100,000 => 2.00·D₂ + 6,400 = -100,000 => D₂ = -$53,200/bp, and D₁₀ = -$53,200 + 8,000 = -$45,200/bp. Verification: PC1 = 1.20(-53,200) + 100,000 + 0.80(-45,200) = -63,840 + 100,000 - 36,160 = $0; PC2 = -0.50(-53,200) - 4,000 + 0.50(-45,200) = 26,600 - 4,000 - 22,600 = $0. Step 4 (PCA Par Notionals): Short 2Y = -$53,200 / $200 = -$266.00M par; Long 5Y = +$250.00M par; Short 10Y = -$45,200 / $800 = -$56.50M par (leaving +$1,600/bp net raw DV01 to offset front-end high PC1 beta).

## Mastery Check

**Q:** A rates desk puts on a long-belly 2s5s10s swap butterfly with belly DV01 D₅ = +$100,000/bp. Empirical PCA eigenvectors for (2Y, 5Y, 10Y) yield changes are PC1 = [1.10, 1.00, 0.90] and PC2 = [-0.50, -0.05, +0.50]. What exact wing DV01s (D₂, D₁₀) make the butterfly simultaneously PC1-neutral and PC2-neutral?

- **A.** D₂ = -$54,500/bp and D₁₀ = -$44,500/bp
- **B.** D₂ = -$50,000/bp and D₁₀ = -$50,000/bp
- **C.** D₂ = -$44,500/bp and D₁₀ = -$54,500/bp
- **D.** D₂ = -$55,000/bp and D₁₀ = -$45,000/bp

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** D₂ = -$54,500/bp and D₁₀ = -$44,500/bp

PC2 neutrality gives -0.50·D₂ - 0.05·(100,000) + 0.50·D₁₀ = 0, so 0.50·(D₁₀ - D₂) = 5,000, or D₁₀ = D₂ + 10,000. Substituting into PC1 neutrality: 1.10·D₂ + 1.00·(100,000) + 0.90·(D₂ + 10,000) = 0 => 2.00·D₂ + 109,000 = 0 => D₂ = -$54,500/bp, which gives D₁₀ = -$54,500 + 10,000 = -$44,500/bp. Checking both constraints: 1.10(-54,500) + 100,000 + 0.90(-44,500) = -59,950 + 100,000 - 40,050 = 0, and -0.50(-54,500) - 5,000 + 0.50(-44,500) = 27,250 - 5,000 - 22,250 = 0.

</details>
