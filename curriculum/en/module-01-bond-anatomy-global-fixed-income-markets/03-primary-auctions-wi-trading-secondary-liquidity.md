# Primary Auctions, Wi Trading & Secondary Liquidity

> **Module 01:** Bond Anatomy & Global Fixed-Income Markets · **Level:** Foundations · **Est. Reading:** 25 min · **Bondy Lab:** `[RES]`

_Auction stops, tails, bid-to-cover ratios, and When-Issued (WI) benchmarks._

Sovereign and corporate debt enters the institutional ecosystem through primary issuance before migrating into tiered secondary liquidity pools. For a rates trading desk, sovereign auctions are high-velocity macro risk events where tens of billions of dollars of duration must clear dealer and end-investor balance sheets within minutes. Between an auction's formal announcement and its issue date, the forthcoming security trades actively on a forward 'When-Issued' (WI) yield basis, enabling primary dealers to pre-distribute duration to pension funds, reserve managers, and relative-value hedge funds while establishing real-time price discovery. Once settled, the newly minted benchmark becomes the 'On-the-Run' (OTR) issue, concentrating order-book depth, tightest bid-ask spreads, and derivatives hedging flow while pushing prior issues into slower 'Off-the-Run' (OFTR) status.

Primary auction clearing rules differ sharply across major sovereign issuers, shaping bidding game theory. The US Treasury (across all marketable securities since November 1998), the Swiss Confederation, UK index-linked Gilts, and 40-year JGBs employ uniform-price (single-price or Dutch) auctions: non-competitive tenders are filled first to prioritize retail and small institutional access, and remaining supply is allocated from lowest yield upward until exhausted at a single 'stop-out' high yield paid by all winning bidders. Conversely, German Bund auctions (conducted via the Bund Issues Auction Group), conventional UK Gilts, and 2-year through 30-year nominal JGBs employ multiple-price (discriminatory) auctions where each winning bidder pays their own submitted price, introducing a 'winner's curse' penalty for aggressive bids. In corporate credit, IG and HY issuers bypass auctions entirely, utilizing syndicated bookbuilding that progresses from Initial Price Thoughts (IPT) through Guidance to final Launch spread.

At the exact auction cutoff (1:00 PM ET for standard US Treasury coupon auctions), desks evaluate demand strength through four quantitative indicators. First, the Auction Tail or Stop-Through equals Δy_auction = y_stop − y_WI(1:00 PM): a positive Δy_auction ('tail') signals weak demand requiring higher yield concessions to clear supply, whereas a negative Δy_auction ('stop-through') signals aggressive end-user sponsorship. Second, the Bid-to-Cover ratio divides total tendered par (competitive plus non-competitive) by accepted par. Third, investor allotment shares partition competitive fills across Indirect Bidders (foreign central banks and end clients routing through dealers), Direct Bidders (domestic asset managers bidding directly via TAAPS), and Primary Dealers—where an elevated dealer takedown indicates unsold inventory stuck on street balance sheets. Fourth, marginal bidders submitting exactly y_stop receive a deterministic pro-rata allocation percentage equal to residual supply at y_stop divided by total par bid at y_stop.

How violently a weak primary auction can reprice global fixed income was demonstrated on Thursday, November 9, 2023, during a $24 billion 30-year US Treasury bond auction held the same day a ransomware attack disrupted US Treasury clearing workflows at ICBC Financial Services. Going into the 1:00 PM ET deadline, the 30-year WI traded near 4.716%, but impaired liquidity and hesitant end-user sponsorship caused the auction to stop at 4.769%—producing an extraordinary 5.3-basis-point tail, one of the largest long-bond tails on modern record. Indirect bidder participation dropped sharply, forcing Primary Dealers to absorb 24.7% of the $24 billion supply, more than double their trailing twelve-month average takedown. Within minutes of the release tape, dealers scrambled to hedge unallocated long-end duration via Ultra-Bond futures and payers swaps, driving cash 30-year yields roughly 15 basis points higher intraday and widening swap spreads.

Navigating the transition from WI to OTR secondary trading exposes desks to two subtle microstructure traps: pro-rata stop-out squeezes and OTR repo specialness. When a dealer shorts WI ahead of an auction to hedge client corporate rate-locks and bids right at the stop-out yield expecting a complete cover, a 40% or 60% pro-rata fill leaves the desk unexpectedly naked short into a post-auction stop-through rally. Furthermore, because OTR Treasuries serve as the street's primary short-duration hedge, heavy short borrowing makes the OTR trade 'special' in repo—often financing 25 to 250 basis points below general collateral SOFR. This financing advantage explains the persistent OTR-versus-OFTR yield premium: an OTR note regularly trades 1.5 to 5.0 basis points lower in yield (richer in price) than an adjacent OFTR note with nearly identical duration, creating mean-reverting 'roll' convergence trades ahead of the next auction announcement.

