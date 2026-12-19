# Primary Auctions, Wi Trading & Secondary Liquidity

**Module 01:** Bond Anatomy & Global Fixed-Income Markets  
**Level:** Foundations · **Estimated Time:** 7 min · **Interactive Lab:** [Bondy `RES`](https://bondy.aulenor.com/app/)

> Auction stops, tails, bid-to-cover ratios, and When-Issued (WI) benchmarks.

---

Sovereign debt offices (US Treasury, German Finanzagentur, UK DMO) sell new bonds via Dutch (single-price) or multiple-price auctions. Prior to auction, the bond trades 'When-Issued' (WI) on yield.

If the clearing high yield settles below the WI yield at the 1:00 PM ET deadline, the auction 'stopped through' (strong demand). If it clears above WI, the auction 'tailed' (weak demand). Indirect bidders largely proxy foreign central banks and real-money accounts.

On-the-run (most recently issued) sovereigns command the tightest bid-ask spreads and richest repo specialness, while off-the-run issues typically trade 2–8 bps cheaper in yield.

## Key Institutional Formula

```text
Tail / Stop-Through (bps) = (Clearing High Yield − WI Yield at Deadline) × 100
```

## Worked Desk Example

WI 10Y yield at deadline = 4.474%; auction clears at 4.462%. Stop-through = -1.2 bps with 72.1% indirect takedown — bullish signal for 10Y duration.

## Mastery Check

**Q:** If a 10Y Treasury auction clears 1.5 bps BELOW its When-Issued yield, how do desks describe it?

- **A.** A 1.5 bp tail
- **B.** A 1.5 bp stop-through
- **C.** Negative convexity
- **D.** An inverted roll

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** A 1.5 bp stop-through

Clearing at a lower yield (higher price) than WI is a 'stop-through', signaling strong buyer demand.

</details>
