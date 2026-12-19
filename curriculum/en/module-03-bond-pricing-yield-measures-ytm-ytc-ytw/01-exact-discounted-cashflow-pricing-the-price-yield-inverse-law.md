# Exact Discounted Cashflow Pricing & The Price-Yield Inverse Law

> **Module 03:** Bond Pricing & Yield Measures (YTM, YTC, YTW) · **Level:** Core Math · **Est. Reading:** 24 min · **Bondy Lab:** `[CALC]`

_Discounting every scheduled coupon and principal flow at periodic yield y/f._

Institutional fixed-income valuation rests on a single arbitrage-enforced principle: the fair value of an option-free bond equals the sum of its promised future cashflows discounted to settlement at appropriate market rates. On a live sovereign or investment-grade credit desk, traders quote securities in clean price (flat price) while actual wire settlement occurs at dirty price (full or invoice price), defined as clean price plus accrued interest. Separating accrued coupon accumulation from clean principal quotation prevents artificial daily sawtooth upward drift and sharp ex-coupon price drops on market screens, isolating pure interest-rate and credit-spread repricing. Microstructure conventions vary sharply across asset classes: interdealer US Treasury screens quote clean prices in 32nds of a point—with '+' denoting a half-32nd (1/64th) and quarters or eighths of a 32nd on short-dated benchmarks—whereas German Bunds, UK Gilts, and corporate bonds trade in decimal hundredths or thousandths of par.

Translating clean market quotes into exact wire settlement invoices requires strict adherence to legal day-count and compounding conventions embedded in each bond indenture. Under street convention, cashflows are discounted across fractional coupon periods using exponent w + k − 1, where w represents remaining days until the next coupon divided by total days in the current coupon period. Sovereign markets including US Treasuries, German Bunds, French OATs, and UK Gilts accrue interest under ACT/ACT (ICMA), counting exact calendar days in both numerator and denominator. By contrast, US investment-grade and high-yield corporate bonds accrue on a 30/360 basis assuming thirty-day months, while Japanese Government Bonds (JGBs) traditionally quote ACT/365 (Fixed) simple yields alongside compound metrics. Furthermore, markets such as UK Gilts incorporate a seven-business-day ex-dividend window prior to coupon dates, during which buyers receive negative accrued interest because the upcoming coupon belongs legally to the seller.

Mathematically, the dirty price function P_dirty(y) = ∑ [CF_k ÷ (1 + y ÷ m)^(w + k − 1)] exhibits two structural properties governing fixed-income trading whenever cashflows CF_k are strictly positive. First, differentiating with respect to yield y gives ∂P_dirty ÷ ∂y < 0, establishing the strict price-yield inverse law: rising required yields compress present values across every cashflow node. Second, differentiating twice gives ∂²P_dirty ÷ ∂y² > 0, meaning the price-yield curve bows inward toward the origin with positive convexity, causing price gains for a given yield drop to exceed price losses for an equal yield rise. On exact coupon dates (w = 1, AI = 0), comparing annual coupon rate c against street yield y immediately classifies equilibrium valuation: c = y prices at par (100), c > y prices at a premium, and c < y prices at a discount, driving deterministic pull-to-par drift toward maturity.

The operational necessity of exact CUSIP-level discounted cashflow pricing versus fitted curve approximations became painfully clear during the March 9–18, 2020 US Treasury liquidity dislocation. As pandemic panic triggered a global dash for cash, the benchmark 10-year Treasury yield surged 72 bps in seven trading sessions from 0.54% to 1.26%, forcing leveraged relative-value funds to unwind massive cash-futures basis positions. Seasoned off-the-run 20-year and 30-year Treasuries dislocated by 40 to 60 ticks (1.25 to 1.875 full price points) below smooth cubic-spline discount curves because primary dealer balance sheets hit repo capacity and supplementary leverage ratio limits. Desks relying on interpolated par-curve proxies rather than exact security-level invoice cashflows, stub dates, and repo-adjusted carry mispriced bilateral block trades by hundreds of thousands of dollars per $100 million notional before Federal Reserve purchases restored cross-issue arbitrage.

