# Macaulay Duration, Modified Duration & Dollar DV01

> **Module 04:** Interest Rate Risk: Duration, DV01 & Convexity · **Level:** Core Math · **Est. Reading:** 26 min · **Bondy Lab:** `[RISK]`

_Translating yield changes into exact percentage and currency P&L._

On an institutional sovereign, interest-rate swap, or corporate credit trading desk, raw par notional face value is an inadequate yardstick of market risk; $100 million of 2-year Treasury notes fluctuates far less than $100 million of 30-year Treasury bonds. Fixed-income desks unify linear interest-rate sensitivity across heterogeneous coupons, maturities, and prices through three foundational metrics: Macaulay Duration, Modified Duration, and Dollar DV01 (also quoted as PVBP or BPV). Introduced by Frederick Macaulay in 1938, Macaulay Duration measures the present-value-weighted average time in years until promised cashflows arrive. Modified Duration converts that time-weighted fulcrum into percentage dirty-price sensitivity per unit change in yield, while Dollar DV01 translates percentage sensitivity directly into exact dollar profit-and-loss per one-basis-point (0.01% or 0.0001) yield move—serving as the universal risk budget currency for trader limits, bid-ask shading, and cross-instrument hedge ratios.

Computing exact duration and DV01 across global markets requires strict consistency regarding dirty settlement prices, compounding frequencies, and futures conversion factors. Because accrued interest represents a locked-in cash claim included in wire value, institutional Modified Duration scales strictly against dirty invoice price P_dirty rather than screen clean price P_clean; multiplying Modified Duration by P_clean on a high-coupon bond nearing its payment date materially understates true dollar DV01. Compounding conventions directly enter the denominator connecting Macaulay to Modified Duration via D_Mod = D_Mac ÷ (1 + y ÷ m): US Treasuries, UK Gilts, JGBs, and USD corporates divide by (1 + y ÷ 2), annual-pay German Bunds and Eurobonds divide by (1 + y), and continuous-compounded zero/swap analytics equate D_Mod = D_Mac. When hedging cash bonds with Treasury or Bund futures, desks scale cheapest-to-deliver (CTD) bond DV01 by the exchange conversion factor.

Differentiating the street pricing formula P_dirty(y) = ∑ [CF_k × (1 + y ÷ m)^(−t_k)] with respect to annual yield y reveals the exact calculus architecture of duration, where t_k = w + k − 1 counts periods to receipt. Applying the power rule yields ∂P_dirty ÷ ∂y = −[1 ÷ (1 + y ÷ m)] × ∑ [(t_k ÷ m) × PV(CF_k)]. Dividing by −P_dirty isolates Modified Duration as D_Mod = −(1 ÷ P_dirty) × (∂P_dirty ÷ ∂y) = D_Mac ÷ (1 + y ÷ m), where Macaulay Duration equals [∑ (t_k ÷ m) × PV(CF_k)] ÷ P_dirty. For a par bond on a coupon date, this sum reduces to the closed-form annuity identity D_Mod = [1 − (1 + y ÷ m)^(−N)] ÷ y. Across option-free bonds, Modified Duration lengthens with maturity (approaching 1 ÷ y asymptotically for perpetuities), shortens with higher coupons or higher yields, and jumps upward discontinuously on ex-coupon dates.

Ignoring portfolio DV01 and unhedged duration mismatch triggered one of history's fastest banking collapses at Silicon Valley Bank (SVB) in March 2023. Flooded with zero-cost venture deposits during 2020–2021, SVB invested roughly $91.3 billion into long-dated agency mortgage pass-throughs and 10-year Treasuries inside its Held-to-Maturity (HTM) book at a weighted-average yield near 1.64%, alongside $26 billion in Available-for-Sale (AFS) securities, creating well over $55 million in unhedged portfolio DV01. Compounding the error, management terminated over $15 billion of protective pay-fixed interest-rate swaps during 2022 to harvest short-term accounting gains just as Federal Reserve tightening accelerated. When intermediate and long yields climbed roughly 300 bps—further lengthened by mortgage prepayment slowdown—SVB's unhedged DV01 translated directly into more than $17.5 billion of economic mark-to-market losses, eclipsing its $16.3 billion tangible common equity and forcing receivership on March 10, 2023.

