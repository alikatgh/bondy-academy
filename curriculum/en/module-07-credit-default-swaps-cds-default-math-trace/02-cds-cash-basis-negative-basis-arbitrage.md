# CDS–Cash Basis & Negative Basis Arbitrage

**Module 07:** Credit Default Swaps (CDS), Default Math & TRACE  
**Level:** Desk Quant · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `CDS`](https://bondy.aulenor.com/app/)

> Trading dislocations between cash corporate bonds and synthetic CDS.

---

The CDS–Cash Basis equals (CDS Spread − Cash Bond Z-Spread/ASW). In frictionless markets it should hover near zero, since owning a corporate bond + buying CDS protection creates a synthetic risk-free asset.

During liquidity crunches, cash bonds often sell off harder than liquid CDS indices, driving the basis deeply negative (e.g., CDS +80 bps vs. Cash Z-Spread +115 bps ⇒ −35 bp basis).

Institutional desks execute 'Negative Basis Trades' by buying the cheap cash bond and buying CDS protection, locking in +35 bps of near-default-free carry minus repo funding.

## Key Institutional Formula

```text
CDS–Cash Basis (bps) = CDS Spread − Bond Z-Spread
```

## Worked Desk Example

Issuer 5Y CDS = 62 bps; 5Y Cash Bond Z-Spread = 70 bps ⇒ Basis = −8 bps (cash bond slightly cheap vs. CDS).

## Mastery Check

**Q:** A negative CDS–Cash Basis means:

- **A.** Cash bond spreads are wider (cheaper) than CDS spreads
- **B.** CDS spreads are wider than cash bond spreads
- **C.** The issuer has already defaulted
- **D.** Recovery rate is 100%

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** Cash bond spreads are wider (cheaper) than CDS spreads

Basis = CDS − Cash Z-Spread < 0 means Cash Z-Spread > CDS, i.e., cash bonds offer wider spread than CDS.

</details>
