# Current Yield, Yield to Call (YTC) & Yield to Worst (YTW)

**Module 03:** Bond Pricing & Yield Measures (YTM, YTC, YTW)  
**Level:** Core Math · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Avoiding yield traps on premium callable corporate and municipal bonds.

---

Current Yield (Annual Coupon / Clean Price) ignores both capital gain/loss to par and time value of money — never rely on it alone.

For callable bonds, the issuer holds the option to redeem the bond early on scheduled call dates at specified call prices (often par or 102). If interest rates fall, the issuer will refinance and call the bond right when the investor would otherwise enjoy a high coupon.

Yield to Worst (YTW) is the minimum of YTM and Yield to Call across every remaining call date. Institutional desks ALWAYS quote and risk-manage callable bonds to YTW.

## Key Institutional Formula

```text
YTW = min( YTM, YTC_1, YTC_2, ..., YTC_k )
```

## Worked Desk Example

A 6.50% corporate bond maturing in 2033 trades at 105.00 and is callable at 100 in 2 years. Its YTM looks attractive (~5.6%), but its YTC is only 3.85%. YTW = 3.85%.

## Mastery Check

**Q:** A 7.00% bond trades at 108.00 and is callable at par in 1 year. Which metric best reflects the realistic conservative yield?

- **A.** Current Yield (6.48%)
- **B.** Yield to Maturity
- **C.** Yield to Worst (YTC)
- **D.** Coupon Rate (7.00%)

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** Yield to Worst (YTC)

Because the bond trades well above its 100 call price, the issuer is incentivized to call it early, making YTC = YTW the binding yield.

</details>
