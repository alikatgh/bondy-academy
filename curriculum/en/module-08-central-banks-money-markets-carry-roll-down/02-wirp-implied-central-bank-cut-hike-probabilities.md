# WIRP: Implied Central Bank Cut & Hike Probabilities

> **Module 08:** Central Banks, Money Markets & Carry / Roll-Down · **Level:** Desk Quant · **Est. Reading:** 26 min · **Bondy Lab:** `[GTMM]`

_Extracting meeting-by-meeting probabilities from Fed Funds Futures and OIS swaps._

World Interest Rate Probability (WIRP) modeling is the live STIR desk methodology for extracting market-implied central bank policy paths and discrete meeting-by-meeting hike or cut odds from front-end money-market derivatives. Rather than interpolating a smooth spline across short maturities—which smears discontinuous policy jumps into artificial forward drift—a WIRP engine models overnight benchmark rates as a piecewise-constant step function that jumps predominantly on scheduled central bank policy effective dates. On an institutional rates or macro desk, WIRP outputs govern intraday risk management around payrolls, CPI prints, and central bank press conferences, allowing traders to separate pure monetary-policy reaction repricing over the next one to eight meetings from longer-horizon term-premium shifts further out the yield curve.

Market conventions for stripping implied policy paths differ between the United States and other G10 jurisdictions according to front-end liquidity concentration. In USD, front-month WIRP traditionally anchors on CBOT 30-Day Fed Funds futures (ticker ZQ, $5,000,000 notional, quoted as 100 − R_avg, DV01 ≈ $41.67 per bp), which cash-settle to the simple arithmetic average of daily Effective Federal Funds Rate (EFFR) prints across every calendar day of the contract month—carrying Friday's fixing across Saturday and Sunday—supplemented by FOMC-dated SOFR OIS adjusted for the prevailing EFFR−SOFR basis. In EUR, GBP, JPY, and CHF, where monthly policy-rate futures lack ZQ's depth, desks strip meeting-date OIS directly, taking strict care with effective-date lags: FOMC changes take effect on T+1 business day, whereas ECB Governing Council rate decisions take effect only at the start of the next Eurosystem reserve maintenance period, typically six days later on Wednesday.

The core WIRP extraction equation exploits clean 'anchor' months containing no scheduled policy effective date alongside adjacent meeting months. If an anchor Fed Funds futures contract fixes the pre-meeting effective rate at r_pre = 100 − P_anchor, then in a meeting month of N calendar days where d_pre days accrue at r_pre and d_post = N − d_pre days accrue at the post-meeting rate r_post, the futures price P_ZQ enforces r_avg = 100 − P_ZQ = (d_pre × r_pre + d_post × r_post) ÷ N. Solving algebraically yields r_post = [ N × (100 − P_ZQ) − d_pre × r_pre ] ÷ d_post. Under a binary risk-neutral branching tree over a standard policy increment Δ_step = ±25 bps (±0.25%), the implied move Δr = r_post − r_pre translates into p_move = Δr ÷ Δ_step; whenever |Δr| exceeds 25 bps, desks interpret the excess above 25 bps as the conditional probability of a 50 bp move.

Few episodes illustrate WIRP volatility better than the late-2023 to mid-2024 Federal Reserve repricing cycle. Following the FOMC's dovish December 13, 2023 Summary of Economic Projections pivot, front-end STIR markets raced to price an aggressive soft-landing easing cycle: by January 12, 2024, USD WIRP implied roughly 165 to 170 bps of cumulative 2024 rate cuts—nearly 6.7 cuts of 25 bps from the 5.25%–5.50% target range—with roughly 75% to 80% odds of an initial cut by March 20, 2024. Three consecutive upside core CPI surprises between January and March 2024 violently unwound that positioning; by late April 2024, full-year 2024 WIRP pricing collapsed to roughly 28 to 35 bps (barely one 25 bp cut), inflicting steep mark-to-market losses on crowded long March and June ZQ positions before cooling summer labor data revived pricing ahead of the Fed's 50 bp cut on September 18, 2024.

Seasoned STIR traders guard against four classic WIRP interpretation and calibration traps. First, WIRP probabilities are risk-neutral money-market expectations rather than physical econometric forecasts: flight-to-quality hedging demand for asymmetric 50 bp or inter-meeting emergency cuts—as seen during the March 2023 regional banking shock—skews implied r_post downward via negative risk premia even if the modal macro forecast remains on hold. Second, regulatory month-end and quarter-end balance-sheet compression often nudges EFFR down by 1 to 3 bps (or lifts SOFR by 10 to 25 bps) on the final day of the month, which corrupts r_post unless an explicit turn adjustment is stripped out first. Third, late-month meetings with tiny d_post weights (such as d_post = 2 or 3 days) amplify futures bid-ask noise by N ÷ d_post (up to 10×–15×), prompting desks to prefer meeting-date OIS switches and apply convexity bias adjustments beyond four quarters.

