# Empirical vs. Analytical Duration in High-Yield Credit: Rate-Spread Correlation & Beta-Adjusted Hedging

**Module 04:** Interest Rate Risk: Duration, DV01 & Convexity  
**Level:** Portfolio · **Estimated Time:** 18 min · **Interactive Lab:** [Bondy `PORT`](https://bondy.aulenor.com/app/)

> Derives total empirical interest-rate duration in speculative-grade credit under negative Treasury-spread correlation (dS/dy_T < 0) and sizes beta-adjusted Treasury hedges to avoid over-hedging.

---

Analytical Modified or Effective Duration (D_analytical) computes partial price sensitivity ∂P/∂y assuming that a corporate bond's credit spread (OAS or Z-spread) remains completely static when benchmark Treasury yields move. While this ceteris paribus assumption works reasonably well for AAA/AA sovereigns and agencies, it breaks down systematically in BB/B/CCC High-Yield (HY) corporate credit. Because speculative-grade corporate debt represents a short put option on enterprise asset value under the Merton (1974) structural credit framework, macroeconomic growth shocks simultaneously drive risk-free Treasury yields UP (via central bank tightening and real rate expansion) and credit spreads DOWN (via rising equity cushions and lower default probabilities).

Applying the total derivative to a credit-risky bond priced off benchmark Treasury yield y_T and Option-Adjusted Spread S (where total yield y ≈ y_T + S) yields dP/P ≈ -D_rate · dy_T - D_spread · dS. Dividing through by -dy_T and taking conditional expectations defines Empirical Duration: D_emp = -(1/P)·E[dP / dy_T] = D_rate + D_spread · (∂S / ∂y_T). Because rate duration D_rate and spread duration D_spread (OASD) are nearly identical for fixed-rate par bullets (D_rate ≈ D_spread ≈ D_analytical), this simplifies cleanly to D_emp ≈ D_analytical · (1 + β_{S,y}), where β_{S,y} = Cov(ΔS, Δy_T) / Var(Δy_T) is the regression slope of credit spread changes against benchmark Treasury yield changes.

Empirically across normal business-cycle expansions and risk-off flights-to-quality, β_{S,y} is strongly negative for High-Yield debt—typically ranging from -0.35 to -0.55 for BB credits, -0.55 to -0.80 for single-B credits, and below -1.00 for CCC/distressed credits. When β_{S,y} = -0.65 on a single-B bond with D_analytical = 4.20 years, its Empirical Duration is only 4.20 · (1 - 0.65) = 1.47 years. For deeply distressed CCC bonds where β_{S,y} = -1.20, Empirical Duration turns NEGATIVE (-0.84 years): during a risk-off recession scare, Treasury yields plunge by 50 bps, yet CCC spreads widen by 200+ bps, causing bond prices to fall sharply even as Treasuries rally.

Ignoring the divergence between D_emp and D_analytical creates severe 'double-bleed' hedging disasters on institutional credit desks. If a portfolio manager holds $100M of single-B high-yield bonds (D_analytical = 4.20, D_emp = 1.47) and puts on a 100% analytical DV01 hedge by shorting $100M-duration-equivalent 5-year Treasury futures, the portfolio retains 2.73 years of net SHORT empirical rate duration! In a flight-to-quality shock where 5-year Treasury yields drop 40 bps and HY spreads widen 120 bps, the trader loses money on the long HY cash bonds (from spread widening) AND loses money simultaneously on the oversized short Treasury hedge (as Treasuries rally).

Crucially, β_{S,y} is regime-dependent rather than a physical constant. During demand-driven growth or flight-to-safety regimes (e.g., 2008, 2020), stock-bond correlation is positive in price / negative in yield-spread (β_{S,y} < 0), compressing D_emp well below D_analytical. Conversely, during supply-side inflation shocks and aggressive central bank tightening shocks (such as 2022), rising real and nominal Treasury yields tighten financial conditions and widen credit spreads simultaneously (β_{S,y} ≥ 0), causing D_emp to surge toward or even exceed D_analytical. Institutional risk desks therefore estimate rolling EWMA or Kalman-filtered β_{S,y} regimes and decompose hedges between Treasury futures (for pure empirical rate beta) and CDX.NA.HY / iTraxx Crossover overlays (to neutralize residual DTS, or Duration Times Spread, exposure).

## Key Institutional Formula

```text
dP / P ≈ -D_eff · dy_T - OASD · dS  |  D_emp = -(1/P)·(dP / dy_T) = D_eff + OASD · β_{S,y}, where β_{S,y} = Cov(ΔS, Δy_T) / Var(Δy_T)  |  For D_eff ≈ OASD: D_emp ≈ D_eff · (1 + β_{S,y})
```

## Worked Desk Example

An institutional credit portfolio holds $100,000,000 market value of single-B High-Yield corporate bonds trading at par (P = 100.00) with Analytical Effective Duration D_eff = 4.50 years and Spread Duration OASD = 4.40 years. Over the current macro regime, daily 5-year Treasury yield changes (Δy_T) have standard deviation σ_y = 6.0 bps, daily HY OAS changes (ΔS) have standard deviation σ_S = 10.8 bps, and their empirical correlation is ρ_{S,y} = -0.35. Step 1 (Compute Rate-Spread Beta β_{S,y}): β_{S,y} = ρ_{S,y} · (σ_S / σ_y) = -0.35 · (10.8 / 6.0) = -0.35 · 1.80 = -0.6300 (-0.63 bps of spread shift per +1 bp of Treasury yield shift). Step 2 (Compute Analytical vs. Empirical Duration & Portfolio DV01): Analytical DV01 = $100,000,000 · 4.50 · 0.0001 = $45,000.00 per bp. Empirical Duration D_emp = D_eff + OASD · β_{S,y} = 4.50 + 4.40 · (-0.6300) = 4.50 - 2.7720 = 1.7280 years. Empirical DV01 = $100,000,000 · 1.7280 · 0.0001 = $17,280.00 per bp. Step 3 (Size 5-Year Treasury Note Hedge): Using a 5-year on-the-run Treasury with DV01 = $46.875 per $100,000 par ($0.046875 per $100 face), a naive Analytical Hedge shorts $45,000 / $46.875 = 960 units of $100k par ($96,000,000 face value). The minimum-variance Empirical Hedge shorts only $17,280 / $46.875 = 368.64 units ($36,864,000 face value)—a 61.60% smaller Treasury short! Step 4 (Flight-to-Quality Stress Test: Δy_T = -30 bps, ΔS = +50 bps): Cash HY Portfolio P&L = (-4.50 · (-0.0030) - 4.40 · (+0.0050)) · $100,000,000 = (+0.0135 - 0.0220) · $100M = -$850,000. Naive Analytical Treasury Short P&L = -30 bps · $45,000/bp = -$1,350,000 -> Total Net P&L = -$2,200,000 (catastrophic double loss). Empirical Beta-Adjusted Hedge P&L = -30 bps · $17,280/bp = -$518,400 -> Total Net P&L = -$1,368,400 (saving $831,600 of over-hedge loss while isolating residual idiosyncratic spread shock ΔS - β·Δy_T = +50 - (-0.63)(-30) = +31.1 bps).

## Mastery Check

**Q:** A $50,000,000 market-value CCC high-yield sleeve has Analytical Effective Duration D_eff = 3.80 years and Spread Duration OASD = 3.60 years. Regression over the past year shows Treasury yield volatility σ_y = 5.0 bps/day, CCC OAS volatility σ_S = 15.0 bps/day, and correlation ρ_{S,y} = -0.40. What are the sleeve's exact Empirical Duration (D_emp) and the minimum-variance Treasury hedge DV01 required?

- **A.** D_emp = -0.5200 years; the desk must BUY $2,600/bp of Treasury DV01 (long Treasuries, not short)
- **B.** D_emp = +1.4000 years; the desk must SHORT $7,000/bp of Treasury DV01
- **C.** D_emp = -0.5200 years; the desk must SHORT $2,600/bp of Treasury DV01
- **D.** D_emp = +2.3600 years; the desk must SHORT $11,800/bp of Treasury DV01

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** D_emp = -0.5200 years; the desk must BUY $2,600/bp of Treasury DV01 (long Treasuries, not short)

First compute rate-spread beta: β_{S,y} = ρ_{S,y} · (σ_S / σ_y) = -0.40 · (15.0 / 5.0) = -0.40 · 3.0 = -1.2000. Next compute Empirical Duration: D_emp = D_eff + OASD · β_{S,y} = 3.80 + 3.60 · (-1.2000) = 3.80 - 4.32 = -0.5200 years. Because D_emp is negative (-0.5200 years), the sleeve's Empirical Rate DV01 is $50,000,000 · (-0.5200) · 0.0001 = -$2,600.00 per bp (meaning the CCC bonds LOSE $2,600 on average for every 1 bp drop in Treasury yields due to the expected +1.20 bp sympathetic spread widening). To neutralize -$2,600/bp of empirical rate sensitivity to zero, the desk must add +$2,600/bp of LONG Treasury DV01 rather than shorting Treasuries.

</details>
