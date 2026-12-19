# Duration Times Spread (DTS) Risk Budgeting: Cross-Sector Credit Volatility Scaling & Portfolio Allocation

**Module 10:** Portfolio Construction, Laddering & Risk Execution  
**Level:** Portfolio · **Estimated Time:** 18 min · **Interactive Lab:** [Bondy `RISK`](https://bondy.aulenor.com/app/)

> Implements Duration Times Spread (DTS) risk budgeting to normalize credit excess-return volatility across spread regimes, rating tiers, and multi-sector tracking-error optimizations.

---

Traditional credit risk metrics such as notional market-value caps and Spread DV01 (CS01) fail dramatically when comparing risk across rating tiers or shifting macroeconomic spread regimes. Allocating equal Spread DV01 to an AA-rated utility trading at an OAS of 55 bps and a single-B issuer trading at 440 bps assumes both credits exhibit identical absolute basis-point spread volatility. Empirically, as demonstrated by Ben Dor et al. (2007) across decades of corporate credit data, basis-point spread changes scale linearly with the prevailing spread level (σ_{Δs} ≈ σ_rel × s). In other words, relative percentage spread volatility (Δs / s) is vastly more stable across sectors, ratings, and market stress episodes than absolute basis-point volatility.

Because a bond's instantaneous excess return over duration-matched Treasuries due to spread movement equals −SD × Δs (where SD is Option-Adjusted Spread Duration), substituting Δs = s × (Δs / s) yields Excess Return ≈ −(SD × s) × (Δs / s) = −DTS × (Δs / s). Duration Times Spread (DTS = SD × OAS) therefore serves as the exact linear beta converting percentage spread shocks into portfolio return volatility: σ_{ExcessReturn} = DTS × σ_rel. Two credits with completely different maturity and rating profiles—for instance, a 10-year BBB bond with SD = 8.0 and OAS = 150 bps (DTS = 1,200 bps-years) and a 4-year BB bond with SD = 3.2 and OAS = 375 bps (DTS = 1,200 bps-years)—deliver virtually identical excess-return volatility.

Unlike backward-looking rolling EWMA covariance matrices on absolute spread changes—which lag dangerously entering a crisis and remain artificially bloated long after spreads normalize—DTS embeds an instantaneous, market-implied volatility scaling mechanism. If a credit widens overnight from 120 bps to 240 bps at constant 6.0-year spread duration, its DTS immediately doubles from 720 to 1,440 bps-years, signaling double the forward excess-return volatility on day one without waiting for trailing 252-day return windows to accumulate observations. Conversely, as spreads compress during benign recoveries, DTS scales down risk estimates automatically, preventing pro-cyclical over-leveraging at tight valuations if managers target a fixed excess-return Sharpe ratio.

In multi-sector fixed-income portfolio construction (spanning IG Corporates, High Yield, Hard-Currency EM, and Securitized Credit), PMs allocate active Tracking Error (TE) budgets in Active DTS units: Active_DTS_i = w_i × DTS_i − w_{b,i} × DTS_{b,i}. Under a sector-level relative spread volatility matrix Σ_rel, total credit excess-return variance is governed by the quadratic form (w ∘ DTS)ᵀ Σ_rel (w ∘ DTS). This framework allows a risk committee to verify immediately whether a tactical 'up-in-yield, short-in-duration' crossover trade into High Yield genuinely preserves active credit beta or inadvertently inflates tail risk relative to the IG benchmark.

Desk practitioners enforce two critical boundary conditions where linear DTS proportionality breaks down. First, at ultra-tight spread floors (< 30 to 40 bps in supranationals, covered bonds, or short-dated AA paper), liquidity noise and swap-spread technicals create a non-zero basis-point volatility floor, so desks impose a minimum OAS floor (typically 35–50 bps) inside DTS calculations to avoid over-leveraging ultra-low-spread carry trades. Second, once distressed credits widen past ~1,000 to 1,200 bps OAS (or dollar prices drop below 70–75), bonds trade on jump-to-default recovery value rather than yield spread; analytical spread duration collapses artificially while true return volatility approaches equity-like price volatility (15%–30% annualized), requiring a switch from DTS to empirical dollar-price/recovery VaR.

## Key Institutional Formula

```text
DTS_i = SD_i × OAS_i  |  σ_{R,i} = DTS_i × σ_{Δs/s, i}  |  σ_{Portfolio}^2 = ∑i ∑j (w_i × DTS_i) × (w_j × DTS_j) × σ{rel,i} × σ{rel,j} × ρ_{ij}  |  CCR_i = (w_i × DTS_i × [Σ_rel (w ∘ DTS)]i) ÷ σ{Portfolio}
```

## Worked Desk Example

Desk Scenario: A $1,000,000,000 multi-sector credit portfolio is allocated 75% ($750,000,000) to Sleeve A (IG Corporates: SD_A = 8.00 years, OAS_A = 100 bps) and 25% ($250,000,000) to Sleeve B (EM / Crossover HY: SD_B = 3.60 years, OAS_B = 400 bps). Annualized relative spread volatility is σ_rel = 30.0% for both sleeves, with cross-sleeve relative-spread correlation ρ_{AB} = 0.50.
Step 1 (Sleeve & Portfolio DTS): DTS_A = 8.00 × 100 bps = 800 bps-years (8.00%); weighted DTS contribution = 0.75 × 800 = 600 bps-years (6.00%). DTS_B = 3.60 × 400 bps = 1,440 bps-years (14.40%); weighted DTS contribution = 0.25 × 1,440 = 360 bps-years (3.60%). Portfolio DTS = 600 + 360 = 960 bps-years (9.60%). Notice Sleeve B is only 13.04% of portfolio Spread DV01 (0.90 ÷ 6.90 yrs) yet 37.50% of portfolio DTS!
Step 2 (Weighted Standalone Volatilities): a = w_A × DTS_A × σ_rel = 6.00% × 0.30 = 1.80% (180.0 bps); b = w_B × DTS_B × σ_rel = 3.60% × 0.30 = 1.08% (108.0 bps).
Step 3 (Exact Portfolio Credit Volatility & Component Risk): σ_P^2 = 180^2 + 108^2 + 2 × 0.50 × 180 × 108 = 32,400 + 11,664 + 19,440 = 63,504 bps^2 ⇒ σ_P = √63,504 = 252.00 bps = 2.52% ($25,200,000 annualized excess-return volatility). Component Contributions to Risk: CCR_A = (32,400 + 9,720) ÷ 252 = 167.14 bps (66.33% of risk); CCR_B = (11,664 + 9,720) ÷ 252 = 84.86 bps (33.67% of risk).

## Mastery Check

**Q:** A credit PM trims a $50,000,000 market-value position in an IG BBB bond (Spread Duration = 7.50 years, OAS = 160 bps) and rotates into a BB High-Yield bond (Spread Duration = 4.00 years, OAS = 375 bps), parking residual cash in zero-DTS T-bills while hedging interest-rate duration separately with Treasury futures. Assuming identical relative spread volatility across both credits, what exact market-value allocation to the BB bond keeps total dollar DTS unchanged?

- **A.** $21,333,333
- **B.** $40,000,000
- **C.** $50,000,000
- **D.** $93,750,000

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** $40,000,000

The BBB bond has DTS_BBB = 7.50 × 160 bps = 1,200 bps-years (12.00%), generating Dollar DTS = $50,000,000 × 0.1200 = $6,000,000. The BB bond has DTS_BB = 4.00 × 375 bps = 1,500 bps-years (15.00%). Matching Dollar DTS requires V_BB × 0.1500 = $6,000,000 ⇒ V_BB = $6,000,000 ÷ 0.1500 = $40,000,000 (with $10,000,000 held in T-bills). Notably, naive Spread-DV01 matching ($50M × 7.50 ÷ 4.00 = $93,750,000) would increase true credit excess-return volatility by 2.34×!

</details>
