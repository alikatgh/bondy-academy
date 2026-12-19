# Clean Price vs. Dirty (Invoice) Price

**Module 02:** Day-Count Conventions & Accrued Interest  
**Level:** Core Math · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `CALC`](https://bondy.aulenor.com/app/)

> Why buyers compensate sellers for earned coupon interest between coupon dates.

---

Between coupon dates, the seller has held the bond for part of the coupon period and earned pro-rata interest. Because the issuer pays the entire upcoming coupon to whoever holds the bond on record date, the buyer pays the seller Accrued Interest (AI) upfront at settlement.

The quoted market price excludes accrued interest (Clean Price) so prices do not exhibit artificial sawtooth drops on every coupon date. The actual cash wired on settlement is the Dirty (Full/Invoice) Price = Clean Price + Accrued Interest.

On a coupon payment date (zero days elapsed), Accrued Interest resets to 0 and Dirty Price equals Clean Price.

## Key Institutional Formula

```text
Dirty Price = Clean Price + Accrued Interest  |  AI = (Coupon / f) × (Accrued Days / Period Days)
```

## Worked Desk Example

Bond clean price = $984.20, semi-annual coupon = $21.25, 33 of 181 days elapsed (ACT/ACT). AI = $21.25 × (33/181) = $3.874. Total Dirty Cash Due = $988.074 per bond.

## Mastery Check

**Q:** Why do bond markets quote Clean Price instead of Dirty Price?

- **A.** To hide coupon rates from retail investors
- **B.** To prevent artificial sawtooth price drops on coupon dates
- **C.** Because accrued interest is tax-exempt
- **D.** To match equity ex-dividend quoting

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** To prevent artificial sawtooth price drops on coupon dates

Quoting clean price isolates true yield/spread price movement from deterministic daily coupon accrual.

</details>
