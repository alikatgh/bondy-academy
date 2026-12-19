# G-Spread & I-Spread: Fast Desk Benchmarks

> **Module 06:** Spread Decomposition & Relative Value · **Level:** Core Math · **Est. Reading:** 22 min · **Bondy Lab:** `[YAS]`

_Measuring corporate excess yield over interpolated sovereign and swap curves._

During live primary bond syndications and fast voice or electronic request-for-quote (RFQ) execution, investment-grade and crossover credit desks require sub-second spread benchmarks that communicate credit risk compensation cleanly across moving underlying rates. Two single-rate conventions anchor rapid desk price discovery: G-Spread (Government Spread), defined as a credit bond's nominal yield to maturity minus the linearly interpolated yield of active on-the-run sovereign benchmarks at the bond's exact maturity date, and I-Spread (Interpolated Spread), defined as the bond's yield to maturity minus the linearly interpolated par interest rate swap rate at that identical maturity. While US dollar corporate secondary desks conventionally negotiate trades on Benchmark Treasury Spread against a single discrete bellwether—quoting G-spread immediately alongside to strip out maturity mismatch—European credit markets predominantly benchmark primary issues and secondary axes against EURIBOR or ESTR mid-swap I-spreads.

Operational accuracy requires distinguishing discrete Benchmark Spread ('T-spread' on trading screens) from maturity-interpolated G-spread and swap-anchored I-spread, while aligning discordant day-count conventions. In USD corporate trading, an 8.2-year industrial bond is conventionally quoted at a fixed T-spread over the active 10-year Treasury note; that raw quote conflates issuer credit spread with the 8.2-year to 10-year Treasury curve roll, which G-spread removes by interpolating linearly between the 7-year and 10-year Treasuries. Furthermore, USD corporate bonds accrue semi-annually on a 30/360 basis, whereas US Treasuries accrue Actual/Actual ICMA semi-annually and USD SOFR OIS swaps quote annual Actual/360 fixed rates. Before subtracting benchmark rates, institutional pricing engines normalize both corporate YTM and par SOFR or EURIBOR swap rates onto an identical semi-annual Actual/Actual bond-equivalent yield basis to prevent 3 to 8 basis points of day-count distortion.

Algebraically, for a credit bond maturing at T bracketed by active benchmark pillars T₁ and T₂ (with T₁ ≤ T ≤ T₂), linear interpolation assigns weight w = (T − T₁) ÷ (T₂ − T₁) to obtain y_bench(T) = y₁ + w × (y₂ − y₁). Subtracting the interpolated government yield gives G-Spread = YTM_bond − y_govt(T), and subtracting the interpolated swap rate gives I-Spread = YTM_bond − y_swap(T). Subtracting the second equation from the first reveals an exact desk identity: G-Spread − I-Spread = y_swap(T) − y_govt(T) = Swap Spread(T). When par swap rates trade below government yields—a persistent negative swap-spread feature in long-end USD SOFR markets—a bond's I-spread exceeds its G-spread by the exact magnitude of that negative swap spread. Even so, both metrics remain single-rate YTM differences that collapse the entire term structure into one point, ignoring intermediate coupon timing.

Both the speed and blind spots of single-rate desk benchmarks surfaced clearly across two recent credit regimes. In mid-March 2020, pandemic liquidity stress widened USD BBB corporate spreads by 250 to 350 basis points in days prior to the Federal Reserve's March 23 Secondary Market Corporate Credit Facility (SMCCF) intervention, while emergency rate cuts steepened the UST 5s10s curve past +45 basis points. Seasoned 7.5-year corporate bonds quoted over the 10-year Treasury appeared 20 to 30 basis points tighter on raw T-spread than their true G-spreads, catching out traders who neglected the steepening 7s10s roll. Later, across 2023 to 2025, heavy US Treasury issuance pushed 10-year USD SOFR swap spreads down to roughly −30 to −45 basis points; an A-rated 10-year corporate bond trading at +105 bps G-spread simultaneously printed near +140 to +150 bps SOFR I-spread, skewing optical comparisons against EUR I-spreads.

Credit traders actively guard against three recurring G-spread and I-spread pitfalls. First is the benchmark roll cliff: when an aging bond crosses a maturity boundary and switches its quoting benchmark from the ten-year Treasury to the seven-year Treasury overnight—or when a newly auctioned note replaces the prior bellwether—its quoted T-spread jumps optically even though dollar price and interpolated G-spread barely moved. Second is coupon duration mismatch: an eight-year 1.75% deep discount 2021 bond carries a noticeably longer modified duration than an eight-year 6.25% par bond from the exact same issuer, meaning equal-maturity G-spreads compare unequal rate durations and exhibit coupon bias along steep curves, prompting desks to monitor duration-matched G-spreads. Third, when high-yield credits slide into distress at prices near 45 to 65, yield-based G-spreads obscure near-term default severity, prompting dealers to quote clean dollar price directly.

