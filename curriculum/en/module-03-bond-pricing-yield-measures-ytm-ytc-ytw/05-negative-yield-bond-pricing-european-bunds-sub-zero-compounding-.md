# Negative-Yield Bond Pricing: European Bunds, Sub-Zero Compounding & Pull-to-Par Dynamics

**Module 03:** Bond Pricing & Yield Measures (YTM, YTC, YTW)  
**Level:** Core Math · **Estimated Time:** 16 min · **Interactive Lab:** [Bondy `CALC`](https://bondy.aulenor.com/app/)

> Analyzes sub-zero discount factor >1 mechanics, negative-yield pull-to-par capital erosion in German Bunds, and Macaulay-to-Modified duration expansion when y < 0.

---

Between 2014 and 2022, ECB Deposit Facility cuts below zero, Public Sector Purchase Programme (PSPP) scarcity, and regulatory HQLA collateral demand pushed trillions of euros of sovereign debt—most notably German Bunds, Swiss Confederations, and Dutch DSLs—into deeply negative nominal yield territory. Mathematically, standard discounted cash-flow algebra remains continuous across y = 0 provided y > -m: when -m < y < 0, the periodic compounding base (1 + y/m) sits strictly between 0 and 1, causing every discount factor DF(t) = (1 + y/m)^(-m·t) to exceed 1.00. Future euros are valued higher today than spot cash because physical vault storage, insurance, and central bank reserve tiers impose an explicit negative carry cost.

Sub-zero yields invert traditional intuition around par pricing and zero-coupon bounds. A zero-coupon Bund (such as a stripped Bundesobligation or newly issued 0.00% coupon Bund) trading at a negative YTM MUST price strictly above par (P_clean > 100). Likewise, a legacy high-coupon Bund (e.g., a 2.50% coupon issue) trades at an extreme premium exceeding the undiscounted sum of all remaining principal and coupon cash flows: P_dirty > 100 + N·(C/m). Investors purchasing at P_dirty = 104.50 to receive 100.00 of cumulative cash flows lock in a deterministic nominal capital loss at redemption if held to maturity.

Pull-to-par dynamics under y < 0 require careful decomposition of total carry and roll-down. For any fixed-coupon bond held at a constant negative yield, clean price inexorably erodes downward toward 100 as maturity approaches—a negative pull-to-par drift that dominates any positive coupon accrual. Even for a 0.00% coupon Bund priced at 103.00 with 4 years remaining, holding yield constant at -0.736% forces roughly 75 cents per year of clean price decay. Paradoxically, institutional total-return desks still profited heavily from negative-yielding Bunds whenever steep sub-zero curves (e.g., 2s10s from -85 bps to -30 bps) allowed positive roll-down capital gains to exceed the negative carry bleed.

Reinvestment assumptions inside the YTM metric also flip direction below zero. Standard YTM implicitly assumes intermediate coupons are reinvested at rate y; when y < 0, received coupons compound at a penalty rate, shrinking over time rather than growing. Consequently, holding a higher-coupon Bund at the exact same negative YTM as a 0.00% coupon Bund exposes the holder to steeper reinvestment drag and requires paying a vastly larger upfront cash price per €100 nominal face, inflating dollar duration (DV01 per par notional) even though percentage Macaulay duration on the coupon-bearing bond is shorter.

Finally, the relationship between Macaulay Duration (D_Mac) and Modified Duration (D_Mod) reverses inequality sign in sub-zero regimes. Because D_Mod = D_Mac / (1 + y/m), whenever y < 0 the denominator (1 + y/m) is less than 1.00, making Modified Duration strictly GREATER than Macaulay Duration (D_Mod > D_Mac). For an annual-compounding 10-year zero-coupon Bund (ICMA Act/Act convention, m = 1) where D_Mac = 10.0000 years exactly, a yield of y = -0.80% produces D_Mod = 10 / 0.9920 = 10.0806 years, amplifying interest-rate sensitivity alongside elevated above-par dirty prices.

## Key Institutional Formula

```text
P_dirty = Σ_{i=1..N} CF_i · (1 + y)^(-t_i) [ICMA Annual m=1]  |  When -1 < y < 0: DF(t_i) = (1 + y)^(-t_i) > 1, P_dirty > Σ CF_i, and D_Mod = D_Mac / (1 + y) > D_Mac
```

## Worked Desk Example

Consider a 3-year 0.00% coupon German Bund (ICMA annual compounding m = 1, Act/Act, Par = €100, accrued interest = €0.00) priced on an exact anniversary date at YTM y = -0.75% (-0.0075). Step 1 (Spot Price & Discount Factor): DF(3) = (1 - 0.0075)^(-3) = (0.9925)^(-3) = 1 / 0.9776682344 = 1.0228418647. Clean/Dirty Price P_0 = €100 · 1.0228418647 = €102.284186 per €100 face. On a €50,000,000 nominal position, upfront cash paid is €51,142,093.24 (€1,142,093.24 above redemption value). Step 2 (1-Year Constant-Yield Pull-to-Par): After 1 year (2 years remaining) at unchanged y = -0.75%, P_1 = €100 · (0.9925)^(-2) = €100 / 0.98505625 = €101.517045. Pull-to-par price change = €101.517045 - €102.284186 = -€0.767141 per €100 par, or -€383,570.50 on €50M notional. Percentage return = -0.767141 / 102.284186 = -0.007500 (-0.75% exact). Step 3 (Roll-Down Rescue): Suppose the 2-year Bund point actually sits at -0.95% (-0.0095). Rolling down 20 bps re-prices the bond at year 1 to P_1_roll = €100 · (0.9905)^(-2) = €100 / 0.98109025 = €101.927422. Total 1-year P&L per €100 par = €101.927422 - €102.284186 = -€0.356764 (roll-down recovered +€0.410377 of the -€0.767141 carry bleed). Step 4 (Duration & DV01 at t=0): D_Mac = 3.000000 years; D_Mod = 3.000000 / 0.9925 = 3.022670 years (> D_Mac). Exact DV01 per €100 par = P_0 · D_Mod · 0.0001 = 102.284186 · 3.022670 · 0.0001 = €0.03091713, or €15,458.57 per bp on €50M notional.

## Mastery Check

**Q:** A 2-year annual-pay European sovereign bond (ICMA m = 1, Par = €100) carries a 1.00% annual coupon and trades on an exact coupon anniversary date at a YTM of y = -1.00% (-0.01). What are its exact clean price and exact Modified Duration?

- **A.** Clean Price = €104.0608; Modified Duration = 1.9706 years
- **B.** Clean Price = €104.0608; Modified Duration = 2.0104 years
- **C.** Clean Price = €104.0710; Modified Duration = 2.0104 years
- **D.** Clean Price = €104.0608; Modified Duration = 1.9903 years

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** Clean Price = €104.0608; Modified Duration = 2.0104 years

With annual compounding (m = 1) at y = -0.01, the discount base is 1 + y = 0.99. The Year-1 cash flow of €1.00 discounts to 1 / 0.99 = €1.01010101, and the Year-2 cash flow of €101.00 discounts to 101 / (0.99)² = 101 / 0.9801 = €103.05070911. Summing the two gives an exact Clean/Dirty Price P = €104.06081012 (€104.0608). Macaulay Duration is the present-value-weighted time to receipt: D_Mac = [1 · 1.01010101 + 2 · 103.05070911] / 104.06081012 = 207.11151923 / 104.06081012 = 1.99029315 years. Dividing by (1 + y) = 0.99 yields Modified Duration D_Mod = 1.99029315 / 0.99 = 2.01039712 years (2.0104 years), illustrating how negative yields push Modified Duration strictly above Macaulay Duration.

</details>
