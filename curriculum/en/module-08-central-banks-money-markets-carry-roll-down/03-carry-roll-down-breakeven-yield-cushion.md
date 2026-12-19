# Carry & Roll-Down + Breakeven Yield Cushion

> **Module 08:** Central Banks, Money Markets & Carry / Roll-Down · **Level:** Desk Quant · **Est. Reading:** 25 min · **Bondy Lab:** `[YAS]`

_Quantifying how much yields can rise before your 1-year total return turns negative._

Carry, Roll-Down, and the resulting Breakeven Yield Cushion constitute the primary ex-ante relative-value framework on institutional government bond, agency, and interest rate swap desks. Formally, total Carry plus Roll-Down measures the deterministic expected excess return of a financed fixed-income position over a specified holding horizon under the benchmark scenario of an unchanged yield curve—contrasting sharply with the forward-curve scenario, under which spot yields evolve along implied forwards and expected excess return collapses toward zero. Carry isolates the net running cash and pull-to-par income earned at a constant entry yield minus short-term financing cost, while Roll-Down captures the mark-to-market price appreciation (or depreciation) generated as the security ages into a shorter-maturity point on a sloped curve; dividing their sum by horizon modified duration yields the exact adverse yield backup a position can withstand before losing money.

Execution mechanics differ meaningfully between cash sovereign bonds and cleared OIS or IRS derivatives because cash bonds require balance-sheet funding in the repurchase agreement (repo) market. When a Treasury, Bund, or Gilt trader purchases a cash bond, the desk finances the full dirty settlement invoice price (Clean Price + Initial Accrued Interest, less a typical 1% to 2% dealer haircut) at the General Collateral (GC) or issue-specific ('special') term repo rate, accruing repo interest on an ACT/360 basis in USD and EUR (or ACT/365F in GBP and JPY) while earning bond coupon accrual on an ACT/ACT ICMA basis. By contrast, a par interest rate swap requires zero initial principal outlay aside from variation and initial margin, so swap carry reduces directly to the annualized spread between the fixed par swap rate and the rolling overnight RFR fixing scaled over the holding horizon.

Rigorous horizon decomposition separates constant-yield aging from curve-slope repricing without double-counting pull-to-par. Over holding horizon Δt, let P_const(T − Δt, y_0) denote the bond's clean price at remaining maturity T − Δt evaluated at its original entry yield y_0: Net Carry equals [ P_const(T − Δt, y_0) + Accrued(T − Δt) + Interim Coupons − P_dirty(0) ] − [ P_dirty(0) × r_repo × (Days ÷ D_repo) ], capturing both coupon-minus-repo income and deterministic pull-to-par on premium or discount bonds. Roll-Down then measures the price shift from re-valuing that seasoned T − Δt bond at the static curve's shorter-tenor yield y_curve(T − Δt): Roll-Down ≈ −D_mod(T − Δt) × [ y_curve(T − Δt) − y_0 ] + 0.5 × Convexity × (Δy_roll)². Crucially, (Net Carry + Roll-Down) ÷ D_mod(T − Δt) equals the horizon forward-minus-spot yield spread y_fwd(Δt, T − Δt) − y_curve(T − Δt), uniting cash financing math with forward-curve arbitrage.

The shift from the 2022–2023 yield-curve inversion to the 2024–2025 re-steepening cycle starkly demonstrated how carry and roll-down dictate macro trade survival. By mid-2023, after the FOMC raised its target band to 5.25%–5.50% while the 2s10s US Treasury curve inverted past −100 bps, 10-year Treasuries yielding roughly 3.85% to 4.10% financed at ~5.35% GC repo suffered −125 to −150 bps of annualized negative carry; simultaneously, along the inverted 2Y–5Y sector, aging down the curve meant rolling into higher shorter-dated yields (negative roll-down), leaving unhedged longs with a negative breakeven cushion that magnified losses as 10Y yields sold off to 5.02% in October 2023. Conversely, as Fed rate cuts between September 2024 and late 2025 brought GC repo down toward ~3.75%–4.35% and restored positive 2Y–5Y slope, positive net carry paired with +15 to +25 bps of 6-month belly roll-down restored healthy downside cushions.

Institutional relative-value desks police several costly practitioner pitfalls when screening carry-and-roll tables. First, assuming generic GC repo across all bonds ignores repo 'specialness': on-the-run (OTR) 5Y and 10Y Treasuries regularly trade 75 to 300 bps below GC ahead of auction reopenings or heavy futures CTD short covering, boosting levered long OTR carry while inflicting severe financing bleed on short OTR cash hedges whenever repo squeezes toward 0.00% or the −300 bp FICC fails penalty. Second, estimating carry loosely as 'yield minus repo' or computing repo on $100 par rather than a $110+ dirty price on high-coupon premium bonds introduces 15 to 40 bps of financing error. Finally, raw basis-point cushions can mislead if a curve node sits on a hyper-volatile policy-pivot point, so desks rank trades by Carry-to-Vol ((Carry + Roll) ÷ Delivered Yield Volatility) and weight curve steepeners to be carry-neutral.

