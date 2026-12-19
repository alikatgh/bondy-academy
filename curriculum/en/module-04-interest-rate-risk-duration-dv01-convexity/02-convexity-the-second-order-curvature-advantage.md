# Convexity: The Second-Order Curvature Advantage

> **Module 04:** Interest Rate Risk: Duration, DV01 & Convexity · **Level:** Desk Quant · **Est. Reading:** 25 min · **Bondy Lab:** `[RISK]`

_Why linear duration understates rallies, overstates selloffs, and how callable bonds turn negatively convex._

Modified Duration approximates the curved price-yield relationship of a bond with a straight tangent line drawn at the current market yield. While accurate for one- to five-basis-point intraday oscillations, that linear tangent systematically underpredicts actual bond prices during large market moves in either direction because option-free bond prices lie strictly above their tangent line. Institutional quants quantify this favorable second-order curvature through Convexity, defined as the percentage-normalized second derivative of dirty price with respect to yield: C = (1 ÷ P_dirty) × (∂²P_dirty ÷ ∂y²). Economically, positive convexity measures the rate at which a bond's Modified Duration itself expands as yields fall—accelerating capital gains into rallies—and contracts as yields rise, braking capital losses during sell-offs. On sovereign derivatives and relative-value desks, positive convexity operates precisely like long gamma in options trading, commanding a measurable yield give-up in equilibrium.

Across global fixed-income asset classes, convexity spans an extraordinary spectrum from extreme positive curvature to hazardous negative curvature. Ultra-long sovereign benchmarks—including 30-year US Treasury STRIPS, 50-year UK Gilts, 40-year JGBs, and 100-year European century bonds—exhibit massive positive convexity scaling roughly with the square of maturity (C ≈ T²), making them indispensable hedging instruments for pension and insurer Liability-Driven Investment (LDI) portfolios whose long-dated actuarial liabilities balloon non-linearly when discount rates drop. At the opposite extreme, US Agency Mortgage-Backed Securities (FNMA and FHLMC 30-year pass-throughs) and callable corporate bonds trading near their call strikes exhibit acute negative convexity (C_Eff < 0). When mortgage rates rally, borrower refinancing waves accelerate prepayments (CPR spikes) at par 100, capping bond upside and shrinking duration just when investors want duration most, while rising rates freeze prepayments and extend duration into losses.

Expanding dirty bond price P_dirty(y + Δy) in a second-order Taylor series around initial market yield y establishes the fundamental curvature pricing law: ΔP_dirty ÷ P_dirty ≈ −D_Mod × Δy + 0.5 × C × (Δy)². Differentiating P_dirty(y) twice with respect to yield y produces the exact discrete-compounding analytical convexity equation: C = [∑ ((t_k × (t_k + 1) ÷ m²) × PV(CF_k))] ÷ [P_dirty × (1 + y ÷ m)²]. Because the squared shock (Δy)² ≥ 0 for every real yield shift Δy ≠ 0, the second-order adjustment +0.5 × C × (Δy)² adds a strictly positive return contribution whenever C > 0—cushioning downside losses when Δy > 0 and magnifying upside gains when Δy < 0. Taking expectations under yield-shift variance σ_y² = E[(Δy)²] establishes E[ΔP ÷ P] ≈ 0.5 × C × σ_y², quantifying why DV01-matched 2Y/30Y barbells outperform 10Y bullets whenever realized rate volatility exceeds initial yield give-up.

No modern security illustrated both the intoxicating upside and brutal asymmetry of ultra-long convexity more vividly than the Republic of Austria's 100-year sovereign century bond (0.85% coupon maturing June 30, 2120, ISIN AT0000A2HLC4). Issued near par in June 2020 with Modified Duration exceeding 55 years and analytical convexity approaching 4,200, the bond surged toward 139 per 100 par by December 2020 as long Eurozone yields compressed toward 0.40%—delivering equity-like windfalls amplified by expanding duration. When post-pandemic inflation forced the European Central Bank into rapid tightening during 2022–2023 and long Austrian yields rose above 2.50%–3.00%, the bond collapsed below 40 cents on the euro. Crucially, without positive convexity progressively compressing its Modified Duration from over 60 years down toward 28 years during the sell-off, a naive linear tangent projection from peak price would have implied an impossible negative bond price well below zero.

Practitioners trading convexity relative value must navigate unit-scaling conventions, carry-versus-volatility breakevens, and numerical noise in option-adjusted engines. First, institutional terminals differ in scaling conventions: raw mathematical convexity expresses C in years-squared (e.g., C = 420.81 for Δy in decimals), whereas Bloomberg YAS displays scaled convexity divided by 100 (4.208) so traders multiplying by percentage-point Δy shifts avoid a 100× decimal error. Second, buying convexity via a DV01-neutral 2Y/30Y barbell against a 10Y bullet normally incurs negative carry or yield give-up Δy_giveup when the curve is concave; desks solve for the breakeven parallel shift Δy_BE = √(2 × Δy_giveup ÷ ΔC) and compare it against implied swaption volatility before putting on the trade. Third, on callable bonds and MBS, finite-difference Effective Convexity C_Eff = (P_+ + P_− − 2 × P_0) ÷ [P_0 × (Δy)²] requires sufficiently wide ±15 to ±25 bp shocks so Monte Carlo prepayment noise does not corrupt second differences.

