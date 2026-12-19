# Ex-Dividend Windows & Negative Accrued Interest

**Module 02:** Day-Count Conventions & Accrued Interest  
**Level:** Core Math · **Estimated Time:** 6 min · **Interactive Lab:** [Bondy `CALC`](https://bondy.aulenor.com/app/)

> How UK Gilts and select sovereigns trade ex-dividend right before a coupon date.

---

Most US Treasuries and Eurobonds settle cum-dividend right up to the coupon date. However, UK Gilts enter an ex-dividend window 7 business days before the coupon payment date.

During an ex-dividend window, the seller keeps the upcoming coupon, so Accrued Interest becomes NEGATIVE — the buyer pays LESS than the clean price to compensate for missing the imminent coupon.

Accurate settlement engines must flag ex-dividend dates so cash-due tickets and P&L attribution remain exact.

## Key Institutional Formula

```text
Ex-Div AI = −(Coupon / f) × (Days Remaining to Coupon / Period Days)
```

## Worked Desk Example

UK Gilt 4.125% settling 5 days before coupon (182-day period): AI = −$20.625 × (5/182) = −£0.567 per £1,000 face.

## Mastery Check

**Q:** When a UK Gilt trades during its 7-business-day ex-dividend window, what is true of its Dirty Price?

- **A.** Dirty Price is greater than Clean Price
- **B.** Dirty Price is less than Clean Price
- **C.** Dirty Price equals Par
- **D.** Coupon is forfeited to the Bank of England

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** Dirty Price is less than Clean Price

Because the seller receives the upcoming coupon, accrued interest is negative and Dirty Price < Clean Price.

</details>
