# 2s10s, 5s30s, 2s5s10s Butterflies & 6 Curve Twists

> **Module 05:** Sovereign Yield Curves & Curve Geometry · **Level:** Desk Quant · **Est. Reading:** 26 min · **Bondy Lab:** `[GC]`

_Bull/Bear Steepeners, Bull/Bear Flatteners, and Belly Butterfly curvature._

Principal Component Analysis across major sovereign and swap term structures consistently demonstrates that three orthogonal factors—parallel level shifts (PC1), slope twists (PC2), and belly curvature (PC3)—explain roughly 97% to 99% of daily yield-curve variance. Rather than taking unhedged outright duration bets, institutional macro and relative-value desks isolate PC2 and PC3 through slope spreads such as 2s10s (y₁₀ − y₂) and 5s30s (y₃₀ − y₅), alongside three-legged curvature butterflies like 2s5s10s, defined by street convention as 2×y₅ − (y₂ + y₁₀). When 2s5s10s trades deeply negative, the five-year belly is rich relative to the two-year and ten-year wings; selling the belly against buying both wings captures positive butterfly widening. Executing every leg on a strict DV01-weighted basis provides first-order immunity to parallel level shocks so portfolio P&L reflects pure slope or curvature migration.

Rates desks classify non-parallel curve dynamics into six canonical curve twists—four directional slope regimes and two pure curvature deformations. A bull steepener occurs when front-end yields fall faster than long-end yields as central banks cut policy rates into slowing growth, whereas a bear steepener sees long-end yields rise faster than anchored front-end rates amid fiscal issuance surges or inflation term-premium expansion. Conversely, a bear flattener unfolds when aggressive central bank tightening drives front-end yields up faster than long bonds, while a bull flattener sees long-end yields drop faster than pinned front-end rates during flight-to-quality rallies while policy easing remains delayed. Completing the sextet, a positive butterfly twist cheapens the intermediate 5Y or 7Y belly relative to 2Y and 10Y wings, whereas a negative butterfly twist richens the belly during central-bank forward-guidance regimes or commercial bank portfolio duration extensions.

Constructing an immunized curve trade starts from dollar duration per $100 par, DV01 = Modified Duration × Dirty Price × 0.0001. In a DV01-neutral 2s10s steepener—long N₂ face of the 2Y note and short N₁₀ face of the 10Y note—zero net level exposure requires N₂×DV01₂ = N₁₀×DV01₁₀; because a 10Y note carries roughly four times the DV01 of a 2Y note, the trader holds approximately four times as much 2Y par notional. In a standard 50/50 DV01-weighted 2s5s10s butterfly selling N₅ of the 5Y belly and buying both wings, each wing absorbs half of the belly's dollar risk: N₂×DV01₂ = 0.5×N₅×DV01₅ and N₁₀×DV01₁₀ = 0.5×N₅×DV01₅. Under this weighting, portfolio mark-to-market simplifies cleanly to ΔP&L ≈ 0.5 × (N₅×DV01₅) × ΔFly plus a structurally positive net convexity pickup because Duration² on the long 10Y wing dominates the short 5Y belly.

The 2022–2024 US Treasury cycle delivered a masterclass across these twists during the deepest and longest 2s10s inversion since 1981. As the Federal Reserve lifted its policy target by 525 basis points between March 2022 and July 2023, a relentless bear flattener crushed 2s10s from +40 basis points down to −108 basis points in early July 2023. Macro funds that entered consensus bull steepeners prematurely suffered punishing negative carry and repo-financing bleed for over a year. Then, between August and October 2023, heavy Treasury refunding supply triggered a violent bear steepener that drove ten-year yields near 5.00% and snapped 2s10s back toward −15 basis points without a single Fed cut. Full dis-inversion above 0 basis points finally arrived in August and September 2024 via a classic bull steepener as cooling labor data catalyzed the Fed's opening 50-basis-point cut.

Two subtle practitioner traps routinely derail textbook DV01-neutral curve trades on live desks. First, front-end yields typically exhibit 1.4 to 1.8 times higher empirical daily volatility than thirty-year yields during active policy cycles; consequently, a naive 50/50 DV01-neutral 2s5s10s butterfly carries residual PC1 beta and trades directionally like a miniature bull steepener during rallies unless desks apply PCA-regression or volatility-adjusted wing weights (such as 60/40 or beta-weighted flies). Second, executing curve trades via Treasury futures (TU, FV, TY, WN) rather than financed cash repo introduces cheapest-to-deliver (CTD) switch optionality: sharp yield shifts can migrate a contract's CTD bond to a different coupon and maturity bucket mid-trade, abruptly altering effective leg DV01. Seasoned traders track net 3-month carry and roll-down breakevens in basis points per month and rebalance wing notionals when cumulative rate moves exceed 25 to 35 basis points.

