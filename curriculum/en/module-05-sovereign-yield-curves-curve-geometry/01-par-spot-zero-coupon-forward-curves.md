# Par, Spot (Zero-Coupon) & Forward Curves

> **Module 05:** Sovereign Yield Curves & Curve Geometry · **Level:** Desk Quant · **Est. Reading:** 24 min · **Bondy Lab:** `[GC]`

_Bootstrapping arbitrage-free zero rates and implied forward rates._

On an institutional fixed-income desk, 'the yield curve' is actually a triad of distinct but mathematically coupled representations: the par coupon curve, the zero-coupon spot curve, and the implied forward curve. Market screens quote par yields or yields to maturity on active coupon-bearing benchmarks, yet discounting an arbitrary cash flow stream at a single yield to maturity implicitly assumes every intermediate coupon can be reinvested at that identical flat rate. Across upward-sloping or inverted term structures, two sovereign bonds maturing on the exact same date with different coupons cannot consistently trade at the same yield to maturity without violating the law of one price—a discrepancy traders call the coupon effect. Consequently, sovereign market makers, swaps desks, and STRIPS arbitrageurs treat the discount factor vector d(t) and its corresponding zero-coupon spot rates as the true atomic pricing primitives from which every par bond, swap, and forward rate derives.

Constructing an arbitrage-free discount curve requires scrupulous alignment of settlement lags, day-count fractions, and compounding frequencies across global instruments. US Treasury notes settle T+1 and accrue semi-annually on an Actual/Actual ICMA basis, matching UK Gilts, whereas German Bunds and Swiss Eidgenossen pay annual coupons under Actual/Actual ICMA with T+2 settlement, and Japanese Government Bonds accrue semi-annually on an Actual/365 Fixed convention. In derivatives markets, overnight index swaps anchored to SOFR in dollars and ESTR in euros compound daily overnight fixings on an Actual/360 basis, whereas legacy six-month EURIBOR swaps pair annual 30/360 fixed legs against Actual/360 floating projections under dual-curve OIS discounting. Because liquid benchmarks exist only at discrete maturity pillars, quantitative desks bridge intermediate cash flow dates using monotone-convex splines, tension B-splines, or parametric Nelson-Siegel-Svensson curves engineered to preserve positive discount factors and smooth local forward rates.

Bootstrapping extracts zero-coupon discount factors recursively from sequential par benchmarks priced at 100.00. Given prior semi-annual discount factors d(t₁) through d(tₙ₋₁), a par bond maturing at Tₙ with annual coupon Cₙ satisfies 100 = (Cₙ÷2) × ∑d(tᵢ) + [100 + (Cₙ÷2)] × d(Tₙ), uniquely determining d(Tₙ) and the semi-annual spot rate zₙ = 2 × [d(Tₙ)^(−1÷n) − 1]. Once spot rates are known, no-arbitrage links adjacent maturities through implied forward rates: investing at spot rate z₁ until T₁ and rolling into forward rate f₁,₂ until T₂ must match investing directly at spot rate z₂, yielding (1 + z₂÷m)^(m×T₂) = (1 + z₁÷m)^(m×T₁) × (1 + f₁,₂÷m)^(m×ΔT). Geometrically, when the par curve slopes upward, spot rates exceed par yields because final principal carries full long-end weight, and marginal forward rates sit above spot rates; when inverted, Par > Spot > Forward.

This ordering generated dramatic relative-value dislocations during the July 2023 US Treasury curve inversion, when two-year par yields approached 4.95% to 5.00% while ten-year par yields traded near 3.85% to 4.05%. Because front-end discount rates sat well above ten-year rates, high-coupon ten-year notes had substantial early coupon payments discounted at steep short-end rates, forcing their yields to maturity noticeably above ten-year zero-coupon Principal STRIPS yields. Simultaneously, bootstrapped implied 1y1y and 2y1y forward rates plunged roughly 90 to 130 basis points below spot rates, reflecting consensus expectations of rapid Federal Reserve easing. Desks running STRIPS books profitably stripped rich low-coupon bonds or reconstituted cheap coupon STRIPS packages when liquidity imbalances pushed synthetic zero-coupon portfolios 3 to 6 basis points away from bootstrapped cash benchmarks, while macro desks paid undervalued forward swaps ahead of the Autumn 2023 term-premium repricing.

Practitioners routinely encounter structural traps when bootstrapping raw screen quotes without filtering market microstructure noise. Active on-the-run US Treasuries frequently trade 'special' in overnight repo markets at financing rates 20 to 150 basis points below general collateral, inflating their cash prices and artificially depressing their par yields relative to adjacent off-the-run issues; feeding unfiltered bellwether pillars directly into a cubic spline induces violent sawtooth 'ringing' in implied quarterly and annual forward strips. Similarly, stitching SOFR futures directly onto over-the-counter forward rate agreements without subtracting a Hull-White volatility convexity adjustment overstates distant forward swap rates because daily futures margining correlates positively with rising overnight rates. Institutional curve builders therefore exclude repo-special bellwethers from spline knot sets, impose Hagan-West monotone-convex interpolation constraints on instantaneous forward rates, and calibrate futures convexity adjustments explicitly from swaption normal volatility.

