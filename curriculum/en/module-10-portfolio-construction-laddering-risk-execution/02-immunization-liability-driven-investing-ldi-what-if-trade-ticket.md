# Immunization, Liability-Driven Investing (LDI) & What-If Trade Tickets

**Module 10:** Portfolio Construction, Laddering & Risk Execution  
**Level:** Portfolio · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `LAD`](https://bondy.aulenor.com/app/)

> Matching asset duration to liability horizons and pre-trade DV01 impact checks.

---

To immunize a known future cash liability (e.g., $1,000,000 due in 7 years) against small parallel rate shifts, match three conditions: (1) Asset PV ≥ Liability PV, (2) Asset Macaulay Duration = Liability Horizon, and (3) Asset Convexity ≥ Liability Convexity.

When yields rise, coupon reinvestment income rises enough to offset the bond's price drop; when yields fall, bond price gains offset lower reinvestment rates.

Before executing any live trade, always run a What-If Ticket ([LAD] in Bondy) to verify post-trade Weighted YTM, Modified Duration, DV01, and currency concentration before sending an order to your broker.

## Key Institutional Formula

```text
Immunization Condition: PV(Assets) ≥ PV(Liab),  Dur(Assets) = Dur(Liab),  Conv(Assets) ≥ Conv(Liab)
```

## Worked Desk Example

Adding +25 lots of UST 4.25% 2034 increases book DV01 by +$16.33/bp and lifts USD weight by +4.2% — visible instantaneously before execution.

## Mastery Check

**Q:** To immunize a single 8-year fixed liability against parallel rate shifts, what Macaulay Duration should your bond portfolio target?

- **A.** 0 years
- **B.** 4 years
- **C.** 8 years
- **D.** 16 years

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** 8 years

Matching portfolio Macaulay Duration to the 8-year liability horizon balances price risk and reinvestment risk.

</details>
