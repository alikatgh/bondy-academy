# Immunization, Liability-Driven Investing (LDI) & What-If Trade Tickets

> **Module 10:** Portfolio Construction, Laddering & Risk Execution · **Level:** Portfolio · **Est. Reading:** 26 min · **Bondy Lab:** `[LAD]`

_Matching asset duration to liability horizons and pre-trade DV01 impact checks._

Unlike total-return bond mandates benchmarked against broad market-capitalization indices, Liability-Driven Investing (LDI) and immunization desks at defined-benefit corporate pensions and life insurance general accounts manage assets strictly relative to long-dated contractual benefit payouts. On an institutional LDI desk, the governing risk metric is not standalone asset volatility, but rather the volatility of Funding Surplus, S = PV_A − PV_L, alongside the Funding Ratio, PV_A ÷ PV_L. Under US GAAP ASC 715 and international IAS 19 accounting standards, corporate pension liabilities are discounted using high-grade AA corporate bond yield curves, whereas economic solvency models typically reference risk-free sovereign or OIS swap curves. Because projected pension benefit streams commonly carry modified durations of 12 to 20 years—far exceeding the 6-year duration of core bond indices—unhedged interest-rate declines inflate discounted liabilities rapidly, making disciplined immunization and pre-trade What-If ticket simulation essential for balance-sheet protection.

Executing institutional immunization involves choosing between exact cash-flow dedication, single-period or multi-period duration immunization, and capital-efficient derivative overlays. Pure cash-flow matching pairs annual projected benefit outflows dollar-for-dollar with bond coupon and principal maturities, but limited corporate bond issuance beyond 20-year tenors generally makes full dedication expensive and inflexible. Consequently, modern LDI portfolios combine a physical hedging core—long-dated investment-grade corporates, 20-to-30-year Treasury STRIPS, and inflation-linked bonds such as TIPS or UK Index-Linked Gilts to hedge inflation sensitivity (IE01)—with collateralized overlays. Cleared receive-fixed interest-rate swaps (referencing USD SOFR or GBP SONIA OIS at LCH or CME with daily variation-margin settlement) and sovereign bond repurchase agreements governed by GMRA master contracts allow underfunded plans to raise their liability DV01 hedge ratio while retaining physical capital for return-seeking growth assets under ISDA/CSA collateral schedules.

The mathematics of immunization follow directly from a second-order Taylor expansion of Funding Surplus S = PV_A − PV_L with respect to a parallel yield change Δy: ΔS ≈ −(PV_A × ModDur_A − PV_L × ModDur_L) × Δy + 0.5 × (PV_A × Conv_A − PV_L × Conv_L) × (Δy)². In Frank Redington's classical funded formulation where PV_A ≥ PV_L, neutralizing first-order rate sensitivity requires ModDur_A = ModDur_L, while enforcing Conv_A > Conv_L ensures that the second-order quadratic term bends ΔS positively for small parallel shifts in either direction. When a pension scheme is underfunded (PV_A < PV_L), merely equating percentage modified durations leaves a negative Surplus DV01 = Asset DV01 − Liability DV01 < 0. Stabilizing dollar surplus instead requires dollar-duration immunization—setting Asset DV01 + Overlay DV01 = Liability DV01 (equivalently scaling effective asset duration to (PV_L ÷ PV_A) × ModDur_L) while maintaining Dollar_Conv_A > Dollar_Conv_L.

The systemic dangers of ignoring liquidity mechanics in levered LDI became unmistakable during the September 2022 UK Gilt crisis. Following the UK government's unfunded fiscal 'mini-budget' on September 23, 2022, 30-year conventional UK Gilt yields surged more than 150 bps in just four trading sessions, rising from roughly 3.50% past 5.10% by September 28. Many UK pension schemes held 3× to 4× levered pooled LDI funds utilizing Gilt repo and SONIA swaps to match 20-year inflation-linked liabilities. Although rising yields improved pension solvency ratios on paper by shrinking PV_L, clearinghouses and repo dealers issued massive same-day variation-margin calls that depleted pooled funds' cash waterfalls before pension trustees could approve and settle T+3 equity or credit redemptions. Forced Gilt liquidations triggered a self-reinforcing spiral until the Bank of England launched an emergency £65 billion long-Gilt purchase backstop on September 28, permanently transforming LDI collateral buffer standards.

Even unlevered or moderately levered immunization books face three major practitioner traps that require active desk adjustments. First, Redington's theorem guards only against flat parallel shifts; because high-convexity asset barbells disperse cash flows more widely than intermediate liability clusters, a sharp 5s/30s curve steepening—where front-end yields fall while 30-year yields rise—can inflict surplus losses despite Conv_A > Conv_L, forcing LDI desks to match bucketed Key-Rate DV01s across 5Y, 10Y, 20Y, and 30Y tenors. Second, hedging AA-corporate-discounted accounting liabilities with risk-free OIS swaps or Treasury STRIPS introduces credit-spread basis risk: when corporate spreads widen without Treasury movement, accounting liabilities drop while swap valuations stay flat, creating noisy accounting surplus swings. Third, levered swap and repo overlays face collateral waterfall exhaustion if physical cash and unencumbered T-bill buffers cannot absorb simultaneous rate spikes, repo haircut hikes, and T+1 versus T+3 fund settlement lags.

