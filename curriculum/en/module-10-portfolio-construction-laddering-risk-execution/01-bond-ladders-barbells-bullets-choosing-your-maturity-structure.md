# Bond Ladders, Barbells & Bullets: Choosing Your Maturity Structure

> **Module 10:** Portfolio Construction, Laddering & Risk Execution · **Level:** Portfolio · **Est. Reading:** 24 min · **Bondy Lab:** `[LAD]`

_Balancing reinvestment risk, liquidity, and convexity across maturity buckets._

On an institutional fixed-income desk, choosing between a bullet, a barbell, and a bond ladder is fundamentally a decision about how to distribute cash-flow dispersion and key-rate exposure across the yield curve while holding headline portfolio duration constant. Two sovereign or investment-grade corporate portfolios can share an identical modified duration of 4.30 years and identical average credit ratings yet deliver sharply different total returns when the term structure shifts, twists, or reshapes its curvature. Market microstructure amplifies these structural choices: primary dealer liquidity concentrates heavily in on-the-run benchmark US Treasury tenors—specifically the 2-year, 5-year, 10-year, and 30-year points—where bid-ask spreads typically trade as tight as 0.25 to 0.50 thirty-seconds of a point and overnight repo financing often trades 'special' below general collateral rates. Consequently, maturity structure governs not only yield-curve risk budgeting and convexity capture, but also roll-down carry, liquidity execution costs, and collateral financing efficiency.

Constructing these structures properly requires close attention to settlement mechanics, day-count conventions, and rung-weighting methodology. Following the May 2024 market-wide settlement transition, US Treasuries and USD corporate bonds both settle T+1, though sovereigns accrue interest under ACT/ACT ICMA conventions whereas most corporate debentures accrue on a 30/360 basis. When building a bond ladder across 1-year to 10-year maturities, retail accounts commonly use equal-par weighting—allocating, say, $10 million par per annual rung—which inadvertently concentrates roughly 38% to 45% of total portfolio DV01 in the longest three rungs. Institutional treasury desks therefore distinguish equal-par ladders from equal-DV01 ladders, which scale up par notionals in shorter maturities so every annual bucket contributes uniform dollar rate sensitivity. Similarly, comparing an intermediate bullet against a duration-matched barbell requires solving for exact market-value wing weights and quantifying the initial yield give-up typically charged by concave curves in exchange for higher positive convexity.

Mathematically, the structural distinction between bullets and barbells arises directly from cash-flow time variance around Macaulay duration. Let M² = ∑ w_i × (t_i − MacDur)² denote the present-value-weighted dispersion of cash-flow receipt times t_i. For a standard semi-annual option-free portfolio yielding y, convexity relates directly to dispersion through Conv ≈ (MacDur² + M² + MacDur ÷ (1 + y ÷ 2)) ÷ (1 + y ÷ 2)². Concentrating exposure in a single zero-coupon or par bullet keeps M² near zero, minimizing convexity for a given duration, whereas splitting market value across short and long barbell wings maximizes M² while keeping linear duration w_s × ModDur_s + w_l × ModDur_l = ModDur_bullet unchanged. In a DV01-neutral butterfly (long barbell, short bullet), small parallel yield shifts Δy generate second-order convexity P&L of ≈ 0.5 × ΔConv × (Δy)² × MV, while non-parallel curve twists generate first-order key-rate P&L driven by relative wing movements.

The 2023–2024 US Treasury regime shift vividly demonstrated how carry, curvature, and twist dynamics interact in live barbell-versus-bullet trades. In July 2023, the 2s/10s Treasury curve reached a deep inversion near −108 bps as 2-year yields traded around 4.95%, 5-year belly notes yielded roughly 4.18%, and 10-year notes sat near 3.87%. Desks structuring duration-matched 2Y/10Y barbells against 5Y bullets allocated roughly 60% to 65% of market value into high-yielding 2-year notes, softening traditional barbell carry drag despite negative roll-down past the front-end inversion peak. When disinflation prompted the Federal Reserve to initiate easing with a 50 bps cut on September 18, 2024, the curve bull-steepened sharply and dis-inverted past +10 bps as 2-year yields plunged toward 3.60% while 10-year yields held near 3.70%. Duration-neutral barbells harvested substantial capital gains on their heavy front-end par allocation alongside elevated realized convexity during 15-to-20 bps intraday yield swings, outperforming static 5-year bullets.

Practitioners must navigate several subtle structural traps before deploying barbells or ladders in live mandates. First, textbook barbell convexity superiority holds cleanly for option-free sovereigns; populating long barbell wings or ladder rungs with callable corporate bonds or agency mortgage-backed securities introduces embedded short call options whose negative convexity caps upside rallies and accelerates prepayment reinvestment drag when yields fall. Second, positive portfolio convexity does not protect a barbell against adverse butterfly curvature moves: if the 5-year belly rallies 15 bps while 2-year and 10-year wings remain unchanged, a duration-neutral barbell incurs immediate mark-to-market losses relative to the bullet despite higher M². Third, passage of time causes asymmetric duration drift—a 2-year barbell wing loses half its duration over 12 months while a 10-year wing decays far more slowly—requiring scheduled DV01 rebalancing whose bid-ask transaction costs (often 5 to 12 bps in off-the-run credit) must be budgeted upfront.

