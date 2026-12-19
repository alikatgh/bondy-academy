# Asset Swap Spreads: Par Asset Swap vs. Proceeds (Market-Value) Asset Swap Mechanics & Credit Risk

**Module 06:** Spread Decomposition & Relative Value  
**Level:** Core Math · **Estimated Time:** 18 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Deconstruct Par-Par versus Proceeds (Market-Value) asset swap cash flows, prove the exact (100 / P_dirty) spread scaling distortion, and evaluate survival-unlinked swap MTM risk upon credit default.

---

An asset swap (ASW) packages a fixed-rate cash bond with a plain-vanilla interest rate swap to transform fixed coupon cash flows into a synthetic floating-rate note paying a spread over an overnight benchmark (SOFR, ESTR, or SONIA). Unlike a Credit Default Swap, a standard asset swap is non-contingent: the interest rate swap does not terminate automatically if the underlying bond issuer defaults. Consequently, the asset swap buyer eliminates benchmark interest-rate duration up to default while retaining full exposure to bond principal loss plus any residual mark-to-market value on the surviving swap tear-up.

In an institutional Par Asset Swap (Par-Par ASW), the investor purchases $100 par of the cash bond in the secondary market for its full dirty price P_dirty = P_clean + AI, and simultaneously enters an interest rate swap with $100 par notional. At inception, an upfront cash equalizer of (100 - P_dirty) is exchanged so the investor's net initial cash outlay always equals exactly 100: for a discount bond (P_dirty < 100), the investor pays (100 - P_dirty) upfront to the swap dealer; for a premium bond, the dealer pays (P_dirty - 100) to the investor. Thereafter, the investor passes the bond's fixed coupons to the dealer and receives Floating + s_par on 100 notional.

Pricing the Par ASW at zero inception NPV on the OIS/swap discount curve yields a clean analytical structure. Letting P_swap denote the present value of the bond's remaining fixed coupons and par redemption discounted off the risk-free OIS curve, and A_float denote the floating-leg day-count annuity ∑ αⱼ·DF(tⱼ), the swap dealer's net present-value gain on the bond cash flows plus upfront adjustment equals (100 - P_dirty) + P_swap - 100 = P_swap - P_dirty. Amortizing that credit discount over 100 notional times the floating annuity gives s_par = (P_swap - P_dirty) / (100 · A_float).

Because Par ASW spreads divide (P_swap - P_dirty) by 100 rather than actual capital invested P_dirty, s_par systematically distorts true credit compensation whenever bonds trade far away from par. A Proceeds (Market-Value) Asset Swap eliminates the upfront cash adjustment: the investor outlays only P_dirty, receives Floating + s_mkt on a floating notional scaled to P_dirty, passes the fixed bond coupons to the dealer, and at maturity exchanges the 100 bond redemption for P_dirty (paying 100 - P_dirty at maturity T). Zero-NPV pricing cancels the maturity principal discount term P_dirty·DF(T), proving the exact identity s_mkt = (P_swap - P_dirty) / (P_dirty · A_float) = (100 / P_dirty) · s_par.

The choice between Par and Proceeds structures carries major counterparty and wrong-way default implications. On a deep-discount stressed bond at P_dirty = 80, s_par understates s_mkt by 20% because the investor must advance 20 points of extra cash upfront to the dealer, tying up balance sheet. On a high-coupon premium bond at P_dirty = 120, s_par overstates s_mkt by 20%, and the dealer effectively extends a 20-point upfront loan to the investor. Worse, if an issuer defaults during a macro flight-to-quality where OIS rates plunge, the surviving pay-fixed/receive-floating swap moves sharply underwater for the investor, compounding bond recovery losses with negative swap close-out MTM.

## Key Institutional Formula

```text
P_swap = ∑ Cᵢ·DF_OIS(tᵢ) + 100·DF_OIS(T)  |  Par ASW Spread: s_par = (P_swap - P_dirty) / (100 · A_float)  |  Proceeds (Market-Value) ASW Spread: s_mkt = (P_swap - P_dirty) / (P_dirty · A_float) = (100 / P_dirty) · s_par
```

## Worked Desk Example

A credit-rates desk evaluates a seasoned $100,000,000 par corporate bond on a coupon payment date (AI = 0) with 4.5 years to maturity, annual coupon C = 3.55%, trading at dirty price P_dirty = 90.0000 ($90,000,000). On the SOFR OIS curve, the par swap rate is S = 4.25%, the swap annuity is A_float = 4.0000, and maturity discount factor is DF(T) = 1 - 0.0425 × 4.0000 = 0.8300. Step 1 (Risk-free swap-curve bond PV): P_swap = 3.55 × 4.0000 + 100.00 × 0.8300 = 14.2000 + 83.0000 = 97.2000 ($97,200,000). Credit PV discount = P_swap - P_dirty = 97.2000 - 90.0000 = 7.2000 points ($7,200,000). Step 2 (Par ASW): Investor buys bond for $90,000,000 and pays $10,000,000 upfront to the swap dealer ($100,000,000 total cash committed). Par ASW spread s_par = 7.2000 / (100 × 4.0000) = 7.2000 / 400.00 = 0.0180 = +180.00 bps over SOFR on $100,000,000 notional ($1,800,000/yr spread cash flow). Step 3 (Proceeds ASW): Zero upfront payment ($90,000,000 invested), floating notional = $90,000,000, and $10,000,000 maturity principal adjustment. Proceeds ASW spread s_mkt = 7.2000 / (90.00 × 4.0000) = 7.2000 / 360.00 = 0.0200 = +200.00 bps over SOFR (confirming (100 / 90.00) × 180.00 = +200.00 bps). Step 4 (Wrong-way default shock): If the issuer defaults immediately at recovery R = 40.00 while SOFR swap rates rally 100 bps in a crisis flight-to-quality, the investor loses $90M - $40M = $50,000,000 on the bond plus an extra 100 bps × $40,000/bp = $4,000,000 swap MTM tear-up loss.

## Mastery Check

**Q:** A high-coupon sovereign bond trades on a coupon date at a premium dirty price P_dirty = 120.00. Discounted on the risk-free OIS curve, its cash flows have present value P_swap = 126.00, and the matching swap floating-leg annuity is A_float = 5.0000. What are the Par Asset Swap spread (s_par) and the Proceeds (Market-Value) Asset Swap spread (s_mkt)?

- **A.** s_par = +100.00 bps and s_mkt = +120.00 bps
- **B.** s_par = +120.00 bps and s_mkt = +144.00 bps
- **C.** s_par = +120.00 bps and s_mkt = +120.00 bps
- **D.** s_par = +120.00 bps and s_mkt = +100.00 bps

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **D.** s_par = +120.00 bps and s_mkt = +100.00 bps

The present-value credit discount is P_swap - P_dirty = 126.00 - 120.00 = 6.00 points. For the Par Asset Swap (where the dealer pays 20.00 points upfront to the investor and notional is 100), s_par = 6.00 / (100 × 5.0000) = 6.00 / 500.00 = 0.0120 = +120.00 bps. For the Proceeds Asset Swap (zero upfront exchange, floating notional equal to 120.00 market value), s_mkt = 6.00 / (120.00 × 5.0000) = 6.00 / 600.00 = 0.0100 = +100.00 bps, confirming s_mkt = (100 / 120.00) × 120.00 bps = +100.00 bps.

</details>
