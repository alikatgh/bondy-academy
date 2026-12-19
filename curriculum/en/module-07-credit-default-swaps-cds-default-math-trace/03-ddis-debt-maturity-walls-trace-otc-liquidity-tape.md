# DDIS Debt Maturity Walls & TRACE OTC Liquidity Tape

**Module 07:** Credit Default Swaps (CDS), Default Math & TRACE  
**Level:** Desk Quant · **Estimated Time:** 7 min · **Interactive Lab:** [Bondy `CDS`](https://bondy.aulenor.com/app/)

> Spotting refinancing cliffs and verifying real execution levels via FINRA TRACE.

---

Credit analysts inspect an issuer's Debt Distribution (DDIS) maturity wall to identify concentrated refinancing cliffs. A heavy maturity wall arriving during high rates or tight credit conditions creates severe rollover risk — especially if debt is floating-rate.

Unlike exchange-traded stocks, corporate bonds trade Over-The-Counter (OTC) across dealer desks. FINRA's TRACE system mandates public reporting of US corporate bond prints within 15 minutes.

Monitoring institutional block prints (≥$1MM) and computing Volume-Weighted Average Price (VWAP) on TRACE prevents paying stale indicative dealer marks.

## Key Institutional Formula

```text
TRACE VWAP = Σ (Trade Price_i × Trade Size_i) / Σ Trade Size_i
```

## Worked Desk Example

Three TRACE prints: $2MM at 96.80, $1MM at 96.90, $2MM at 96.85 ⇒ VWAP = (193.60 + 96.90 + 193.70) / 5 = 96.84.

## Mastery Check

**Q:** Why do credit analysts inspect an issuer's DDIS maturity wall before buying a 10-year corporate bond?

- **A.** To calculate the bond's day-count convention
- **B.** To detect near-term refinancing cliffs and floating-rate interest shocks
- **C.** To compute US Treasury 32nds
- **D.** To verify municipal tax status

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** To detect near-term refinancing cliffs and floating-rate interest shocks

Heavy near-term maturities can trigger liquidity stress or downgrade pressure well before a 10-year bond matures.

</details>
