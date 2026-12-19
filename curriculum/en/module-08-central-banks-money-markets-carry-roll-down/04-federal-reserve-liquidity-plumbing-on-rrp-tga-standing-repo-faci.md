# Federal Reserve Liquidity Plumbing: ON RRP, TGA, Standing Repo Facility & Quantitative Tightening (QT) Reserves

**Module 08:** Central Banks, Money Markets & Carry / Roll-Down  
**Level:** Portfolio · **Estimated Time:** 20 min · **Interactive Lab:** [Bondy `GTMM`](https://bondy.aulenor.com/app/)

> Model commercial bank reserve dynamics across the Federal Reserve's H.4.1 balance sheet identity, linking SOMA runoff, TGA tax swings, ON RRP sterilization, and SRF ceiling operations.

---

Every dollar of Federal Reserve asset purchases or Quantitative Tightening (QT) runoff transmits into funding markets through the weekly H.4.1 consolidated balance sheet identity. On the asset side stand the System Open Market Account (SOMA) portfolio of Treasuries and agency MBS alongside liquidity facilities such as the Standing Repo Facility (SRF) and Discount Window. On the liability side sit physical Currency in Circulation, the Overnight Reverse Repo Facility (ON RRP), the U.S. Treasury General Account (TGA), foreign official repo pools, and commercial Bank Reserves. Because assets equal liabilities plus capital, bank reserves adjust residually whenever autonomous liabilities fluctuate.

Under the Fed's ample-reserves floor framework, two administered rates bracket the FOMC target range: Interest on Reserve Balances (IORB) paid strictly to depository institutions, and the lower ON RRP award rate open to eligible money market funds (MMFs), Government-Sponsored Enterprises (such as Federal Home Loan Banks), and primary dealers. Because FHLBs earn zero interest on Fed reserve balances and lack IORB eligibility, they lend overnight cash to domestic and foreign banks below IORB in the federal funds market, while MMFs enforce a firm sub-floor by diverting excess cash into the ON RRP whenever private tri-party repo rates soften toward the ON RRP rate.

During QT, SOMA redemptions shrink the total Fed balance sheet, yet bank reserves do not necessarily fall dollar-for-dollar. When the Treasury finances deficits smoothly via net Treasury bill issuance priced slightly above the ON RRP award rate, MMFs willingly rotate cash out of ON RRP and into T-bills or private dealer repo. On the Fed's liability ledger, a contraction in ON RRP acts as a reserve injection that sterilizes SOMA runoff. Once ON RRP approaches frictional depletion, however, ongoing QT drains commercial bank reserves one-for-one, pushing the banking system closer to its Lowest Comfortable Level of Reserves (LCLoR).

Fluctuations in the Treasury General Account create sharp intra-quarter reserve volatility even when SOMA runoff proceeds on autopilot. Corporate and individual quarterly tax dates, or heavy net coupon settlements, sweep private deposits out of the commercial banking system into the Treasury's account at the New York Fed, instantly draining bank reserves (ΔReserves = −ΔTGA). Conversely, debt-ceiling extraordinary measures that force the Treasury to spend down TGA cash inject vast waves of liquidity back into commercial bank reserves, temporarily loosening overnight repo funding and compressing SOFR-to-IORB spreads until T-bill rebuilding resumes.

To prevent reserve scarcity or dealer balance-sheet bottlenecks from igniting a September-2019-style repo spike, the Federal Reserve operates the Standing Repo Facility as an upper-bound rate ceiling. Eligible primary dealers and depository institutions can pledge Treasuries and agency securities at the SRF minimum bid rate (typically set at the top of the target range) in exchange for overnight reserve creation. Friction remains on regulatory reporting dates: GSIB window-dressing and Basel leverage constraints can widen bilateral general collateral (GC) spreads for non-SRF-eligible buy-side borrowers even while primary dealers arbitrage extreme spikes through tri-party clearing.

## Key Institutional Formula

```text
ΔReserves = ΔSOMA + ΔSRF − ΔCurrency − ΔON_RRP − ΔTGA − ΔOther ; Daily Repo Cost = Principal × r_repo × (Days / 360)
```

## Worked Desk Example

Over a corporate tax month during QT, commercial bank reserves start at $3,320.0 billion. SOMA Treasury and MBS holdings run off by $60.0 billion (ΔSOMA = −$60.0B). Tax receipts and net bill issuance lift the TGA from $710.0 billion to $895.0 billion (ΔTGA = +$185.0B). MMFs shift cash out of the Fed's ON RRP into higher-yielding bills, dropping ON RRP from $410.0 billion to $275.0 billion (ΔON_RRP = −$135.0B). Currency in circulation rises by $8.0 billion (ΔCurrency = +$8.0B), quarter-end pressure triggers $18.0 billion of Standing Repo Facility take-up (ΔSRF = +$18.0B), and other items are unchanged. Step 1 (Reserve Accounting): ΔReserves = (−$60.0B) + (+$18.0B) − (+$8.0B) − (−$135.0B) − (+$185.0B) = −$100.0 billion, leaving ending reserves at $3,220.0 billion. Step 2 (Dealer SRF Ceiling Arbitrage): With the target range at 4.25%–4.50% (ON RRP = 4.25%, IORB = 4.40%, SRF rate = 4.50%), bilateral GC Treasury repo spikes to 4.68% on quarter-end. A primary dealer financing $2,000,000,000 of Treasuries overnight (1 day, ACT/360) via the SRF pays $2,000,000,000 × 0.0450 × (1 / 360) = $250,000 instead of $2,000,000,000 × 0.0468 × (1 / 360) = $260,000 in bilateral GC, saving exactly $10,000.

## Mastery Check

**Q:** During a one-month debt-ceiling episode, the Federal Reserve executes $45.0 billion of QT SOMA runoff while the ON RRP facility remains completely depleted at $0.0 billion throughout the period. Simultaneously, the U.S. Treasury spends down the TGA from $820.0 billion to $745.0 billion, physical currency in circulation declines by $5.0 billion, SRF usage is $0.0 billion, and all other H.4.1 factors are unchanged. What is the exact net change in commercial bank reserves?

- **A.** −$45.0 billion
- **B.** −$115.0 billion
- **C.** +$25.0 billion
- **D.** +$35.0 billion

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **D.** +$35.0 billion

Apply the H.4.1 reserve change identity: ΔReserves = ΔSOMA + ΔSRF − ΔCurrency − ΔON_RRP − ΔTGA. Here, ΔSOMA = −$45.0B, ΔSRF = $0.0B, ΔCurrency = −$5.0B (currency returning to banks adds reserves), ΔON_RRP = $0.0B, and ΔTGA = $745.0B − $820.0B = −$75.0B (Treasury TGA spending credits commercial bank reserve accounts). Thus, ΔReserves = −$45.0B + $0.0B − (−$5.0B) − $0.0B − (−$75.0B) = −$45.0B + $5.0B + $75.0B = +$35.0 billion.

</details>
