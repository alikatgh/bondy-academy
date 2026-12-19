# Cross-Market Sovereign Curves: UST, Bund, Gilt, Swiss & JGB

**Module 05:** Sovereign Yield Curves & Curve Geometry  
**Level:** Desk Quant · **Estimated Time:** 7 min · **Interactive Lab:** [Bondy `GC`](https://bondy.aulenor.com/app/)

> Comparing G5 benchmark curves and nominal vs. FX-hedged sovereign spreads.

---

Global fixed-income managers track five anchor sovereign curves: US Treasuries (USD), German Bunds (EUR), UK Gilts (GBP), Swiss Confederations (CHF), and Japanese Government Bonds (JPY).

A 185 bp nominal yield pickup of US 10Y (4.46%) over German 10Y Bund (2.61%) is NOT free return for a EUR-based investor: hedging USD back to EUR via 3-month FX forwards costs roughly the short-term interest-rate differential (SOFR − €STR) plus cross-currency basis.

When short-rate differentials compress faster than 10Y spreads, FX-hedged foreign sovereigns can yield dramatically more than domestic bonds.

## Key Institutional Formula

```text
FX-Hedged Yield ≈ Foreign Bond YTM − (Foreign 3M Rate − Domestic 3M Rate) ± XCCY Basis
```

## Worked Desk Example

USD 10Y at 4.46%, SOFR 4.35%, €STR 2.90% (hedge cost ~145 bps): EUR-hedged UST 10Y ≈ 4.46% − 1.45% = 3.01% vs. German 10Y Bund at 2.61% (+40 bp hedged pickup!).

## Mastery Check

**Q:** For a EUR-based investor buying a USD Treasury and hedging FX via 3M forwards, what is the primary determinant of annual FX hedge cost?

- **A.** 30-year equity volatility
- **B.** The short-term policy rate differential (SOFR − €STR) plus cross-currency basis
- **C.** The bond's coupon frequency
- **D.** The issuer's credit rating

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** The short-term policy rate differential (SOFR − €STR) plus cross-currency basis

Covered interest parity ties FX forward points directly to the short-term rate differential plus cross-currency basis.

</details>
