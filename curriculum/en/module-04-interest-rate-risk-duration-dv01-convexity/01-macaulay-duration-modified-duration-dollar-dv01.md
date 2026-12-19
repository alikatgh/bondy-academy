# Macaulay Duration, Modified Duration & Dollar DV01

**Module 04:** Interest Rate Risk: Duration, DV01 & Convexity  
**Level:** Core Math · **Estimated Time:** 9 min · **Interactive Lab:** [Bondy `RISK`](https://bondy.aulenor.com/app/)

> Translating yield changes into exact percentage and currency P&L.

---

Macaulay Duration is the present-value-weighted average time (in years) until a bond's cashflows are received. For a zero-coupon bond, Macaulay Duration equals its exact time to maturity.

Modified Duration (ModDur = MacDur / (1 + y/f)) measures the first-order percentage price change for a 100 bps (1%) parallel yield shift: ΔP/P ≈ −ModDur × Δy.

Trading desks manage risk in cash terms via DV01 (Dollar Value of a 01 — the cash P&L for a 1 bp yield move). DV01 per $1MM face lets you immediately size hedges: Hedge Notional = Portfolio DV01 / Hedge Bond DV01.

## Key Institutional Formula

```text
ModDur = MacDur / (1 + y/f)  |  DV01 = P_dirty × ModDur × 0.0001
```

## Worked Desk Example

UST 4.25% 2034 at $988 dirty price with ModDur = 6.61y: DV01 per $1,000 bond = $988 × 6.61 × 0.0001 = $0.653 ($653 per $1MM face). A +10 bp selloff costs ~$6,530 per $1MM.

## Mastery Check

**Q:** A $5,000,000 bond position has a Modified Duration of 6.0 years and trades at par. Approximately what is its DV01?

- **A.** $300 / bp
- **B.** $3,000 / bp
- **C.** $30,000 / bp
- **D.** $600 / bp

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** $3,000 / bp

DV01 = $5,000,000 × 6.0 × 0.0001 = $3,000 per 1 basis point move.

</details>