Inside the Bondy Ladder/Barbell Structure Builder, a portfolio analyst translates this theory into an auditable pre-trade workflow in four steps. First, the analyst selects the target mandate notional, reference sovereign or corporate curve, and headline modified duration constraint. For ladder mandates, toggling between 'Equal-Par' and 'Equal-DV01' modes immediately recalculates par notional allocations, bucketed Key-Rate Durations across 1Y to 10Y tenors, and projected quarterly coupon-reinvestment waterfalls. For active curve positioning, the Barbell-versus-Bullet optimizer solves linearly for DV01-neutral wing weights, displays annualized carry and 12-month roll-down bps against net convexity pick-up ΔConv, and renders a two-dimensional P&L surface across parallel shifts and 2s/5s/10s twist scenarios so the PM can verify break-even yield volatility before staging executable order tickets.

## Key Institutional Formula

```text
ModDur_barbell = w_s × ModDur_s + w_l × ModDur_l = ModDur_bullet (w_s + w_l = 1) | Conv ≈ (MacDur² + M² + MacDur ÷ (1 + y ÷ 2)) ÷ (1 + y ÷ 2)² where M² = ∑ w_i × (t_i − MacDur)² | ΔP_butterfly ≈ 0.5 × (Conv_barbell − Conv_bullet) × (Δy)² × MV
```

## Worked Desk Example

Desk Scenario: On October 15, 2024, a US Treasury PM compares a $100,000,000 market-value 5-year UST Bullet (ModDur = 4.30, Convexity = 21.20, YTM = 4.02%) against a duration-neutral 2-year / 10-year UST Barbell using 2Y notes (ModDur = 1.90, Convexity = 4.50, YTM = 3.85%) and 10Y notes (ModDur = 7.90, Convexity = 73.80, YTM = 4.10%). 1. Duration-Neutral Barbell Weights & DV01: Solving 1.90 × w₂ + 7.90 × (1 − w₂) = 4.30 yields w₂ = (7.90 − 4.30) ÷ (7.90 − 1.90) = 3.60 ÷ 6.00 = 0.60 ($60,000,000 in 2Y, DV01 = $11,400/bp) and w₁₀ = 0.40 ($40,000,000 in 10Y, DV01 = $31,600/bp), matching the Bullet's aggregate ModDur of 4.30 and DV01 of $43,000/bp. 2. Carry Give-Up vs. Convexity Pick-Up: Barbell market-value weighted YTM = (0.60 × 3.85%) + (0.40 × 4.10%) = 2.31% + 1.64% = 3.95%, creating an initial yield give-up of 3.95% − 4.02% = −0.07% (−7.0 bps or −$70,000/year), while Barbell Convexity = (0.60 × 4.50) + (0.40 × 73.80) = 2.70 + 29.52 = 32.22, delivering ΔConv = 32.22 − 21.20 = +11.02. 3. Parallel −150 bps Rate Shock P&L: Under an instantaneous Δy = −0.0150 parallel rally, first-order duration gains match at +$6,450,000 (+6.45%), while second-order convexity adds 0.5 × 21.20 × (−0.0150)² × $100,000,000 = +$238,500 to the Bullet (total +$6,688,500) versus 0.5 × 32.22 × (−0.0150)² × $100,000,000 = +$362,475 to the Barbell (total +$6,812,475), generating +$123,975 (+12.40 bps) of pure convexity outperformance. 4. Desk Takeaway: Because 1-year parallel break-even yield volatility is √((2 × 0.0007) ÷ 11.02) ≈ ±112.7 bps, the Barbell outperforms the 5Y Bullet over a 12-month horizon whenever realized parallel rate moves exceed ±112.7 bps or the 2s/10s curve bull-steepens.

## Did You Know?

Since 1985, the US Treasury's STRIPS program has enabled primary dealers to separate and reconstitute individual coupon and principal cash flows on eligible notes and bonds whenever the sum of zero-coupon pieces trades away from the underlying coupon issue by even a fraction of a basis point. During episodes of acute curve repositioning, on-the-run 5-year and 10-year notes frequently trade 'special' in overnight repo at financing rates 50 to 200 bps below general collateral, materially shifting the net carry economics of shorting the belly in a leveraged 2s/5s/10s butterfly.

## Key Takeaways

- Equal-par bond ladders concentrate a disproportionate share of portfolio DV01 in the longest rungs, whereas equal-DV01 ladders overweight short-maturity par notionals to equalize bucketed rate risk.
- Barbells maximize cash-flow time dispersion M² relative to duration-matched bullets, generating higher positive convexity that markets typically price via a modest initial yield give-up on normal concave curves.
- In a DV01-neutral barbell-versus-bullet butterfly, realized parallel rate volatility exceeding √(2 × CarryCost ÷ ΔConv) allows second-order convexity gains to overcome annual negative carry.
- Positive convexity does not insulate a barbell from non-parallel butterfly curvature richening in the belly or from asymmetric wing duration drift, requiring periodic Key-Rate Duration monitoring and cost-aware rebalancing.

## Mastery Check

**Q:** Which maturity structure maximizes positive convexity for a given target portfolio duration?

- A. Bullet
- B. Barbell
- C. Cash-only
- D. Single floating-rate note

<details><summary>Show Answer & Explanation</summary>

**Answer:** B — Because convexity grows roughly with maturity squared, combining short + very long bonds (Barbell) yields higher convexity than a same-duration Bullet.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
