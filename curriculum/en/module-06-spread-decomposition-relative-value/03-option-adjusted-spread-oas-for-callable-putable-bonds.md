# Option-Adjusted Spread (OAS) for Callable & Putable Bonds

> **Module 06:** Spread Decomposition & Relative Value · **Level:** Desk Quant · **Est. Reading:** 28 min · **Bondy Lab:** `[YAS]`

_Stripping out embedded option cost via binomial interest-rate trees._

Static valuation metrics—G-spread, I-spread, Z-spread, and Yield to Worst (YTW)—break down fundamentally when a fixed-income security contains embedded contingent claims such as an issuer call right, an investor put right, or residential homeowner mortgage prepayment optionality. Because cash flows on callable corporate bonds, FHLB and FNMA agency debentures, agency MBS pass-throughs, and putable notes contract or extend endogenously as interest rates evolve, discounting a single deterministic cash-flow schedule misprices asymmetric volatility exposure. Institutional rates and credit desks therefore anchor valuation on Option-Adjusted Spread (OAS): the constant spread added to every short-rate node across a volatility-calibrated, arbitrage-free interest-rate tree (or Monte Carlo path ensemble) so that the risk-neutral expected discounted value of state-contingent cash flows equals the observed dirty market price. OAS strips out embedded option value to isolate pure credit and liquidity compensation.

Structuring and pricing embedded options requires mapping exact bond indenture provisions onto an arbitrage-free short rate lattice or path simulator calibrated simultaneously to today's zero coupon curve and the active swaption or cap and floor implied volatility surface. Call conventions span European (one exercise date), Bermudan (periodic discrete dates after lockout, such as quarterly par calls after year three or declining corporate schedules at 103.00, 101.50, and 100.00), and American (continuous exercise after lockout), distinct from make-whole calls (UST + 15 to 50 bps) that rarely bind economically. Whereas early desks used lognormal short rate lattices such as Black-Derman-Toy and Black-Karasinski that prohibit negative rates, modern global desks deploy one-factor or two-factor normal Gaussian Hull-White trees, or multi-factor Brace-Gatarek-Musiela (BGM) SOFR market models for path-dependent agency MBS, calibrated directly to normal swaption volatility quoted in annualized basis points.

On a calibrated recombining binomial short-rate tree, valuation proceeds via backward induction from final maturity T back to t = 0. At each node (t, j) with local one-period short rate r, the unexercised continuation value equals V_hold = 0.5 × [V_up + V_down + 2×Coupon] ÷ [1 + (r + OAS)÷m]. For a callable bond, the issuer minimizes funding cost by calling when continuation exceeds the call strike: V = min(V_hold, Call_Price), truncating upside price appreciation as yields drop and producing negative effective convexity near the strike. Conversely, for a putable bond, the investor maximizes value via V = max(V_hold, Put_Price), generating enhanced positive convexity. Because a callable bondholder is short an interest-rate call option, Z-Spread = OAS + Option_Cost (so OAS < Z-Spread, and higher volatility σ raises Option_Cost and lowers OAS at a given price); for putables, OAS = Z-Spread + Option_Value (OAS > Z-Spread).

The 2022–2023 US interest-rate volatility surge provided a vivid demonstration of OAS versus optical Z-spread traps. As inflation uncertainty and rapid Federal Reserve tightening propelled the ICE BofA MOVE Index from roughly 55 basis points in mid-2021 to nearly 199 basis points during the March 2023 regional banking turmoil, annualized 1y10y normal swaption volatility doubled past 135 to 160 basis points while the Fed reduced its MBS holdings. Newly issued par agency callables and current-coupon 30-year agency MBS saw static Z-spreads jump to +160 to +190 basis points, attracting yield-focused buyers who relied on Yield to Worst screens. Yet volatility-calibrated OAS models revealed that embedded option costs alone consumed 90 to 115 basis points of that headline spread! Worse, negative effective convexity punished unhedged portfolios—capping rally gains during brief dips while extending modified duration from 3.5 years toward 7.5 years during selloffs.

Live callable and MBS desks navigate three persistent OAS modeling pitfalls. First, OAS is explicitly model- and volatility-dependent: quoting +65 bps OAS calibrated to 115 bps normal Hull-White volatility is non-comparable against a dealer run quoting +78 bps OAS calibrated to suppressed historical volatility or uncalibrated lognormal dynamics. Second, frictionless optimal-exercise lattices overstate call efficiency for heterogeneous mortgage pools (refinancing burnout and media effects) and corporate issuers facing rating-agency, tax, or underwriting transaction frictions, requiring empirical exercise-threshold adjustments. Third, modified duration calculated to fixed maturity or discrete YTW call dates fails sharply near the call strike cliff; desks compute OAS-constant Effective Duration D_eff = (P_− − P_+) ÷ (2×P₀×Δy) and Effective Convexity C_eff = (P_− + P_+ − 2×P₀) ÷ [P₀×(Δy)²] by shifting the zero curve ±25 to ±50 bps, recalibrating the tree, and holding OAS constant.

