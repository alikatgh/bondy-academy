# DV01 Hedging with Treasury Futures: Cheapest-to-Deliver (CTD), Conversion Factors & Delivery-Option Risk

**Module 04:** Interest Rate Risk: Duration, DV01 & Convexity  
**Level:** Desk Quant · **Estimated Time:** 19 min · **Interactive Lab:** [Bondy `CALC`](https://bondy.aulenor.com/app/)

> Derives Treasury futures Conversion Factor DV01 scaling, Implied Repo Rate CTD identification, and negative futures convexity triggered by CTD basket switches near the 6% standard coupon threshold.

---

CME U.S. Treasury Note and Bond futures (TU, FV, TY, TN, US, UB) allow a short position holder to deliver any eligible U.S. Treasury CUSIP within a specified remaining maturity basket during the delivery month. To put bonds with disparate coupons and maturities onto an equitable footing against the exchange's standardized 6.00% notional coupon standard, CME assigns each deliverable bond i a static Conversion Factor (CF_i): the approximate decimal clean price per $1 par at which bond i would trade on the first day of the delivery month if its semi-annual Yield-to-Maturity were 6.00%. Upon physical delivery of $100,000 par, the long pays Principal Invoice Price = Futures_Settlement · CF_i · $1,000 plus accrued interest.

Because Conversion Factors are frozen at a 6.00% flat-yield assumption while actual Treasury yields fluctuate away from 6.00% along non-flat curves, CF adjustments remain imperfect, creating a clear economic preference for the short to deliver one specific CUSIP—the Cheapest-to-Deliver (CTD). Institutional basis traders identify the CTD either by minimizing Net Basis (BNOC_i = P_spot_i - F · CF_i - Carry_i, which equals the value of embedded delivery optionality) or, equivalently, by maximizing the Implied Repo Rate (IRR_i): the synthetic annualized money-market return earned by buying cash bond i today, shorting CF_i futures against it, collecting interim coupons, and delivering bond i into the contract at expiration. The deliverable bond whose IRR_i sits closest to (or highest relative to) actual term general-collateral (GC) repo is the CTD.

Prior to delivery switches, a Treasury futures contract tracks the forward price of its prevailing CTD scaled down by 1 / CF_CTD. Differentiating F ≈ (P_fwd_CTD - Embedded_Option_Value) / CF_CTD with respect to CTD yield demonstrates a pivotal institutional rule: excluding financing carry decay and option delta, Futures DV01 per $100 par notional equals DV01_CTD / CF_CTD (or more precisely on forward price prior to final expiration, Forward_DV01_CTD / CF_CTD). When a low-coupon CTD (e.g., a 3.875% 7-year note delivered into TY) has CF_CTD = 0.8840 < 1.00, dividing DV01_CTD by 0.8840 INFLATES the futures contract's dollar DV01 per $100,000 contract above the cash CTD's DV01 per $100,000 face!

Constructing a cross-asset duration hedge for a fixed-income portfolio with dollar sensitivity DV01_port therefore requires accounting for both the Conversion Factor and any yield-beta difference β_{CTD,port} between the CTD's maturity point on the Treasury curve and the portfolio's benchmark tenor: N_contracts = - (DV01_port / DV01_futures_contract) · β_{CTD,port}, where DV01_futures_contract = (DV01_CTD_per_100k_par / CF_CTD). Forgetting to divide DV01_CTD by CF_CTD—or mistakenly multiplying by CF_CTD—is one of the most frequent and costly implementation errors on junior trading desks, mis-sizing hedges by 10% to 20% whenever prevailing coupons sit well below 6.00%.

Beyond linear DV01, the short futures seller holds valuable quality, timing, wildcard, and end-of-month delivery options, endowing Treasury futures with NEGATIVE convexity near CTD switch thresholds. Under classic duration bias rules, when market yields sit BELOW 6.00%, bonds with lower duration (shorter maturity / higher coupon) tend to be CTD; when yields rise ABOVE 6.00%, bonds with higher duration (longer maturity / lower coupon) become CTD. Consequently, as yields fall sharply, the CTD switches to a shorter-duration bond (slowing futures price gains), and as yields surge past 6.00%, the CTD switches to a longer-duration bond (accelerating futures price losses). Option-Adjusted Futures DV01 blends probability-weighted basket DV01s across a yield-curve factor model rather than relying solely on deterministic single-CTD scaling.

## Key Institutional Formula

```text
Gross Basis_i = P_clean_i - F · CF_i  |  IRR_i = [(F · CF_i + AI_T) - (P_clean_i + AI_0)] / [(P_clean_i + AI_0) · (Days / 360)]  |  DV01_fut (per $100k contract) ≈ DV01_CTD (per $100k par) / CF_CTD  |  Hedge Ratio N = -(DV01_Portfolio / DV01_fut) · β_yield
```

## Worked Desk Example

A corporate bond desk needs to hedge $80,000,000 par ($78,400,000 market value) of 8-year investment-grade bonds with Modified Duration = 6.50 years (Portfolio DV01 = $78,400,000 · 6.50 · 0.0001 = $50,960.00/bp) using CME 10-Year Treasury Note futures (TY, $100,000 par per contract) with 90 days to delivery (Days = 90, no interim coupon payment during the 90-day window). Two deliverable Treasury notes compete for CTD at TY futures price F = 110.50 (110-16): Bond A: Clean Price = 97.60, Accrued AI_0 = 0.80, Delivery Accrued AI_T = 1.75, CF_A = 0.8800, Cash DV01_A = $58.52 per $100k par. Bond B: Clean Price = 101.90, AI_0 = 1.10, AI_T = 2.25, CF_B = 0.9180, Cash DV01_B = $64.20 per $100k par. Step 1 (Identify CTD via Implied Repo Rate): For Bond A: Dirty_0 = 97.60 + 0.80 = 98.40; Invoice_T = 110.50 · 0.8800 + 1.75 = 97.24 + 1.75 = 98.99. IRR_A = [(98.99 - 98.40) / 98.40] · (360 / 90) = (0.59 / 98.40) · 4 = 0.00599593 · 4 = 2.3984% (Gross Basis_A = 97.60 - 97.24 = 0.36 pts). For Bond B: Dirty_0 = 101.90 + 1.10 = 103.00; Invoice_T = 110.50 · 0.9180 + 2.25 = 101.4390 + 2.25 = 103.6890. IRR_B = [(103.6890 - 103.00) / 103.00] · 4 = (0.6890 / 103.00) · 4 = 0.00668932 · 4 = 2.6757% (Gross Basis_B = 101.90 - 101.4390 = 0.4610 pts). Even though Bond A has a smaller Gross Basis (0.36 vs 0.461), Bond B has the HIGHER Implied Repo Rate (2.6757% > 2.3984%), making Bond B the exact CTD! Step 2 (Compute TY Futures Contract DV01): Using CTD Bond B (adjusting spot DV01 by term repo financing factor 1 + r_repo·90/360 ≈ 1.0070 if r_repo = 2.80%, or using standard spot approximation DV01_CTD / CF_CTD): Standard Desk DV01_fut = $64.20 / 0.9180 = $69.9346 per contract (or forward-financed: $64.20 · 1.0070 / 0.9180 = $70.4242 per contract). Step 3 (Exact Contract Count at standard spot scaling & yield beta β = 1.00): N = -$50,960.00 / $69.93464 = -728.68 -> Short 729 TY contracts (had the trader mistakenly multiplied $64.20 · 0.9180 = $58.9356, they would have shorted 865 contracts—an over-hedge error of 136 contracts or $9,511/bp of unwanted short duration!).

## Mastery Check

**Q:** A fixed-income manager needs to hedge a long government bond portfolio with total DV01 = $42,000/bp using $100,000-notional Ultra 10-Year Treasury futures (TN). The confirmed Cheapest-to-Deliver (CTD) 10-year note has a cash DV01 of $81.90 per $100,000 face value and a Conversion Factor of CF_CTD = 0.8750. Assuming negligible net basis option delta, flat spot-to-forward repo adjustment (factor = 1.00), and yield beta β = 1.05 (the portfolio's yield shifts 1.05 bps per 1.00 bp shift in the CTD yield), how many TN futures contracts must the manager trade?

- **A.** Short 471 contracts
- **B.** Short 615 contracts
- **C.** Short 449 contracts
- **D.** Short 538 contracts

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** Short 471 contracts

Step 1: Compute the DV01 of one $100,000 TN futures contract using the CTD scaling relationship: DV01_fut = DV01_CTD / CF_CTD = $81.90 / 0.8750 = $93.6000 per bp per contract. Step 2: Apply the yield beta β = 1.05 (since each 1.00 bp shift in CTD yield moves the portfolio's yield by 1.05 bps, effective CTD-equivalent portfolio DV01 to neutralize is $42,000 · 1.05 = $44,100.00 per bp of CTD yield change). Step 3: Compute contract count: N = -($42,000 · 1.05) / $93.6000 = -$44,100.00 / $93.6000 = -471.1538 contracts, which rounds to Short 471 contracts. (Notice the common desk traps: forgetting yield beta gives -448.7 -> 449; mistakenly multiplying $81.90 · 0.8750 = $71.6625 instead of dividing gives -$44,100 / $71.6625 = -615.38 -> 615 contracts.)

</details>
