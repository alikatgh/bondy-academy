# Global Day-Count Conventions: ACT/ACT, 30/360, ACT/365F & ACT/360

**Module 02:** Day-Count Conventions & Accrued Interest  
**Level:** Core Math · **Estimated Time:** 9 min · **Interactive Lab:** [Bondy `CALC`](https://bondy.aulenor.com/app/)

> Matching exact market conventions across US Treasuries, US Corps, Gilts, and Money Markets.

---

ACT/ACT (ICMA) uses exact calendar days in the numerator and exact calendar days in the current coupon period in the denominator. It is standard for US Treasuries, German Bunds, UK Gilts, and French OATs.

30/360 (Bond Basis) assumes every month has 30 days and every year has 360 days. It is standard for US corporate bonds, US municipal bonds, and US agency debentures.

ACT/360 is used in USD/EUR money markets (SOFR, €STR, T-Bills, commercial paper) and floating-rate notes, while ACT/365F is standard for GBP/JPY/CAD/AUD money markets and Sterling FRNs.

## Key Institutional Formula

```text
30/360 Days = 360(Y2−Y1) + 30(M2−M1) + (min(D2,30) − min(D1,30))
```

## Worked Desk Example

For a 5.00% bond over 90 actual days in a 181-day period: ACT/ACT gives 2.50 × (90/181) = $12.431 per $1,000; 30/360 over 3 full months gives 2.50 × (90/180) = $12.500.

## Mastery Check

**Q:** Which day-count convention is standard for US Investment-Grade Corporate Bonds?

- **A.** ACT/360
- **B.** ACT/365F
- **C.** 30/360
- **D.** ACT/ACT ISDA

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** 30/360

US corporate and municipal bonds overwhelmingly accrue interest on a 30/360 basis.

</details>
