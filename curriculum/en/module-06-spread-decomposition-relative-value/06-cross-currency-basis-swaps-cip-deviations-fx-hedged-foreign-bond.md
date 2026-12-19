# Cross-Currency Basis Swaps: CIP Deviations, FX-Hedged Foreign Bond Yields & USD Funding Premia

**Module 06:** Spread Decomposition & Relative Value  
**Level:** Portfolio · **Estimated Time:** 20 min · **Interactive Lab:** [Bondy `PORT`](https://bondy.aulenor.com/app/)

> Analyze post-GFC Covered Interest Parity (CIP) deviations, mark-to-market cross-currency basis swap principal exchanges, and directional yield-pickup asymmetry for USD versus foreign asset allocators.

---

Classical Covered Interest Parity (CIP) asserts that the FX forward premium F/S between two currencies should reflect strictly their risk-free money-market interest differential, preventing riskless round-trip arbitrage. Since 2008, however, regulatory balance-sheet constraints—including Basel III Leverage Ratio charges on FX swap notional, G-SIB surcharges, and segmented direct access to Federal Reserve dollar liquidity—have prevented dealer banks from warehousing unlimited synthetic FX funding. Consequently, persistent, non-zero CIP deviations exist across G10 currencies, priced explicitly via the Cross-Currency Basis (b), which measures the spread over (or below) the non-USD overnight benchmark required to swap foreign currency against flat USD SOFR.

An institutional mark-to-market Cross-Currency Basis Swap (XCCY) differs fundamentally from a single-currency interest rate swap because notional principals are physically exchanged at BOTH inception and maturity, and periodically reset. At t = 0, a counterparty borrowing USD delivers foreign principal (e.g., EUR or JPY) and receives USD principal at prevailing spot FX. Quarterly over the swap's life, that USD borrower pays flat USD SOFR and receives Foreign OIS + b (such as ESTR + b or TONA + b), while periodic mark-to-market resets adjust the USD notional to spot FX via cash transfers to prevent FX drift from inflating bilateral counterparty credit exposure.

In interbank convention, a negative cross-currency basis (b < 0, e.g., -45 bps on JPY TONA vs. USD SOFR) signals a global USD funding scarcity premium. Structurally, non-US institutional investors—such as Japanese life insurers and European pension funds holding vast domestic savings but lacking natural USD deposits—must borrow synthetic dollars via FX swaps and XCCY basis swaps to hedge large US corporate and Treasury bond portfolios. To induce counterparties to lend scarce USD balance sheet, those foreign hedgers must accept sub-benchmark interest on the domestic currency collateral they post (receiving TONA - 45 bps while paying full USD SOFR).

Crucially, the cross-currency basis affects cross-border fixed-income investors asymmetrically depending on which currency they naturally hold. Consider a USD-funded global bond portfolio buying a foreign sovereign bond (Bund or JGB) and hedging FX back to USD: at t = 0, the US investor lends USD and borrows EUR or JPY, meaning the US investor RECEIVES flat USD SOFR and PAYS (Foreign OIS + b). When b is negative (say -50 bps), paying ESTR - 50 bps reduces the US investor's foreign borrowing cost, ADDING +50 bps of synthetic pickup: y_USD^hedged ≈ y_for + (S_USD^OIS - S_for^OIS) - b.

Conversely, a foreign-currency investor (e.g., a Tokyo lifer) buying US Treasuries and hedging back into JPY must borrow USD and lend JPY at t = 0, paying flat USD SOFR and receiving TONA + b; when b = -45 bps, the negative basis subtracts directly from hedged yield: y_JPY^hedged ≈ y_UST - (S_USD^OIS - S_JPY^OIS) + b. In full multi-year execution, institutional desks eliminate curve-slope and coupon FX mismatch by structuring a three-swap Cross-Currency Asset Swap package: swapping the foreign bond's fixed coupons to local OIS, crossing via the XCCY basis swap into USD SOFR, and locking fixed USD OIS.

## Key Institutional Formula

```text
Short-Dated CIP with Basis: F_mkt = S · [1 + r_USD·(d/360)] / [1 + (r_for + b)·(d/DC_for)]  |  USD Investor Hedged Foreign Yield: y_USD^hedged ≈ y_for + (S_USD^OIS - S_for^OIS) - b  |  Foreign Investor Hedged UST Yield: y_for^hedged ≈ y_UST - (S_USD^OIS - S_for^OIS) + b
```

## Worked Desk Example

A US real-money portfolio allocates $108,000,000 for d = 360 days (ACT/360 = 1.0000 year fraction) into a 360-day German Bubill yielding y_Bund = 2.60%, compared against a 360-day US Treasury Bill yielding 4.50%. Spot EUR/USD is S = 1.0800 ($1.0800 per €1.00), 360-day USD SOFR OIS is r_USD = 4.55%, 360-day EUR ESTR OIS is r_EUR = 2.50%, and the 1Y EUR/USD cross-currency basis is b = -50.00 bps (-0.50%). Step 1 (Frictionless vs. Market FX Forward): Zero-basis CIP forward F_CIP = 1.0800 × (1.0455 / 1.0250) = 1.0800 × 1.020000 = 1.101600 (+216.00 pips). With b = -50.00 bps, r_EUR + b = 2.00%, so actual market forward F_mkt = 1.0800 × (1.0455 / 1.0200) = 1.0800 × 1.025000 = 1.107000 (+270.00 pips, an extra +54.00 pips for lending scarce USD). Step 2 (Exact Cash-Flow Settlement): At t = 0, convert $108,000,000 at spot 1.0800 into €100,000,000 to buy the Bubill, redeeming €100,000,000 × 1.0260 = €102,600,000 at day 360. Sell €102,600,000 forward at F_mkt = 1.107000 to lock in €102,600,000 × 1.107000 = $113,578,200 at maturity. Step 3 (Exact Hedged Yield & Pickup): Realized USD-hedged yield = ($113,578,200 / $108,000,000) - 1 = 5.1650% (516.50 bps). Against the 4.50% UST Bill ($108,000,000 × 1.0450 = $112,860,000), exact pickup is +66.50 bps, or +$718,200 extra riskless USD cash (vs. linear desk estimate 2.60% + (4.55% - 2.50%) - (-0.50%) = 5.1500%, where the extra +1.50 bps reflects hedging the 2.60% EUR interest accrual at the 2.50% forward premium).

## Mastery Check

**Q:** A Tokyo life insurer holds JPY cash and evaluates buying a 5-year US Treasury yielding 4.35% fully FX-hedged back into JPY via a 5-year cross-currency asset swap package. Given 5Y USD SOFR OIS = 4.10%, 5Y JPY TONA OIS = 0.85%, 5Y JPY/USD cross-currency basis b = -45.00 bps (quoted on TONA vs. flat USD SOFR), and a domestic 5-year cash JGB yield of 0.75%, what are the synthetic JPY-hedged UST yield and its pickup versus the 5Y JGB?

- **A.** 1.55% JPY-hedged yield (+80.00 bps pickup over 5Y JGB)
- **B.** 1.10% JPY-hedged yield (+35.00 bps pickup over 5Y JGB)
- **C.** 0.65% JPY-hedged yield (-10.00 bps pickup vs. 5Y JGB)
- **D.** 0.40% JPY-hedged yield (-35.00 bps pickup vs. 5Y JGB)

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** 0.65% JPY-hedged yield (-10.00 bps pickup vs. 5Y JGB)

Because the Tokyo insurer delivers JPY and borrows USD at t = 0 to fund the UST purchase, it pays the USD funding premium embedded in the negative basis: Leg 1 swaps the 4.35% UST against 4.10% 5Y USD OIS for USD SOFR + 25.00 bps; Leg 2 swaps USD SOFR via the XCCY basis swap into JPY TONA - 45.00 bps (netting TONA - 20.00 bps); Leg 3 swaps TONA into 0.85% fixed 5Y JPY OIS, producing a synthetic JPY-hedged yield of 0.85% - 0.20% = 0.65% (equivalently, 4.35% - (4.10% - 0.85%) + (-0.45%) = 0.65%). Relative to the domestic 5Y JGB at 0.75%, the hedged UST pick-up is 0.65% - 0.75% = -0.10% (-10.00 bps).

</details>
