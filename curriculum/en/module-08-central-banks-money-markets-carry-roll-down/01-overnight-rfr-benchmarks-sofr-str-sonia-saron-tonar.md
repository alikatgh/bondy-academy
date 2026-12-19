# Overnight RFR Benchmarks: SOFR, €STR, SONIA, SARON & TONAR

> **Module 08:** Central Banks, Money Markets & Carry / Roll-Down · **Level:** Core Math · **Est. Reading:** 24 min · **Bondy Lab:** `[GTMM]`

_How post-LIBOR Risk-Free Rates anchor global yield curves and repo funding._

Overnight Risk-Free Rate (RFR) benchmarks form the discounting and floating-rate accrual spine of modern global fixed-income markets, having replaced survey-based Interbank Offered Rates (IBORs) following the 2021–2023 LIBOR cessation. Unlike legacy forward-looking term LIBOR fixings—which relied on panel-bank expert judgment over sparse wholesale unsecured term loans and mixed pure policy expectations with fluctuating bank credit-default and term-liquidity premia—overnight RFRs anchor directly on deep, auditable daily wholesale money-market transactions. On a live Short-Term Interest Rate (STIR) and Overnight Index Swap (OIS) trading desk, understanding the market microstructure behind each currency's RFR is essential because central clearinghouses such as LCH and CME calculate Price Alignment Interest (PAI) and collateralized Credit Support Annex (CSA) discounting off these exact overnight indices, meaning any structural basis shift directly reprices trillions in derivatives.

Although often grouped under a single 'risk-free' umbrella, the five major G10 benchmarks split sharply across collateralization, counterparty scope, and day-count conventions. In the United States and Switzerland, the benchmarks are secured repo rates: SOFR is published at 8:00 a.m. ET by the New York Fed as a transaction-weighted median across roughly $1.5 trillion to $2.0 trillion of tri-party Treasury repo, FICC GCF, and FICC-cleared bilateral DVP repo on an ACT/360 basis, whereas SARON is administered by SIX off Swiss franc interbank repo backed by SNB-eligible collateral (ACT/360). Conversely, the Eurozone's €STR (ACT/360), the United Kingdom's SONIA (ACT/365F), and Japan's TONAR (ACT/365F) measure wholesale unsecured overnight borrowing, with €STR and SONIA capturing bank deposit funding from non-bank financial counterparties such as money-market funds alongside interbank trades, and standard cash FRNs accruing via daily compounding in arrears with a 5-business-day observation shift or lookback.

Mathematically, because overnight fixings are only observed day by day rather than locked in advance for three or six months, OIS floating legs and RFR notes synthesize term coupons by geometrically compounding daily rates over the accrual window of d_0 calendar days: R_comp = [ ∏(i=1..d_b) (1 + (r_i × n_i) ÷ D_cc) − 1 ] × (D_cc ÷ d_0), where r_i is business day i's overnight fixing, n_i is the calendar-day weight (typically 1 on Monday–Thursday and 3 across standard weekends), and D_cc is the currency day-count denominator (360 or 365). Under an observation shift, the weight n_i follows the backward-shifted observation calendar, whereas under a pure lookback without observation shift, n_i remains tied to the unshifted interest period, creating subtle convexity divergences over long holiday weekends. Under the risk-neutral money-market measure, discounting expected compounded accrual yields the OIS zero-coupon bond identity P_OIS(0, T), against which par OIS fixed rates clear.

The operational distinction between secured repo and unsecured policy rates became unmistakable during the September 16–17, 2019 US repo market dislocation. On Monday, September 16, roughly $100 billion in corporate quarterly tax payments drained commercial bank reserves into the Treasury General Account simultaneously with $78 billion of net Treasury coupon settlements, colliding with post-QT reserve scarcity and GSIB intraday liquidity buffers. With primary dealers bloated with Treasury inventory and cash lenders pulling back, overnight general collateral repo seized up: on September 17, 2019, the official SOFR fixing surged +282 bps in a single session from 2.43% to 5.25%—with intraday bilateral DVP prints touching 9.00% to 10.00%—breaching the FOMC's 2.00%–2.25% target corridor even as unsecured EFFR rose only modestly to 2.30%, compelling the New York Fed desk to deploy emergency $75 billion overnight repo injections.

Practitioners routinely navigate subtle microstructure traps when trading and hedging RFR exposures across calendar turns and cross-market instruments. At quarter-ends and year-ends, GSIB regulatory balance-sheet scoring causes dealer banks to ration repo balance-sheet capacity; when Treasury supply is heavy, collateral abundance pushes SOFR sharply above EFFR and the Fed's Interest on Reserve Balances (IORB) up toward the Standing Repo Facility ceiling, whereas collateral scarcity in German Bunds historically dragged Euro repo and €STR downward on year-end turns. Furthermore, CME 1-Month SOFR futures settle to a simple arithmetic average rather than geometric compounding, introducing an arithmetic-versus-compounded convexity basis during steep or volatile rate regimes, while hedging a 5-day-lookback FRN with a standard LCH 2-day-payment-lag OIS leaves a 5-day stub fixing mismatch at coupon roll dates that desks neutralize using short-dated turn OIS overlays.

