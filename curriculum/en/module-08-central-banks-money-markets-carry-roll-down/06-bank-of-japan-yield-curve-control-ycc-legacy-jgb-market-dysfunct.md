# Bank of Japan Yield Curve Control (YCC) Legacy, JGB Market Dysfunction & Cross-Currency Yen Carry Dynamics

**Module 08:** Central Banks, Money Markets & Carry / Roll-Down  
**Level:** Portfolio · **Estimated Time:** 22 min · **Interactive Lab:** [Bondy `GC`](https://bondy.aulenor.com/app/)

> Evaluate post-YCC JGB term-structure normalization, BoJ ownership concentration and CTD futures squeezes, FX-hedged foreign bond economics for Japanese lifers, and USDJPY cross-currency basis swaps.

---

Eight years of Bank of Japan Yield Curve Control (YCC)—from September 2016 until its formal dismantling in March 2024 alongside the exit from negative interest rates—left an unprecedented structural footprint across Japanese Government Bonds (JGBs). Defending hard caps on 10-year JGB yields via unlimited fixed-rate purchase operations (sashine-ope) alongside scheduled Rinban buying left the BoJ holding roughly half of the entire outstanding JGB market and over 70% of specific benchmark 10-year issues. Even as the BoJ raises the uncollateralized overnight call rate (TONA) and tapers monthly JGB purchases, legacy stock effects continue to shape free-float liquidity.

During late-stage YCC defense, acute market dysfunction manifested as pronounced kinks between the pinned 10-year benchmark issue, freely trading 8-to-9-year off-the-run JGBs (the cheapest-to-deliver basket into 10-year Osaka JGB futures), and 10-year TONA overnight indexed swaps. Speculative macro shorts sold JGB futures and paid 10-year JPY OIS, widening the swap spread and forcing dealers short CTD cash bonds into the BoJ's Securities Lending Facility (SLF), where punitive lending fee hikes and minimum-fee tightening engineered painful repo specialness squeezes. Post-YCC normalization has gradually compressed the cash-to-TONA basis while shifting term-premium discovery outward into 20-year, 30-year, and 40-year super-long sectors.

Super-long JGB pricing is anchored heavily by Japanese life insurers (lifers) and pension funds managing long-duration yen liabilities under Economic Value-Based Solvency Regulations (ESR). For decades, depressed domestic yields pushed Japanese lifers into FX-hedged U.S. Treasuries, agency MBS, and European sovereigns by rolling 3-month FX swaps or cross-currency basis swaps. Under Covered Interest Parity (CIP), however, rolling a short-dated USD hedge extracts the full 3-month USD–JPY interest rate differential plus the USDJPY cross-currency basis premium, meaning an inverted or flat U.S. yield curve turns FX-hedged 10-year Treasuries deeply negative against unhedged domestic JGBs.

The USDJPY cross-currency basis (α < 0, quoted on the JPY leg against flat USD SOFR) measures the structural dollar funding premium beyond pure TONA-versus-SOFR rate differentials. Because Japanese mega-banks and insurers run structural dollar asset surpluses without direct retail USD deposit bases, their persistent demand to borrow USD via FX swaps pushes α negative, raising FX hedging costs for Japanese buyers of foreign bonds. Conversely, foreign USD-rich reserve managers and macro funds capture that exact distortion in reverse: swapping USD into JPY to buy 3-month JGB Treasury Discount Bills (T-DBs) often generates synthetic USD yields substantially above U.S. Treasury bills.

Unhedged yen carry trades—borrowing low-yielding JPY to fund higher-yielding USD, MXN, or global credit assets—exhibit extreme asymmetric tail dynamics because carry accumulates linearly in basis points while FX spot unwinds nonlinearly through Value-at-Risk deleveraging cascades. When narrowing Fed–BoJ rate differentials or hawkish BoJ shifts trigger initial JPY appreciation, leveraged accounts breach volatility stops simultaneously, liquidating risk assets and buying back funding yen. Portfolio managers must monitor IMM speculative JPY positioning, Japanese lifer FX hedge-ratio filings, and 30-year JGB yield thresholds that incentivize domestic capital repatriation.

## Key Institutional Formula

```text
F = S × [1 + (r_JPY + α) × (d / 360)] / [1 + r_USD × (d / 360)] ; y_Foreign_Hedged_JPY ≈ y_Foreign − [(r_Foreign − r_JPY) − α] ; y_JGB_Synth_USD ≈ y_JGB + (r_USD − r_JPY) − α
```

## Worked Desk Example

A Japanese life insurer allocates ¥45,450,000,000 at spot S = 151.50 JPY/USD (exact principal $300,000,000) into 10Y U.S. Treasuries yielding 4.20% (assuming flat clean bond price to isolate 90-day carry) and hedges currency risk via a 90-day (90 / 360 = 0.25) FX forward. Market rates are 3M USD SOFR r_USD = 4.00%, 3M JPY TONA r_JPY = 0.75%, and 3M USDJPY cross-currency basis α = −0.35% (−35 bps), giving an implied JPY swap rate of 0.75% − 0.35% = 0.40%. Step 1 (Exact 90-Day CIP Forward): F_90 = 151.50 × [1 + 0.0040 × 0.25] / [1 + 0.0400 × 0.25] = 151.50 × (1.0010 / 1.0100) = 150.00 × 1.0010 = 150.1500 JPY/USD (−1.3500 JPY forward points). Step 2 (Hedged UST Proceeds): Over 90 days, the $300,000,000 UST accrues $300,000,000 × 0.0420 × 0.25 = $3,150,000 of carry. Selling $303,150,000 forward at 150.1500 delivers ¥45,517,972,500, a net 90-day gain of ¥67,972,500 (0.5982% annualized ACT/360, vs 0.6000% linear approximation 4.20% − [(4.00% − 0.75%) − (−0.35%)]). Step 3 (Domestic JGB Repatriation Comparison): Holding an unhedged domestic 10Y JGB at 1.40% earns ¥45,450,000,000 × 0.0140 × 0.25 = ¥159,075,000 over 90 days, revealing a ¥91,102,500 quarterly carry deficit on FX-hedged USTs.

## Mastery Check

**Q:** A USD reserve manager executes a 90-day (ACT/360) cross-currency asset swap on $100,000,000 notional, swapping USD into JPY to purchase 3-month JGB Treasury Discount Bills yielding 0.65%. Three-month USD SOFR is 4.30%, 3-month JPY TONA is 0.70%, and the 3-month USDJPY cross-currency basis is −40 bps (−0.40% quoted on the JPY leg). Using standard linear cross-currency asset-swap decomposition, what is the synthetic USD yield and the exact 90-day excess dollar carry over a 3-month U.S. Treasury bill yielding 4.25%?

- **A.** Synthetic USD yield = 3.85%; excess 90-day carry = −$100,000
- **B.** Synthetic USD yield = 4.25%; excess 90-day carry = $0
- **C.** Synthetic USD yield = 4.65%; excess 90-day carry = +$100,000
- **D.** Synthetic USD yield = 4.70%; excess 90-day carry = +$112,500

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** Synthetic USD yield = 4.65%; excess 90-day carry = +$100,000

Lending USD and borrowing JPY via the FX swap earns the USD–JPY rate differential minus the negative JPY basis (meaning a USD lender captures the 40 bp dollar scarcity premium): y_JGB_Synth_USD = y_JGB + (r_USD − r_JPY) − α = 0.65% + (4.30% − 0.70%) − (−0.40%) = 0.65% + 3.60% + 0.40% = 4.65% (equivalently, USD SOFR 4.30% + JGB-to-TONA spread of −0.05% + 0.40% basis pickup = 4.65%). Against a 4.25% U.S. T-bill, the +0.40% (+40 bps) pickup generates $100,000,000 × 0.0040 × (90 / 360) = +$100,000 of excess 90-day carry.

</details>