Experienced risk managers vigilantly police three major practitioner traps when deploying duration metrics across live institutional portfolios. First, analytical Modified Duration assumes promised cashflows remain completely invariant as yields move, rendering it invalid for callable corporates, putable bonds, and agency MBS; desks substitute finite-difference Effective Duration D_Eff = (P_− − P_+) ÷ (2 × P_dirty × Δy) evaluated on an option-pricing lattice holding OAS constant. Second, in lower-rated BB and B high-yield credit, empirical price sensitivity to Treasury yields diverges sharply from analytical Modified Duration because rising risk-free yields during economic expansions frequently coincide with tightening credit spreads—requiring separate Spread Duration (CS01) and empirical beta-adjusted Treasury hedges. Third, even an option-free Treasury hedge drifts out of DV01 balance as large yield moves alter curvature or coupon dates roll overnight, requiring disciplined dynamic rebalancing.

Inside Bondy's workstation, fixed-income traders control linear rate exposure across multi-currency portfolios using the Bondy DV01/Convexity Risk Ladder. The live desk blotter aggregates position-level dirty-price DV01 across physical sovereigns, corporate credit tranches (cleanly separating Treasury rate IR-DV01 from credit spread CS01), interest-rate swaps, and CTD-adjusted sovereign futures in real time. Analysts highlight any unhedged cash bond block and invoke the Hedge Sizing Solver, which calculates the exact par notional of an on-the-run benchmark Treasury—or exact integer contract counts of CME TU, FV, TY, or WN futures incorporating live conversion factors and implied repo rates—required to flatten net desk DV01, while generating automated pre-close alerts whenever upcoming ex-coupon rolls threaten to spike overnight portfolio duration and hedge slippage.

## Key Institutional Formula

```text
D_Mac = [∑_{k=1}^N (t_k ÷ m) × PV(CF_k)] ÷ P_dirty | D_Mod = D_Mac ÷ (1 + y ÷ m), DV01 = D_Mod × P_dirty × 0.0001
```

## Worked Desk Example

Desk Scenario: Computing exact duration and Dollar DV01 on $100,000,000 notional of a 4.500% semi-annual 5-Year US Treasury Note maturing 30-Apr-2031, settling Friday 31-Jul-2026 (mid-period: 92 of 184 days accrued in 30-Apr-2026 to 31-Oct-2026 window, w = 0.5000, N = 10 coupons) at YTM = 4.000%. 1. Dirty versus Clean Valuation: Discounting 10 flows at t_k = 0.5, 1.5, ..., 9.5 semi-annual periods gives P_dirty = 103.263041; subtracting AI = 2.2500 × (92 ÷ 184) = 1.125000 leaves P_clean = 102.138041. 2. Macaulay & Modified Duration: Time-weighted present value ∑ [(t_k ÷ 2) × PV(CF_k)] = 442.906350, yielding D_Mac = 442.906350 ÷ 103.263041 = 4.289108 years and D_Mod = 4.289108 ÷ 1.0200 = 4.205008. 3. True Dirty Dollar DV01: Scaling by dirty invoice value gives DV01 = 4.205008 × ($103,263,041) × 0.0001 = $43,422.19/bp (matching exact ±0.5 bp finite-difference revaluation). 4. Desk Takeaway: Multiplying D_Mod by clean market value ($102,138,041) would miscalculate DV01 at $42,949.13/bp—understating hedge size by $473.06/bp ($47,306 error across a 100 bp move).

## Did You Know?

On a coupon payment date, a bond's Macaulay and Modified Duration jump upward instantaneously—not downward—because the maturing coupon's zero-year weight drops out of the present-value-weighted average of remaining distant cashflows. Even a perpetual fixed-rate bond (consol) maturing at infinity possesses a strictly finite coupon-date Modified Duration equal to 1 ÷ y (25.00 years at a 4.00% yield) and Macaulay Duration equal to (1 + y ÷ m) ÷ y.

## Key Takeaways

- Macaulay Duration measures PV-weighted cashflow timing in years; Modified Duration measures percentage dirty-price sensitivity per unit yield shift.
- Dollar DV01 must scale Modified Duration by full dirty invoice value (P_dirty), as scaling by P_clean understates true rate sensitivity.
- Analytical Modified Duration breaks down when cashflows depend on rates; callable bonds and MBS require OAS-constant Effective Duration.
- Credit portfolios separate Treasury rate DV01 from credit spread CS01 because empirical rate duration compresses in high-yield debt.

## Mastery Check

**Q:** A $5,000,000 bond position has a Modified Duration of 6.0 years and trades at par. Approximately what is its DV01?

- A. $300 / bp
- B. $3,000 / bp
- C. $30,000 / bp
- D. $600 / bp

<details><summary>Show Answer & Explanation</summary>

**Answer:** B — DV01 = $5,000,000 × 6.0 × 0.0001 = $3,000 per 1 basis point move.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