Inside Bondy's workstation, analysts monitor these cross-market dynamics in real time through the Bondy Global RFR Benchmark Board. The board streams T+1 official fixings for SOFR, €STR, SONIA, SARON, and TONAR directly against each central bank's policy corridor—such as the Fed's ON RRP floor, IORB, and SRF ceiling or the ECB's Deposit Facility Rate—while plotting SOFR's 1st, 25th, 75th, and 99th volume percentiles to flag emerging dealer balance-sheet stress days before quarter-end turns. Analysts then open the Compounded Accrual Calculator to toggle ACT/360 versus ACT/365F conventions and compare 5-business-day observation-shift versus lookback cash flows on custom holiday calendars, pushing calibrated multi-currency CSA OIS discount curves straight into Bondy's cross-currency basis and swap pricing Blotter.

## Key Institutional Formula

```text
R_comp = [ ∏(i=1..d_b) (1 + (r_i × n_i) ÷ D_cc) − 1 ] × (D_cc ÷ d_0) | Cash Accrual = Notional × [ ∏(i=1..d_b) (1 + (r_i × n_i) ÷ D_cc) − 1 ]
```

## Worked Desk Example

Desk Scenario: Settling a 5-calendar-day observation-shifted USD SOFR OIS floating stub on $500,000,000 notional spanning Thursday, May 28 to Tuesday, June 2, 2026 (d_0 = 5 calendar days across 3 business fixings over a month-end weekend, ACT/360). 1. Daily Compounding Factors: Thursday fixing r_1 = 4.32% (n_1 = 1) gives 1 + (0.0432 × 1 ÷ 360) = 1.0001200000; Friday weekend fixing r_2 = 4.32% (n_2 = 3) gives 1 + (0.0432 × 3 ÷ 360) = 1.0003600000; Monday month-turn fixing r_3 = 4.68% (n_3 = 1) gives 1 + (0.0468 × 1 ÷ 360) = 1.0001300000. 2. Cumulative Product & Annualized Coupon: Multiplying the three factors yields 1.00012 × 1.00036 × 1.00013 = 1.0006101056, so R_comp = 0.0006101056 × (360 ÷ 5) = 4.3928% (0.08 bp above the 4.3920% simple time-weighted average). 3. Exact Cash Settlement: Multiplying $500,000,000 by the unrounded accrual factor 0.0006101056056 produces $305,052.80 (versus $305,000.00 under arithmetic averaging, a +$52.80 compounding pickup). 4. Desk Takeaway: Daily compounding smooths a +36 bp single-day month-turn repo jump down to +7.28 bps over a 5-day stub (and roughly +0.40 bp across a 90-day quarterly OIS), insulating floating coupons from brief repo squeezes.

## Did You Know?

SONIA actually predates the post-LIBOR transition by more than two decades, having been introduced in March 1997 by the Wholesale Markets Brokers' Association before the Bank of England took over administration in 2016 and broadened its transaction capture in April 2018. Because SONIA and TONAR accrue on an ACT/365F basis whereas SOFR, €STR, and SARON use ACT/360, a quoted 4.0000% SONIA rate translates to 3.9452% on an ACT/360 money-market equivalent basis—a 5.48 bp optical day-count gap that routinely catches unadjusted cross-currency comparisons off guard.

## Key Takeaways

- SOFR (USD) and SARON (CHF) are secured repo benchmarks on an ACT/360 basis, whereas €STR (EUR, ACT/360), SONIA (GBP, ACT/365F), and TONAR (JPY, ACT/365F) track wholesale unsecured overnight funding.
- Term OIS and cash FRN coupons compound daily overnight fixings in arrears, using a 5-business-day observation shift or lookback plus a 2-day swap payment lag to ensure final cash flows are known ahead of settlement.
- Because secured RFRs respond directly to Treasury supply and dealer balance-sheet constraints, SOFR can spike above unsecured policy corridors during reserve drains or quarter-end turns without implying a central bank hike.
- Cross-instrument hedgers must explicitly account for arithmetic-versus-compounded basis in 1-Month SOFR futures and observation-window stub mismatches between cash FRNs and cleared LCH/CME OIS.

## Mastery Check

**Q:** What is the official USD overnight Risk-Free Rate backed by US Treasury repo transactions?

- A. SONIA
- B. €STR
- C. SOFR
- D. TONAR

<details><summary>Show Answer & Explanation</summary>

**Answer:** C — SOFR (Secured Overnight Financing Rate) is published daily by the NY Fed from Treasury repo transactions.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
