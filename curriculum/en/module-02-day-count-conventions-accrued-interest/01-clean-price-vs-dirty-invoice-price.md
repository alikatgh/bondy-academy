# Clean Price vs. Dirty (Invoice) Price

> **Module 02:** Day-Count Conventions & Accrued Interest · **Level:** Core Math · **Est. Reading:** 22 min · **Bondy Lab:** `[CALC]`

_Why buyers compensate sellers for earned coupon interest between coupon dates._

On an institutional rates or investment-grade credit trading desk, a bond effectively carries two distinct prices at any instant: the quoted 'clean' (flat) price displayed on Bloomberg YAS screens and electronic order books, and the 'dirty' (full or invoice) price actually wired upon trade settlement. Formally, the dirty price equals the total present value of all remaining contractual cashflows discounted to the settlement date, whereas the clean price strips out the deterministic accrued interest earned by the seller since the prior coupon payment. Market microstructure separates these two quantities because accrued interest climbs mechanically every calendar day even when interest rates and credit spreads remain stationary. Without clean quoting, trader run sheets and limit-order books would drift upward daily and drop abruptly on every coupon roll, obscuring genuine shifts in benchmark yields, curve slope, and issuer credit risk.

Legal entitlement to a bond's upcoming coupon transfers on the contractual settlement date rather than the trade execution date, making settlement conventions central to invoice pricing. Under modern market standards, US Treasuries, US corporate bonds, and UK Gilts typically settle T+1, whereas German Bunds, French OATs, and Japanese Government Bonds (JGBs) generally settle T+2. Because the issuer pays the full periodic coupon to whichever party holds registered title on the record date without splitting payments across interim holders, the buyer compensates the seller up front via accrued interest at settlement. Global markets compute that accrual under distinct conventions: US Treasuries and German Bunds apply ACT/ACT (ICMA), US corporates apply 30/360 (NASD/ISDA), UK Gilts apply ACT/ACT with a 7-business-day ex-dividend window, Australian Commonwealth Government Bonds apply ACT/ACT with a 7-calendar-day ex-dividend window, JGBs use ACT/365F, and repo markets use ACT/360.

Mathematically, holding yield-to-maturity constant at y for a par-rate bond, the dirty price traces a discontinuous 'sawtooth' trajectory across time while the clean price stays anchored near par. Let m denote coupon frequency, w denote the fractional period remaining until the next coupon payment (0 ≤ w ≤ 1), and CF_i denote the i-th remaining cashflow. Discounting cashflows from settlement yields P_dirty = ∑ [CF_i ÷ (1 + y ÷ m)^(w + i − 1)]. As settlement advances day by day toward the coupon date, w shrinks toward zero, compounding P_dirty upward at the periodic yield rate before plunging vertically by C ÷ m the moment coupon ownership detaches. Subtracting linear accrued interest AI = (C ÷ m) × (1 − w) removes the first-order accrual ramp, leaving only second-order pull-to-par and slight intra-period convexity curvature between simple linear accrual and exponential discounting.

The operational boundary between clean and dirty pricing moved to the center of Wall Street risk management on Monday, September 15, 2008, when Lehman Brothers Holdings Inc. filed for Chapter 11 bankruptcy protection. Up to Friday, September 12, Lehman's senior unsecured notes traded on standard US corporate conventions, requiring buyers to wire substantial 30/360 accrued interest atop distressed clean prices. Following SIFMA default guidelines upon the bankruptcy filing, secondary trading switched overnight to 'trading flat,' meaning accrued interest dropped immediately to zero and unpaid pre-petition coupon claims folded implicitly into a single all-in recovery quote near 14 to 18 cents on the dollar. Desks holding unsettled bilateral trades or financing Lehman paper in tri-party repo faced abrupt invoice discrepancies and collateral valuation shortfalls because margin engines calibrated to clean quotes had neglected how much collateral value sat inside vanished accrued interest.

Practitioners encounter several expensive traps when bridging clean screen quotes to live risk and funding sheets. First, true dollar interest-rate sensitivity (DV01) scales strictly with dirty market value rather than par or clean price: ΔP_dirty ≈ −D_mod × P_dirty × Δy. Five months into a semi-annual cycle on a high-coupon sovereign bond, dirty value can sit 2% to 4% above a discount clean price, causing naive clean-scaled hedges to systematically under-hedge Treasury futures or interest-rate swap overlays. Second, under Global Master Repurchase Agreement (GMRA) standards, repo lenders apply haircuts directly against dirty collateral value, so ignoring accrued cash distorts liquidity buffers across large coupon rolls. Third, when distressed high-yield credits breach payment grace periods and begin trading flat, automated pricing feeds occasionally double-count accrued interest unless traders explicitly toggle the security's accrual status flag to flat.