Within Bondy's workstation, traders run front-end event analysis using the Bondy WIRP Central Bank Implied Path Engine. The engine displays live meeting-by-meeting implied rates, cumulative basis points priced, and discrete 25 bp / 50 bp probability distributions simultaneously across the Fed, ECB, BoE, BoJ, SNB, and BoC, updating tick-by-tick off composite ZQ and meeting-dated OIS feeds. Analysts routinely engage the Turn-Adjusted Stripping toggle to scrub calibrated quarter-end and year-end repo or EFFR turn anomalies before solving for r_post, preventing false hike or cut signals around June and December contracts. Using the Meeting-Gap Switch Builder, traders then structure isolated forward OIS switches—such as paying the June meeting gap against receiving September—and stress-test DV01 P&L across custom central-bank outcome grids ahead of Tier-1 macro releases.

## Key Institutional Formula

```text
r_post = [ (N × (100 − P_ZQ)) − (d_pre × r_pre) ] ÷ d_post | p_move = (r_post − r_pre) ÷ Δ_step
```

## Worked Desk Example

Desk Scenario: Extracting June 17, 2026 FOMC rate-cut odds and event P&L on a 720-contract long June 2026 CBOT 30-Day Fed Funds futures position (ZQM6, N = 30 days, total DV01 = 720 × $41.6667 = $30,000/bp) trading at P_ZQ = 95.7350, with clean May/early-June anchor EFFR fixed at r_pre = 4.3300%. 1. Calendar Split & Implied Monthly Average: With the FOMC announcement on Wednesday, June 17 taking effect Thursday, June 18, d_pre = 17 days (June 1–17) and d_post = 13 days (June 18–30), while ZQM6 implies r_avg = 100 − 95.7350 = 4.2650%. 2. Post-Meeting Rate Extraction: Solving r_post = [ (30 × 4.2650%) − (17 × 4.3300%) ] ÷ 13 = (127.9500% − 73.6100%) ÷ 13 = 54.3400% ÷ 13 = 4.1800%. 3. Implied Cut Probability: The implied step Δr = 4.1800% − 4.3300% = −0.1500% (−15.00 bps); dividing by Δ_step = −25.00 bps gives p_cut = −15.00 ÷ −25.00 = 60.0% odds of a 25 bp cut to 4.0800% (and 40.0% odds of Hold at 4.3300%). 4. Desk Takeaway: Each post-meeting bp moves ZQM6 by 13 ÷ 30 bp ($13,000/bp on 720 contracts), so a realized 25 bp cut (−10.00 bps vs implied 4.1800%) earns +$130,000 whereas an on-hold print (+15.00 bps vs implied) loses −$195,000.

## Did You Know?

When the Chicago Board of Trade launched 30-Day Fed Funds futures in October 1988, the Federal Reserve did not publicly announce FOMC target-rate decisions, forcing wall-street money-market desks to deduce policy changes mid-morning by watching whether the New York Fed open-market desk injected reserves via system repos or drained them via matched sale-purchase transactions. Explicit same-day FOMC policy statements only began in February 1994, transforming Fed Funds futures from an open-market sleuthing contract into the global standard for binary central-bank event pricing.

## Key Takeaways

- WIRP models central bank policy rates as a piecewise-constant step function jumping on exact policy effective dates—T+1 business day for the FOMC versus the next reserve maintenance period start for the ECB.
- In a single-meeting month, Fed Funds futures lock in a calendar-weighted average of pre-meeting and post-meeting EFFR, allowing exact algebraic extraction of r_post once r_pre is anchored by a non-meeting contract.
- Late-month policy meetings with small post-meeting day weights (d_post) severely magnify futures tick noise, making meeting-dated OIS gap switches the preferred institutional instrument for clean single-meeting risk.
- Because WIRP reflects risk-neutral money-market pricing rather than physical macro forecasts, desks must strip out month-end turn effects and account for asymmetric tail-hedging risk premia before reading raw probabilities.

## Mastery Check

**Q:** If OIS swaps price −12.5 bps for the upcoming FOMC meeting, what is the implied probability of a 25 bp rate cut?

- A. 12.5%
- B. 25%
- C. 50%
- D. 75%

<details><summary>Show Answer & Explanation</summary>

**Answer:** C — 12.5 bps / 25 bps = 50% implied probability of a 25 bp cut (and 50% hold).

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
