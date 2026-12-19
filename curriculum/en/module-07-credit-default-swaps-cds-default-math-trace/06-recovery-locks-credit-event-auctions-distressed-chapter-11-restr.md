# Recovery Locks, Credit Event Auctions & Distressed Chapter 11 Restructuring Waterfalls

**Module 07:** Credit Default Swaps (CDS), Default Math & TRACE  
**Level:** Portfolio · **Estimated Time:** 21 min · **Interactive Lab:** [Bondy `RES`](https://bondy.aulenor.com/app/)

> Navigate Chapter 11 §506(a) deficiency claim waterfalls, ISDA two-stage Credit Event Auction mechanics, Cheapest-to-Deliver bond biases, and recovery lock hedging.

---

When an issuer files for Chapter 11 bankruptcy or misses a grace-period coupon payment, the regional ISDA Credit Derivatives Determinations Committee (DC) convenes to rule on whether a Bankruptcy, Failure to Pay, or Restructuring Credit Event has occurred. Because outstanding CDS notional frequently exceeds the physical par amount of deliverable bonds—a condition historically prone to severe short squeezes under physical settlement—ISDA hardwired cash settlement via a two-stage Credit Event Auction administered by Creditex and Markit. Protection buyers receive par minus the auction final price (100% − P_auction), while participants desiring physical bond transfer submit matched Physical Settlement Requests.

Stage 1 of the ISDA auction gathers dealer two-way inside markets (subject to tight maximum bid-ask caps) alongside customer and dealer Physical Settlement Requests to establish an Initial Market Midpoint (IMM) and the net Open Interest (OI) of physical bonds to buy or sell. If net Open Interest is zero, the IMM immediately becomes the auction final price. Otherwise, Stage 2 opens a Dutch limit-order auction to clear the imbalance: when protection buyers submit excess physical delivery requests, net OI is to sell bonds, frequently pushing the clearing price up to a protective cap or slightly below fundamental secondary mid-levels.

Because protection buyers exercising physical delivery may tender any qualifying obligation meeting the deliverable seniority, currency, and maturity characteristics (such as Not Subordinated and Maximum Maturity of 30 years under Modified-Modified Restructuring), rational sellers deliver the Cheapest-to-Deliver (CTD) obligation. Long-duration low-coupon bonds, illiquid off-the-run notes, or structurally disadvantaged opco/holdco obligations meeting deliverable criteria typically trade several points below high-coupon benchmark notes or pre-petition bank loans with tighter covenants. Consequently, the ISDA auction final price systematically tracks the CTD bond rather than the average recovery across the reference tier.

Fundamental distressed valuation begins by estimating Reorganization Total Enterprise Value (TEV) and cascading distributable value down the Absolute Priority Rule waterfall. Super-priority Debtor-in-Possession (DIP) financing and administrative claims recover first in cash. Under U.S. Bankruptcy Code §506(a), an undersecured first-lien creditor's claim bifurcates into a secured claim equal to the encumbered collateral value and an unsecured deficiency claim for the shortfall. That deficiency claim ranks pari passu with senior unsecured bondholders in claiming unencumbered estate assets, diluting unsecured bond recoveries well below naive collateral-subtraction estimates.

Distressed desks isolate recovery uncertainty from default-timing risk using Recovery Locks (recovery swaps). In a standard ISDA recovery lock, the recovery seller commits to deliver defaulted deliverable obligations in exchange for a fixed contractual recovery price R_lock (or cash-settles the difference R_lock − P_auction through the Credit Event Auction) if and only if a Credit Event triggers before maturity; if no Credit Event occurs, the contract expires with zero payment. Alternatively, desks synthesize implicit recovery trades prior to default by pairing standard upfront CDS protection against physical deliverable bonds at matched par notional.

## Key Institutional Formula

```text
r_unsecured = V_unencumbered / (C_unsecured + max(0, C_secured − V_collateral)) ; CDS Payout = N × (1 − P_auction) ; Recovery Lock Payoff (Seller) = N × (R_lock − P_auction)
```

## Worked Desk Example

A Chapter 11 debtor is valued at a Reorganization TEV of $850,000,000. Administrative and DIP priority claims total $50,000,000, leaving $800,000,000 of distributable estate value split between $520,000,000 of encumbered first-lien collateral and $280,000,000 of unencumbered assets. Pre-petition debt consists of a $600,000,000 First-Lien Term Loan and $720,000,000 of Senior Unsecured Notes. Step 1 (§506(a) Waterfall): The First-Lien Term Loan captures $520,000,000 of collateral and asserts an $80,000,000 unsecured deficiency claim ($600,000,000 − $520,000,000). Total general unsecured claims equal $80,000,000 + $720,000,000 = $800,000,000. Pro-rata unsecured recovery is $280,000,000 / $800,000,000 = 35.00% ($252,000,000 to Senior Notes; $28,000,000 deficiency recovery to First-Lien lenders for $548,000,000 total or 91.33% recovery). Step 2 (Auction & Derivatives Settlement): Due to CTD bias on long-dated low-coupon notes and net physical OI to sell, the ISDA Credit Event Auction clears at P_auction = 33.50%. On $30,000,000 notional of Senior Unsecured CDS, the protection buyer receives $30,000,000 × (1.0000 − 0.3350) = $19,950,000. A distressed fund that previously locked in selling recovery at R_lock = 42.00% on $30,000,000 notional realizes a cash-settled gain of $30,000,000 × (0.4200 − 0.3350) = $2,550,000.

## Mastery Check

**Q:** A bankrupt issuer has a $600,000,000 Total Enterprise Value, $20,000,000 of administrative priority claims, $400,000,000 of First-Lien Debt secured by collateral valued at $310,000,000, and $510,000,000 of Senior Unsecured Notes (with remaining estate value unencumbered and zero leakage to equity). If Cheapest-to-Deliver bond bias causes the ISDA Credit Event Auction to clear exactly 2.00 percentage points below the Senior Unsecured Notes' §506(a) waterfall recovery, what is the CDS cash payout on $25,000,000 protection notional?

- **A.** $14,250,000
- **B.** $13,750,000
- **C.** $11,762,500
- **D.** $10,750,000

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** $14,250,000

After $20,000,000 of administrative priority claims, distributable estate value is $580,000,000, comprising $310,000,000 of encumbered collateral and $270,000,000 of unencumbered assets. Under §506(a), the $400,000,000 First-Lien claim takes $310,000,000 of collateral and asserts a $90,000,000 unsecured deficiency claim, creating a total unsecured pool of $90,000,000 + $510,000,000 = $600,000,000. Fundamental unsecured recovery is $270,000,000 / $600,000,000 = 45.00%. Subtracting the 2.00 point CTD auction discount yields P_auction = 43.00%, so CDS payout = $25,000,000 × (1.00 − 0.43) = $14,250,000.

</details>
