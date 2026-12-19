# CDS–Cash Basis & Negative Basis Arbitrage

> **Module 07:** Credit Default Swaps (CDS), Default Math & TRACE · **Level:** Desk Quant · **Est. Reading:** 26 min · **Bondy Lab:** `[CDS]`

_Trading dislocations between cash corporate bonds and synthetic CDS._

The CDS–cash basis measures the spread differential between an issuer's synthetic default protection and its physical funded debt at an identical maturity and seniority tier, formally defined on trading desks as Basis = CDS Par Spread − Cash Bond Z-Spread (or Asset Swap Spread). Under frictionless textbook arbitrage (Duffie, 1999), holding a floating-rate corporate bond funded at risk-free OIS and buying maturity-matched CDS protection replicates a default-free floater, implying the basis should hover near zero. On live credit floors across Bloomberg YAS and CDSW, however, the basis persistently deviates from parity due to asymmetric repo funding costs, dealer balance-sheet leverage constraints, synthetic hedging pressure, and cheapest-to-deliver options. When cash bond spreads exceed CDS spreads, the resulting negative basis offers relative-value desks an opportunity to buy the cheap physical bond, buy cheap synthetic CDS protection, and harvest locked-in credit spread carry.

Executing an institutional Negative Basis Trade (NBT) requires coordinating four distinct market legs under real-world settlement conventions. First, the desk purchases the physical corporate bond in the OTC cash market and finances the dirty purchase price via term repo, posting a collateral haircut h (typically 5% to 10% for Investment Grade and 15% to 30% for High Yield). Second, to eliminate benchmark interest-rate duration, the desk executes either a Par-Par Asset Swap, a Market-Value (Proceeds) Asset Swap, or a duration-matched pay-fixed SOFR OIS swap. Third, the desk buys ISDA 2014 CDS protection aligned to the nearest quarterly IMM roll date following bond maturity, paying or receiving upfront points against the standard 100 or 500 bps coupon. Notably, when bonds trade far below par, desks prefer Proceeds ASW or Z-spread benchmarks over Par-Par ASW because Par-Par structures exchange 100 par upfront, distorting actual funded capital.

Rigorous negative-basis pricing distinguishes raw screen optics from net funded carry and default convexity. While Gross Basis equals s_CDS − Z_Bond (negative when s_CDS < Z_Bond), true annual par-equivalent arbitrage carry after financing frictions satisfies Net Carry ≈ (P ÷ 100) × Z_Bond − s_CDS − (P ÷ 100) × [(1 − h) × f_Repo + h × f_Treasury] − (UF ÷ 100) × f_Treasury, where P is dirty bond price, UF is upfront CDS points paid, f_Repo is repo spread over SOFR, and f_Treasury is unsecured funding spread on haircut capital. Crucially, equal-notional packages carry non-zero Jump-to-Default convexity: at matched recovery R, bond value plus CDS payout equals R + (100 − R) = 100, yielding JTD = 100 − P − UF points. Thus, discount bonds deliver positive default windfalls while premium bonds suffer JTD losses.

Two systemic liquidity crises demonstrated how levered negative-basis arbitrage can violently implode before snapping back. Following Lehman Brothers' September 2008 bankruptcy, prime brokers hiked corporate repo haircuts from 5% to over 30% and withdrew balance-sheet financing; forced unwinds by basis hedge funds drove Investment Grade negative basis to −250 to −400 bps and High Yield beyond −600 bps, bankrupting levered desks despite zero underlying defaults on their A-rated holdings. A faster shock struck during the March 9–23, 2020 COVID-19 dash for cash: mutual fund redemptions overwhelmed dealer inventories, pushing US IG cash Z-spreads toward 370 bps while liquid CDX.NA.IG 5Y peaked near 155 bps, opening −150 to −225 bps negative basis dislocations across pristine issuers like Apple, ExxonMobil, and Verizon. Unlevered real-money desks stepping in prior to the Federal Reserve's March 23 SMCCF corporate bond backstop captured generational gains as the basis normalized toward −20 bps.

Institutional basis traders actively manage three structural mismatch traps that routinely ambush naive arbitrageurs. First, contingent interest-rate swap termination risk arises whenever a fixed-rate bond is hedged via a pay-fixed SOFR swap or Par-Par ASW: if Treasury yields drop sharply prior to a credit event, the issuer's default forces the desk to unwind an out-of-the-money interest-rate swap at a steep cash loss uncompensated by CDS recovery. Second, Cheapest-to-Deliver (CTD) and recovery basis risk occurs if an ISDA auction prices recovery off a deeply discounted long-dated or restructured obligation at R_Auction = 48% while the desk's held short-dated or special-covenant bond trades at R_Bond = 41%, leaking 7 points at settlement. Third, mark-to-market margin asymmetry between tri-party repo haircuts and ICE Clear Credit initial margin can drain cash reserves if the negative basis widens from −60 bps to −180 bps mid-trade.

