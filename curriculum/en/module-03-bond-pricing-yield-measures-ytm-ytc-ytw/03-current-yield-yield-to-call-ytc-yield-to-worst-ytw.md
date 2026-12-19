# Current Yield, Yield to Call (YTC) & Yield to Worst (YTW)

> **Module 03:** Bond Pricing & Yield Measures (YTM, YTC, YTW) · **Level:** Core Math · **Est. Reading:** 25 min · **Bondy Lab:** `[YAS]`

_Avoiding yield traps on premium callable corporate and municipal bonds._

Standard Yield to Maturity assumes a fixed-income security survives undisturbed until final stated maturity, an assumption routinely broken across corporate credit markets where indentures embed early issuer redemption rights. At the simplest income-screening tier, Current Yield divides annual cash coupon by clean market price, measuring running coupon carry while ignoring pull-to-par principal amortization, discounting time value, and early call write-downs. Because a callable corporate bond decomposes economically into an option-free straight bond minus an issuer-owned Bermudan or American call option, value-maximizing corporate treasurers refinance debt whenever prevailing funding yields drop sufficiently below the contractual coupon rate. Consequently, institutional high-yield and investment-grade credit desks quote, execute, and risk-manage callable bonds on Yield to Worst (YTW) and Spread to Worst (STW), defined as the minimum yield across every legally permissible redemption date and final maturity.

Corporate call architectures differ substantially across high-yield leveraged finance, investment-grade corporates, and securitized mortgage markets. High-yield notes typically incorporate multi-year call protection followed by a stepped descending premium schedule—such as an 8-year Non-Call 3 (8NC3) issue callable in year three at 100 plus half an annual coupon, stepping down annually to par in year five—alongside 35% equity-clawback clauses and 101% change-of-control investor puts. Investment-grade corporates pair deep out-of-the-money Make-Whole Calls (discounting remaining flows at benchmark Treasuries plus 15 to 50 bps) with short par-call windows spanning one to three months prior to final maturity. Once a seasoned callable bond passes its initial protection window without redemption, it frequently becomes continuously callable on 10 to 30 calendar days' rolling notice, echoing the continuous household prepayment optionality that drives negative convexity across US agency mortgage-backed pass-throughs.

Calculating YTW requires solving the internal-rate-of-return equation independently for every candidate workout date T_j in the legal call schedule, substituting contractual call strike K_j for par redemption: P_dirty = ∑_{k=1}^{N_j} [CF_k ÷ (1 + YTC_j ÷ m)^(w + k − 1)] + [K_j ÷ (1 + YTC_j ÷ m)^(w + N_j − 1)]. Taking YTW = min({YTC_1, YTC_2, ..., YTC_m, YTM}) uncovers subtle crossover mechanics whenever stepped call premiums apply. For a bond callable strictly at par (K_j = 100), discount pricing ensures YTM < YTC so final maturity sets YTW, whereas premium pricing above par makes the earliest par call date the binding worst workout. Under stepped high-yield call schedules (e.g., K_1 = 103.750, K_2 = 101.875, K_3 = 100.000), an intermediate step-down or first par-call date often produces a strictly lower yield than either the immediate premium call or final maturity.

The severe portfolio hazard of abrupt workout-date extensions materialized across global credit desks during the 2022–2023 high-yield call-extension shock. Throughout the 2020–2021 low-rate refinancing boom, BB- and B-rated corporate borrowers printed hundreds of billions in 4.00% to 5.50% callable notes that quickly rallied to 103 to 106, leading short-duration credit managers to book 1.5- to 2.5-year workout durations priced to first call. When rapid Federal Reserve and European Central Bank tightening pushed high-yield yields above 8.50% in 2022, secondary bond prices tumbled into the 80 to 88 discount zone, pushing embedded issuer call options far out of the money. Almost simultaneously across leveraged credit—and extending into European bank AT1 perpetual reset scares in early 2023—binding YTW workout dates snapped from near-term 2023–2024 calls out to 2028–2029 final maturities, doubling effective duration mid-drawdown and magnifying mark-to-market portfolio losses.