Within the Bondy LDI Immunization & What-If Trade Ticket Simulator, the portfolio manager manages both curve risk and collateral resilience in an integrated pre-trade cockpit. After importing actuarial nominal and inflation-indexed liability cash flows alongside the mandate's AA-corporate or OIS discount curve, Bondy computes baseline Funding Ratio, Liability DV01, IE01, and tenored Surplus Key-Rate DV01 gaps against live physical holdings. The PM then constructs a multi-leg What-If Trade Ticket—pairing physical STRIPS reallocations with cleared 30-year receive-fixed OIS swaps or zero-coupon inflation swaps—and inspects real-time post-trade hedge ratios, dollar-convexity surplus parabolas, and a post-2022 regulatory collateral stress waterfall simulating instantaneous +150 to +300 bps rate spikes, verifying that unencumbered liquidity coverage remains safely above desk thresholds before routing tickets for execution.

## Key Institutional Formula

```text
Redington Conditions: PV_A ≥ PV_L, ModDur_A = ModDur_L, Conv_A > Conv_L | Surplus DV01 = (Asset DV01 + Overlay DV01) − Liability DV01 | ΔSurplus ≈ Surplus_DV01 × (−Δy_bps) + 0.5 × (PV_A × Conv_A − PV_L × Conv_L) × (Δy)²
```

## Worked Desk Example

Desk Scenario: On November 4, 2024, a corporate pension LDI desk oversees $420,000,000 in physical Assets (ModDur_A = 8.50) against $500,000,000 in AA-discounted Liabilities (ModDur_L = 14.80), leaving an 84.0% funding ratio (−$80,000,000 deficit) and staging a What-If Trade Ticket to achieve a 1.00× Liability DV01 hedge. 1. Baseline Surplus DV01 Gap: Asset DV01 = $420,000,000 × 8.50 × 0.0001 = $357,000/bp and Liability DV01 = $500,000,000 × 14.80 × 0.0001 = $740,000/bp (48.24% baseline hedge ratio), producing Surplus DV01 = $357,000 − $740,000 = −$383,000/bp (meaning a −50 bps rate drop widens the funding deficit by −$19,150,000). 2. Physical STRIPS & Cleared OIS Swap Ticket Sizing: Reallocating $50,000,000 from short cash buffers (ModDur = 0.20, DV01 = $1,000/bp) into 25-year Treasury STRIPS (ModDur = 24.20, DV01 = $121,000/bp) adds +$120,000/bp of physical DV01; closing the remaining $263,000/bp gap ($383,000 − $120,000) via a 30-year receive-fixed USD SOFR OIS swap (ModDur = 20.00, DV01 = $2,000/bp per $1,000,000 notional) requires $263,000 ÷ $2,000 = $131,500,000 swap notional. 3. Post-Trade Verification & +150 bps Collateral Stress Test: Post-ticket Asset + Overlay DV01 = $357,000 + $120,000 + $263,000 = $740,000/bp (Surplus DV01 = $0/bp); assuming 8.0% cleared initial margin ($10,520,000) plus a +150 bps rate-spike variation-margin call (150 × $263,000 = $39,450,000), peak collateral demand equals $49,970,000 against $75,000,000 of retained cash and T-bills (1.50× liquidity coverage ratio). 4. Desk Takeaway: Combining $50,000,000 of physical 25Y STRIPS with $131,500,000 of 30Y receive-fixed SOFR OIS swaps neutralizes first-order parallel surplus rate volatility while preserving a 1.50× liquid collateral buffer against a 2022-style +150 bps yield shock.

## Did You Know?

British actuary Frank Redington coined the financial term 'immunization' in a landmark 1952 paper presented to the Institute of Actuaries, drawing on a medical metaphor while serving as chief actuary at Prudential Assurance in London to describe insulating a life insurer's surplus against small parallel yield changes. Following the September 2022 UK Gilt liquidity crisis, UK and European pension supervisors introduced resilience guidelines requiring levered LDI funds to maintain immediate eligible collateral buffers capable of surviving instantaneous 250 to 400 bps yield spikes.

## Key Takeaways

- For underfunded pensions where PV_A < PV_L, matching percentage modified durations leaves negative Surplus DV01; stabilizing dollar surplus requires matching Dollar DV01 via physical long bonds or derivative overlays.
- Redington immunization requires Asset Dollar Convexity to exceed Liability Dollar Convexity for local parallel shifts, alongside tenored Key-Rate DV01 matching to guard against non-parallel 5s/30s curve twists.
- Hedging AA-corporate-discounted accounting liabilities with OIS swaps or Treasury STRIPS introduces credit-spread basis risk that must be balanced against physical investment-grade credit allocations.
- Every levered LDI What-If Trade Ticket must pair DV01 hedge-ratio optimization with a multi-hundred-basis-point variation-margin stress test so collateral calls do not outrun T+1 liquid cash waterfalls.

## Mastery Check

**Q:** To immunize a single 8-year fixed liability against parallel rate shifts, what Macaulay Duration should your bond portfolio target?

- A. 0 years
- B. 4 years
- C. 8 years
- D. 16 years

<details><summary>Show Answer & Explanation</summary>

**Answer:** C — Matching portfolio Macaulay Duration to the 8-year liability horizon balances price risk and reinvestment risk.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