Inside Bondy's workstation, portfolio managers and desk strategists operationalize this framework through the Bondy Carry & Roll-Down Horizon Scanner. The module computes exact 1-month, 3-month, 6-month, and 12-month net carry, pull-to-par, exact bond-price roll-down (including second-order convexity), and breakeven yield cushions simultaneously across global sovereign curves and cleared OIS par curves. Rather than defaulting to a flat overnight benchmark, the scanner ingests CUSIP-level Specific and GC Term Repo feeds alongside exact dirty settlement prices and haircut assumptions so OTR specialness drag on short hedges is surfaced immediately. Strategists then switch to the Carry-to-Vol Efficient Frontier Matrix to rank outright tenors, 2s5s10s butterflies, and matched-maturity asset swaps by breakeven cushion per unit of annualized curve volatility, pinpointing optimal risk-adjusted entry tenors.

## Key Institutional Formula

```text
Total Horizon Return (bps) = Net Carry + Roll-Down ≈ [ (Coupon + Pull-to-Par − Dirty Repo Cost) ÷ Par ] − [ D_mod(T − Δt) × Δy_roll ] | Breakeven Yield Cushion (bps) = (Net Carry + Roll-Down) ÷ D_mod(T − Δt)
```

## Worked Desk Example

Desk Scenario: Evaluating a 182-day (6-month semi-annual coupon cycle) levered long position in $100,000,000 par 5.0-Year US Treasury notes (4.40% coupon, priced at par 100.00 on a coupon date, y_5Y = 4.40%) financed in term GC repo at 3.60% (ACT/360), where the static 4.5-Year UST curve yield sits at y_4.5Y = 4.20% and horizon Modified Duration is D_mod(4.5Y) = 4.00 years ($40,000/bp DV01). 1. Net 6-Month Carry: Semi-annual coupon income equals $100,000,000 × (4.40% ÷ 2) = $2,200,000 (+220.0 bps of par), while 182-day ACT/360 repo interest on $100,000,000 dirty cash equals $100,000,000 × 0.0360 × (182 ÷ 360) = $1,820,000 (182.0 bps), leaving Net Carry = +38.0 bps (+$380,000). 2. Horizon Roll-Down: Aging 0.50 years down an unchanged curve shifts the note's yield by Δy_roll = 4.20% − 4.40% = −20.0 bps, generating first-order Roll-Down = −4.00 × (−20.0 bps) = +80.0 bps (+$800,000). 3. Total Return & Breakeven Cushion: Combining Carry and Roll-Down yields +38.0 + 80.0 = +118.0 bps (+$1,180,000); dividing by D_mod(4.5Y) = 4.00 gives a Breakeven Yield Cushion of 118.0 ÷ 4.00 = +29.50 bps above the 4.20% rolled yield. 4. Desk Takeaway: The 4.5Y Treasury yield can sell off up to 4.4950% at the 6-month horizon (+9.50 bps above the original 4.40% 5Y entry yield) before the levered position incurs a net mark-to-market loss.

## Did You Know?

Under the pure Local Expectations Hypothesis—where implied forward yields are unbiased predictors of future spot yields with zero term premium—every basis point of positive carry and roll-down on an upward-sloping yield curve is offset in expectation by the forward curve pricing in rising spot rates. Mathematically, harvesting positive carry and roll-down is equivalent to running a systematic short-forward-rate position that profits whenever realized spot yields rise by less than the horizon forward-spot spread.

## Key Takeaways

- Carry measures constant-yield running return (coupon accrual plus pull-to-par minus dirty-price repo cost), whereas Roll-Down captures capital appreciation from aging into a lower yield along an upward-sloping static curve.
- The Breakeven Yield Cushion—computed as (Net Carry + Roll-Down) ÷ Horizon Modified Duration—equals the exact horizon forward-minus-spot yield spread and quantifies how many basis points of sell-off a trade can absorb.
- Cash bond financing accrues on full dirty settlement prices (clean price plus accrued interest) and ACT/360 money-market day counts, making naive 'yield minus overnight rate' approximations hazardous on premium bonds.
- Issue-specific repo specialness on on-the-run benchmarks can dramatically boost long cash carry or devastate short cash bond hedges, requiring CUSIP-level term repo inputs and volatility-adjusted Carry-to-Vol ranking.

## Mastery Check

**Q:** A 5-year duration bond generates +100 bps of combined 1-year Carry & Roll-Down. How much can its yield rise over 1 year before total excess return hits zero?

- A. +5 bps
- B. +20 bps
- C. +50 bps
- D. +100 bps

<details><summary>Show Answer & Explanation</summary>

**Answer:** B — Breakeven Cushion = +100 bps / 5.0y ModDur = +20 bps.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
