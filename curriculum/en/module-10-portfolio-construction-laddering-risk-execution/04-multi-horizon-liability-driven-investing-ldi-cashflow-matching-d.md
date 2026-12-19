# Multi-Horizon Liability-Driven Investing (LDI): Cashflow Matching, Duration/Convexity Immunization & Surplus Risk

**Module 10:** Portfolio Construction, Laddering & Risk Execution  
**Level:** Portfolio · **Estimated Time:** 21 min · **Interactive Lab:** [Bondy `LAD`](https://bondy.aulenor.com/app/)

> Structures pension and insurance LDI portfolios across exact cashflow dedication, Redington dollar-duration/convexity immunization, key-rate overlays, and repo/swap collateral liquidity buffers.

---

Liability-Driven Investing (LDI) shifts institutional performance measurement from asset-only benchmark tracking error to economic Surplus Risk—the volatility of Funded Surplus (S = A − L) and Funded Ratio (A / L). For defined-benefit pension plans and life insurers, actuarial benefit obligations behave like ultra-long-duration, high-convexity, often inflation-linked bond portfolios discounted off high-grade corporate curves (under IAS 19 / ASC 715 accounting) or sovereign OIS/Treasury curves (for economic buyout valuation). Because unhedged liabilities carry modified durations of 12 to 22 years while traditional 60/40 portfolios carry effective rate durations below 4 years, unhedged interest rate rallies trigger severe balance-sheet deficits precisely when risk assets frequently falter.

Across near- to medium-term horizons (typically Years 1 through 10 to 15), where liability benefit outflows are highly predictable and physical zero-coupon or low-coupon supply is abundant, desks deploy Exact Cashflow Matching (Dedication) via linear programming. Starting from the longest maturity date within the dedicated window and working backward recursively, the optimizer selects the minimum-cost portfolio of non-callable Treasuries, STRIPS, and high-grade corporate bonds whose coupon and principal inflows exactly fund or slightly exceed projected monthly liability payouts without relying on reinvestment assumptions. Cashflow dedication eliminates yield-curve twist risk over the matched window, though credit downgrades and calls must be strictly filtered out to preserve deterministic cashflows.

Beyond 15 to 20 years—or when plans are underfunded and must allocate capital simultaneously to return-seeking growth assets to close deficits—full cashflow dedication becomes capital-prohibitive, requiring Redington Immunization and derivative overlays. Importantly, for any funded ratio other than 100%, matching percentage duration (D_A = D_L) fails to immunize dollar surplus; the desk must match Dollar Duration (A × D_A = L × D_L, or equivalently DV01_A = DV01_L) scaled by the target Liability Hedge Ratio. Under Redington's second-order condition for parallel yield shifts, local surplus non-deterioration (d²S / dy² > 0) additionally requires Asset Dollar Convexity to exceed Liability Dollar Convexity (A × C_A > L × C_L), preventing barbell liabilities from out-convexing bullet asset hedges.

Because real yield curves undergo steepenings, flattenings, and butterfly twists that violate Redington's parallel-shift assumption—where an overly wide asset barbell can actually lose surplus during a 10s30s steepener—institutional LDI desks decompose liability cashflows into a vector of Key-Rate DV01s (KRDs across 2Y, 5Y, 10Y, 20Y, and 30Y nodes) and inflation-breakeven sensitivities (IE01). Physical long-credit cores naturally provide credit-spread beta against AA accounting discount curves, while Treasury STRIPS, cleared receiver interest rate swaps, zero-coupon inflation swaps, and Treasury bond repo complete the ultra-long KRD profile without forcing liquidation of equity or private-credit growth sleeves.

Levered LDI overlays introduce acute liquidity and basis hazards, starkly illustrated during the September 2022 UK gilt crisis. Cleared receiver swaps and rolling gilt/Treasury repo lines require daily cash variation margin when yields spike; if yield rises outpace operational capital-call cycles from illiquid growth sleeves, forced deleveraging unwinds hedges at market troughs and crystallizes permanent funded-ratio impairment. Modern LDI governance therefore enforces explicit yield-buffer stress tests (maintaining liquid collateral waterfalls sized to withstand an instantaneous +250 to +350 bps parallel/steepening rate shock without selling illiquid assets) while actively managing swap-spread basis risk between OIS-discounted derivatives and physical sovereign/corporate liability discount curves.

## Key Institutional Formula

```text
ΔS = ΔA − ΔL ≈ −(DV01_A − DV01_L) × Δy_bps + 0.5 × (A × C_A − L × C_L) × (Δy)^2  |  Hedge_Ratio = DV01_A ÷ DV01_L  |  Surplus_Vol: σ_S = √(σ_A^2 + σ_L^2 − 2 × ρ_{AL} × σ_A × σ_L)
```

## Worked Desk Example

Desk Scenario: A corporate pension fund has Liability PV L = $800,000,000 (Modified Duration D_L = 14.50 years, Convexity C_L = 260.0) and Assets A = $720,000,000 (90.0% funded ratio; Surplus S = −$80,000,000). Assets consist of $432,000,000 (60%) in physical IG credit with D_B = 8.00 years and $288,000,000 (40%) in global equities with empirical rate duration D_E = 0.00. Management mandates raising the Liability Hedge Ratio to 85.0% of liability dollar duration using par 30-year cleared receiver swaps (Modified Duration D_swap = 20.00, DV01 = $2,000/bp per $1,000,000 notional).
Step 1 (Unhedged Dollar Duration Gap): DV01_L = $800,000,000 × 14.50 × 0.0001 = $1,160,000/bp. Unhedged DV01_A = $432,000,000 × 8.00 × 0.0001 = $345,600/bp. Unhedged Hedge Ratio = $345,600 ÷ $1,160,000 = 29.79%. Unhedged Surplus DV01 = −$814,400/bp (a −50 bps rate rally expands the deficit by ~$40,720,000).
Step 2 (Overlay Sizing): Target 85.0% hedged DV01_A = 0.85 × $1,160,000 = $986,000/bp. Required overlay DV01 = $986,000 − $345,600 = $640,400/bp. Receiver swap notional N = $640,400 ÷ $2,000 per $1M = $320,200,000.
Step 3 (Collateral Buffer Stress): Under an instantaneous +300 bps rate spike, variation margin outflow on the swap overlay ≈ 300 × $640,400 = $192,120,000 (moderated slightly by positive receiver swap convexity on rate sell-offs? Note: receiving fixed has positive convexity, reducing mark-to-market loss slightly below linear DV01, yet physical cash + repo-eligible collateral of at least ~$195,000,000 including initial margin haircuts must sit in the liquid LDI waterfall).

## Mastery Check

**Q:** An underfunded pension plan has $500,000,000 PV of liabilities with modified duration D_L = 16.00 years and $400,000,000 of total assets (80% funded). If the entire $400,000,000 asset pool is allocated across two physical Treasury STRIPS buckets—7-year STRIPS (D_1 = 7.00) and long STRIPS (D_2 = 27.00)—what exact dollar allocation to the D_2 = 27.00 STRIPS bucket achieves a 100% dollar-duration hedge (DV01_A = DV01_L)?

- **A.** $180,000,000
- **B.** $220,000,000
- **C.** $260,000,000
- **D.** $320,000,000

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** $260,000,000

Full dollar-duration immunization requires matching A × D_A = L × D_L, not percentage duration D_A = D_L. Liability dollar-years = $500,000,000 × 16.00 = $8,000,000,000 (DV01_L = $800,000/bp). Letting x represent the dollar allocation to D_2 = 27.00 STRIPS and ($400M − x) to D_1 = 7.00 STRIPS gives: 27x + 7($400,000,000 − x) = $8,000,000,000 ⇒ 20x + $2,800,000,000 = $8,000,000,000 ⇒ 20x = $5,200,000,000 ⇒ x = $260,000,000 (with $140,000,000 in 7Y STRIPS, giving effective asset duration D_A = 20.00 years). Choosing $180,000,000 erroneously matches D_A = 16.00 and leaves 20% of liability DV01 unhedged.

</details>