Within the Bondy CDS-Cash Basis Monitor, a relative-value analyst screens and structures executable basis packages across an entire sector curve. First, align each CUSIP's dirty price, call schedule (using Yield-to-Worst Z-spread for callable IG/HY notes), and Proceeds ASW spread against IMM-interpolated single-name CDS quotes at matched seniority. Second, input the desk's live term-repo spread, collateral haircut tier, and internal treasury equity charge to rank opportunities by Net Funded Carry rather than misleading gross screen basis. Third, toggle the hedge-ratio optimizer between equal-par notional (maximizing discount-bond JTD convexity), default-loss neutrality (N_CDS = N_Bond × (P − R) ÷ (100 − R)), and CS01-neutral DV01 matching. Finally, run a 100 bps basis-widening stress test to size uncommitted cash buffers against peak variation and repo margin calls.

## Key Institutional Formula

```text
Gross CDS–Cash Basis = s_CDS − Z_Bond | Net Funded Arbitrage Carry ≈ (P ÷ 100) × Z_Bond − s_CDS − (P ÷ 100) × [(1 − h) × f_Repo + h × f_Treasury] − (UF ÷ 100) × f_Treasury
```

## Worked Desk Example

Desk Scenario: On March 20, 2026, a credit relative-value desk structures an equal-notional Negative Basis Trade on $20,000,000 par 5Y BBB Senior Unsecured Notes trading at dirty price P = 96.00 with a SOFR Z-spread (Proceeds ASW) of 195.00 bps, paired against $20,000,000 par 5Y IG CDS (100 bps coupon, RPV01 = 4.4000) quoted at s_CDS = 125.00 bps; bond repo finances 90% of market value (h = 10% haircut) at SOFR + 25.00 bps while unsecured desk equity funds the haircut and CDS upfront at SOFR + 100.00 bps. 1. Gross Basis & Capital Deployment: Gross screen basis = 125.00 − 195.00 = −70.00 bps; bond purchase outlay is $20,000,000 × 0.96 = $19,200,000 and CDS upfront is (0.0125 − 0.0100) × 4.4000 = 1.10 points ($220,000), requiring $17,280,000 in repo debt (90% × $19.20MM) and $2,140,000 in unsecured cash equity ($1,920,000 haircut + $220,000 upfront). 2. Net Funded Arbitrage Carry: Annual credit spread earned over SOFR on $19.20MM market value at 195.00 bps is $374,400 (187.20 bps of $20MM par), less annualized par-equivalent CDS cost of $250,000 (125.00 bps of par), less repo spread drag ($17,280,000 × 0.0025 = $43,200, or 21.60 bps) and unsecured equity drag ($2,140,000 × 0.0100 = $21,400, or 10.70 bps; total funding drag = $64,600 or 32.30 bps), leaving Net Carry = $374,400 − $250,000 − $64,600 = +$59,800/year (+29.90 bps on par, or +2.79% excess spread over SOFR on $2.14MM cash equity). 3. Jump-to-Default Convexity: Assuming matched bond and auction recovery R with unchanged OIS rates, an immediate default pays $20,000,000 combined par against $19,420,000 total basis ($19.20MM + $0.22MM), creating a +$580,000 (+2.90 points) windfall. 4. Desk Takeaway: Financing drag consumes 32.30 bps and discount dollar-price scaling trims 7.80 bps of the raw 70.00 bps gross basis, yet the package still locks in +29.90 bps of default-hedged net carry plus +$580,000 of positive JTD convexity.

## Did You Know?

During sovereign and corporate distress episodes, CDS contracts with Restructuring credit events can occasionally trade at a persistent positive basis where synthetic protection costs far more than the underlying bond's Z-spread because protection buyers acquire a valuable Cheapest-to-Deliver option across multiple debt maturities. In the famous 2000 Conseco Finance restructuring, protection buyers purchased deeply discounted long-dated bonds at roughly 68 cents and physically delivered them against short-dated bank-loan CDS protection for par, prompting ISDA to introduce the 30-month Modified Restructuring (Mod-R) maturity cap.

## Key Takeaways

- A negative CDS–cash basis (s_CDS < Z_Bond) is only actionable after deducting term-repo spreads, repo haircut equity funding charges, and non-par bond price scaling from gross screen spreads.
- Equal-par negative basis trades on discount bonds (P + UF < 100) embed positive Jump-to-Default convexity because physical recovery R plus CDS payout (100 − R) sums to 100 par regardless of recovery severity, assuming zero auction-to-bond recovery slippage.
- Systemic liquidity squeezes such as September 2008 and March 2020 can force negative basis packages wider by 150 to 400 bps via repo haircut hikes and variation margin calls long before eventual convergence.
- Hedging fixed-rate cash bonds with plain-vanilla interest-rate swaps or Par-Par Asset Swaps introduces contingent rate-default correlation risk if benchmark rates fall prior to an issuer default.

## Mastery Check

**Q:** A negative CDS–Cash Basis means:

- A. Cash bond spreads are wider (cheaper) than CDS spreads
- B. CDS spreads are wider than cash bond spreads
- C. The issuer has already defaulted
- D. Recovery rate is 100%

<details><summary>Show Answer & Explanation</summary>

**Answer:** A — Basis = CDS − Cash Z-Spread < 0 means Cash Z-Spread > CDS, i.e., cash bonds offer wider spread than CDS.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
