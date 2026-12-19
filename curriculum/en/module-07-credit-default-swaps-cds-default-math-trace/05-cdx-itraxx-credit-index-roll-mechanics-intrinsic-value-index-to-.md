# CDX & iTraxx Credit Index Roll Mechanics: Intrinsic Value, Index-to-Constituent Basis & On-the-Run Rolls

**Module 07:** Credit Default Swaps (CDS), Default Math & TRACE  
**Level:** Desk Quant · **Estimated Time:** 19 min · **Interactive Lab:** [Bondy `PORT`](https://bondy.aulenor.com/app/)

> Decompose semiannual CDX and iTraxx index roll spreads into curve maturity extension, constituent credit migration, and flow-driven index-to-constituent skew arbitrage.

---

Every March 20 and September 20, benchmark credit indices—most notably CDX.NA.IG (125 equal-weighted North American investment-grade issuers), CDX.NA.HY (100 high-yield issuers), iTraxx Europe Main (125 European IG issuers), and iTraxx Crossover (75 European sub-IG issuers)—roll into a newly issued on-the-run (OTR) series. Within days of launch, secondary liquidity, dealer market-making inventory, and index option open interest migrate heavily out of the 4.5-year off-the-run (OFR) contract into the fresh 5.25-year OTR maturity. Passive benchmarks and macro overlay portfolios must decide whether to execute the roll to preserve liquidity or hold seasoned series to capture carry.

The quoted spread differential between the new OTR series and the outgoing OFR series decomposes into three rigorous pricing drivers: maturity extension, constituent substitution, and technical skew. Maturity extension typically widens the roll whenever the 4.5Y-to-5.25Y credit curve slopes upward, reflecting conditional survival risk over an additional six months. Constituent substitution normally works in the opposite direction for IG indices: issuers downgraded to high yield, rendered illiquid, or impaired by corporate actions exit the index committee's selection pool and are replaced by solidly rated IG names, mechanically tightening the intrinsic spread of the incoming basket.

To value an index relative to its underlying single-name universe, desk quants compute the index's theoretical intrinsic spread as the RPV01-weighted average par spread of its N equal-weighted constituents rather than a naive arithmetic mean. Because wider-spread constituents exhibit shorter risky durations (lower RPV01) due to higher implied hazard rates, an arithmetic average overstates true intrinsic spread in dispersed portfolios. Exact intrinsic pricing requires equating the portfolio upfront value of the index contract to the sum of the N individual constituent upfront values discounted on a unified OIS curve, isolating pure relative-value discrepancy.

The difference between the traded market index spread and its RPV01-weighted intrinsic spread defines the index-to-constituent skew (or index basis). Macro risk-off shocks commonly trigger surges in index protection buying from multi-asset funds seeking instant beta hedges, pushing the traded index spread significantly wider than single-name intrinsic (positive skew). Authorized index arbitrage desks exploit extreme positive skew by selling protection on the cheap OTR index and buying protection across all 125 single-name constituents, locking in mark-to-market convergence while managing jump-to-default convexity and bid-ask slippage on illiquid single-name legs.

Executing an OTR roll on equal notional alters a portfolio's credit duration profile because the new 5.25Y series carries roughly 9% to 11% higher RPV01 than the seasoning 4.5Y series. Portfolio managers running strict CS01 risk budgets must execute duration-neutral rolls—scaling down OTR notional by the ratio RPV01_OFR / RPV01_OTR—whereas benchmarked funds rolling dollar-for-dollar accept an immediate step-up in spread sensitivity. On the March 20 or September 20 roll date itself, clean upfront valuation governs the principal cash wire on the new series because zero accrual days have elapsed.

## Key Institutional Formula

```text
S_intrinsic = [Σ(i=1..N) w_i × S_i × RPV01_i] / [Σ(i=1..N) w_i × RPV01_i] ; Skew = S_index − S_intrinsic ; Roll Spread = ΔS_curve + ΔS_constituents + ΔSkew
```

## Worked Desk Example

On the March 20 IMM roll date (zero accrued days), a long-risk credit fund rolls $100,000,000 equal notional out of off-the-run CDX.NA.IG Series 45 (4.5Y remaining, standard coupon 100 bps, market spread 54.00 bps, RPV01 = 4.1800) into new on-the-run Series 46 (5.25Y, coupon 100 bps, RPV01 = 4.6200). Six-month maturity extension adds +5.50 bps to the surviving portfolio (to 59.50 bps). Three downgraded constituents averaging 180.00 bps (at 5Y equivalent duration) are replaced by three solid IG entrants averaging 80.00 bps, shifting intrinsic spread by (3 / 125) × (80.00 − 180.00) = 0.024 × (−100.00) = −2.40 bps to 57.10 bps. Macro hedging flow prices S46 at a +0.90 bp positive skew, setting the S46 market spread at 58.00 bps (+4.00 bps roll). Step 1 (Close S45 by buying protection at 54.00 bps): Trader receives $100,000,000 × ((100 − 54) / 10,000) × 4.1800 = $1,922,800. Step 2 (Enter S46 by selling protection at 58.00 bps): Trader pays $100,000,000 × ((100 − 58) / 10,000) × 4.6200 = $1,940,400. Step 3 (Net Roll Cash & Risk): The fund wires a net $17,600 ($1,940,400 − $1,922,800), while its CS01 rises by $4,400/bp from $41,800/bp to $46,200/bp.

## Mastery Check

**Q:** An index arbitrage desk observes 5Y iTraxx Europe Main trading at 64.50 bps while the RPV01-weighted intrinsic spread of its 125 equal-weighted constituents is 61.50 bps. The desk enters a $200,000,000 notional skew arbitrage ($1,600,000 per single name) and unwinds after the skew converges entirely to 0.00 bps at a realized RPV01 of 4.5000 on both legs. Ignoring carry and bid-ask costs, what is the trade positioning and exact convergence P&L?

- **A.** Buy index protection and sell single-name protection; +$270,000 P&L
- **B.** Sell index protection and buy single-name protection; +$180,000 P&L
- **C.** Sell index protection and buy single-name protection; +$270,000 P&L
- **D.** Buy index protection and sell single-name protection; +$90,000 P&L

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** Sell index protection and buy single-name protection; +$270,000 P&L

Because the index spread (64.50 bps) exceeds intrinsic spread (61.50 bps) by a +3.00 bp positive skew, index protection is rich (the index is cheap in price). The arbitrage desk sells $200,000,000 of index protection to earn 64.50 bps and buys $1,600,000 of protection across each of the 125 constituents ($200,000,000 total) paying 61.50 bps. When the 3.00 bp skew collapses to 0.00 bps at RPV01 = 4.5000, convergence P&L = $200,000,000 × (3.00 / 10,000) × 4.5000 = $60,000 × 4.5000 = $270,000.

</details>
