# Parametric & Spline Yield Curve Fitting: Nelson-Siegel-Svensson (NSS) vs. Penalized Cubic Splines

**Module 05:** Sovereign Yield Curves & Curve Geometry  
**Level:** Desk Quant · **Estimated Time:** 18 min · **Interactive Lab:** [Bondy `GC`](https://bondy.aulenor.com/app/)

> Compare parsimonious macroeconomic Nelson-Siegel-Svensson parameterizations against roughness-penalized cubic B-splines for zero-coupon curve extraction, forward-rate stability, and relative-value rich/cheap bond screening.

---

Extracting a continuous discount function P(0, τ) from discrete, coupon-bearing sovereign bonds requires resolving an inherent bias-variance trade-off between pricing accuracy and forward-rate smoothness. Exact interpolation schemes that force zero pricing errors across noisy off-the-run issues inevitably induce severe oscillations in the instantaneous forward curve f(τ) = -∂ln P(0, τ)/∂τ, because numerical differentiation amplifies local liquidity premia, repo specials, and coupon-tax effects. Institutional G10 desks therefore segregate curve construction by mandate: central banks and macro strategists favor low-dimensional parametric forms for horizon forecasting, whereas market-making and relative-value desks deploy penalized splines calibrated directly in clean-price space with inverse-duration weights.

The Nelson-Siegel-Svensson (NSS) six-parameter specification models the continuously compounded zero rate z(τ) via four economically interpretable basis loadings governed by two decay constants, λ₁ and λ₂. Here β₀ represents the asymptotic long-end rate as τ approaches infinity, while β₀ + β₁ defines the instantaneous short rate r(0), making -β₁ the total curve slope. The hump loadings on β₂ and β₃ start at zero, peak at τ = λ₁ and τ = λ₂ respectively, and decay back to zero at ultra-long maturities. Adding the Svensson second hump resolves the classic single-hump inability to fit simultaneous front-end policy kinks and 15-to-30-year pension convexity troughs.

Despite its intuitive macro decomposition, NSS optimization suffers from severe collinearity and non-convex local minima whenever λ₁ approaches λ₂. In that regime, the Jacobian matrix of basis loadings becomes nearly rank-deficient, allowing β₂ and β₃ to explode into large offsetting values of opposite sign with negligible change in fitted bond prices—a pathology known on quantitative desks as parameter blow-up. Production implementations mitigate this instability by enforcing separation constraints (such as λ₂ ≥ 2·λ₁), imposing ridge priors on (β₂, β₃), or running a coarse two-dimensional grid search over (λ₁, λ₂) while solving the inner duration-weighted linear least-squares problem analytically.

Penalized cubic splines—formalized in fixed income by Fisher-Nychka-Zervos and Waggoner's variable-roughness penalty—replace global functional stiffness with piecewise cubic B-splines joined at interior knot tenors with continuous first and second derivatives. Rather than fitting zero rates directly, the desk minimizes duration-weighted squared price residuals ∑ wᵢ·(Pᵢ - P̂ᵢ)² plus a smoothness penalty μ(τ)·[f''(τ)]² integrated across maturity, where weights wᵢ ≈ 1/DV01ᵢ² convert dollar price errors into approximate yield-equivalent residuals. Waggoner's maturity-dependent stiffness μ(τ) applies light smoothing at the liquid front end to capture central-bank meeting steps, while enforcing heavy smoothing past ten years to suppress spurious forward-rate waves.

Choosing between NSS and penalized splines directly governs how a desk identifies rich/cheap bond dislocations. Because NSS imposes rigid global geometry across only six degrees of freedom, it intentionally underfits localized micro-structural distortions—making its yield residuals ideal for flagging broad sector richness, such as an on-the-run 5-year special trading 4 bps through surrounding off-the-runs, though dangerous when structural Butterfly kinks are misclassified as mean-reverting alpha. Conversely, a tightly knotted penalized spline absorbs sector curvature and isolates idiosyncratic cusip-level dislocations against adjacent neighbors, serving as the industry-standard benchmark for automated sovereign bond RV screening and collateral Basket valuation.

## Key Institutional Formula

```text
NSS Zero Rate: z(τ) = β₀ + β₁·[(1 - e^(-τ/λ₁))/(τ/λ₁)] + β₂·[(1 - e^(-τ/λ₁))/(τ/λ₁) - e^(-τ/λ₁)] + β₃·[(1 - e^(-τ/λ₂))/(τ/λ₂) - e^(-τ/λ₂)]  |  Penalized Spline Objective: min_θ ∑ᵢ (1/DV01ᵢ²)·[Pᵢ - P̂ᵢ(θ)]² + ∫₀ᵀ μ(τ)·[f''(τ; θ)]² dτ
```

## Worked Desk Example

A G10 RV desk fits an NSS zero curve with parameters β₀ = 450.00 bps (4.50%), β₁ = -100.00 bps (-1.00%), β₂ = +200.00 bps (+2.00%), β₃ = -150.00 bps (-1.50%), λ₁ = 2.00 yr, and λ₂ = 1.00 yr. Evaluate the model 2.00-year zero rate z(2.0) and quantify the convergence P&L on an off-the-run 2Y strip trading at 3.9859% (398.5866 bps) on $100,000,000 par (DV01 = $18,500/bp). Step 1 (Factor loadings at τ = 2.00): x₁ = τ/λ₁ = 2.00/2.00 = 1.00, with e^(-1) = 0.36787944. Loading L₁(2) = (1 - 0.36787944)/1.00 = 0.63212056; Loading L₂(2) = 0.63212056 - 0.36787944 = 0.26424112. Step 2 (Second hump loading): x₂ = τ/λ₂ = 2.00/1.00 = 2.00, with e^(-2) = 0.13533528. Loading L₃(2) = (1 - 0.13533528)/2.00 - 0.13533528 = 0.43233236 - 0.13533528 = 0.29699708. Step 3 (Fitted zero yield): z(2.0) = 450.00 + (-100.00)(0.63212056) + (200.00)(0.26424112) + (-150.00)(0.29699708) = 450.00 - 63.212056 + 52.848224 - 44.549562 = 395.086606 bps (3.9509%). Step 4 (RV residual & dollar capture): Market yield minus model yield = 398.5866 - 395.0866 = +3.50 bps cheap. Full convergence to the NSS curve on $100M par generates 3.50 bps × $18,500/bp = $64,750.

## Mastery Check

**Q:** An institutional desk calibrates a Svensson curve with β₀ = 4.50%, β₁ = -1.00%, β₂ = +2.00%, β₃ = 0.00%, and λ₁ = 2.00 years. Taking e^(-1) = 0.3679, what are the instantaneous short rate r(0) and the fitted 2.00-year zero rate z(2.00)?

- **A.** r(0) = 4.5000% and z(2.00) = 4.1321%
- **B.** r(0) = 3.5000% and z(2.00) = 4.3963%
- **C.** r(0) = 3.5000% and z(2.00) = 3.8679%
- **D.** r(0) = 5.5000% and z(2.00) = 4.3963%

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** r(0) = 3.5000% and z(2.00) = 4.3963%

As τ → 0, the slope loading L₁(τ) → 1 while hump loadings L₂(τ) → 0 and L₃(τ) → 0, yielding r(0) = β₀ + β₁ = 4.50% - 1.00% = 3.5000%. At τ = 2.00 with λ₁ = 2.00 (τ/λ₁ = 1.00 and e^(-1) = 0.3679), L₁(2) = (1 - 0.3679)/1 = 0.6321 and L₂(2) = 0.6321 - 0.3679 = 0.2642. Substituting into z(2.00) gives 4.5000% + (-1.0000%)(0.6321) + (2.0000%)(0.2642) + 0 = 4.5000% - 0.6321% + 0.5284% = 4.3963%.

</details>
