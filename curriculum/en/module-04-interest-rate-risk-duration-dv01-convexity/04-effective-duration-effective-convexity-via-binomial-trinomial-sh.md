# Effective Duration & Effective Convexity via Binomial/Trinomial Short-Rate Trees (Callable/Putable Bonds)

**Module 04:** Interest Rate Risk: Duration, DV01 & Convexity  
**Level:** Desk Quant · **Estimated Time:** 20 min · **Interactive Lab:** [Bondy `RISK`](https://bondy.aulenor.com/app/)

> Constructs arbitrage-free short-rate lattices (BDT/Hull-White) to price embedded option exercise boundaries, negative convexity compression, and OAS-constant Effective Duration/Convexity.

---

Modified Duration and Analytical Convexity assume that a bond's promised cash flows remain invariant when interest rates shift. For bonds with embedded contingent claims—such as corporate callables (including make-whole/par-call hybrids), agency debentures, putable bonds, and agency MBS pass-throughs—rate movements dynamically alter optimal exercise decisions and expected cash-flow timing. Consequently, institutional desks replace analytical yield-based sensitivities with Effective Duration (D_eff) and Effective Convexity (C_eff), evaluated via central finite-difference perturbations of an arbitrage-free short-rate lattice while holding the Option-Adjusted Spread (OAS) constant.

To build the valuation engine, quantitative pricing libraries calibrate a one-factor arbitrage-free short-rate model—classically Black-Derman-Toy (lognormal r_t, preventing negative rates) or Hull-White / Ho-Lee (normal/mean-reverting dr_t = [θ(t) - a·r_t]dt + σ·dW_t, permitting sub-zero rates and closed-form trinomial branching probabilities)—directly to the benchmark par or zero-coupon swap/Treasury curve and the swaption/cap volatility surface. At each time step i and state node j, backward induction discounts expected continuation value under risk-neutral probabilities (typically p_u = p_d = 0.5 in a symmetric binomial tree) using the spread-shifted short rate r_{i,j} + OAS.

Embedded optionality enforces dynamic boundary conditions at every call or put date during backward induction. For an issuer-callable bond with call schedule K_i, a cost-minimizing issuer exercises the call whenever ex-coupon continuation value exceeds K_i, imposing the cap V_{i,j} = min(V_continuation_{i,j}, K_i) + C_i. Conversely, for an investor-putable bond with put strike P_i, the holder maximizes value via V_{i,j} = max(V_continuation_{i,j}, P_i) + C_i. First, the root value V_{0,0}(OAS) is calibrated to match the observed market dirty price P_0, isolating the bond's credit and liquidity compensation (OAS) stripped of embedded option value.

Once OAS is solved, computing D_eff and C_eff requires shifting the initial benchmark par or spot curve up by +Δy and down by -Δy (typically Δy = 10 to 25 bps on institutional risk systems), re-calibrating the short-rate tree drifts θ(t) to fit the shifted benchmark curves, and re-running backward induction at the unchanged base OAS to obtain P_+ and P_-. Simply shifting nodal tree rates by ±Δy without curve recalibration can introduce subtle drift bias on steep curves, although on annual normal-rate lattices with flat volatility, uniform nodal shifts approximate parallel zero-rate shifts closely.

Near and below the call strike yield, callable bonds exhibit severe compression of Effective Duration and negative Effective Convexity (C_eff < 0). As yields fall (-Δy), continuation value rises above the call price and gets truncated at K_i, capping price upside (P_- - P_0 shrinks), whereas as yields rise (+Δy), the call option moves out-of-the-money and the bond extends toward its final maturity bullet, causing steeper price declines (P_0 - P_+ expands). Because (P_- + P_+ - 2·P_0) < 0, negative convexity implies that delta-hedged long-callable positions suffer mark-to-market drag on large parallel rate shocks in either direction unless realized rate volatility remains below the implied volatility priced into the option.

## Key Institutional Formula

```text
Callable Node: V_{i,j} = min(K_i, [0.5·V_{i+1,j+1} + 0.5·V_{i+1,j}] / (1 + r_{i,j} + OAS)) + C_i  |  D_eff = (P_- - P_+) / (2 · P_0 · Δy)  |  C_eff = (P_- + P_+ - 2·P_0) / (P_0 · (Δy)²)
```

## Worked Desk Example

Price a 2-year annual-pay corporate callable bond (Par = 100, Coupon C = 5.50%, callable at Par K_1 = 100.00 at t = 1) on a calibrated 2-period annual binomial short-rate tree with OAS = +50 bps (0.0050) and parallel shock Δy = 100 bps (0.0100). Base Tree (r_0 = 4.50%; at t = 1, r_{1,u} = 5.50%, r_{1,d} = 3.50%): Adding OAS = 0.50% gives spread-adjusted nodal discount rates d_0 = 5.00%, d_{1,u} = 6.00%, d_{1,d} = 4.00%. Terminal t = 2 payoff = 105.50. At t = 1 (ex-coupon continuation): Node u: V_cont_{1,u} = 105.50 / 1.06 = 99.528302 (< 100, NOT called) -> V_{1,u} = 99.528302 + 5.50 = 105.028302. Node d: V_cont_{1,d} = 105.50 / 1.04 = 101.442308 (> 100, CALLED at 100.00) -> V_{1,d} = 100.00 + 5.50 = 105.500000. Base Price P_0 = [0.5·(105.028302) + 0.5·(105.500000)] / 1.05 = 105.264151 / 1.05 = 100.251572. Up-Shift (+100 bps: d_0 = 6.00%, d_{1,u} = 7.00%, d_{1,d} = 5.00%): V_cont_{1,u} = 105.50 / 1.07 = 98.598131 (not called); V_cont_{1,d} = 105.50 / 1.05 = 100.476190 (> 100, called at 100.00). P_+ = [0.5·(98.598131 + 5.50) + 0.5·(100.00 + 5.50)] / 1.06 = 104.799065 / 1.06 = 98.867043. Down-Shift (-100 bps: d_0 = 4.00%, d_{1,u} = 5.00%, d_{1,d} = 3.00%): V_cont_{1,u} = 105.50 / 1.05 = 100.476190 (called at 100.00); V_cont_{1,d} = 105.50 / 1.03 = 102.427184 (called at 100.00). Both nodes call, so P_- = 105.50 / 1.04 = 101.442308. Sensitivities: D_eff = (101.442308 - 98.867043) / (2 · 100.251572 · 0.01) = 2.575265 / 2.00503144 = 1.284401 years (versus 1.8551 years for an identical option-free bullet). C_eff = (101.442308 + 98.867043 - 2 · 100.251572) / (100.251572 · 0.0001) = -0.193793 / 0.0100251572 = -19.3307. On a $25,000,000 face value position (market value $25,062,893), Effective DV01 is $25,062,893 · 1.284401 · 0.0001 = $3,219.08 per bp.

## Mastery Check

**Q:** A 2-year annual-pay investor-PUTABLE bond (Par = 100, Coupon = 4.00%, putable at Par = 100.00 at t = 1) is priced at OAS = 0 bps on a 2-period binomial short-rate tree where base rates are r_0 = 3.00%, r_{1,u} = 4.50%, and r_{1,d} = 2.50%. Using parallel nodal rate shifts of Δy = ±100 bps (0.01), what are the bond's exact base price P_0, Effective Duration D_eff, and Effective Convexity C_eff?

- **A.** P_0 = 101.6813; D_eff = 1.5601 years; C_eff = +27.0149
- **B.** P_0 = 101.6813; D_eff = 1.5601 years; C_eff = -27.0149
- **C.** P_0 = 100.0000; D_eff = 1.9135 years; C_eff = +5.4820
- **D.** P_0 = 101.6813; D_eff = 0.9709 years; C_eff = +13.5074

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** P_0 = 101.6813; D_eff = 1.5601 years; C_eff = +27.0149

Terminal t = 2 payoff is 104.00. 1) Base Tree (r_0 = 3.0%, r_{1,u} = 4.5%, r_{1,d} = 2.5%): At node u, continuation 104 / 1.045 = 99.521531 (< 100, investor exercises put at 100.00) gives V_{1,u} = 104.000000; at node d, continuation 104 / 1.025 = 101.463415 (> 100, not put) gives V_{1,d} = 105.463415. Thus P_0 = [0.5 · 104.000000 + 0.5 · 105.463415] / 1.03 = 101.681269 (101.6813). 2) Up-Shift (+100 bps: r_0 = 4.0%, r_{1,u} = 5.5%, r_{1,d} = 3.5%): Node u puts at 100 (V_{1,u} = 104.000000); node d continues at 104 / 1.035 = 100.483092 (V_{1,d} = 104.483092). Thus P_+ = [0.5 · 104.000000 + 0.5 · 104.483092] / 1.04 = 100.232256. 3) Down-Shift (-100 bps: r_0 = 2.0%, r_{1,u} = 3.5%, r_{1,d} = 1.5%): Neither node puts (V_{1,u} = 104.483092, V_{1,d} = 106.463054), giving P_- = [0.5 · 104.483092 + 0.5 · 106.463054] / 1.02 = 103.404974. 4) Sensitivities: D_eff = (103.404974 - 100.232256) / (2 · 101.681269 · 0.01) = 1.5601 years, and C_eff = (103.404974 + 100.232256 - 2 · 101.681269) / (101.681269 · 0.0001) = +27.0149, confirming strong positive convexity from the investor-owned put floor.

</details>
