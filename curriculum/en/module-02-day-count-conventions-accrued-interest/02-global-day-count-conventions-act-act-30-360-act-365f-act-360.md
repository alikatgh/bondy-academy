# Global Day-Count Conventions: ACT/ACT, 30/360, ACT/365F & ACT/360

> **Module 02:** Day-Count Conventions & Accrued Interest · **Level:** Core Math · **Est. Reading:** 25 min · **Bondy Lab:** `[CALC]`

_Matching exact market conventions across US Treasuries, US Corps, Gilts, and Money Markets._

A day-count convention defines the contractual year-fraction α(t_1, t_2) used to accrue interest between two dates across bonds, interest-rate swaps, floating-rate notes, and repurchase agreements. While retail primers often dismiss day-count rules as minor back-office bookkeeping, institutional desks treat them as hard pricing inputs that directly alter invoice wires, swap basis spreads, and daily carry P&L. On a $100,000,000 balance-sheet ticket, switching between ACT/ACT, 30/360, ACT/365F, and ACT/360 over a single quarter routinely shifts accrued cash by $15,000 to $45,000. In structured asset swaps and cross-currency basis packages—where a fixed-rate corporate or sovereign bond is paired against a floating-rate derivative leg and funded in overnight repo—up to three distinct day-count conventions interact simultaneously, requiring exact fraction alignment to avoid hidden carry leakage.

Global fixed-income markets partition day-count conventions along strict jurisdictional and product boundaries. Sovereign bond markets including US Treasuries, German Bunds, French OATs, UK Gilts, and Australian Commonwealth Government Bonds accrue under ACT/ACT (ICMA), which measures actual elapsed calendar days relative to the actual days in the active coupon reference period—distinct from ACT/ACT (ISDA), which splits accrual across 365-day non-leap years and 366-day leap years. US corporate, municipal, and agency bonds predominantly follow 30/360 (NASD/ISDA Bond Basis), whereas Eurobonds frequently adopt 30E/360 (ICMA Eurobond Basis), differing subtly on day-31 adjustments. Japanese Government Bonds (JGBs), GBP SONIA swaps, and Canadian money markets mandate ACT/365F (Fixed), dividing actual days by 365 even during leap years. Conversely, USD SOFR, EUR €STR, global repo lines, and commercial paper accrue on ACT/360.

Each convention embeds distinct mathematical dynamics across the calendar year. Under ACT/ACT (ICMA) for a bond paying m coupons annually, α = Δt_act ÷ (m × D_ref), where D_ref is the actual day length of the current coupon cycle. Because semi-annual cycles range from 181 days (for example, January 15 to July 15 in a common year) to 184 days (May 15 to November 15), a bond's daily dollar accrual rate actually speeds up by roughly 1.66% during shorter winter half-years compared with longer summer half-years. Under 30/360 rules, months normalize to 30 days via α = [360 × (Y_2 − Y_1) + 30 × (M_2 − M_1) + (D_2* − D_1*)] ÷ 360: in 30/360 US, D_2 = 31 converts to 30 only when D_1 ≥ 30, whereas 30E/360 converts D_2 = 31 unconditionally to 30. Meanwhile, ACT/360 inflates annualized simple interest over a 365-day year by 365 ÷ 360 ≈ 1.01389.

Leap-year transitions regularly expose sloppy day-count implementations on live structuring desks, as demonstrated during the February 29, 2020 month-end settlement roll. Multi-currency credit desks running par-par asset swaps on USD corporate bonds (30/360 US) and Eurobonds (30E/360) hedged against swaps and funded via ACT/360 repo encountered sharp cashflow mismatches across February 28 and February 29. Under 30/360 US End-of-Month rules, February 29 in a leap year adjusts toward day 30 under specific maturity conditions, allowing February 28 to accrue two synthetic days into March 1, whereas ACT/360 repo lines charged strictly one actual day per overnight roll and ACT/365F yen collateral legs ignored the extra leap-year denominator entirely. Desks relying on simplified spreadsheet macros rather than ISDA-compliant schedule generators suffered systematic invoice reconciliation breaks and unhedged one-day funding drags across multi-billion-dollar inventory books.

Three practitioner traps require particular vigilance on institutional desks. First, when financing an ACT/ACT sovereign bond or 30/360 corporate bond at an apparently 'flat' carry spread in ACT/360 repo—say a 5.00% coupon bond financed at a 5.00% repo rate—the desk actually bleeds negative carry of roughly 6.9 to 8.3 basis points annualized because the ACT/360 funding denominator is smaller than 365 or 366. Second, newly issued bonds frequently feature 'odd' short or long first coupon stubs; under ACT/ACT (ICMA), dealers cannot simply use the irregular stub length as D_ref, and must instead project backward or forward to construct hypothetical 'quasi-coupon' periods. Third, 30/360 US End-of-Month (EOM) election flags on February-maturity corporates alter whether D_1 = 28 (or 29) shifts to 30, creating subtle one- or two-day invoice errors if omitted.