Inside Bondy's Spread & OAS Decomposition Desk, analyzing callable agencies, high-yield step-down callables, or putable notes unifies lattice calibration with dynamic Greek hedging. First, calibrate the 1-factor Hull-White normal short-rate tree to the bootstrapped SOFR OIS discount curve and the live ATM swaption normal volatility matrix. Second, run backward induction across the exact Bermudan call or put schedule to decompose static OIS Z-spread into pure OAS plus Embedded Option Cost in basis points and dollars per $100 par. Third, execute ±25 bps and ±50 bps OAS-constant curve shifts to extract Effective Duration D_eff, negative Effective Convexity C_eff, and key-rate durations isolating call-date versus maturity-date exposure. Finally, bump the swaption volatility surface +15 bps to measure Vega DV01 and size an offsetting swaption straddle hedge.

## Key Institutional Formula

```text
Callable: OAS = Z-Spread − Option_Cost | Node Rule: V = min(Call, E[V_next + C] ÷ [1 + (r + OAS) ÷ m]) | D_eff = (P_− − P_+) ÷ (2 × P₀ × Δy)
```

## Worked Desk Example

Desk Scenario: On November 4, 2026, an agency structuring desk prices $50,000,000 face of a 2-year annual-pay 5.50% FHLB callable note (callable at 100.00 at t = 1) quoted at P₀ = 100.5777 on a calibrated 1-factor recombining short-rate tree with r₀ = 4.20% and t = 1 nodes r_u = 5.10%, r_d = 3.50% (implying zero-coupon spot rates s₁ = 4.2000%, s₂ = 4.2469%). 1. Backward Induction Verification at OAS = +60.00 bps: At t = 1 up node, V_hold,u = 105.50 ÷ (1 + 0.0510 + 0.0060) = 99.8108 < 100.00 (uncalled, V_u = 99.8108); at down node, V_hold,d = 105.50 ÷ (1 + 0.0350 + 0.0060) = 101.3449 > 100.00 (called at V_d = 100.0000); discounting to t = 0 yields P₀ = [0.5 × (99.8108 + 5.50) + 0.5 × (100.0000 + 5.50)] ÷ (1 + 0.0420 + 0.0060) = 100.5777, confirming OAS = +60.00 bps (versus 101.2193 option-free bullet value, embedding 0.6416 or $320,800 of call value). 2. Static Z-Spread & Option Cost: Solving 100.5777 = 5.50 ÷ (1.0420 + Z) + 105.50 ÷ (1.042469 + Z)² gives Z-Spread = +94.28 bps, isolating Option_Cost = 94.28 − 60.00 = +34.28 bps. 3. Effective Duration & Negative Convexity (±50 bps shift at constant 60.00 bps OAS): Shifting tree rates −50 bps caps both t = 1 nodes at 100.00 for P_− = 101.1505, while +50 bps leaves only r_d called for P_+ = 99.8770, yielding D_eff = (101.1505 − 99.8770) ÷ (2 × 100.5777 × 0.0050) = 1.2663 and C_eff = (101.1505 + 99.8770 − 201.1554) ÷ (100.5777 × 0.000025) = −50.85. 4. Desk Takeaway: Relying on the optical +94.28 bps Z-spread overstates true volatility-adjusted spread by 34.28 bps and ignores severe −50.85 negative convexity that caps rally upside at 101.1505.

## Did You Know?

In corporate bond indentures, a 'make-whole call' sets the redemption strike equal to the present value of remaining scheduled payments discounted at a matched US Treasury yield plus a tight spread of 15 to 50 basis points—typically narrower than the issuer's secondary credit spread—making early call exercise uneconomic unless the issuer requires urgent covenant relief or M&A debt retirement. Consequently, Bloomberg YAS and institutional OAS desks generally treat investment-grade bonds carrying pure make-whole calls (prior to their final 1-to-3-month par-call window) nearly as option-free bullets with negligible option cost.

## Key Takeaways

- OAS decomposes a callable bond's static Z-spread into pure volatility-adjusted credit and liquidity compensation plus positive Embedded Option Cost (OAS = Z-Spread − Option_Cost).
- Rising implied interest-rate volatility inflates embedded call value, reducing a callable bond's OAS at a fixed price or cheapening its price at a constant OAS.
- Callable bonds exhibit negative effective convexity near the call strike because backward induction caps upside node values at Call_Price while leaving downside extension uncapped.
- Effective duration and effective convexity should be computed via OAS-constant parallel tree shifts rather than deterministic modified duration to maturity or Yield to Worst.

## Mastery Check

**Q:** For a callable corporate bond, how does Option-Adjusted Spread (OAS) compare to Z-Spread?

- A. OAS is lower than Z-Spread
- B. OAS is higher than Z-Spread
- C. OAS always equals G-Spread
- D. OAS is always negative

<details><summary>Show Answer & Explanation</summary>

**Answer:** A — The investor is short the call option, so Z-Spread includes option compensation; stripping it out leaves OAS = Z-Spread − Call Cost < Z-Spread.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
