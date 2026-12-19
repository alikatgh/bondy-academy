# Perpetuals & AT1 CoCos: Yield-to-First-Call (YTC), Reset Spreads & Extension Risk Pricing

**Module 03:** Bond Pricing & Yield Measures (YTM, YTC, YTW)  
**Level:** Desk Quant · **Estimated Time:** 20 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Models Basel III Additional Tier 1 (AT1) contingent convertibles across Yield-to-Call, mid-swap reset spreads, non-economic extension risk, and CET1 write-down optionality.

---

Additional Tier 1 (AT1) Contingent Convertible (CoCo) bonds—created post-GFC under Basel III and CRD IV/CRR—sit immediately above Common Equity Tier 1 (CET1) in a bank's loss-absorbing capital stack. Structurally, AT1s are perpetual undated instruments with no fixed maturity, carrying fully discretionary, non-cumulative coupons that regulators or management can cancel without triggering an event of default (subject to Maximum Distributable Amount, or MDA, restrictions). Moreover, if the issuer's CET1 ratio breaches a contractual trigger (typically 5.125% or 7.00% of risk-weighted assets) or regulators declare Point of Non-Viability (PONV), principal undergoes either permanent/temporary write-down or mandatory equity conversion.

Because AT1s have no final maturity date, standard Yield-to-Maturity (YTM) collapses into Yield-to-Perpetuity (YTP), while market convention quotes trading levels on Yield-to-First-Call (YTC) and Yield-to-Worst (YTW). At issuance, an AT1 pays a fixed coupon C_init until its First Call Date T_call (typically 5 to 10 years forward, sometimes paired with a 6-month par call window). If not redeemed at par on T_call, the coupon does not step up (Basel III strictly bans dividend/coupon step-up incentives); instead, it resets every 5 years to the prevailing 5-year benchmark Mid-Swap rate (or Treasury yield) plus the original fixed Initial Margin / Reset Spread S_reset locked in at launch.

Extension risk arises when the issuer's secondary credit spread at T_call widens significantly beyond S_reset. From a pure funding-cost standpoint, calling an old AT1 with S_reset = +325 bps when refinancing a new AT1 costs +550 bps destroys net interest margin by 225 bps per annum. While European banks historically exercised non-economic calls to preserve reputational market access, idiosyncratic stress—such as Santander's 2019 non-call decision or Deutsche Bank and macro rate-spread shocks in 2022–2023—proved that AT1s switch abruptly from 'price-to-call' bullets (duration ~3–4 years) to 'price-to-perpetuity' instruments (spread duration jumping to 10–15+ years), causing convex downside gap risk.

Quantitatively decomposing an AT1 reveals a packaged derivative structure: Investor Long AT1 = Long Fixed-Reset Perpetual + Short Bermudan Issuer Call Option on Credit Spread + Short Down-and-In CET1 Barrier Digital/Equity Put + Short MDA Coupon-Skip Option. Crucially, unlike standard corporate callables where the issuer calls when RISK-FREE RATES fall, an AT1 resets its base rate to prevailing 5-year swaps at T_call! Therefore, the issuer's call option is nearly pure credit-spread optionality (calling if current refinancing spread S_mkt < S_reset) rather than interest-rate optionality, though rising risk-free rates still indirectly depress clean prices prior to T_call.

Institutional desk valuation prices extension risk by comparing current trading Z-spread to call against S_reset and modeling forward refinancing probabilities via a credit-spread tree or reduced-form intensity model. A quick deterministic sanity check compares P_call (present value assuming par redemption at T_call) against P_perp (present value assuming the coupon resets to Forward_5Y_Swap + S_reset in perpetuity, discounted at Forward_5Y_Swap + S_mkt_perp). Whenever S_mkt > S_reset, P_perp < 100 at T_call, meaning Yield-to-Worst shifts from YTC to Yield-to-Perpetuity (YTP), and risk managers must bucket spread DV01 to perpetuity rather than the first call date.

## Key Institutional Formula

```text
YTC solves: P_dirty = Σ_{i=1..n_c} (C_init/m)·(1 + y_c/m)^(-i) + 100·(1 + y_c/m)^(-n_c)  |  If extended at T_call: C_reset = R_swap5Y(T_call) + S_reset, V_perp(T_call) = 100 · (R_swap5Y + S_reset) / (R_swap5Y + S_mkt)  |  YTW = min(YTC, YTP_all_calls)
```

