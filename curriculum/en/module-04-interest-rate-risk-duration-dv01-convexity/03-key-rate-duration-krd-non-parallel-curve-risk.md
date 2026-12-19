# Key-Rate Duration (KRD) & Non-Parallel Curve Risk

> **Module 04:** Interest Rate Risk: Duration, DV01 & Convexity · **Level:** Desk Quant · **Est. Reading:** 26 min · **Bondy Lab:** `[RISK]`

_Decomposing portfolio DV01 into 2Y, 5Y, 10Y, 20Y, and 30Y curve buckets._

Neutralizing aggregate Modified Duration and total Dollar DV01 immunizes a fixed-income portfolio against only one highly restrictive market scenario: an instantaneous, uniform parallel shift across every maturity point along the yield curve. In empirical sovereign bond and interest-rate swap markets, Principal Component Analysis demonstrates that while parallel level shifts (PC1) explain roughly 80% to 85% of daily yield variance, non-parallel slope twists (PC2: steepeners and flatteners) and butterfly curvature bows (PC3) drive the remaining 15% to 20%—and dominate realized P&L volatility inside aggregate-DV01-neutral relative-value trading books. Introduced by Thomas Ho in 1992, Key-Rate Duration (KRD, also quoted on desks as Partial DV01) resolves this dimensionality blind spot by decomposing a security's or portfolio's total Effective Duration into localized partial sensitivities across benchmark curve tenors—typically 3M, 1Y, 2Y, 3Y, 5Y, 7Y, 10Y, 20Y, and 30Y.

Constructing an arbitrage-consistent Key-Rate Duration vector relies on localized piecewise-linear 'tent' (or hat) perturbations applied to the benchmark spot or par curve. To measure KRD at key node τ_i (for example, the 10-year point flanked by 7Y and 20Y), the pricing engine bumps the 10Y rate by ±Δr (commonly ±1 bp or ±5 bps), holds every non-adjacent key node at zero shift, and linearly tapers the perturbation from ±Δr at 10Y down to 0 bp at the neighboring 7Y and 20Y nodes—applying flat horizontal extrapolation outside the shortest (3M) and longest (30Y) boundary nodes. Because these overlapping triangular tent basis functions sum identically to 1.00 across every maturity t ≥ 0 (forming a mathematical partition of unity), summing every simultaneous localized shift reproduces an exact parallel shift across the entire curve, ensuring ∑ KRD_i = D_Eff and ∑ KRDV01_i = Total_DV01.

Formally, Key-Rate Duration at benchmark node i is defined as the partial derivative sensitivity KRD_i = −(1 ÷ P_dirty) × (∂P_dirty ÷ ∂r_i) ≈ (P_{i,−} − P_{i,+}) ÷ (2 × P_dirty × Δr), with corresponding dollar partial sensitivity KRDV01_i = KRD_i × P_dirty × 0.0001. Under any arbitrary non-parallel curve deformation vector Δr = [Δr_1, Δr_2, ..., Δr_K] expressed in basis points, first-order portfolio P&L evaluates as the negative inner product ΔP_dirty ≈ −∑_{i=1}^K (KRDV01_i × Δr_i). This vector decomposition immediately exposes structural curve risk between seemingly equivalent positions: a par 10-year coupon bond concentrates roughly 92% to 95% of its KRD at the 10Y node with modest positive KRD leakage at 1Y through 7Y from interim coupons, whereas a DV01-matched 2Y/30Y barbell carries zero 10Y KRD alongside heavy 2Y and 30Y wings—making a 'DV01-flat' barbell-versus-bullet switch a pure leveraged bet on 2s10s30s curve curvature and slope.

Non-parallel curve dislocations and tenor-mismatched hedging lay at the epicenter of the September–October 2022 UK Gilt Liability-Driven Investment (LDI) crisis. Following the UK government's September 23, 2022 fiscal 'mini-budget' announcement, sovereign markets suffered an extreme bear-steepening blowout concentrated at the ultra-long end: 30-year UK Gilt yields surged more than 150 bps in just four trading sessions to pierce 5.10%, vastly outpacing front-end moves before the Bank of England intervened with an emergency £65 billion long-Gilt purchase backstop on September 28. UK pension LDI funds running leveraged 30-year to 50-year inflation-linked and nominal Gilt repo books alongside imperfect intermediate swap overlays discovered that partial hedges concentrated in liquid 10Y–20Y buckets failed to offset massive 30Y–50Y KRDV01 losses, triggering cascading variation-margin collateral calls and forced long-end liquidation spirals across thinly traded long Gilt strips.

Institutional structurers and hedge desks watch closely for three subtle pitfalls when implementing KRD frameworks in production. First, zero-rate (spot) KRD and par-yield KRD produce noticeably different bucket profiles: bumping a 10Y par coupon yield and re-bootstrapping the zero curve slightly alters stripped 15Y–30Y discount factors to keep longer par bonds priced at 100, inducing small negative KRD spillover at nodes beyond a bond's own maturity—a quirk absent under direct zero-curve tent bumps. Second, as calendar time passes, an 8.5-year bond's principal cashflow passively rolls across tent weights from 50% 10Y and 50% 7Y toward full 7Y bucket allocation, silently shifting multi-tenor futures hedge ratios even when yields stay unchanged. Third, on callable corporates and agency MBS, specific curve nodes drive option exercise asymmetrically: a 10Y rate rally triggers mortgage refinancing waves across the whole cashflow vector, whereas a 2Y shift barely alters 30-year mortgage rates.