Relying exclusively on deterministic YTW exposes credit desks to dangerous option-valuation blind spots whenever callable bonds trade near their refinancing threshold. Because YTW assumes zero interest-rate and credit-spread volatility, it treats early redemption as a binary certainty on one fixed date, ignoring the extrinsic time value of the issuer's option to wait when refinancing economics appear marginal. On seasoned high-coupon 'cushion bonds' trading slightly above an active rolling 30-day par call strike, deterministic YTW to the notice window can plunge toward zero or negative percentages even though underwriting fees and market uncertainty often delay actual issuer redemption for several quarters. Institutional structuring and credit trading desks therefore pair YTW with lattice-based Option-Adjusted Spread (OAS) models calibrated to swaption volatility surfaces, sizing Treasury hedges using effective option-adjusted duration rather than static workout-date modified duration.

Inside Bondy's workstation, credit analysts dissect redemption optionality directly through the Bondy Yield-to-Worst Call Schedule Matrix. Loading any callable corporate CUSIP or ISIN automatically populates every contractual stepped call strike, make-whole floor spread, par-call window, and rolling T+10 or T+30 continuous notice date for seasoned callable tranches. The valuation matrix solves Newton-Raphson YTC, workout modified duration, dollar DV01, and interpolated Treasury G-spread across all candidate dates in parallel, flagging the binding YTW workout horizon in crimson. Portfolio managers then enable the Binomial Short-Rate Tree OAS overlay to decompose Z-spread into pure credit compensation plus embedded call option cost in basis points, running +50 bp to +200 bp rate-and-spread stress scenarios to quantify sudden call-extension DV01 jumps before executing benchmark hedges.

## Key Institutional Formula

```text
CY = C_annual ÷ P_clean | P_dirty = ∑_{k=1}^{N_j} [CF_k ÷ (1 + YTC_j ÷ m)^(w + k − 1)] + [K_j ÷ (1 + YTC_j ÷ m)^(w + N_j − 1)], YTW = min(YTC_1, ..., YTC_m, YTM)
```

## Worked Desk Example

Desk Scenario: Evaluating $20,000,000 notional of a 7.500% semi-annual US High-Yield Senior Note maturing 15-May-2031, settling Friday 15-May-2026 (AI = 0) at P_clean = 104.250, with stepped calls on 15-May-2028 @ 103.750, 15-May-2029 @ 101.875, and 15-May-2030 @ 100.000. 1. Current Yield & YTM: CY = 7.500 ÷ 104.250 = 7.1942%, while full 5-year (N = 10) discounting to par 100.000 yields YTM = 6.4910%. 2. Stepped Call Matrix Evaluation: Solving IRR to each call horizon yields YTC_2028 (N = 4 @ 103.750) = 6.9666%, YTC_2029 (N = 6 @ 101.875) = 6.4942%, and YTC_2030 (N = 8 @ 100.000) = 6.2819%. 3. Binding YTW Selection: Evaluating min(6.9666%, 6.4942%, 6.2819%, 6.4910%) locks YTW = 6.2819% on the 15-May-2030 par-call workout date. 4. Desk Takeaway: Checking only first call and maturity misstates yield at 6.4910% (+20.91 bps error) and overstates workout modified duration at 4.1438 years ($8,639.89/bp DV01) versus 3.4326 years ($7,156.88/bp DV01), skewing Treasury hedges by $1,483.01/bp.

## Did You Know?

Under a stepped high-yield call schedule, a premium bond's binding Yield to Worst frequently lands on an intermediate par-call step rather than either the first call date or final maturity because early call premiums cushion principal write-down. On currently callable cushion bonds trading at 100.50 with a 30-day par notice window, annualized YTW can print negative even while running current yield exceeds 7%.

## Key Takeaways

- Current Yield captures annual cash coupon income (C ÷ P_clean) only, ignoring pull-to-par amortization and redemption write-downs.
- Callable bondholders are short an embedded issuer refinancing option, mandating valuation via YTW = min(all eligible YTCs, YTM).
- Stepped call schedules require testing every intermediate call strike and rolling notice date rather than comparing only first call against maturity.
- Static YTW assumes zero rate volatility; desks pair YTW with lattice OAS analytics to hedge sudden call-extension duration spikes.

## Mastery Check

**Q:** A 7.00% bond trades at 108.00 and is callable at par in 1 year. Which metric best reflects the realistic conservative yield?

- A. Current Yield (6.48%)
- B. Yield to Maturity
- C. Yield to Worst (YTC)
- D. Coupon Rate (7.00%)

<details><summary>Show Answer & Explanation</summary>

**Answer:** C — Because the bond trades well above its 100 call price, the issuer is incentivized to call it early, making YTC = YTW the binding yield.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
