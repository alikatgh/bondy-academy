# Security Identifiers & Reference Data: ISIN, CUSIP, SEDOL, and OpenFIGI Conventions

**Module 01:** Bond Anatomy & Global Fixed-Income Markets  
**Level:** Foundations · **Estimated Time:** 18 min · **Interactive Lab:** [Bondy `SECF`](https://bondy.aulenor.com/app/)

> Deconstructs national and international fixed-income symbologies, Luhn Mod-10 check-digit verification for CUSIP and ISIN codes, Reg S versus 144A tranche separation, and OpenFIGI hierarchy mapping.

---

Institutional fixed-income execution, clearing, and risk systems depend on deterministic security symbology to link front-office pricing engines with back-office settlement rails. Three legacy national and cross-border standards dominate bond reference data: CUSIP (ANSI X9.6), a 9-character alphanumeric code governing North American securities; SEDOL, a 7-character UK and Irish exchange-level identifier utilizing a weighted Modulo-10 check digit that excludes vowels to prevent accidental words; and ISIN (ISO 6166), a 12-character global wrapper combining a 2-letter ISO 3166-1 alpha-2 country or XS ICSD prefix, a 9-character National Securities Identifying Number (NSIN), and a trailing Luhn check digit.

Within a 9-character CUSIP, characters 1 through 6 identify the legal issuer (the CUSIP-6 prefix), characters 7 and 8 identify the specific debt issue or maturity tranche, and character 9 is a Modulo-10 Double-Add-Double check digit. International Eurobonds deposited straight into Euroclear and Clearstream carry the supranational prefix XS followed by a 9-digit Common Code assigned jointly by the ICSDs and a 12th check digit. Importantly, dual-tranche institutional offerings split rule sets into distinct identifiers: a Rule 144A private placement tranche receives a distinct CUSIP/ISIN from its parallel Regulation S offshore tranche until any registered exchange offer consolidates fungibility.

Programmatic validation of CUSIP and ISIN feeds protects automated trading desks from fat-finger ticker corruption and malformed FIX messages. Both standards convert letters A through Z into integers 10 through 35 (ordinal alphabet position plus 9), though their weighting mechanics differ subtly. In ANSI X9.6 CUSIP verification, each of the first 8 character values (including two-digit letter values) is multiplied by 2 at even positions and 1 at odd positions from left to right, summing floor(p / 10) + (p mod 10) for each product p. In ISO 6166 ISIN verification, two-digit letter values expand first into a raw digit string before applying standard right-to-left Luhn doubling.

Fungible identifier standards such as ISIN and CUSIP identify a transferable legal claim for settlement, yet they lack venue and pricing-source granularity. A single EUR corporate ISIN trades simultaneously across Tradeweb, MarketAxess, Bloomberg MTF, Frankfurt, and bilateral OTC voice desks, potentially carrying distinct trading currencies or settlement conventions by venue. Conversely, corporate actions, debt exchanges, stripped principal/coupon Treasury STRIPS (which assign distinct generic coupon-strip versus principal-strip CUSIPs), and temporary Reg S 40-day distribution-compliance lockup codes can cause identifier lineage shifts that break naive historical time-series joins.

OpenFIGI (the Financial Instrument Global Identifier standard, OMG FIGI) resolves this structural ambiguity through a non-recycled, immutable 12-character alphanumeric identifier prefixed with BBG and protected by a modified Luhn check character. Rather than collapsing custody and execution into one key, OpenFIGI separates security metadata across three hierarchical levels where applicable: Share Class or Global level, Composite level (grouping venues within a country or market sector), and Venue/Pricing-Source level. Quant reference-data pipelines therefore key settlement and custodian reconciliations on ISIN/CUSIP while keying execution routing, liquidity analytics, and vendor tick databases on FIGI paired with Legal Entity Identifiers (LEIs).

## Key Institutional Formula

```text
Letter Map: v(L) = ord(L) − ord('A') + 10 (A=10 ... Z=35) | CUSIP Check Digit: S_CUSIP = Σ_{i=1..8} [ ⌊w_i / 10⌋ + (w_i mod 10) ] where w_i = v_i × (2 if i even else 1), d_9 = (10 − (S_CUSIP mod 10)) mod 10 | ISIN Check Digit: Expand 11-char base to digit sequence d_1..d_m; moving right-to-left (k=1..m from right), u_k = d_{m−k+1} × (2 if k odd else 1), S_ISIN = Σ_{k=1..m} [ ⌊u_k / 10⌋ + (u_k mod 10) ], d_12 = (10 − (S_ISIN mod 10)) mod 10
```

## Worked Desk Example

Desk Scenario: Validate both the 9th CUSIP check digit and the 12th ISIN check digit for the US Treasury 4.000% 15-Nov-2052 30-year bond given its 8-character CUSIP base '912810TL' and country prefix 'US'.
1. Letter Conversion: T = 20 + 9 = 29; L = 12 + 9 = 21; U = 21 + 9 = 30; S = 19 + 9 = 28.
2. CUSIP Check Digit (positions 1..8 of '912810TL', doubling even positions 2, 4, 6, 8):
   i=1 ('9', odd): w=9 -> 0+9 = 9
   i=2 ('1', even): w=2 -> 0+2 = 2
   i=3 ('2', odd): w=2 -> 0+2 = 2
   i=4 ('8', even): w=16 -> 1+6 = 7
   i=5 ('1', odd): w=1 -> 0+1 = 1
   i=6 ('0', even): w=0 -> 0+0 = 0
   i=7 ('T'=29, odd): w=29 -> 2+9 = 11
   i=8 ('L'=21, even): w=42 -> 4+2 = 6
   S_CUSIP = 9 + 2 + 2 + 7 + 1 + 0 + 11 + 6 = 38 -> d_9 = (10 − (38 mod 10)) mod 10 = 2. Full 9-character CUSIP = 912810TL2.
3. ISIN Check Digit for 11-character base 'US912810TL2':
   Expand letters into a 15-digit string: U(30) S(28) 9 1 2 8 1 0 T(29) L(21) 2 -> '3 0 2 8 9 1 2 8 1 0 2 9 2 1 2'.
   Because length m = 15 is odd, doubling from right-to-left doubles every odd left-to-right index (1, 3, 5, 7, 9, 11, 13, 15):
   Doubled odd digits: 3×2=6, 2×2=4, 9×2=18->9, 2×2=4, 1×2=2, 2×2=4, 2×2=4, 2×2=4 (subtotal = 37).
   Undoubled even digits: 0 + 8 + 1 + 8 + 0 + 9 + 1 = 27.
   S_ISIN = 37 + 27 = 64 -> d_12 = (10 − (64 mod 10)) mod 10 = 6. Validated ISIN = US912810TL26.

## Mastery Check

**Q:** Using the ISO 6166 Luhn Modulo-10 algorithm, what is the valid 12th check digit for the German sovereign Bund carrying the 11-character ISIN base 'DE000110258'?

- **A.** 0 (DE0001102580)
- **B.** 2 (DE0001102582)
- **C.** 6 (DE0001102586)
- **D.** 8 (DE0001102588)

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** 0 (DE0001102580)

Convert D = 13 and E = 14 to expand 'DE000110258' into the 13-digit string '1 3 1 4 0 0 0 1 1 0 2 5 8'. Moving right-to-left and doubling the rightmost digit first (positions 13, 11, 9, 7, 5, 3, 1 from the left): 8×2=16 (1+6=7), 2×2=4, 1×2=2, 0×2=0, 0×2=0, 1×2=2, 1×2=2 (doubled sum = 17). Summing the remaining undoubled digits (positions 12, 10, 8, 6, 4, 2): 5 + 0 + 1 + 0 + 4 + 3 = 13. Total Luhn sum S = 17 + 13 = 30, yielding check digit (10 − (30 mod 10)) mod 10 = 0, or DE0001102580.

</details>