Inside Bondy's workstation, sovereign and credit portfolio managers neutralize curve-twist exposure using the Bondy Key-Rate Duration Bucket Profiler. The module disaggregates every physical bond, callable OAS lattice position, swap, and futures contract across nine customizable spot or par key-rate buckets (3M through 30Y), plotting net active KRDV01 exposures against benchmark liabilities. Rather than relying on a single-tenor 10Y hedge, traders invoke the Multi-Tenor Matrix Hedge Solver, which inverts the 4×4 Jacobian KRDV01 matrix of CME TU (2Y), FV (5Y), TY (10Y), and WN (Ultra-30Y) futures—or on-the-run cash benchmarks—to flatten 2s5s10s30s slope and butterfly exposures simultaneously, before verifying residual twist P&L against historical 2022 UK Gilt and 2023 US Treasury bear-steepener replays inside the Scenario Stress Tester.

## Key Institutional Formula

```text
KRD_i = −(1 ÷ P_dirty) × (∂P_dirty ÷ ∂r_i), where ∑_{i=1}^K KRD_i = D_Eff | ΔP_dirty ≈ −∑_{i=1}^K [KRDV01_i × Δr_i (in bps)]
```

## Worked Desk Example

Desk Scenario: Auditing non-parallel twist risk on Friday 15-May-2026 for a relative-value Treasury book that is Long a 2Y/30Y Barbell (+$40,000/bp at 2Y, +$60,000/bp at 30Y; total +$100,000/bp) hedged Short an on-the-run 10Y Treasury Bullet (−$2,000/bp at 2Y, −$4,000/bp at 5Y, −$94,000/bp at 10Y; total −$100,000/bp) during a sharp bear-steepener twist (2Y: −15 bps, 5Y: −5 bps, 10Y: +10 bps, 30Y: +30 bps). 1. Net KRDV01 Vector: Summing positions bucket-by-bucket gives Net KRDV01 = [2Y: +$38,000/bp, 5Y: −$4,000/bp, 10Y: −$94,000/bp, 30Y: +$60,000/bp], confirming Aggregate Net DV01 = +38,000 − 4,000 − 94,000 + 60,000 = $0/bp. 2. Bucket P&L Attribution (−Net_KRDV01_i × Δr_i): 2Y rally gains −(+$38,000) × (−15) = +$570,000; 5Y rally loses −(−$4,000) × (−5) = −$20,000; 10Y sell-off gains −(−$94,000) × (+10) = +$940,000; 30Y sell-off loses −(+$60,000) × (+30) = −$1,800,000. 3. Total Twist P&L: Summing node attributions (+$570,000 − $20,000 + $940,000 − $1,800,000) produces a −$310,000 net loss. 4. Desk Takeaway: Despite a $0/bp headline aggregate DV01, unhedged 10s30s steepening exposure (+$60,000/bp long 30Y vs −$94,000/bp short 10Y) inflicts a $310,000 drawdown; neutralizing twist risk requires replacing single-tenor 10Y shorts with matched TU (2Y) and WN (Ultra-30Y) futures hedges.

## Did You Know?

Under par-yield Key-Rate Duration bootstrapping, a standard option-free 10-year coupon bond exhibits slightly negative KRD at the 20-year and 30-year nodes because bumping intermediate par rates alters the stripped long-end zero discount curve—an artifact absent when bumping zero-coupon spot rates directly. Even a single 8-year bullet bond splits its principal KRD linearly across adjacent 7-year and 10-year buckets (two-thirds in 7Y and one-third in 10Y) under triangular tent interpolation.

## Key Takeaways

- Aggregate DV01 = $0 protects against parallel curve shifts (PC1) only, leaving books exposed to steepeners, flatteners (PC2), and butterflies (PC3).
- Key-Rate Duration bumps individual curve nodes with overlapping triangular tent functions that sum to unity, ensuring ∑ KRD_i = D_Eff.
- Non-parallel P&L equals the negative dot product −∑ (KRDV01_i × Δr_i) across all benchmark maturity buckets.
- Immunizing curve-shape risk requires solving a multi-instrument hedge matrix (e.g., TU, FV, TY, WN futures) matched bucket-by-bucket to portfolio KRDV01.

## Mastery Check

**Q:** Which risk metric exposes whether a 7-year duration book is concentrated in a 7Y bullet vs. a 2Y/30Y barbell?

- A. Current Yield
- B. Macaulay Duration
- C. Key-Rate DV01 (KRD)
- D. Accrued Interest

<details><summary>Show Answer & Explanation</summary>

**Answer:** C — Key-Rate DV01 maps sensitivity into distinct maturity buckets (2Y, 5Y, 10Y, 20Y, 30Y), revealing barbell vs. bullet exposure.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
