# Treasury Futures Implied Repo Rate (IRR), Net Basis & Cash-and-Carry Basis Trading

**Module 05:** Sovereign Yield Curves & Curve Geometry  
**Level:** Core Math · **Estimated Time:** 18 min · **Interactive Lab:** [Bondy `GTMM`](https://bondy.aulenor.com/app/)

> Master physical Treasury futures delivery mechanics, conversion-factor invoicing, implied repo rate rankings, and Basis Net of Carry (BNOC) valuation of the embedded short delivery option.

---

Physical Treasury futures traded on CME allow the short position to satisfy delivery using any eligible US Treasury security within a specified maturity basket. To place heterogeneous coupons on a common footing, the exchange assigns each deliverable cusip a static Conversion Factor (CF), calculated as the clean price per $1 par that the bond would command on the first day of the delivery month assuming a flat 6.00% semiannual yield curve. Upon delivery, the futures long pays the Principal Invoice Amount equal to Futures Settlement Price × CF × $1,000 plus accrued interest through the physical settlement date.

Because the static 6.00% conversion factor is an imperfect duration proxy whenever prevailing yields deviate from 6.00%, one bond in the basket emerges economically dominant to deliver: the Cheapest-to-Deliver (CTD). When yields sit below 6.00%, conversion factors under-penalize low-duration bonds, tilting CTD status toward low-coupon, shorter-maturity issues; above 6.00%, high-duration bonds become favored. Rather than relying solely on spot Gross Basis (P_clean - F₀·CF), cash-futures desks rank eligible deliverables rigorously by the Implied Repo Rate (IRR)—the synthetic money-market return earned by buying the cash bond today, shorting the futures contract, and delivering the bond at expiry.

In a frictionless basket with a single deliverable and deterministic delivery date, no-arbitrage forces the CTD's Implied Repo Rate to equal its actual term general-collateral or special repo rate r_repo. The difference between Gross Basis and Net Carry (coupon accrual earned minus ACT/360 repo financing cost on the dirty purchase price) defines Net Basis, also called Basis Net of Carry (BNOC). Mathematically, BNOC equals the present-value financing gap between actual repo and IRR; hence the CTD is simultaneously the basket issue exhibiting the highest IRR and the lowest (least positive) BNOC across eligible cusips.

Empirically, even the CTD almost always trades at a non-negative BNOC prior to delivery because the futures short retains valuable embedded quality and timing options. The quality (switch) option grants the short the right to deliver a newly cheapest bond if yield-level shifts, curve steepenings, or idiosyncratic rich/cheap moves reorder basket IRRs before expiry—treating BNOC as the upfront option premium paid by a long basis trader. Timing options—including carry-driven early vs. end-of-month delivery, the afternoon Wild Card window between 2:00 PM CT futures settlement and 8:00 PM notice, and the End-of-Month window—further depress futures prices relative to converted CTD forward prices.

Constructing an institutional long basis trade (buying cash CTD, selling futures) requires distinguishing between a hold-to-delivery arbitrage and a mark-to-market switch option position. A pure physical delivery match against $100,000,000 par requires shorting 1,000 contracts ($100,000 face each), which over-hedges spot DV01 whenever CF < 1.00. Before the delivery month, desks instead execute a conversion-factor-weighted hedge by shorting 1,000 × CF contracts so that ΔP_clean ≈ CF·ΔF₀ keeps the package locally duration-neutral, dynamically buying or selling the remaining 1,000·(1 - CF) 'tail' contracts as delivery approaches or adjusting hedge ratios further using option-adjusted Empirical DV01 when CTD switch probabilities climb.

## Key Institutional Formula

```text
Gross Basis = P_clean - F₀·CF  |  IRR = [(F₀·CF + AI_T + C_interim·(1 + r_reinv·d₂/360)) / (P_clean + AI₀) - 1] · (360 / d)  |  Carry = (AI_T - AI₀ + C_interim) - (P_clean + AI₀)·r_repo·(d / 360)  |  Net Basis (BNOC) = Gross Basis - Carry
```

## Worked Desk Example

A basis trader evaluates the CTD 10Y Treasury note priced at P_clean = 98.5000 (98-16) with spot accrued interest AI₀ = 0.5000 (dirty price = 99.0000). The front TY futures contract trades at F₀ = 115.6250 (115-20), the CTD conversion factor is CF = 0.8500, delivery occurs in d = 90 days (ACT/360) with no interim coupon payout, delivery accrued interest is AI_T = 1.6250, and 90-day term repo is r_repo = 3.2000%. Step 1 (Gross Basis): Converted futures price = 115.6250 × 0.8500 = 98.28125. Gross Basis = 98.5000 - 98.28125 = 0.21875 points (exactly 7/32nds). Step 2 (Implied Repo Rate): Delivery invoice proceeds = 98.28125 + 1.6250 = 99.90625. IRR = [(99.90625 - 99.0000) / 99.0000] × (360 / 90) = (0.90625 / 99.0000) × 4 = 3.6616%. Step 3 (Carry & Net Basis): Accrued earned = 1.6250 - 0.5000 = 1.12500. Repo financing cost = 99.0000 × 0.0320 × (90 / 360) = 0.79200. Carry = 1.12500 - 0.79200 = +0.33300 points. Net Basis = 0.21875 - 0.33300 = -0.11425 points (-3.656/32nds). Step 4 (Trade execution): Because IRR (3.6616%) exceeds actual repo (3.2000%), buying $100,000,000 par cash CTD, financing at 3.20%, and delivering into 1,000 short futures contracts locks in $100,000,000 × (0.11425 / 100) = $114,250 riskless terminal profit (prior to delivery, a spot DV01-neutral basis position shorts 1,000 × 0.8500 = 850 CF-weighted contracts, leaving a 150-contract tail).

## Mastery Check

**Q:** A deliverable Treasury note trades at clean price 99.25 with spot accrued interest 0.75. The Treasury futures price is 123.75, the note's conversion factor is 0.80, delivery is in 90 days (ACT/360) with no interim coupon and delivery accrued interest of 1.75, and the 90-day term repo rate is 3.40%. What are the Implied Repo Rate (IRR) and Net Basis (BNOC)?

- **A.** IRR = 3.40% and Net Basis = 0.00 points
- **B.** IRR = 3.00% and Net Basis = +0.25 points
- **C.** IRR = 3.00% and Net Basis = +0.10 points
- **D.** IRR = 2.60% and Net Basis = +0.15 points

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** IRR = 3.00% and Net Basis = +0.10 points

Dirty purchase price = 99.25 + 0.75 = 100.00. Converted futures price = 123.75 × 0.80 = 99.00, so Gross Basis = 99.25 - 99.00 = 0.25 points. Delivery invoice = 99.00 + 1.75 = 100.75, giving IRR = [(100.75 - 100.00) / 100.00] × (360 / 90) = 0.75% × 4 = 3.00%. Over 90 days, coupon accrual is 1.75 - 0.75 = 1.00 and repo financing cost is 100.00 × 0.0340 × (90 / 360) = 0.85, so Carry = 1.00 - 0.85 = 0.15 points. Net Basis = Gross Basis - Carry = 0.25 - 0.15 = +0.10 points (reflecting the embedded short delivery option value).

</details>