Inside Bondy's Spread & OAS Decomposition Desk, evaluating fast credit benchmarks alongside exact treasury or swap hedges takes only seconds during a live market axe. Load any USD, EUR, or GBP corporate CUSIP to view normalized Bond-Equivalent YTM, discrete T-spread with explicit curve roll attribution against active 2Y, 3Y, 5Y, 7Y, 10Y, and 30Y bellwethers, maturity-interpolated G-spread, duration-matched G-spread, and SOFR or ESTR I-spread side by side. When pricing a secondary block trade or primary new issue concession, open the Rate Lock Hedge Calculator to solve the exact DV01 split across adjacent seven-year and ten-year Treasury futures or cash notes, or matching SOFR OIS swap notional, neutralizing benchmark curve drift during execution before running full zero-curve Z-spread verification.

## Key Institutional Formula

```text
y_interp(T) = y₁ + [(T − T₁) ÷ (T₂ − T₁)] × (y₂ − y₁) | G-Spread = YTM_bond − y_govt(T) | G-Spread − I-Spread = Swap Spread(T)
```

## Worked Desk Example

Desk Scenario: On September 10, 2026, a USD IG credit trader bids on $25,000,000 face of an A-rated 8.20-year senior unsecured note (DV01 = $680 per $1M, total DV01 = $17,000/bp) at a semi-annual BEY YTM of 5.37%, while active benchmarks quote 7.00Y UST = 4.10%, 10.00Y UST = 4.40%, 7.00Y SOFR OIS (BEY) = 3.75%, and 10.00Y SOFR OIS (BEY) = 4.00%. 1. Linear Maturity Interpolation (T = 8.20Y): Interpolation weight w = (8.20 − 7.00) ÷ (10.00 − 7.00) = 1.20 ÷ 3.00 = 0.4000, giving y_govt(8.20Y) = 4.10% + 0.40 × (4.40% − 4.10%) = 4.22% and y_swap(8.20Y) = 3.75% + 0.40 × (4.00% − 3.75%) = 3.85%. 2. G-Spread vs. 10Y Benchmark T-Spread: G-Spread = 5.37% − 4.22% = +115.0 bps, whereas discrete 10Y T-Spread = 5.37% − 4.40% = +97.0 bps, isolating an 18.0 bps 8.20s10s curve roll. 3. SOFR I-Spread & Swap-Spread Reconciliation: I-Spread = 5.37% − 3.85% = +152.0 bps; checking G-Spread − I-Spread = 115.0 − 152.0 = −37.0 bps matches the interpolated 8.20Y SOFR swap spread (3.85% − 4.22% = −37.0 bps). 4. Desk Takeaway: Mistaking the +115.0 bps peer G-spread comp for a +115.0 bps spread over the 10Y UST (5.55% YTM) would cheapen the bid by 18.0 bps × $17,000/bp = $306,000 and forfeit the competitive axe.

## Did You Know?

Since post-2008 bank balance-sheet leverage ratios (SLR) constrained dealer repo intermediation while US Treasury net supply expanded, 10-year and 30-year USD interest-rate swap rates have traded persistently below matching US Treasury yields, producing negative swap spreads. Because an interest-rate swap exchanges no principal and requires modest initial margin relative to repo-financed cash Treasuries, derivatives balance-sheet efficiency allows SOFR OIS curves to trade richer than the sovereign itself, pushing USD corporate I-spreads consistently wider than G-spreads.

## Key Takeaways

- G-spread removes the maturity-mismatch roll embedded in discrete on-the-run T-spreads by linearly interpolating surrounding sovereign pillars to the bond's exact maturity.
- G-spread minus I-spread algebraically equals the interpolated par swap spread at the bond's maturity, making I-spread exceed G-spread when swap spreads are negative.
- Day-count normalization to a unified semi-annual Actual/Actual bond-equivalent basis is essential before comparing 30/360 corporate yields against Actual/360 OIS swaps.
- Because G-spread and I-spread subtract single yields to maturity rather than discounting cash flows along the zero curve, low-coupon and high-coupon bonds of identical credit risk exhibit divergent spreads on steep curves.

## Mastery Check

**Q:** A 7-year corporate bond yields 5.15%. Interpolated 7Y UST is 4.35%. What is its G-Spread?

- A. +50 bps
- B. +80 bps
- C. +115 bps
- D. -80 bps

<details><summary>Show Answer & Explanation</summary>

**Answer:** B — (5.15% − 4.35%) × 100 = +80 bps.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
