# Overnight RFR Benchmarks: SOFR, €STR, SONIA, SARON & TONAR

**Module 08:** Central Banks, Money Markets & Carry / Roll-Down  
**Level:** Core Math · **Estimated Time:** 7 min · **Interactive Lab:** [Bondy `GTMM`](https://bondy.aulenor.com/app/)

> How post-LIBOR Risk-Free Rates anchor global yield curves and repo funding.

---

Following the retirement of LIBOR, global fixed income is anchored by transaction-based overnight Risk-Free Rates (RFRs): SOFR (USD Treasury repo), €STR (EUR unsecured wholesale), SONIA (GBP), SARON (CHF Swiss repo), and TONAR (JPY).

Because central banks set the corridor around overnight rates, the 0–2Y front end of every sovereign curve is tightly linked to expected central-bank meeting outcomes.

Repo rates (typically close to SOFR/€STR, or lower if a bond trades 'special' in high short demand) dictate the cost of financing a levered bond position.

## Key Institutional Formula

```text
Net Financing Carry (bps/yr) = (Bond YTM − Repo Funding Rate) × 100
```

## Worked Desk Example

Bond YTM = 4.88%, Repo funding = 4.35%: Positive Carry = +53 bps/yr (+13.25 bps per quarter).

## Mastery Check

**Q:** What is the official USD overnight Risk-Free Rate backed by US Treasury repo transactions?

- **A.** SONIA
- **B.** €STR
- **C.** SOFR
- **D.** TONAR

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** SOFR

SOFR (Secured Overnight Financing Rate) is published daily by the NY Fed from Treasury repo transactions.

</details>