Inside Bondy Curve Lab and the Par/Spot/Forward Bootstrapper, an analyst moves cleanly from raw market quotes to institutional relative-value execution. First, load the sovereign or SOFR OIS benchmark table, flag repo-special on-the-run issues for spline exclusion, and standardize day-count conventions to Actual/Actual semi-annual or continuous compounding. Next, execute the recursive bootstrapper to generate the discount factor vector d(t), zero-coupon spot curve, and 6-month or 1y1y forward strip, inspecting the forward diagnostic chart to confirm smooth monotone-convex interpolation free of spline oscillation. Finally, evaluate any seasoned coupon bond or Principal STRIPS CUSIP against the zero curve to quantify its rich-cheap residual in basis points and dollar DV01 terms before staging a duration-matched reconstitution switch.

## Key Institutional Formula

```text
d(Tₙ) = [100 − (Cₙ ÷ m) × ∑ d(tᵢ)] ÷ [100 + (Cₙ ÷ m)] | (1 + z₂ ÷ m)^(m × T₂) = (1 + z₁ ÷ m)^(m × T₁) × (1 + f₁,₂ ÷ m)^(m × ΔT)
```

## Worked Desk Example

Desk Scenario: On March 16, 2026, a sovereign STRIPS desk bootstraps semi-annual UST par benchmarks (0.5Y = 4.00%, 1.0Y = 4.40%, 1.5Y = 4.70%, 2.0Y = 5.00%) to price $100,000,000 face of 2.0-year Principal STRIPS and quote the 1y1y implied forward rate. 1. Sequential Discount Factors: d(0.5) = 100 ÷ 102.00 = 0.980392; d(1.0) = [100 − 2.20 × 0.980392] ÷ 102.20 = 0.957369; d(1.5) = [100 − 2.35 × (0.980392 + 0.957369)] ÷ 102.35 = 0.932548; d(2.0) = [100 − 2.50 × (0.980392 + 0.957369 + 0.932548)] ÷ 102.50 = 0.905602. 2. Bootstrapped Spot Rates: Semi-annual 1.0Y spot z(1.0) = 2 × [0.957369^(−0.5) − 1] = 4.4044%; 2.0Y spot z(2.0) = 2 × [0.905602^(−0.25) − 1] = 5.0197% (+1.97 bps above the 5.00% par yield). 3. Implied 1y1y Forward Rate: Solving [1 + f₁,₂ ÷ 2]² = d(1.0) ÷ d(2.0) = 0.957369 ÷ 0.905602 = 1.057163 yields f₁,₂ = 5.6369%, confirming Par (5.0000%) < Spot (5.0197%) < Forward (5.6369%). 4. Desk Takeaway: Exact 2.0Y Principal STRIPS value is 100 × 0.905602 = 90.5602 versus 90.5951 if naively discounted at the 5.00% par YTM, preventing a $34,859 overpayment on $100,000,000 face.

## Did You Know?

Before the US Treasury launched the official STRIPS program in February 1985, Wall Street investment banks physically purchased long-term Treasury bonds, placed them into irrevocable custodian trusts, and issued proprietary zero-coupon receipts bearing feline acronyms such as Merrill Lynch's TIGRs, Salomon Brothers' CATS, and Lehman's LIONs. Today, every active Treasury note and bond holds distinct CUSIPs for its principal component and each semi-annual interest payment, allowing primary dealers to strip and reconstitute billions of dollars in minutes when zero-coupon prices diverge from the underlying cash bond.

## Key Takeaways

- Discount factors d(t) and zero-coupon spot rates remove reinvestment and coupon-effect distortions inherent in single-rate yield-to-maturity comparisons.
- Along an upward-sloping curve, no-arbitrage dictates Par Yield < Spot Rate < Implied Forward Rate, whereas an inverted curve flips the ordering to Par > Spot > Forward.
- Unfiltered on-the-run repo specialness and unconstrained cubic splines generate artificial forward-rate oscillations that corrupt off-the-run relative-value pricing.
- Futures-implied short rates exceed OTC forward rate agreements by a volatility-driven convexity bias that scales roughly with maturity squared.

## Mastery Check

**Q:** On a normal upward-sloping sovereign curve, what is the ordering of Par, Spot, and Forward rates at the 10Y point?

- A. Par > Spot > Forward
- B. Forward > Spot > Par
- C. Spot > Par > Forward
- D. All three are always equal

<details><summary>Show Answer & Explanation</summary>

**Answer:** B — When yields rise with maturity, marginal forward rates pull spot rates above par coupon yields: Forward > Spot > Par.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
