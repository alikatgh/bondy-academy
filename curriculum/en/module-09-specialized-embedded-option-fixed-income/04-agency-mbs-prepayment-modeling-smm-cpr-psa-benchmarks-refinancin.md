# Agency MBS Prepayment Modeling: SMM, CPR, PSA Benchmarks, Refinancing S-Curves & Negative Convexity Hedging

**Module 09:** Specialized & Embedded-Option Fixed Income  
**Level:** Desk Quant · **Estimated Time:** 20 min · **Interactive Lab:** [Bondy `SECF`](https://bondy.aulenor.com/app/)

> Quantifies agency pass-through prepayment dynamics across seasoning ramps and refinancing S-curves while constructing dynamic duration and vega hedges against negative convexity.

---

Agency mortgage-backed securities (FNMA, FHLMC, and GNMA pass-throughs) carry an implicit taxpayer-backed or explicit sovereign credit guarantee, transforming credit analysis entirely into path-dependent prepayment modeling. Because underlying U.S. residential borrowers generally hold a penalty-free American call option to prepay principal at par via refinancing, housing turnover, curtailment, or default buyouts, monthly cashflows fluctuate endogenously with primary mortgage rates. Portfolio managers measure unscheduled principal amortization via the Single Monthly Mortality (SMM) rate—defined strictly on the pool balance remaining after that month's scheduled amortization—and compound it into an annualized Conditional Prepayment Rate (CPR).

Because newly originated mortgages exhibit suppressed mobility and minimal refinancing incentives immediately after closing, the Public Securities Association (PSA) standard benchmark normalizes seasoning effects across cohorts. Under 100% PSA, annualized CPR begins at 0.20% in month 1 of Weighted Average Loan Age (WALA) and increases linearly by 0.20% per month until reaching a 6.00% CPR plateau at month 30, remaining constant at 6.00% thereafter. Quoting speeds as multiples of PSA (such as 225% PSA) allows trading desks to compare seasoned and newly issued TBA (To-Be-Announced) cohorts on a seasoning-adjusted basis, though real pools diverge sharply from linear PSA ramps once rate incentives dominate.

Institutional econometric prepayment models decompose total CPR into four additive or multiplicative drivers: housing turnover (incorporating summer seasonal peaks and lock-in effects when borrowers hold deep out-of-the-money coupons), rate-driven refinancing, partial curtailments, and involuntary credit buyouts. The refinancing component follows a nonlinear S-curve plotted against refinancing incentive—typically measured as Weighted Average Coupon (WAC) minus the prevailing primary 30-year mortgage rate. Deep out-of-the-money pools sit on a low turnover floor (2% to 5% CPR); as WAC exceeds market rates by 50 to 150 bps, speeds accelerate steeply through the inflection zone before flattening at an asymptotic ceiling (40% to 65% CPR) constrained by underwriting capacity and borrower friction.

Cross-sectional heterogeneity shifts the slope and asymptote of the refinancing S-curve across collateral attributes, creating persistent specified-pool pay-ups over generic cheapest-to-deliver TBA contracts. Pools characterized by Low Loan Balance (LLB, such as loans ≤ $150,000), high Loan-to-Value (LTV), geographic recording-tax friction (such as New York pools), or investor-property occupancy exhibit flatter S-curves because fixed closing costs erode dollar refinancing savings or credit filters restrict eligibility. Conversely, repeated exposure to in-the-money rate rallies induces path-dependent burnout: high-propensity borrowers exit the pool early, leaving behind credit-constrained or inert borrowers whose subsequent CPR response to future rallies is structurally muted.

From a portfolio risk perspective, the borrower's embedded prepayment call imparts severe negative effective convexity near the S-curve inflection point. When Treasury yields rally, surging prepayments return par principal prematurely, compressing price appreciation toward par plus carry and shortening Option-Adjusted Duration (OAD); when yields sell off, prepayments collapse into extension risk, lengthening OAD precisely as bond prices fall. Hedging an MBS book with static Treasury futures or interest rate swaps requires continuous delta-rebalancing—buying duration into rallies and selling into sell-offs—which locks in realized volatility bleed unless paired with long-gamma instruments such as receiver and payer swaptions calibrated across key-rate tenors.

## Key Institutional Formula

```text
SMM = 1 − (1 − CPR)^(1/12)  |  CPR = 1 − (1 − SMM)^12  |  100% PSA CPR(t) = min(6.0%, 0.2% × WALA_t)  |  Prepayment_t = SMM_t × (BeginningBalance_t − ScheduledPrincipal_t)  |  ΔP/P ≈ −OAD × Δy + 0.5 × OAC × (Δy)^2
```

## Worked Desk Example

Desk Scenario: You hold $100,000,000 current face of a FNMA 5.50% pass-through priced at 100-00 ($100,000,000 market value) with WALA = 20 months, WAC = 6.10%, OAD = 4.20 years, and Option-Adjusted Convexity (OAC) = −180.0 (where Δy is in decimal units). Month-20 scheduled principal amortization is $120,000, and the pool pays at 250% PSA.
Step 1 (PSA to CPR): At WALA = 20 (< 30), 100% PSA base speed = 20 × 0.20% = 4.00% CPR. At 250% PSA, annualized CPR = 2.50 × 4.00% = 10.00%.
Step 2 (CPR to SMM): SMM = 1 − (1 − 0.10)^(1/12) = 1 − (0.90)^(1/12) = 1 − 0.99125839 = 0.00874161 (0.874161%).
Step 3 (Cashflow Decomposition): Scheduled remaining balance = $100,000,000 − $120,000 = $99,880,000. Unscheduled principal prepayment = $99,880,000 × 0.0087416112 = $873,112.13. Total principal cashflow = $120,000.00 + $873,112.13 = $993,112.13.
Step 4 (Negative Convexity Drag under a −50 bps Rally): With Δy = −0.0050, linear duration return = −4.20 × (−0.0050) = +2.100% (+$2,100,000). Convexity term = 0.5 × (−180.0) × (−0.0050)^2 = −90.0 × 0.000025 = −0.225% (−$225,000). If delta-hedged solely with a zero-convexity swap of matching $42,000/bp DV01, the desk suffers a −$225,000 gamma loss on the rally unless protected by receiver swaptions.

## Mastery Check

**Q:** An institutional MBS portfolio holds $50,000,000 current balance of a seasoned Agency pass-through with WALA = 35 months paying at 300% PSA. If scheduled principal amortization for the current month is $100,000, what is the exact unscheduled principal prepayment dollar amount?

- **A.** $750,000.00
- **B.** $818,439.14
- **C.** $820,079.30
- **D.** $918,439.14

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** $818,439.14

Because WALA = 35 months exceeds the 30-month ramp, 100% PSA equals the 6.00% CPR plateau. At 300% PSA, CPR = 3.00 × 6.00% = 18.00%. Converting to monthly mortality yields SMM = 1 − (1 − 0.18)^(1/12) = 1 − (0.82)^(1/12) = 1 − 0.983598414 = 0.016401586 (1.640159%). Applying SMM strictly to the post-scheduled balance ($50,000,000 − $100,000 = $49,900,000) gives $49,900,000 × 0.016401586 = $818,439.14 ($820,079.30 omits the scheduled principal deduction, and $918,439.14 is total principal).

</details>