Inside Bondy's workstation, analysts eliminate cross-market accrual errors by routing multi-leg structures through the Global Day-Count Engine alongside the Bondy YAS Pricer. Selecting any ISIN automatically loads its prospectus convention—including 30/360 EOM flags, 30E/360 ISDA overrides, or ACT/ACT ICMA quasi-coupon stub schedules—while letting structurers toggle alternative conventions side by side to quantify basis dollar differences. Within Bondy YAS Pricer's carry-and-roll tab, repo financing quotes entered on ACT/360 are automatically converted to bond-equivalent yield terms so net carry and breakeven yield shifts reflect exact day-count scaling. Analysts then audit period-by-period cashflow schedules in the Ex-Dividend Calendar & Cashflow Inspector and export penny-verified principal and interest splits from Clean/Dirty Invoice Decomposition directly to middle-office settlement queues.

## Key Institutional Formula

```text
α_ACT/ACT(ICMA) = Δt_act ÷ (m × D_ref) | α_30/360 = [360×(Y_2 − Y_1) + 30×(M_2 − M_1) + (D_2* − D_1*)] ÷ 360 | α_ACT/365F = Δt_act ÷ 365 | α_ACT/360 = Δt_act ÷ 360
```

## Worked Desk Example

Desk Scenario: Compare accrued interest on $100,000,000 notional at a 5.00% annual rate from May 15, 2026 to Monday, August 31, 2026 (semi-annual coupon dates May 15 and November 15). 1. Actual Calendar Counts: Elapsed days Δt_act = 16 (May) + 30 (Jun) + 31 (Jul) + 31 (Aug) = 108 actual days; semi-annual reference period (May 15 to Nov 15, 2026) D_ref = 184 actual days. 2. Bond Accruals: Under ACT/ACT (ICMA), AI = $100,000,000 × 0.05 × [108 ÷ (2 × 184)] = $5,000,000 × (108 ÷ 368) = $1,467,391.30; under 30/360 US (since D_1 = 15 < 30, D_2 = 31 stays 31), days = 30×(8 − 5) + (31 − 15) = 106, giving AI = $5,000,000 × (106 ÷ 360) = $1,472,222.22 (whereas 30E/360 caps D_2 at 30 for 105 days, yielding $1,458,333.33). 3. Fixed & Money-Market Accruals: Under ACT/365F, AI = $5,000,000 × (108 ÷ 365) = $1,479,452.05; under ACT/360 repo funding, interest = $5,000,000 × (108 ÷ 360) = $1,500,000.00. 4. Desk Takeaway: Financing a 5.00% US Treasury via 5.00% ACT/360 repo over these 108 days generates $1,467,391.30 in coupon accrual against $1,500,000.00 in repo interest—an immediate $32,608.70 negative carry loss purely from day-count mismatch.

## Did You Know?

In institutional money markets, a 5.00% ACT/360 quote charges 365 ÷ 360 times the stated annual rate over a common calendar year—an effective simple interest cost of 5.0694% (and 5.0833% in a 366-day leap year). European repo traders historically dubbed this 360-day denominator the 'banker's year' because it quietly added extra interest revenue without raising the headline quoted rate.

## Key Takeaways

- ACT/ACT (ICMA) scales elapsed actual days against the exact length of the active coupon period (181 to 184 days for semi-annual bonds), causing daily dollar accrual velocity to vary slightly between winter and summer cycles.
- 30/360 US (Bond Basis) and 30E/360 (Eurobond Basis) treat the 31st day of the month differently when D_1 < 30, producing one-day ($13,888.89 per $100M at 5%) invoice divergences on month-end settlements.
- ACT/360 money-market and repo rates accrue faster per calendar day than ACT/ACT, 30/360, or ACT/365F bonds, requiring traders to multiply ACT/360 rates by 365 ÷ 360 (or 366 ÷ 360) when computing true bond-equivalent carry.
- Odd short or long first coupon stubs under ACT/ACT (ICMA) require constructing synthetic quasi-coupon periods rather than plugging the irregular stub day count directly into the denominator.

## Mastery Check

**Q:** Which day-count convention is standard for US Investment-Grade Corporate Bonds?

- A. ACT/360
- B. ACT/365F
- C. 30/360
- D. ACT/ACT ISDA

<details><summary>Show Answer & Explanation</summary>

**Answer:** C — US corporate and municipal bonds overwhelmingly accrue interest on a 30/360 basis.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