Inside Bondy's workstation, portfolio strategists evaluate second-order curvature payoffs directly within the Bondy DV01/Convexity Risk Ladder and Scenario Stress Tester modules. Loading a 10-year bullet benchmark alongside a DV01-neutral 2Y/30Y Treasury barbell displays raw years-squared Convexity, Bloomberg-scaled Convexity, and Dollar Gamma (dollar P&L boost per ±100 bp parallel shift), automatically solving for annual carry give-up and exact breakeven daily yield volatility in basis points. Fixed-income analysts then run the Scenario Stress Tester across ±50 bp, ±150 bp, and ±300 bp parallel rate shocks to compare first-order linear duration approximations, second-order Taylor duration-plus-convexity estimates, and exact full-revaluation discounted cashflow P&L side by side—isolating higher-order cubic tail residuals across ultra-long 30Y and 50Y sovereign strips.

## Key Institutional Formula

```text
C = [∑_{k=1}^N (t_k × (t_k + 1) ÷ m^2) × PV(CF_k)] ÷ [P_dirty × (1 + y ÷ m)^2] | ΔP_dirty ÷ P_dirty ≈ −D_Mod × Δy + 0.5 × C × (Δy)^2
```

## Worked Desk Example

Desk Scenario: Quantifying convexity P&L protection on $50,000,000 notional of an on-the-run 4.000% semi-annual 30-Year US Treasury Bond maturing 15-May-2056, settling Friday 15-May-2026 at par (P_dirty = 100.0000, y = 4.000%, N = 60 periods, AI = 0) across ±150 bp (±0.0150) yield shocks. 1. Duration & Convexity Parameters: Exact summation yields D_Mac = 17.728052 years, D_Mod = 17.380443, and raw analytical Convexity C = 420.812952. 2. Bear Shock (+150 bps to 5.500%): First-order linear duration predicts −17.380443 × 0.0150 = −26.0707% (−$13,035,332.50); adding convexity +0.5 × 420.812952 × (0.0150)^2 = +4.7341% (+$2,367,072.85) yields −21.3365% (−$10,668,259.65), closely tracking exact DCF revaluation P = 78.0830 (−21.9170% or −$10,958,498.25). 3. Bull Shock (−150 bps to 2.500%): Linear duration predicts +26.0707% (+$13,035,332.50); convexity adds the identical +4.7341% (+$2,367,072.85) for +30.8048% (+$15,402,405.36), closely matching exact DCF revaluation P = 131.5259 (+31.5259% or +$15,762,971.92). 4. Desk Takeaway: Positive curvature generates a $4,804,473.67 exact return asymmetry between −150 bp rallies (+$15.76M) and +150 bp sell-offs (−$10.96M), whereas linear duration erroneously predicts symmetric ±$13.04M outcomes.

## Did You Know?

Among bonds sharing identical Modified Duration, a dispersed two-bond barbell portfolio strictly possesses higher positive convexity than a concentrated single-maturity bullet bond because convexity scales quadratically with cashflow timing (t^2) while duration scales only linearly (t). On negative-convexity 30-year US agency mortgage pass-throughs, hedge rebalancing flows from MBS servicers and dealers selling Treasury futures as rates rise ('convexity hedging') can amplify 10-year Treasury sell-offs by an extra 15 to 25 bps during sharp bond market routs.

## Key Takeaways

- Convexity measures normalized second-order price curvature (∂²P/∂y² ÷ P_dirty), capturing how Modified Duration lengthens in rallies and shortens in sell-offs.
- The second-order Taylor adjustment +0.5 × C × (Δy)^2 is strictly positive for option-free bonds in both bull and bear rate moves.
- DV01-matched barbells deliver higher convexity than bullets because cashflow dispersion increases ∑ t^2 × PV weights relative to ∑ t × PV.
- Callable corporates near their strike and agency MBS suffer negative convexity, capping rally upside while accelerating sell-off duration extension.

## Mastery Check

**Q:** For an option-free 30Y Treasury experiencing a +100 bps yield jump, how does positive convexity affect price change vs. the linear duration estimate?

- A. Makes the loss larger
- B. Cushions the loss (smaller price drop)
- C. Has zero effect above 50 bps
- D. Reverses duration sign

<details><summary>Show Answer & Explanation</summary>

**Answer:** B — Positive convexity adds +½ × C × (Δy)² > 0, softening price declines when yields jump and amplifying gains when yields fall.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
