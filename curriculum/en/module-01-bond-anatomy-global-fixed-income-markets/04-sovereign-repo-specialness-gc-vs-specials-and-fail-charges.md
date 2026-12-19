# Sovereign Repo Specialness, GC vs. Specials, and Fail Charges

**Module 01:** Bond Anatomy & Global Fixed-Income Markets  
**Level:** Desk Quant · **Estimated Time:** 20 min · **Interactive Lab:** [Bondy `GTMM`](https://bondy.aulenor.com/app/)

> Quantifies general collateral versus issue-specific repo financing spreads, CTD and short-squeeze drivers of specialness, and the TMPG fail-charge floor governing negative repo rates.

---

In institutional sovereign repo markets, transactions bifurcate into General Collateral (GC) and Specials. A GC repo represents a cash-driven financing trade in which the cash lender accepts any security from a predefined basket of homogeneous sovereign obligations, such as US Treasuries or German Bunds, within a specified maturity bucket. Because collateral substitution is permissible within the GC basket, the GC repo rate tracks overnight unsecured and central-bank policy benchmarks closely, typically trading within a few basis points of SOFR in USD or ESTR in EUR across bilateral and cleared tri-party venues.

Specials trading emerges when market participants demand a specific CUSIP or ISIN rather than generic basket collateral, transforming a cash-financing transaction into a security-driven borrowing trade. To induce holders of a scarce bond to lend that exact issue via reverse repo, cash lenders accept a below-market financing rate. Repo specialness is measured as the positive basis-point spread between the prevailing GC rate and the issue-specific special rate. Economic ownership of coupons and mark-to-market price exposure remains with the original collateral seller through manufactured payments and daily variation margin.

Structural specialness concentrates predominantly in on-the-run sovereign benchmarks and cheapest-to-deliver (CTD) bonds underlying liquid bond futures contracts. Primary dealers shorting an newly auctioned 10-year Treasury to hedge corporate underwritings or curve-steepener positions must source that exact CUSIP in the bilateral or FICC-cleared DVP repo market to make T+1 delivery. As cumulative short interest expands relative to Lendable Float—net of central-bank SOMA holdings and unlent custodial portfolios—specialness widens nonlinearly, frequently spiking around quarterly futures delivery cycles, reopened auction settlement dates, and balance-sheet reporting quarter-ends.

For a relative-value desk, expected repo specialness maps directly into cash-bond richness on the sovereign spline. An investor holding an on-the-run benchmark rather than a matched-duration off-the-run issue captures an incremental financing carry advantage by lending the scarce bond on special and reinvesting the cash proceeds at GC. In equilibrium before balance-sheet haircuts, the clean price premium of an on-the-run bond approximates the discounted present value of expected cumulative specialness up to the next benchmark auction roll, explaining why newly issued benchmarks trade several basis points lower in yield than surrounding off-the-run issues.

When collateral scarcity becomes acute, special repo rates can pierce zero and trade negative, meaning the cash lender pays interest simply to borrow the bond. The lower bound on special repo rates is anchored by the market's settlement fail penalty regime. Under Treasury Market Practices Group (TMPG) conventions for US Treasuries, a failing seller incurs a daily fail charge equal to max(0, 3.00% minus the Federal Funds target range lower bound) on settlement proceeds. Consequently, a short seller generally refuses to borrow collateral at a special repo rate deeper negative than the negative fail-charge threshold.

## Key Institutional Formula

```text
Specialness Spread s = r_GC − r_special | Repo Interest I = P_dirty × (1 − h) × r_repo × (d / 360) | Financing Advantage ΔI = P_invoice × (r_GC − r_special) × (d / 360) | TMPG Daily Fail Charge = P_settlement × max(0, 0.03 − r_FF_lower) × (1 / 360)
```

## Worked Desk Example

Desk Scenario: A Treasury RV desk finances $50,000,000 par of an on-the-run 10-year US Treasury trading at a dirty price of 99.50000 ($49,750,000.00 settlement invoice value, 0% FICC interdealer haircut) over a 7-day term repo on an Act/360 basis. Suppose 1-week Treasury GC trades at 5.30% while this specific CUSIP trades special at 1.80%.
1. Specialness Spread: s = 5.30% − 1.80% = 3.50% (350.0 bps).
2. GC Financing Cost: $49,750,000.00 × 0.0530 × (7 / 360) = $51,270.14.
3. Special Repo Financing Cost: $49,750,000.00 × 0.0180 × (7 / 360) = $17,412.50.
4. Net Dollar Specialness Capture: $51,270.14 − $17,412.50 = $33,857.64 (equivalently $49,750,000.00 × 0.0350 × 7 / 360).
5. TMPG Fail Floor Illustration: When the Fed Funds target lower bound is 5.25%, max(0, 3.00% − 5.25%) = 0.00%, placing the economic repo floor near 0.00%. Conversely, in a low-rate regime where the Fed Funds lower bound is 1.00%, the TMPG fail rate is max(0, 3.00% − 1.00%) = 2.00%; failing on $50,000,000.00 settlement value over a 3-day weekend fail incurs $50,000,000.00 × 0.0200 × (3 / 360) = $8,333.33, allowing specials to trade down toward −2.00%.

## Mastery Check

**Q:** A primary dealer covers a short delivery on $100,000,000 dirty settlement value of an on-the-run 10-year US Treasury via a 5-calendar-day reverse repo (Act/360, zero haircut). If Treasury GC is 4.85% and the issue trades special at 1.25%, what is the exact dollar financing give-up incurred relative to earning GC?

- **A.** $49,315.07
- **B.** $50,000.00
- **C.** $17,361.11
- **D.** $67,361.11

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** $50,000.00

The specialness spread is r_GC − r_special = 4.85% − 1.25% = 3.60% (360 bps). Over 5 calendar days on an Act/360 basis, lending $100,000,000.00 at GC yields $100,000,000 × 0.0485 × (5 / 360) = $67,361.11, whereas reversing in the special issue yields $100,000,000 × 0.0125 × (5 / 360) = $17,361.11. The net financing give-up is $100,000,000 × 0.0360 × (5 / 360) = $50,000.00 ($49,315.07 erroneously uses an Act/365 denominator).

</details>