Inside Bondy's fixed-income workstation, institutional analysts manage clean-to-dirty translation across four integrated modules before executing or hedging a ticket. In the Bondy YAS Pricer, entering a clean quote in decimal or 32nds immediately solves for yield-to-maturity while displaying modified duration and DV01 scaled properly by dirty invoice value. Opening the Clean/Dirty Invoice Decomposition panel splits total wire proceeds into principal and exact accrued cash across custom settlement horizons such as T+1 cash versus T+3 forward settle. Analysts then cross-check accrual fractions inside the Global Day-Count Engine to match underlying bond accruals against ACT/360 repo financing costs. Finally, checking the Ex-Dividend Calendar & Cashflow Inspector flags upcoming record-date cutoffs or flat-trading restructurings so treasury operations wire verified invoice cash without settlement fails.

## Key Institutional Formula

```text
P_dirty = P_clean + AI | P_dirty = ∑ [CF_i ÷ (1 + y ÷ m)^(w + i − 1)] | Invoice Cash = (Notional ÷ 100) × (P_clean + AI) | DV01 = (P_dirty × D_mod) × 0.0001
```

## Worked Desk Example

Desk Scenario: An institutional rates desk buys $50,000,000 par of US Treasury 4.500% due November 15, 2033 at a clean quote of 98-16 (98.5000 per $100 par) for T+1 settlement on Wednesday, September 30, 2026 (coupons pay May 15 and November 15, ACT/ACT ICMA). 1. Day-Count Fraction: Exact calendar days elapsed from May 15, 2026 to September 30, 2026 = 16 (May) + 30 (Jun) + 31 (Jul) + 31 (Aug) + 30 (Sep) = 138 days; exact reference period from May 15, 2026 to November 15, 2026 = 138 + 31 (Oct) + 15 (Nov) = 184 days, giving fraction 138 ÷ 184 = 0.750000. 2. Accrued Interest: Semi-annual coupon = 4.500 ÷ 2 = $2.2500 per $100 par; AI = $2.2500 × 0.750000 = $1.6875 per $100 par, or ($50,000,000 ÷ 100) × $1.6875 = $843,750.00. 3. Dirty Price & Wire Cash: P_dirty = 98.5000 + 1.6875 = 100.1875 per $100 par; Clean Principal = $49,250,000.00, plus Accrued Interest = $843,750.00, equals Total Settlement Invoice Cash = $50,093,750.00. 4. Desk Takeaway: Even though the note trades at a 1.50-point clean discount, the desk must fund $50,093,750.00 (above par) in overnight repo and size its DV01 hedge off 100.1875 rather than 98.5000, adding 1.71% more dollar duration hedge.

## Did You Know?

US Treasury notes and bonds still quote clean prices in 32nds of a percent (with '+' denoting a half-32nd, or 1/64th), a convention inherited from colonial-era Spanish silver pieces of eight that were physically divisible into eighths, quarters, and thirty-seconds. Despite fractional screen quotes, every Fedwire settlement invoice converts clean principal and ACT/ACT accrued interest into decimal dollars rounded to the exact penny.

## Key Takeaways

- Clean prices isolate yield and credit-spread movements on trading screens, whereas dirty (invoice) prices govern actual cash wired on the contractual settlement date.
- Holding yield constant, a bond's dirty price climbs along a sawtooth accrual ramp between coupon dates and drops by the periodic coupon amount when coupon entitlement detaches.
- True dollar risk (DV01) and GMRA repo collateral haircuts scale off dirty market value rather than clean price or par notional, requiring hedge ratios to expand as accrued interest builds.
- Defaulted or restructured bonds typically switch by market convention to trading 'flat,' collapsing accrued interest to zero and folding unpaid coupon claims into a single clean price.

## Mastery Check

**Q:** Why do bond markets quote Clean Price instead of Dirty Price?

- A. To hide coupon rates from retail investors
- B. To prevent artificial sawtooth price drops on coupon dates
- C. Because accrued interest is tax-exempt
- D. To match equity ex-dividend quoting

<details><summary>Show Answer & Explanation</summary>

**Answer:** B — Quoting clean price isolates true yield/spread price movement from deterministic daily coupon accrual.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
