# Bondy Academy — Open-Source Institutional Fixed-Income & Bond Course

[![License: CC BY 4.0](https://img.shields.io/badge/Course_Text-CC_BY_4.0-085E42.svg)](./LICENSE)
[![License: MIT](https://img.shields.io/badge/Schema_%26_Tools-MIT-095987.svg)](./LICENSE)
[![Interactive Reader](https://img.shields.io/badge/Interactive_Course-bondy.aulenor.com%2Facademy-26D09C.svg)](https://bondy.aulenor.com/academy/)

**Bondy Academy** is a 100% free, open-source, practitioner-grade curriculum covering **100% of global fixed income** — from bond anatomy, US Treasury 32nds, and day-count conventions to Newton-Raphson YTM pricing, duration/DV01/convexity, sovereign yield curve bootstrapping, G/Z/ASW/OAS spreads, CDS hazard rates, central bank policy paths, structured bonds, and institutional portfolio execution.

- **10 Complete Modules · 60 Institutional Lessons**
- **Clone & study offline** in Markdown (Obsidian, VS Code, GitHub) or JSON (`curriculum/en/course.json`)
- **Practice every formula live** in the free web reader at **[bondy.aulenor.com/academy](https://bondy.aulenor.com/academy/)**
- **Multilingual roadmap:** English master edition first, followed by 11 language editions (`de`, `fr`, `es`, `it`, `pt`, `nl`, `ja`, `zh`, `ko`, `ru`, `tr`) in [`translations/`](./translations/README.md).

## Quick Clone (Read Offline)

```bash
git clone https://github.com/alikatgh/bondy-academy.git
cd bondy-academy
```

## Complete English Curriculum (60 Lessons)

### Module 01: Bond Anatomy & Global Fixed-Income Markets
Contract terms, global issuers, seniority, T+1 settlement, and US Treasury 32nds.

- [01. Anatomy of a Bond Contract & Cashflow Structure](curriculum/en/module-01-bond-anatomy-global-fixed-income-markets/01-anatomy-of-a-bond-contract-cashflow-structure.md) — *Foundations · 8 min · Bondy `YAS`*
- [02. Quoting Conventions: Decimal %, 32nds (98-13+) & T+1 Settlement](curriculum/en/module-01-bond-anatomy-global-fixed-income-markets/02-quoting-conventions-decimal-32nds-98-13-t-1-settlement.md) — *Foundations · 7 min · Bondy `GTMM`*
- [03. Primary Auctions, Wi Trading & Secondary Liquidity](curriculum/en/module-01-bond-anatomy-global-fixed-income-markets/03-primary-auctions-wi-trading-secondary-liquidity.md) — *Foundations · 7 min · Bondy `RES`*
- [04. Sovereign Repo Specialness, GC vs. Specials, and Fail Charges](curriculum/en/module-01-bond-anatomy-global-fixed-income-markets/04-sovereign-repo-specialness-gc-vs-specials-and-fail-charges.md) — *Desk Quant · 20 min · Bondy `GTMM`*
- [05. Eurobond Settlement via Euroclear/Clearstream, Bridge Mechanics & Custody Chains](curriculum/en/module-01-bond-anatomy-global-fixed-income-markets/05-eurobond-settlement-via-euroclear-clearstream-bridge-mechanics-c.md) — *Foundations · 18 min · Bondy `YAS`*
- [06. Security Identifiers & Reference Data: ISIN, CUSIP, SEDOL, and OpenFIGI Conventions](curriculum/en/module-01-bond-anatomy-global-fixed-income-markets/06-security-identifiers-reference-data-isin-cusip-sedol-and-openfig.md) — *Foundations · 18 min · Bondy `SECF`*

### Module 02: Day-Count Conventions & Accrued Interest
Exact cash settlement math across ACT/ACT, 30/360, ACT/365F, and ACT/360.

- [01. Clean Price vs. Dirty (Invoice) Price](curriculum/en/module-02-day-count-conventions-accrued-interest/01-clean-price-vs-dirty-invoice-price.md) — *Core Math · 8 min · Bondy `CALC`*
- [02. Global Day-Count Conventions: ACT/ACT, 30/360, ACT/365F & ACT/360](curriculum/en/module-02-day-count-conventions-accrued-interest/02-global-day-count-conventions-act-act-30-360-act-365f-act-360.md) — *Core Math · 9 min · Bondy `CALC`*
- [03. Ex-Dividend Windows & Negative Accrued Interest](curriculum/en/module-02-day-count-conventions-accrued-interest/03-ex-dividend-windows-negative-accrued-interest.md) — *Core Math · 6 min · Bondy `CALC`*
- [04. Holiday Calendars, TARGET2/SIFMA Rules & Modified Following Business-Day Adjustments](curriculum/en/module-02-day-count-conventions-accrued-interest/04-holiday-calendars-target2-sifma-rules-modified-following-busines.md) — *Core Math · 18 min · Bondy `CALC`*
- [05. Odd First and Last Stub Coupon Math (Short/Long Front & Back Stubs, ICMA vs US Treasury)](curriculum/en/module-02-day-count-conventions-accrued-interest/05-odd-first-and-last-stub-coupon-math-short-long-front-back-stubs-.md) — *Desk Quant · 22 min · Bondy `YAS`*
- [06. Inflation-Indexed Bond Accrual: Index Ratios, Reference CPI Interpolation & Real vs. Nominal Accrued](curriculum/en/module-02-day-count-conventions-accrued-interest/06-inflation-indexed-bond-accrual-index-ratios-reference-cpi-interp.md) — *Desk Quant · 20 min · Bondy `YAS`*

### Module 03: Bond Pricing & Yield Measures (YTM, YTC, YTW)
Exact discounted cashflows, Newton-Raphson solving, and yield-to-worst discipline.

- [01. Exact Discounted Cashflow Pricing & The Price-Yield Inverse Law](curriculum/en/module-03-bond-pricing-yield-measures-ytm-ytc-ytw/01-exact-discounted-cashflow-pricing-the-price-yield-inverse-law.md) — *Core Math · 9 min · Bondy `CALC`*
- [02. Solving YTM Numerically: Newton-Raphson & Bond Equivalent Yield](curriculum/en/module-03-bond-pricing-yield-measures-ytm-ytc-ytw/02-solving-ytm-numerically-newton-raphson-bond-equivalent-yield.md) — *Core Math · 8 min · Bondy `YAS`*
- [03. Current Yield, Yield to Call (YTC) & Yield to Worst (YTW)](curriculum/en/module-03-bond-pricing-yield-measures-ytm-ytc-ytw/03-current-yield-yield-to-call-ytc-yield-to-worst-ytw.md) — *Core Math · 8 min · Bondy `YAS`*
- [04. Yield Solver Numerics: Newton-Raphson vs. Halley's Method Convergence & Distressed/Deep-Discount Edge Cases](curriculum/en/module-03-bond-pricing-yield-measures-ytm-ytc-ytw/04-yield-solver-numerics-newton-raphson-vs-halley-s-method-converge.md) — *Desk Quant · 18 min · Bondy `YAS`*
- [05. Negative-Yield Bond Pricing: European Bunds, Sub-Zero Compounding & Pull-to-Par Dynamics](curriculum/en/module-03-bond-pricing-yield-measures-ytm-ytc-ytw/05-negative-yield-bond-pricing-european-bunds-sub-zero-compounding-.md) — *Core Math · 16 min · Bondy `CALC`*
- [06. Perpetuals & AT1 CoCos: Yield-to-First-Call (YTC), Reset Spreads & Extension Risk Pricing](curriculum/en/module-03-bond-pricing-yield-measures-ytm-ytc-ytw/06-perpetuals-at1-cocos-yield-to-first-call-ytc-reset-spreads-exten.md) — *Desk Quant · 20 min · Bondy `YAS`*

### Module 04: Interest Rate Risk: Duration, DV01 & Convexity
Measuring first-order sensitivity, second-order curvature, and key-rate exposures.

- [01. Macaulay Duration, Modified Duration & Dollar DV01](curriculum/en/module-04-interest-rate-risk-duration-dv01-convexity/01-macaulay-duration-modified-duration-dollar-dv01.md) — *Core Math · 9 min · Bondy `RISK`*
- [02. Convexity: The Second-Order Curvature Advantage](curriculum/en/module-04-interest-rate-risk-duration-dv01-convexity/02-convexity-the-second-order-curvature-advantage.md) — *Desk Quant · 8 min · Bondy `RISK`*
- [03. Key-Rate Duration (KRD) & Non-Parallel Curve Risk](curriculum/en/module-04-interest-rate-risk-duration-dv01-convexity/03-key-rate-duration-krd-non-parallel-curve-risk.md) — *Desk Quant · 8 min · Bondy `RISK`*
- [04. Effective Duration & Effective Convexity via Binomial/Trinomial Short-Rate Trees (Callable/Putable Bonds)](curriculum/en/module-04-interest-rate-risk-duration-dv01-convexity/04-effective-duration-effective-convexity-via-binomial-trinomial-sh.md) — *Desk Quant · 20 min · Bondy `RISK`*
- [05. Empirical vs. Analytical Duration in High-Yield Credit: Rate-Spread Correlation & Beta-Adjusted Hedging](curriculum/en/module-04-interest-rate-risk-duration-dv01-convexity/05-empirical-vs-analytical-duration-in-high-yield-credit-rate-sprea.md) — *Portfolio · 18 min · Bondy `PORT`*
- [06. DV01 Hedging with Treasury Futures: Cheapest-to-Deliver (CTD), Conversion Factors & Delivery-Option Risk](curriculum/en/module-04-interest-rate-risk-duration-dv01-convexity/06-dv01-hedging-with-treasury-futures-cheapest-to-deliver-ctd-conve.md) — *Desk Quant · 19 min · Bondy `CALC`*

### Module 05: Sovereign Yield Curves & Curve Geometry
Par, Spot, and Forward curves, bootstrapping, butterflies, and 6 curve twists.

- [01. Par, Spot (Zero-Coupon) & Forward Curves](curriculum/en/module-05-sovereign-yield-curves-curve-geometry/01-par-spot-zero-coupon-forward-curves.md) — *Desk Quant · 9 min · Bondy `GC`*
- [02. 2s10s, 5s30s, 2s5s10s Butterflies & 6 Curve Twists](curriculum/en/module-05-sovereign-yield-curves-curve-geometry/02-2s10s-5s30s-2s5s10s-butterflies-6-curve-twists.md) — *Desk Quant · 8 min · Bondy `GC`*
- [03. Cross-Market Sovereign Curves: UST, Bund, Gilt, Swiss & JGB](curriculum/en/module-05-sovereign-yield-curves-curve-geometry/03-cross-market-sovereign-curves-ust-bund-gilt-swiss-jgb.md) — *Desk Quant · 7 min · Bondy `GC`*
- [04. Parametric & Spline Yield Curve Fitting: Nelson-Siegel-Svensson (NSS) vs. Penalized Cubic Splines](curriculum/en/module-05-sovereign-yield-curves-curve-geometry/04-parametric-spline-yield-curve-fitting-nelson-siegel-svensson-nss.md) — *Desk Quant · 18 min · Bondy `GC`*
- [05. Treasury Futures Implied Repo Rate (IRR), Net Basis & Cash-and-Carry Basis Trading](curriculum/en/module-05-sovereign-yield-curves-curve-geometry/05-treasury-futures-implied-repo-rate-irr-net-basis-cash-and-carry-.md) — *Core Math · 18 min · Bondy `GTMM`*
- [06. 2s5s10s Butterfly Construction: DV01-Neutral, Regression-Weighted & PCA-Weighted Curvature Trades](curriculum/en/module-05-sovereign-yield-curves-curve-geometry/06-2s5s10s-butterfly-construction-dv01-neutral-regression-weighted-.md) — *Portfolio · 20 min · Bondy `RISK`*

### Module 06: Spread Decomposition & Relative Value
Separating benchmark rates from credit and option compensation: G, I, Z, ASW & OAS.

- [01. G-Spread & I-Spread: Fast Desk Benchmarks](curriculum/en/module-06-spread-decomposition-relative-value/01-g-spread-i-spread-fast-desk-benchmarks.md) — *Core Math · 7 min · Bondy `YAS`*
- [02. Z-Spread (Zero-Volatility Spread) & Asset Swap Spread (ASW)](curriculum/en/module-06-spread-decomposition-relative-value/02-z-spread-zero-volatility-spread-asset-swap-spread-asw.md) — *Desk Quant · 9 min · Bondy `YAS`*
- [03. Option-Adjusted Spread (OAS) for Callable & Putable Bonds](curriculum/en/module-06-spread-decomposition-relative-value/03-option-adjusted-spread-oas-for-callable-putable-bonds.md) — *Desk Quant · 8 min · Bondy `YAS`*
- [04. Asset Swap Spreads: Par Asset Swap vs. Proceeds (Market-Value) Asset Swap Mechanics & Credit Risk](curriculum/en/module-06-spread-decomposition-relative-value/04-asset-swap-spreads-par-asset-swap-vs-proceeds-market-value-asset.md) — *Core Math · 18 min · Bondy `YAS`*
- [05. Z-Spread vs. Option-Adjusted Spread (OAS): Implied Volatility Sensitivity & Option Cost Decomposition](curriculum/en/module-06-spread-decomposition-relative-value/05-z-spread-vs-option-adjusted-spread-oas-implied-volatility-sensit.md) — *Desk Quant · 19 min · Bondy `CALC`*
- [06. Cross-Currency Basis Swaps: CIP Deviations, FX-Hedged Foreign Bond Yields & USD Funding Premia](curriculum/en/module-06-spread-decomposition-relative-value/06-cross-currency-basis-swaps-cip-deviations-fx-hedged-foreign-bond.md) — *Portfolio · 20 min · Bondy `PORT`*

### Module 07: Credit Default Swaps (CDS), Default Math & TRACE
Reduced-form hazard rates, CDS-cash basis, debt maturity walls, and OTC prints.

- [01. CDS Mechanics, Hazard Rate (λ) & Implied Default Probability](curriculum/en/module-07-credit-default-swaps-cds-default-math-trace/01-cds-mechanics-hazard-rate-implied-default-probability.md) — *Desk Quant · 9 min · Bondy `CDS`*
- [02. CDS–Cash Basis & Negative Basis Arbitrage](curriculum/en/module-07-credit-default-swaps-cds-default-math-trace/02-cds-cash-basis-negative-basis-arbitrage.md) — *Desk Quant · 8 min · Bondy `CDS`*
- [03. DDIS Debt Maturity Walls & TRACE OTC Liquidity Tape](curriculum/en/module-07-credit-default-swaps-cds-default-math-trace/03-ddis-debt-maturity-walls-trace-otc-liquidity-tape.md) — *Desk Quant · 7 min · Bondy `CDS`*
- [04. ISDA Big Bang CDS Mechanics: Standard 100bp/500bp Running Coupons, Upfront Points & Accrued Rebates](curriculum/en/module-07-credit-default-swaps-cds-default-math-trace/04-isda-big-bang-cds-mechanics-standard-100bp-500bp-running-coupons.md) — *Core Math · 18 min · Bondy `CDS`*
- [05. CDX & iTraxx Credit Index Roll Mechanics: Intrinsic Value, Index-to-Constituent Basis & On-the-Run Rolls](curriculum/en/module-07-credit-default-swaps-cds-default-math-trace/05-cdx-itraxx-credit-index-roll-mechanics-intrinsic-value-index-to-.md) — *Desk Quant · 19 min · Bondy `PORT`*
- [06. Recovery Locks, Credit Event Auctions & Distressed Chapter 11 Restructuring Waterfalls](curriculum/en/module-07-credit-default-swaps-cds-default-math-trace/06-recovery-locks-credit-event-auctions-distressed-chapter-11-restr.md) — *Portfolio · 21 min · Bondy `RES`*

### Module 08: Central Banks, Money Markets & Carry / Roll-Down
WIRP policy probabilities, overnight RFR fixes, repo funding, and total carry cushion.

- [01. Overnight RFR Benchmarks: SOFR, €STR, SONIA, SARON & TONAR](curriculum/en/module-08-central-banks-money-markets-carry-roll-down/01-overnight-rfr-benchmarks-sofr-str-sonia-saron-tonar.md) — *Core Math · 7 min · Bondy `GTMM`*
- [02. WIRP: Implied Central Bank Cut & Hike Probabilities](curriculum/en/module-08-central-banks-money-markets-carry-roll-down/02-wirp-implied-central-bank-cut-hike-probabilities.md) — *Desk Quant · 8 min · Bondy `GTMM`*
- [03. Carry & Roll-Down + Breakeven Yield Cushion](curriculum/en/module-08-central-banks-money-markets-carry-roll-down/03-carry-roll-down-breakeven-yield-cushion.md) — *Desk Quant · 9 min · Bondy `YAS`*
- [04. Federal Reserve Liquidity Plumbing: ON RRP, TGA, Standing Repo Facility & Quantitative Tightening (QT) Reserves](curriculum/en/module-08-central-banks-money-markets-carry-roll-down/04-federal-reserve-liquidity-plumbing-on-rrp-tga-standing-repo-faci.md) — *Portfolio · 20 min · Bondy `GTMM`*
- [05. ECB Monetary Plumbing: Deposit Facility Corridor, TLTRO Repayments, €STR & Excess Liquidity Transmission](curriculum/en/module-08-central-banks-money-markets-carry-roll-down/05-ecb-monetary-plumbing-deposit-facility-corridor-tltro-repayments.md) — *Desk Quant · 19 min · Bondy `GTMM`*
- [06. Bank of Japan Yield Curve Control (YCC) Legacy, JGB Market Dysfunction & Cross-Currency Yen Carry Dynamics](curriculum/en/module-08-central-banks-money-markets-carry-roll-down/06-bank-of-japan-yield-curve-control-ycc-legacy-jgb-market-dysfunct.md) — *Portfolio · 22 min · Bondy `GC`*

### Module 09: Specialized & Embedded-Option Fixed Income
Inflation-linked TIPS/Linkers, FRNs, Tax-Exempt Munis, Callable & Convertible bonds.

- [01. Inflation-Linked Bonds (TIPS, Bundei, UK Linkers) & Breakeven Inflation](curriculum/en/module-09-specialized-embedded-option-fixed-income/01-inflation-linked-bonds-tips-bundei-uk-linkers-breakeven-inflatio.md) — *Core Math · 8 min · Bondy `SECF`*
- [02. Floating-Rate Notes (FRNs) & Tax-Exempt Municipal Bonds](curriculum/en/module-09-specialized-embedded-option-fixed-income/02-floating-rate-notes-frns-tax-exempt-municipal-bonds.md) — *Core Math · 8 min · Bondy `SECF`*
- [03. Callable, Make-Whole & Convertible Bonds](curriculum/en/module-09-specialized-embedded-option-fixed-income/03-callable-make-whole-convertible-bonds.md) — *Desk Quant · 7 min · Bondy `YAS`*
- [04. Agency MBS Prepayment Modeling: SMM, CPR, PSA Benchmarks, Refinancing S-Curves & Negative Convexity Hedging](curriculum/en/module-09-specialized-embedded-option-fixed-income/04-agency-mbs-prepayment-modeling-smm-cpr-psa-benchmarks-refinancin.md) — *Desk Quant · 20 min · Bondy `SECF`*
- [05. CLO Capital Stack & Structural Protections: Tranche Subordination, OC/IC Coverage Tests & Equity Arbitrage](curriculum/en/module-09-specialized-embedded-option-fixed-income/05-clo-capital-stack-structural-protections-tranche-subordination-o.md) — *Core Math · 19 min · Bondy `SECF`*
- [06. Green Bonds & Sustainability-Linked Bonds (SLBs): Greenium Measurement, KPI Step-Up Coupons & Option Valuation](curriculum/en/module-09-specialized-embedded-option-fixed-income/06-green-bonds-sustainability-linked-bonds-slbs-greenium-measuremen.md) — *Desk Quant · 17 min · Bondy `YAS`*

### Module 10: Portfolio Construction, Laddering & Risk Execution
Ladders vs. Barbells, LDI immunization, What-If DV01 tickets, and vault hygiene.

- [01. Bond Ladders, Barbells & Bullets: Choosing Your Maturity Structure](curriculum/en/module-10-portfolio-construction-laddering-risk-execution/01-bond-ladders-barbells-bullets-choosing-your-maturity-structure.md) — *Portfolio · 8 min · Bondy `LAD`*
- [02. Immunization, Liability-Driven Investing (LDI) & What-If Trade Tickets](curriculum/en/module-10-portfolio-construction-laddering-risk-execution/02-immunization-liability-driven-investing-ldi-what-if-trade-ticket.md) — *Portfolio · 8 min · Bondy `LAD`*
- [03. Multi-Currency Consolidation, Cost Basis & Zero-Knowledge Security](curriculum/en/module-10-portfolio-construction-laddering-risk-execution/03-multi-currency-consolidation-cost-basis-zero-knowledge-security.md) — *Portfolio · 7 min · Bondy `PORT`*
- [04. Multi-Horizon Liability-Driven Investing (LDI): Cashflow Matching, Duration/Convexity Immunization & Surplus Risk](curriculum/en/module-10-portfolio-construction-laddering-risk-execution/04-multi-horizon-liability-driven-investing-ldi-cashflow-matching-d.md) — *Portfolio · 21 min · Bondy `LAD`*
- [05. Duration Times Spread (DTS) Risk Budgeting: Cross-Sector Credit Volatility Scaling & Portfolio Allocation](curriculum/en/module-10-portfolio-construction-laddering-risk-execution/05-duration-times-spread-dts-risk-budgeting-cross-sector-credit-vol.md) — *Portfolio · 18 min · Bondy `RISK`*
- [06. Institutional Fixed-Income Execution: RFQ Protocols, Portfolio Trading, Dealer Balance Sheets & TRACE TCA](curriculum/en/module-10-portfolio-construction-laddering-risk-execution/06-institutional-fixed-income-execution-rfq-protocols-portfolio-tra.md) — *Portfolio · 18 min · Bondy `PORT`*


## Contributing

Pull requests from bond traders, fixed-income quants, students, and translators are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

- Course prose, worked examples, and quizzes: **Creative Commons Attribution 4.0 International (CC BY 4.0)**.
- JSON schema and helper scripts: **MIT License**.

## Educational Disclaimer

All curriculum chapters, mathematical formulas, worked desk examples, and quiz items in this repository are provided strictly for **general educational and informational purposes**. Nothing in this repository constitutes investment advice, legal advice, tax advice, or a solicitation to buy or sell any security or derivative. See [bondy.aulenor.com/terms](https://bondy.aulenor.com/terms/) for full terms.