Inside the Bondy workstation, primary issuance and secondary liquidity analytics converge across Curve Lab and the Bondy YAS Pricer. Ahead of an auction, analysts plot the live WI yield directly onto Curve Lab's spline-fitted OFTR par and zero curves to quantify the exact OTR liquidity richness (in tenths of a basis point) and implied repo specialness required to justify holding the benchmark over first-off-the-run alternatives. On the YAS Pricer's WI Roll ticket, traders simulate pro-rata fill scenarios across candidate bid yields and calculate net carry-and-roll between the outgoing OTR and incoming WI issue up to issue date. Once auction results print, feeding dealer takedown and tail metrics into the Portfolio Risk Ledger stress-tests secondary bid-ask widening and cash-futures basis exposure across off-the-run inventory.

## Key Institutional Formula

```text
Auction Tail (bps) = (y_stop − y_WI_close) × 100 | Pro-Rata Factor = (Supply_comp − ∑ Bids_<stop) ÷ Bids_at_stop
```

## Worked Desk Example

Desk Scenario: US Treasury auctions $42.0B of a new 10-Year Note ($1.2B non-competitive bids; $40.8B competitive supply; DV01 = $820 per $1M par). A rates desk shorted $100,000,000 WI earlier at 4.180%, observes 1:00 PM ET WI at 4.185%, and submits a $100,000,000 competitive cover bid at 4.175%. 1. Auction Clearing & Bid-to-Cover: Total tenders reach $98.7B (Bid-to-Cover = $98.7B ÷ $42.0B = 2.35x); competitive bids strictly below 4.175% total $37.8B, with $5.0B stacked right at 4.175%, causing a −1.0 bp stop-through (4.175% − 4.185%). 2. Pro-Rata Stop Allocation: Remaining competitive supply of $40.8B − $37.8B = $3.0B fills pro-rata at $3.0B ÷ $5.0B = 60.00%, allocating the desk $60,000,000 at 4.175% and leaving a $40,000,000 uncovered WI short. 3. Squeeze Cover P&L: The strong stop-through squeezes secondary OTR yields down to 4.150% where the desk covers its $40M residual short, generating P&L of [60 × $820 × (−0.5)] + [40 × $820 × (−3.0)] = −$24,600 + (−$98,400) = −$123,000. 4. Desk Takeaway: Partial pro-rata allocation added $82,000 of extra short-squeeze slippage beyond the −$41,000 loss expected under a full fill at 4.175%.

## Did You Know?

The US Treasury moved entirely to single-price Dutch auctions in November 1998 after economic studies—accelerated by the 1991 Salomon Brothers two-year note short-squeeze scandal—indicated that removing the multiple-price 'winner's curse' encouraged broader bidding and lowered long-run taxpayer borrowing costs. Primary Dealers remain contractually obligated to bid pro-rata at reasonable market prices in every Treasury auction to backstop sovereign funding.

## Key Takeaways

- Contrast uniform-price auctions (USTs, Swiss Confederations, 40Y JGBs) against multiple-price auctions (Bunds, conventional Gilts, 2Y–30Y JGBs) where aggressive bids pay a winner's curse.
- Read auction health instantaneously by pairing the Tail/Stop-Through (y_stop − y_WI) with Primary Dealer takedown percentage rather than Bid-to-Cover alone.
- Account for pro-rata partial allocations at the exact stop-out yield when using primary auction bids to cover large When-Issued short hedges.
- Price the On-the-Run versus Off-the-Run yield spread jointly with repo specialness, recognizing that cheaper OTR financing offsets lower headline cash yield.

## Mastery Check

**Q:** If a 10Y Treasury auction clears 1.5 bps BELOW its When-Issued yield, how do desks describe it?

- A. A 1.5 bp tail
- B. A 1.5 bp stop-through
- C. Negative convexity
- D. An inverted roll

<details><summary>Show Answer & Explanation</summary>

**Answer:** B — Clearing at a lower yield (higher price) than WI is a 'stop-through', signaling strong buyer demand.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