Inside Bondy's 6-Twist Curve Scenario Engine and Butterfly Builder, structuring a curvature or slope trade follows a disciplined four-step risk workflow. First, select the 2Y, 5Y, and 10Y benchmark CUSIPs or futures contracts and toggle between standard 50/50 DV01 sizing and empirical 90-day PCA-beta-neutral wing weights. Second, inspect the ex-ante Carry, Roll-Down, and Repo Financing matrix to check how many basis points the curve can move against the position over a 3-month horizon before exhausting net carry. Third, shock the portfolio across all six canonical twist templates—bull and bear steepeners, bull and bear flatteners, and ±20 bps belly deformations—to verify convexity asymmetry and tail drawdowns. Finally, export exact par notionals and key-rate DV01 buckets to the blotter with automated drift alerts.

## Key Institutional Formula

```text
2s10s Slope = y₁₀ − y₂ | 2s5s10s Fly = 2 × y₅ − (y₂ + y₁₀) | 50/50 Fly Sizing: N₂ × DV01₂ = 0.5 × N₅ × DV01₅ = N₁₀ × DV01₁₀
```

## Worked Desk Example

Desk Scenario: On May 12, 2026, UST yields sit at 2Y = 4.60% (DV01 = $187.50 per $1M), 5Y = 4.25% (DV01 = $450.00 per $1M), and 10Y = 4.40% (DV01 = $750.00 per $1M), putting 2s10s at −20.0 bps and the 2s5s10s butterfly at 2 × 4.25% − (4.60% + 4.40%) = −50.0 bps; a relative-value desk shorts $100,000,000 of the rich 5Y belly against a 50/50 DV01-neutral long-wings package. 1. Belly & Wing DV01 Allocation: Short $100.00M 5Y generates −$45,000/bp DV01, requiring +$22,500/bp on each long wing so net portfolio DV01 = $0/bp. 2. Exact Wing Notionals: Long 2Y notional N₂ = $22,500 ÷ $187.50 = $120,000,000; Long 10Y notional N₁₀ = $22,500 ÷ $750.00 = $30,000,000 (total long wings = $150.00M against $100.00M short belly). 3. Bull-Steepening Twist Shock: Over two weeks, yields shift Δy₂ = −30 bps (to 4.30%), Δy₅ = −12 bps (to 4.13%), and Δy₁₀ = −6 bps (to 4.34%), cheapening the butterfly by ΔFly = 2 × (−12) − (−30 − 6) = +12.0 bps (from −50.0 to −38.0 bps). 4. Desk Takeaway: Leg P&Ls sum to +$675,000 on 2Y [−(−30) × $22,500], −$540,000 on short 5Y [(−12) × $45,000], and +$135,000 on 10Y [−(−6) × $22,500], realizing +$270,000 net profit (matching 0.5 × $45,000/bp × 12.0 bps) despite an aggressive overall market rally.

## Did You Know?

A 50/50 DV01-neutral long-wings, short-belly butterfly structurally earns positive net convexity because bond convexity scales roughly with the square of duration, allowing the long 10-year wing's convexity to outweigh the short 5-year belly even at half the DV01 weight. Under efficient-market equilibrium, therefore, 2s5s10s butterflies often price with slight negative carry against long-wings holders as the market's fair actuarial charge for owning positive gamma against large parallel yield shocks.

## Key Takeaways

- DV01-neutral slope trades require holding roughly 3.5 to 4.5 times more 2Y par notional than 10Y par notional to immunize first-order parallel level shifts.
- The six canonical curve twists comprise bull steepeners, bear steepeners, bull flatteners, bear flatteners, positive belly-cheapening butterflies, and negative belly-richening butterflies.
- In a 50/50 DV01 butterfly (short belly, long wings), first-order P&L equals half the belly's dollar DV01 multiplied by the basis-point change in 2 × y₅ − (y₂ + y₁₀).
- Because front-end yields often display higher volatility than long bonds, institutional desks adjust 50/50 weights using empirical PCA betas and monitor CTD switch risk in futures legs.

## Mastery Check

**Q:** The Federal Reserve delivers surprise rate hikes, pushing 2Y yields up +35 bps while 10Y yields rise only +10 bps. What curve move is this?

- A. Bull Steepener
- B. Bear Steepener
- C. Bull Flattener
- D. Bear Flattener

<details><summary>Show Answer & Explanation</summary>

**Answer:** D — Yields rose (Bear) and 2s10s narrowed by 25 bps (Flattener) ⇒ Bear Flattener.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
