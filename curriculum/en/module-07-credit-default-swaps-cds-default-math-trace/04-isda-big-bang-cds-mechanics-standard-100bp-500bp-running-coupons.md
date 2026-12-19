# ISDA Big Bang CDS Mechanics: Standard 100bp/500bp Running Coupons, Upfront Points & Accrued Rebates

**Module 07:** Credit Default Swaps (CDS), Default Math & TRACE  
**Level:** Core Math · **Estimated Time:** 18 min · **Interactive Lab:** [Bondy `CDS`](https://bondy.aulenor.com/app/)

> Master post-2009 ISDA Big Bang single-name CDS valuation, translating market par spreads into standard-coupon upfront points, Risky PV01 sensitivities, and full-first-coupon accrued settlement rebates.

---

Prior to the April 2009 ISDA Big Bang Protocol, single-name credit default swaps traded with bespoke running coupons set equal to each contract's prevailing par spread at inception. While that convention eliminated initial principal cash exchange, it fractured secondary-market fungibility: an investor unwinding a 145 bp contract against an offsetting 210 bp contract retained residual annuity cash-flow risk until maturity or counterparty novation. Standardized fixed running coupons—predominantly 100 bps for North American investment-grade credits and 500 bps for high-yield credits, alongside 25 bps, 100 bps, 500 bps, and 1000 bps tiers in European iTraxx conventions—transformed single-name CDS into clearinghouse-eligible instruments with uniform quarterly IMM cash flows.

Because the contractual running coupon C rarely equals the prevailing market par spread S, the present value of the spread differential settles immediately at trade inception as an upfront payment. Using the ISDA CDS Standard Model—which bootstraps a piecewise-constant hazard rate curve from benchmark OIS discount factors and an assumed standard recovery rate (typically 40% for senior unsecured corporate debt and 20% or 25% for subordinated debt)—desks convert par spread differentials into principal upfront points via the Risky PV01 (RPV01, or risky annuity). When S exceeds C, the protection buyer compensates the seller upfront; when S trades tighter than C, the protection seller pays upfront points to the buyer.

Crucially, the ISDA Standard Model enforces a flat-curve quoting convention purely as a deterministic price-to-spread converter rather than an econometric forecast of term default probabilities. High-yield single-name credits normally quote directly in points upfront rather than par spread because distressed credits with steep or inverted survival curves can fail to admit a unique flat hazard rate solution at low assumed recoveries. Sensitivity to a one-basis-point parallel shift in par spread (CS01) scales directly with RPV01, which itself compresses as spreads widen—creating positive mark-to-market convexity for protection buyers and negative convexity for leveraged protection sellers.

Settlement mechanics introduce an essential second cash component: the full-first-coupon accrued rebate. Standard CDS coupon periods roll quarterly on IMM dates (March 20, June 20, September 20, and December 20) using an ACT/360 day-count convention with unadjusted accrual boundaries and T+1 or standard cash settlement. Regardless of when a trade executes mid-quarter, the protection buyer pays the entire quarterly running coupon on the upcoming IMM payment date. To prevent overcharging the buyer for protection prior to the trade's effective protection start, the protection seller rebates the pre-trade accrued running coupon back to the buyer at initial settlement.

Institutional traders must distinguish sharply between clean upfront quotes and dirty cash settlement wires, particularly when trading tight investment-grade credits below their 100 bp coupon. For an IG credit trading at 65 bps, the principal upfront is negative for the protection buyer—meaning the seller pays principal upfront points to the buyer—and the seller simultaneously pays the accrued coupon rebate to the buyer, causing both cash flows to move in the same direction. Conversely, if a Credit Event occurs mid-quarter, coupon accrual terminates on the Event Determination Date, requiring the buyer to pay only stub accrued coupon through default rather than receiving a windfall.

## Key Institutional Formula

```text
Principal Upfront = N × ((S − C) / 10,000) × RPV01 ; Accrued Rebate = N × (C / 10,000) × (d_accrued / 360) ; Net Cash Paid by Protection Buyer = Principal Upfront − Accrued Rebate
```

## Worked Desk Example

A credit desk buys $25,000,000 notional of 5Y single-name high-yield CDS carrying a standard running coupon C = 500 bps (5.00%). The credit quotes at a market par spread S = 640 bps (6.40%), and the ISDA Standard Model yields a Risky PV01 (RPV01) of 4.1500. The trade settles with exactly 45 days of accrued coupon elapsed since the prior IMM date (ACT/360). Step 1 (Clean Principal Upfront): Principal Upfront = $25,000,000 × ((640 − 500) / 10,000) × 4.1500 = $25,000,000 × 0.0140 × 4.1500 = $1,452,500 (or 5.8100 points upfront owed by the protection buyer). Step 2 (Accrued Coupon Rebate): Because the buyer will pay the full quarterly coupon on the next IMM date, the seller rebates 45 days of the 500 bp running coupon at settlement: Accrued Rebate = $25,000,000 × 0.0500 × (45 / 360) = $25,000,000 × 0.0500 × 0.1250 = $156,250 (0.6250 points). Step 3 (Dirty Net Settlement Wire): Net Cash Paid by Protection Buyer = $1,452,500 − $156,250 = $1,296,250 (5.1850 dirty upfront points wired from buyer to seller).

## Mastery Check

**Q:** A portfolio manager buys $40,000,000 notional of 5Y investment-grade CDS (standard running coupon 100 bps) at a market spread of 65 bps and an ISDA Standard Model RPV01 of 4.6000. Settlement occurs with 36 days of accrued coupon elapsed since the last IMM date (ACT/360). What is the exact net cash settlement payment and direction?

- **A.** Protection seller pays protection buyer $604,000
- **B.** Protection seller pays protection buyer $684,000
- **C.** Protection buyer pays protection seller $604,000
- **D.** Protection buyer pays protection seller $644,000

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** Protection seller pays protection buyer $684,000

Principal Upfront = $40,000,000 × ((65 − 100) / 10,000) × 4.6000 = −$140,000 × 4.6000 = −$644,000 (because the 65 bp spread is tighter than the 100 bp running coupon, the protection seller owes the buyer $644,000 principal upfront). Accrued Rebate = $40,000,000 × 0.0100 × (36 / 360) = $40,000, which the protection seller also rebates to the buyer at settlement. Net cash paid by buyer = −$644,000 − $40,000 = −$684,000, meaning the protection seller pays the protection buyer $684,000.

</details>
