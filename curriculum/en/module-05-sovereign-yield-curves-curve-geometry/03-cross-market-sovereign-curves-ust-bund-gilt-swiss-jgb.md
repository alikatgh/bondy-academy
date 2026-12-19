# Cross-Market Sovereign Curves: UST, Bund, Gilt, Swiss & JGB

> **Module 05:** Sovereign Yield Curves & Curve Geometry · **Level:** Desk Quant · **Est. Reading:** 25 min · **Bondy Lab:** `[GC]`

_Comparing G5 benchmark curves and nominal vs. FX-hedged sovereign spreads._

Global fixed-income mandates benchmark sovereign duration across the five core government curves: US Treasuries (UST), German Bunds, UK Gilts, Swiss Confederation bonds (Eidgenossen), and Japanese Government Bonds (JGBs). Comparing raw nominal ten-year yields across these five sovereign markets—for instance, contrasting a 4.35% US Treasury note against a 1.05% JGB or a 0.65% Swiss Eidgenossen—is a classic analytical error because unhedged foreign exchange volatility typically dwarfs sovereign bond price volatility by three to five times. Institutional life insurers, commercial bank treasuries, reserve managers, and global macro pods therefore evaluate cross-border sovereigns on a currency-hedged or cross-currency asset-swapped basis. Once currency risk is neutralized, international yield differentials reflect relative domestic term premia, fiscal supply dynamics, pension Liability-Driven Investment (LDI) demand, and cross-currency dollar or euro funding scarcity rather than headline central bank policy rates.

Executing cross-market sovereign switches demands strict precision across divergent local market conventions and settlement protocols. US Treasuries and UK Conventional Gilts pay semi-annual coupons on an Actual/Actual ICMA basis with T+1 settlement (with USTs quoting in 32nds on interdealer screens and Gilts in decimal pounds per £100 par), whereas ten-year German Bunds, five-year Bobls, two-year Schatz notes, and Swiss Eidgenossen pay annual Actual/Actual ICMA coupons settling T+2. Japanese Government Bonds pay semi-annual coupons on an Actual/365 Fixed basis with T+2 domestic settlement; notably, Tokyo interdealer brokers traditionally quote JGBs using non-compounded simple yield rather than internationally comparable semi-annual compound yield. Portfolio managers neutralize currency exposure either by rolling 3-month FX forwards or by executing maturity-matched cross-currency basis swaps (XCCY) exchanging floating SOFR against ESTR, SONIA, SARON, or TONA plus a quoted basis spread.

Covered Interest Rate Parity dictates that hedging a foreign bond via rolling short-dated FX forwards adds the domestic-minus-foreign short-rate differential plus the cross-currency basis spread b_XCCY to the foreign bond's nominal yield: y_hedged ≈ y_for + (r_dom − r_for) + b_XCCY. Rearranging terms exposes one of global macro's most instructive pricing identities: y_hedged ≈ r_dom + (y_for − r_for) + b_XCCY. Rolling FX-hedged return equals the investor's own domestic short rate plus the foreign yield curve's term slope (y_for − r_for) adjusted for the XCCY basis! Consequently, a Tokyo or Zurich institution rolling 3-month FX hedges earns higher hedged yield from a low-yielding foreign market with a steep upward-sloping curve than from a high-yielding foreign market with an inverted curve, where paying elevated foreign short rates erodes the entire nominal yield advantage.

Recent sovereign history vividly illustrated both negative-yield collateral scarcity and cross-market policy shifts. In August 2019, safe-haven inflows and European monetary accommodation drove the entire Swiss Eidgenossen curve negative out to 50 years (10Y Swiss yields reached roughly −1.10% and 50Y traded near −0.25%) while 30-year German Bunds also yielded below zero, yet USD-based accounts buying negative-yielding Bunds hedged back into higher-rate dollars harvested positive FX-hedged carry! Conversely, across 2022–2024, two structural shocks reshaped global sovereigns: Autumn 2022 repo collateral scarcity squeezed 10-year Bund-EURIBOR swap spreads past +95 to +105 basis points, while the Bank of Japan dismantled Yield Curve Control—widening its 10Y JGB band from ±25 bps to ±50 bps in December 2022, relaxing the 1.00% cap in 2023, and exiting negative policy rates in March 2024—sparking massive Japanese insurer repatriation into domestic super-long JGBs.

Cross-market sovereign books face acute operational and liquidity traps when funding conditions tighten. First, hedging a 10-year foreign sovereign with rolling 3-month FX forwards introduces maturity-mismatch roll risk and cash liquidity strain: if the foreign currency rallies 10% rapidly, the bond posts unrealized FX gains while the maturing 3-month FX forward requires immediate cash variation settlement, forcing under-buffered funds to sell bonds into wide bid-offers. Second, leveraged sovereign duration can trigger margin spirals, exemplified by the September 2022 UK Gilt crisis when 30-year Gilt yields surged over 120 basis points in days, exhausting LDI pension repo collateral buffers prior to Bank of England intervention. Third, comparing off-par JGBs on Tokyo simple yield [C + (100−P)÷T] ÷ P against UST compound YTM introduces 5 to 25 basis points of optical distortion on long-dated discount or premium issues.

