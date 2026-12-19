# CLO Capital Stack & Structural Protections: Tranche Subordination, OC/IC Coverage Tests & Equity Arbitrage

**Module 09:** Specialized & Embedded-Option Fixed Income  
**Level:** Core Math · **Estimated Time:** 19 min · **Interactive Lab:** [Bondy `SECF`](https://bondy.aulenor.com/app/)

> Analyzes BSL CLO priority-of-payments waterfalls, Overcollateralization and Interest Coverage diversion mechanics, CCC/defaulted par haircuts, and levered equity arbitrage.

---

A Broadly Syndicated Loan (BSL) Collateralized Loan Obligation (CLO) finances a diversified pool of 150 to 300 senior secured first-lien corporate leveraged loans (typically rated B+/B/B−) through a bankruptcy-remote SPV issuing sequentially subordinated floating-rate tranches from AAA down to BB/B, supported by a first-loss Subordinated Note (equity) slice. Unlike mark-to-market repo vehicles, CLOs utilize non-recourse, matched-term funding devoid of forced liquidation triggers on collateral price swings. In a standard U.S. or European BSL structure, AAA notes command roughly 36% to 38% credit enhancement, absorbing principal losses only after cumulative pool defaults net of recoveries completely wipe out equity and mezzanine tranches.

Structural resilience relies on dual priority-of-payments waterfalls—separate Interest and Principal cascades—policed by monthly Overcollateralization (OC) and Interest Coverage (IC) tests at each rated tranche hurdle. A tranche's OC ratio divides the Adjusted Collateral Principal Balance by the cumulative par of that tranche plus all tranches senior to it; its IC ratio divides net collateral interest collections (after senior trustee, administrative, and senior management fees) by cumulative interest due through that tranche. Crucially, the OC numerator is par-based for performing loans but imposes punitive mark-to-market haircuts on credit migration before actual defaults occur.

Specifically, CLO indentures cap CCC/Caa-rated holdings (typically at 7.5% of target collateral par). Performing loans and CCC assets up to the 7.5% allowance carry full 100% par credit in the OC numerator, whereas any excess CCC par above the threshold is marked down to current secondary market prices—specifically targeting the lowest-priced CCC loans in the tail. Defaulted loans and deferring PIK assets receive an immediate haircut to the lesser of rating-agency recovery assumptions and market value, while deeply discounted purchases below an indenture threshold (such as 80% of par) carry purchase-price credit to prevent managers from artificially manufacturing par through distressed loan swaps.

When credit migration or defaults push any tranche's OC or IC ratio below its indenture trigger, the cashflow diversion mechanism shuts off downstream distributions immediately. Under a Junior (Class BB) OC breach, interest cash that would otherwise pay subordinated management fees and equity distributions is redirected up the waterfall to prepay Class AAA notes at par sequentially until the failing OC ratio is restored to compliance. Because retiring senior AAA liabilities reduces both the numerator (if cured via principal proceeds) or strictly shrinks the denominator (when cured via diverted interest proceeds), diversion de-levers the capital structure organically at the exact expense of near-term equity cashflows.

CLO equity investors underwrite levered spread arbitrage—typically 9× to 11× debt-to-equity leverage—capturing the net excess spread between floating-rate loan assets (plus SOFR floors and OID amortization) and the weighted-average liability cost plus ~45 to 55 bps of running deal fees. Equity IRR hinges dynamically on three active management levers across the deal lifecycle: a 2-year non-call period followed by refinancing or reset optionality when liability spreads tighten; a 4- to 5-year reinvestment period during which loan prepayments and credit-improved sales can buy discounted loans during sell-offs to rebuild par; and post-reinvestment amortization speed, which steadily raises weighted-average funding cost as cheap AAA notes pay down first.

## Key Institutional Formula

```text
OC_k = (Par_Perf + Par_CCC_Cap + MV_CCC_Excess + min(MV_Def, Rec_Def) + Cash_Prin) ÷ (∑{j=1..k} DebtPar_j)  |  Equity Cash Yield ≈ SOFR + Spread_Assets − Fees + (Debt/Equity) × (Spread_Assets − Fees − Spread_Debt)
```

## Worked Desk Example

Desk Scenario: A $500,000,000 target-par BSL CLO holds $445,000,000 performing non-CCC loans, $45,000,000 CCC loans (weighted market price 80.00 on excess tail), and $10,000,000 defaulted loans (rating agency recovery 70.00, current market price 65.00), with $0 principal cash. The indenture CCC cap is 7.5% of $500,000,000 ($37,500,000). Rated tranches are: AAA $315M, AA $55M, A $30M, BBB $30M, BB $25M (cumulative rated debt = $455,000,000; Equity = $45,000,000). The Class BB OC trigger is 110.00%.
Step 1 (OC Numerator Haircuts): Performing non-CCC = $445,000,000. Allowed CCC at par = $37,500,000. Excess CCC = $45,000,000 − $37,500,000 = $7,500,000 carried at 80% MV = $6,000,000 ($1,500,000 haircut). Defaulted loans = $10,000,000 carried at min(70%, 65%) = 65% = $6,500,000 ($3,500,000 haircut). Adjusted Collateral Par = $445,000,000 + $37,500,000 + $6,000,000 + $6,500,000 = $495,000,000.
Step 2 (Class BB OC Test): OC_BB = $495,000,000 ÷ $455,000,000 = 108.7912% (< 110.00% trigger — BREACH by 120.88 bps).
Step 3 (Interest Diversion Cure): Diverting interest cash to pay down Class AAA par D reduces cumulative rated debt without depleting collateral par: $495,000,000 ÷ ($455,000,000 − D) = 1.1000 ⇒ $455,000,000 − D = $450,000,000 ⇒ D = $5,000,000. Exactly $5,000,000 of interest collections must be diverted from equity/sub-fees to retire AAA par down to $310,000,000, restoring Class BB OC to $495,000,000 ÷ $450,000,000 = 110.00%.

## Mastery Check

**Q:** A $400,000,000 fully ramped BSL CLO is financed with $360,000,000 of rated debt tranches at a weighted-average coupon of SOFR + 195 bps and $40,000,000 par of equity. The loan pool earns SOFR + 375 bps, 3-month SOFR is 4.25%, annual senior/subordinated deal fees equal 50 bps on the $400,000,000 collateral pool, and all OC/IC tests pass with zero defaults. What is the annualized pre-default cash-on-cash yield on equity par?

- **A.** 11.70%
- **B.** 16.20%
- **C.** 19.20%
- **D.** 23.70%

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** 19.20%

Gross collateral interest = $400,000,000 × (4.25% + 3.75%) = $400,000,000 × 8.00% = $32,000,000. Annual deal fees = $400,000,000 × 0.50% = $2,000,000. Rated liability interest = $360,000,000 × (4.25% + 1.95%) = $360,000,000 × 6.20% = $22,320,000. Residual cash distributed to equity = $32,000,000 − $2,000,000 − $22,320,000 = $7,680,000. Divided by $40,000,000 equity par, cash-on-cash yield = $7,680,000 ÷ $40,000,000 = 19.20% (equivalently: 7.50% unlevered net asset yield + 9 × 1.30% net excess spread = 19.20%).

</details>