## Worked Desk Example

A European G-SIB bank AT1 has €100 par, annual coupon m = 1, initial fixed coupon C_init = 6.00%, exactly 2 years to First Call Date (T_call = 2), and Reset Spread S_reset = +350 bps (3.50%) over 5Y EUR Mid-Swaps. Current clean/dirty price is P = €92.00. Forward 5Y EUR Mid-Swap at T_call is 2.50%, while the bank's fair perpetual AT1 credit spread in stressed markets is S_mkt = +550 bps (5.50%). Step 1 (Exact Yield-to-First-Call YTC): Solve 92.00 = 6/(1 + y_c) + 106/(1 + y_c)². Let x = 1/(1 + y_c): 106x² + 6x - 92 = 0 -> 53x² + 3x - 46 = 0. By quadratic formula: x = [-3 + sqrt(9 - 4·53·(-46))] / 106 = [-3 + sqrt(9 + 9752)] / 106 = [-3 + sqrt(9761)] / 106 = [-3 + 98.797773] / 106 = 95.797773 / 106 = 0.90375258. Thus 1 + y_c = 1 / 0.90375258 = 1.10649753 -> YTC = 10.6498% (10.65%). Step 2 (Perpetual Reset Cash Flow & Extension Valuation at T_call): If not called at t = 2, the coupon resets to C_reset = 2.50% + 3.50% = 6.00% (€6.00/yr forever). Discounted at the bank's perpetual required yield y_perp_fwd = 2.50% + 5.50% = 8.00% (0.08), the bond's continuation value at t = 2 is V_perp(2) = €6.00 / 0.08 = €75.00 (a 25-point discount to the €100 call price, confirming strict economic non-call incentive). Step 3 (Yield-to-Perpetuity YTP Today): Since C_init = 6.00% for years 1–2 and C_reset = 6.00% for years 3..∞, the cash flow stream under expected forward swaps is a level €6.00 perpetuity! Thus YTP = €6.00 / €92.00 = 0.06521739 = 6.5217%. Because YTW = min(YTC, YTP) = min(10.6498%, 6.5217%) = 6.5217%, quoting YTC (10.65%) overstates Yield-to-Worst by +412.80 bps, while Modified Duration jumps from 1.75 years (to call) to 1 / 0.06521739 / 1.06521739 = 14.3956 years (to perpetuity)!

## Mastery Check

**Q:** An annual-pay AT1 CoCo (Par = 100) has exactly 1 year remaining to its First Call Date, pays a 5.00% initial coupon, and resets to the 5Y Swap rate + 300 bps if not called. Assuming constant forward 5Y Swap rates of 3.00% across all future reset cycles and a current dirty price of 90.00, what are its exact Yield-to-First-Call (YTC) and Yield-to-Perpetuity (YTP)?

- **A.** YTC = 16.6667%; YTP = 6.5979%
- **B.** YTC = 16.6667%; YTP = 6.6667%
- **C.** YTC = 15.0000%; YTP = 6.5979%
- **D.** YTC = 16.6667%; YTP = 5.5556%

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** YTC = 16.6667%; YTP = 6.5979%

1) For Yield-to-First-Call (1 year to par redemption at 100): 90.00 = (5.00 + 100.00) / (1 + y_c) = 105.00 / (1 + y_c), so 1 + y_c = 105 / 90 = 7 / 6 = 1.16666667, giving YTC = 16.6667%. 2) For Yield-to-Perpetuity (YTP): the investor receives 5.00 at t = 1, after which the coupon resets to 3.00% + 3.00% = 6.00% (6.00 per year) starting at t = 2 in perpetuity. At t = 1 ex-coupon, that reset perpetuity has present value 6.00 / y_p. Discounting back to t = 0 gives 90.00 = (5.00 + 6.00 / y_p) / (1 + y_p). Multiplying through by y_p(1 + y_p) produces 90·y_p² + 85·y_p - 6 = 0. Applying the quadratic formula gives y_p = [-85 + sqrt(85² - 4 · 90 · (-6))] / 180 = [-85 + sqrt(9385)] / 180 = [-85 + 96.87620967] / 180 = 11.87620967 / 180 = 0.06597894 (6.5979%).

</details>
