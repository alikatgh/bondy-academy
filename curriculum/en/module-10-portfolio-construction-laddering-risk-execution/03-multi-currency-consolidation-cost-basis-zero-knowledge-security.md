# Multi-Currency Consolidation, Cost Basis & Zero-Knowledge Security

**Module 10:** Portfolio Construction, Laddering & Risk Execution  
**Level:** Portfolio · **Estimated Time:** 7 min · **Interactive Lab:** [Bondy `PORT`](https://bondy.aulenor.com/app/)

> Managing global USD/EUR/GBP/CHF/JPY books safely without cloud brokerage passwords.

---

Running a global fixed-income book requires rolling clean value, accrued interest, coupon income, and DV01 across multiple currencies into one base currency using verified daily FX rates (e.g., direct ECB reference rates).

Keep track of original purchase clean price and purchase date separately from live market quotes so unrealized price P&L is cleanly separated from earned coupon carry and FX translation.

Finally, protect your net-worth privacy: never upload brokerage credentials to cloud aggregators. Use read-only BYO APIs (IBKR Flex, OpenFIGI, UST/ECB) stored in your OS Keychain and encrypted AES-256-GCM .bondy.enc vaults.

## Key Institutional Formula

```text
Total Base Return = Price Return + Coupon Carry + FX Translation Return
```

## Worked Desk Example

A EUR Bund gains +1.5% in clean price, earns +2.5% coupon, while EUR/USD rises +2.0% ⇒ USD base total return ≈ +6.0%.

## Mastery Check

**Q:** Which three components make up a USD investor's unhedged total return on a German EUR Bund?

- **A.** Clean price change, coupon income, and EUR/USD FX change
- **B.** Only clean price change and accrued interest
- **C.** Only yield-to-maturity and face value
- **D.** Broker commissions, tax rate, and repo rate

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** Clean price change, coupon income, and EUR/USD FX change

Unhedged foreign bond total return combines local price change, local coupon carry, and FX translation.

</details>
