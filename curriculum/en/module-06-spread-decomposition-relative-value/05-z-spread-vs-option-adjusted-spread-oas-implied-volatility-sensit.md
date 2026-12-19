# Z-Spread vs. Option-Adjusted Spread (OAS): Implied Volatility Sensitivity & Option Cost Decomposition

**Module 06:** Spread Decomposition & Relative Value  
**Level:** Desk Quant · **Estimated Time:** 19 min · **Interactive Lab:** [Bondy `CALC`](https://bondy.aulenor.com/app/)

> Distinguish static zero-volatility Z-spreads from stochastic lattice/Monte Carlo Option-Adjusted Spreads (OAS), quantify embedded option cost in basis points, and analyze OAS vega and negative convexity.

---

The Zero-Volatility Spread (Z-Spread) is the constant parallel shift Z added to every point on the risk-free zero-coupon benchmark curve z(tᵢ) that equates the discounted present value of a bond's promised static cash flows to its observed dirty market price. While vastly superior to a single maturity-matched benchmark I-spread or G-spread—particularly for amortizing structures, steep curves, or high-coupon bonds—the Z-Spread treats future cash flows as deterministic. Whenever a bond contains embedded contingent claims, such as an issuer call schedule, holder put option, sinking-fund delivery option, or mortgage borrower prepayment right, static discounting conflates pure credit/liquidity compensation with embedded option premium.

Option-Adjusted Spread (OAS) isolates pure credit and liquidity compensation by valuing path-dependent cash flows across an arbitrage-free stochastic interest-rate model—using short-rate lattices (Black-Derman-Toy, Hull-White, or Black-Karasinski) for Bermudan callable corporates and agencies, or multi-factor Monte Carlo simulations for path-dependent Agency MBS. Calibrated first to match the benchmark zero curve and swaption/caplet implied volatility surface, the tree evolves risk-neutral short rates r_{t,s} across time and states. Backward induction applies optimal exercise rules at each call or put node (e.g., V_callable = min(Call_Price, V_continuation)) while discounting state cash flows by (1 + r_{t,s} + OAS), solving iteratively for the unique OAS matching market dirty price.

The spread wedge Option Cost = Z-Spread - OAS measures the annualized yield give-up (or pickup) attributable strictly to embedded optionality. For a callable corporate bond or Agency MBS, the investor is short an interest-rate call (prepayment) option to the issuer/borrower; to compensate for upside price capping when rates rally, the static Z-Spread must exceed the true OAS, making Option Cost strictly positive (Z-Spread > OAS). Conversely, for a putable bond where the investor owns the right to put principal back at par if yields surge, the investor pays for protection through a lower static yield, making Z-Spread < OAS and Option Cost negative.

Holding the observed market price of a callable bond fixed, OAS exhibits pronounced negative vega (∂OAS/∂σ < 0) with respect to implied interest-rate volatility σ. When swaption implied volatility rises, the dispersion of future short-rate nodes widens, increasing the expected value of the issuer's embedded call option without symmetrical upside gain for the capped bondholder. Because the bond's cash market price hasn't changed while the embedded short call became more expensive, less residual yield remains to compensate for credit and liquidity—forcing the model-implied OAS downward and widening Option Cost (Z-Spread remains completely invariant to σ).

Valuation on an OAS lattice simultaneously produces Option-Adjusted Duration (OAD) and Option-Adjusted Convexity (OAC) by shifting the underlying benchmark curve up and down by Δy, recalibrating the tree at fixed OAS and fixed implied volatility, and applying central finite differences. As yields rally toward a callable bond's strike, call probability rises rapidly, compressing OAD toward the call date (duration shortening) and driving OAC deeply negative. Institutional portfolio managers hedging callable agencies or MBS must actively buy receiver swaptions or dynamically receive swaps on rallies to offset this negative gamma, treating OAS—never Z-Spread—as the sole valid cross-bond relative-value metric.

## Key Institutional Formula

```text
Z-Spread: P_dirty = ∑ᵢ CFᵢ / (1 + zᵢ + Z)^(tᵢ)  |  Lattice Backward Induction: V_{t,s} = min(K_call, [0.5·(V_{t+1,u} + C_{t+1}) + 0.5·(V_{t+1,d} + C_{t+1})] / (1 + r_{t,s} + OAS))  |  Option Cost (bps) = Z-Spread - OAS
```

## Worked Desk Example

A desk prices a $100,000,000 par 2-year annual-pay corporate bond with coupon C = 6.08%, callable in 1 year at K = 100.00, trading at dirty price P_callable = 100.0000. On a calibrated 1-year step binomial OIS tree (equal risk-neutral probabilities q = 0.50), today's 1Y short rate is r₀ = 5.00%, and t = 1 short rates are r_{1,u} = 5.25% and r_{1,d} = 3.00% (implying benchmark spot rates z₁ = 5.0000% and z₂ = 4.5550%, since DF(2) = (1/1.05)·[0.5/1.0525 + 0.5/1.0300] = 0.91475836). Step 1 (Verify OAS = 100.00 bps): At t = 1 with OAS = 1.00%, Up-state continuation value = 106.08 / (1 + 0.0525 + 0.0100) = 106.08 / 1.0625 = 99.84 (< 100.00 call strike, uncalled => V_{1,u} = 99.84). Down-state continuation value = 106.08 / (1 + 0.0300 + 0.0100) = 106.08 / 1.0400 = 102.00 (> 100.00 strike, called => V_{1,d} = 100.00). Discounting to t = 0: P_callable = [0.5·(99.84) + 0.5·(100.00) + 6.08] / (1 + 0.0500 + 0.0100) = (99.92 + 6.08) / 1.0600 = 106.00 / 1.0600 = 100.0000, proving OAS = +100.00 bps exactly. Step 2 (Dollar Call Value): Option-free value at OAS = 100 bps is [0.5·(99.84 + 102.00) + 6.08] / 1.0600 = 107.00 / 1.0600 = 100.943396, so embedded call value = 0.943396 points ($943,396 on $100M par). Step 3 (Z-Spread & Option Cost): Solving 6.08/(1.0500 + Z) + 106.08/(1.045550 + Z)² = 100.0000 yields Z = +151.19 bps, so Option Cost = 151.19 - 100.00 = +51.19 bps. Step 4 (Vega check): Widening t = 1 rates to r_{1,u} = 6.00%, r_{1,d} = 2.25% drops V_{1,u} to 99.1402 while V_{1,d} stays capped at 100.00, cutting OAS at fixed market price 100.00 to ~67 bps.

## Mastery Check

**Q:** A $100,000,000 par 2-year annual-pay corporate bond carries a 7.73% coupon and is callable at t = 1 at par (100.00). On an arbitrage-free binomial short-rate tree (q = 0.50 up / 0.50 down), r₀ = 3.00%, r_{1,u} = 7.00%, and r_{1,d} = 4.00%. At an OAS of +100.00 bps (1.00%), what is the exact t = 0 dollar value of the issuer's embedded call option?

- **A.** $1,300,000
- **B.** $1,250,000
- **C.** $2,500,000
- **D.** $1,000,000

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** $1,250,000

At t = 1 with OAS = 1.00%, the Up-state discount factor is 1 + 0.0700 + 0.0100 = 1.0800, giving straight continuation value 107.73 / 1.0800 = 99.75 (< 100.00 strike, so uncalled and call payoff = 0.00). The Down-state discount factor is 1 + 0.0400 + 0.0100 = 1.0500, giving straight continuation value 107.73 / 1.0500 = 102.60 (> 100.00 strike, so called at 100.00 with call payoff = 102.60 - 100.00 = 2.60 points). Discounting back to t = 0 at 1 + r₀ + OAS = 1 + 0.0300 + 0.0100 = 1.0400 yields Embedded Call Value = (0.50 × 0.00 + 0.50 × 2.60) / 1.0400 = 1.30 / 1.0400 = 1.2500 points, or exactly $1,250,000 on $100,000,000 par.

</details>