Even experienced practitioners encounter pricing traps at final coupon stubs, bad-business-day boundaries, and distressed credit regimes. During a bond's final coupon period (N = 1), street convention switches from fractional exponential discounting (1 + y ÷ m)^w to money-market simple-interest discounting (1 + w × y ÷ m) so maturing bond yields align seamlessly with Treasury bill and commercial paper money-market benchmarks. Another subtle discrepancy arises between street yield—which assumes coupons arrive on nominal calendar dates—and true yield, which adjusts discounting exponents for weekend and holiday payment delays under Following or Modified Following business-day rules, shifting short-end valuations by 0.5 to 2.0 bps over long holiday weekends. Finally, in deeply distressed corporate credit trading near 25 to 40 cents on the dollar, constant-yield discounting loses economic validity because bankruptcy filings accelerate recovery claims immediately to par plus accrued pre-petition interest.

Inside Bondy's workstation, fixed-income analysts execute institutional valuation workflows directly through the Bondy YAS Pricer module. Upon entering a sovereign or corporate ISIN or CUSIP alongside a standard T+1 settlement date, the valuation engine parses the security master for ACT/ACT or 30/360 day-count conventions, calculates the exact fractional stub w, and decomposes total settlement invoice value into clean price and accrued interest down to six decimal places. Desk strategists routinely toggle between Street Yield and True Yield modes to quantify weekend bad-day payment drag on large front-end blocks, then route exact dirty invoice proceeds directly into the Repo & Carry Horizon Analyzer to lock in breakeven overnight financing rates and forward drop prices across multi-week holding horizons.

## Key Institutional Formula

```text
P_dirty = ∑_{k=1}^N [CF_k ÷ (1 + y ÷ m)^(w + k − 1)] | P_clean = P_dirty − AI, where AI = (C ÷ m) × (Days_accrued ÷ Days_period)
```

## Worked Desk Example

Desk Scenario: Pricing $50,000,000 notional of a 4.500% semi-annual US Treasury Note maturing 15-Nov-2029, settling Tuesday 17-Feb-2026 at a street YTM of 4.100% (ACT/ACT ICMA, m = 2). 1. Day-Count & Stub Fraction: Current coupon window 15-Nov-2025 to 15-May-2026 spans 181 calendar days; accrued days = 94, remaining days = 87, giving w = 87 ÷ 181 = 0.48066298 and N = 8 remaining coupons of 2.2500 (final flow 102.2500). 2. Dirty DCF Valuation: Discounting all 8 flows at 1 + y ÷ 2 = 1.0205^(w + k − 1) produces P_dirty = 102.536881 per 100 par. 3. Accrued & Clean Decomposition: AI = 2.2500 × (94 ÷ 181) = 1.168508, yielding P_clean = 102.536881 − 1.168508 = 101.368372 (approximately 101-11+ in 32nds). 4. Desk Takeaway: Screen quotation reflects $50,684,186.23 clean principal, while Fedwire settlement requires wiring $51,268,440.37 total invoice cash including $584,254.14 accrued interest.

## Did You Know?

US Treasury clean prices still trade in base-32 fractions inherited from colonial Spanish milled dollars ('pieces of eight'), where '101-16+' denotes 101 plus 16.5/32nds, or 101.515625 per 100 par. In UK Gilts settling inside their seven-business-day ex-dividend window, accrued interest turns mathematically negative, making the wired dirty invoice price strictly lower than the quoted screen clean price.

## Key Takeaways

- Bonds quote in clean price to strip out daily coupon accrual drift, while cash settlement executes at dirty invoice value (P_dirty = P_clean + AI).
- Option-free fixed-rate bonds obey strict inverse monotonicity (∂P/∂y < 0) and positive curvature (∂²P/∂y² > 0) across positive yields.
- Day-count mismatches between ACT/ACT sovereigns and 30/360 corporates materially alter accrued cash and stub discount exponents.
- Final-period bonds switch from exponential street discounting to simple-interest discounting to prevent money-market arbitrage.

## Mastery Check

**Q:** A 4.00% coupon bond trades at a clean price of 95.50% of par. What must be true of its YTM?

- A. YTM < 4.00%
- B. YTM = 4.00%
- C. YTM > 4.00%
- D. Cannot be determined

<details><summary>Show Answer & Explanation</summary>

**Answer:** C — A discount bond (price < 100) delivers capital appreciation to par at maturity in addition to its 4% coupon, so YTM > 4.00%.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