Inside Bondy's Sovereign Relative-Value Matrix, a global portfolio manager evaluates G5 duration opportunities on an exact apples-to-apples footing. First, the engine converts Tokyo JGB simple yields, annual-pay Bund and Swiss yields, and semi-annual UST and Gilt quotes onto a unified semi-annual Actual/Actual compound basis. Second, select the Investor Base Currency (USD, EUR, GBP, CHF, or JPY) to overlay live 3-month FX-forward carry alongside 5Y and 10Y SOFR, ESTR, SONIA, SARON, and TONA cross-currency basis curves. Third, inspect the Slope-Plus-Basis Decomposition chart to separate genuine foreign term-premium pickup from transient XCCY funding squeezes. Finally, run a +100 bps foreign short-rate shock and 10% FX spot jump to size cash variation-margin buffers before executing cross-market spreads across TY, RX, G, and JB futures.

## Key Institutional Formula

```text
y_hedged ≈ y_for + (r_dom − r_for) + b_XCCY = r_dom + (y_for − r_for) + b_XCCY | JGB Simple Yield = [C + (100 − P) ÷ T] ÷ P
```

## Worked Desk Example

Desk Scenario: On June 18, 2026, a Tokyo life insurer allocating ¥15,000,000,000 (~$100M equivalent) compares 10-year domestic JGBs (compound yield = 1.05%, 3M TONA OIS = 0.50%) against 3-month FX-hedged 10-year USTs (yield = 4.35%, 3M SOFR = 4.55%, 3M USD/JPY XCCY basis = −0.25%) and 10-year German Bunds (annual yield standardized to 2.75% BEY, 3M ESTR = 1.90%, 3M EUR/JPY XCCY basis = −0.12%). 1. FX-Hedged 10Y UST Yield in JPY: Applying y_hedged ≈ 4.35% + (0.50% − 4.55%) + (−0.25%) = +0.05%, because the −20 bps inverted US 3m10y slope and −25 bps USD funding basis erase 430 bps of headline UST yield, underperforming domestic 10Y JGBs by −100 bps. 2. FX-Hedged 10Y Bund Yield in JPY: Applying y_hedged ≈ 2.75% + (0.50% − 1.90%) + (−0.12%) = +1.23%, because Germany's +85 bps upward-sloping 3m10y curve preserves positive term carry above TONA. 3. Cross-Market Pickup Comparison: FX-hedged Bunds beat domestic 10Y JGBs by +18 bps (1.23% − 1.05%) and outperform FX-hedged USTs by +118 bps (1.23% − 0.05%). 4. Desk Takeaway: Rotating ¥15,000,000,000 out of rolling FX-hedged 10Y USTs into FX-hedged 10Y Bunds adds ¥177,000,000 in annualized carry while avoiding negative US curve carry.

## Did You Know?

Switzerland's nickname for federal government bonds, 'Eidgenossen' (Confederates), reflects a fiscal regime protected by a constitutional 'debt brake' enacted in 2003 that severely restricts structural federal deficits and keeps marketable sovereign debt remarkably scarce relative to domestic pension demand. During August 2019, this acute scarcity pushed the 50-year Swiss Confederation bond maturing in 2064 to a negative yield to maturity, meaning institutional buyers locked in a lower nominal CHF redemption sum over half a century than their upfront purchase price.

## Key Takeaways

- Rolling 3-month FX-hedged foreign sovereign yield equals the domestic short rate plus the foreign curve slope (y_for − r_for) plus the cross-currency basis.
- High nominal foreign yields fail to generate FX-hedged pickup when the foreign yield curve is deeply inverted and cross-currency funding basis is negative.
- USTs and Gilts pay semi-annually (T+1), Bunds and Swiss Eidgenossen pay annually (T+2), and JGBs require converting domestic Actual/365 simple yield into compound yield.
- Hedging long-duration foreign bonds with short-dated rolling FX forwards creates variation-margin cash-flow risk during sharp currency rallies and roll vulnerability if foreign policy rates rise.

## Mastery Check

**Q:** For a EUR-based investor buying a USD Treasury and hedging FX via 3M forwards, what is the primary determinant of annual FX hedge cost?

- A. 30-year equity volatility
- B. The short-term policy rate differential (SOFR − €STR) plus cross-currency basis
- C. The bond's coupon frequency
- D. The issuer's credit rating

<details><summary>Show Answer & Explanation</summary>

**Answer:** B — Covered interest parity ties FX forward points directly to the short-term rate differential plus cross-currency basis.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
