# Quoting Conventions: Decimal %, 32nds (98-13+) & T+1 Settlement

**Module 01:** Bond Anatomy & Global Fixed-Income Markets  
**Level:** Foundations · **Estimated Time:** 7 min · **Interactive Lab:** [Bondy `GTMM`](https://bondy.aulenor.com/app/)

> Why institutional desks quote US Treasuries in 32nds/64ths and settle on T+1.

---

Bonds are quoted as a percentage of par (clean price) rather than currency amount, allowing instant comparison across lot sizes. A quote of 98.42 means 98.42% of face value ($984.20 per $1,000 bond).

US Treasury Notes and Bonds trade in 32nds of a point, with '+' denoting half a 32nd (1/64th) and digits 1–7 denoting eighths of a 32nd (256ths). For example, 98-13+ equals 98 + 13.5/32 = 98.421875% of par.

Since May 2024, US Treasuries and US corporate bonds settle T+1 (one business day after trade date); most Eurobonds settle T+2. Accrued interest is always computed up to the settlement date, never the trade date.

## Key Institutional Formula

```text
Decimal Price % = Handle + (32nds / 32) + (Half-32nd ? 0.5 / 32 : 0)
```

## Worked Desk Example

Quote 98-13+: Handle = 98, 32nds = 13, '+' = 0.5/32. Decimal = 98 + 13.5/32 = 98.421875%. On $1,000,000 face, clean principal = $984,218.75.

## Mastery Check

**Q:** What decimal percentage of par corresponds to a US Treasury quote of 101-16?

- **A.** 101.16%
- **B.** 101.32%
- **C.** 101.50%
- **D.** 101.25%

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** 101.50%

16/32 equals 0.50, so 101-16 = 101.50% of par.

</details>
