# Quoting Conventions: Decimal %, 32nds (98-13+) & T+1 Settlement

> **Module 01:** Bond Anatomy & Global Fixed-Income Markets · **Level:** Foundations · **Est. Reading:** 24 min · **Bondy Lab:** `[GTMM]`

_Why institutional desks quote US Treasuries in 32nds/64ths and settle on T+1._

Global fixed-income desks quote nearly all performing sovereign and corporate bonds on a 'clean' (or flat) price basis while settling cash wires on a 'dirty' (full or invoice) price basis. Were markets to quote dirty prices directly on trading screens, every bond's displayed price would ratchet upward by one day of coupon accrual each afternoon and plummet violently on coupon payment dates—obscuring genuine shifts in interest rates and credit spreads beneath mechanical time drift. Separating clean price from accrued interest isolates pure market repricing on electronic order books. Yet traders finance dirty cash outlays in the repo market, meaning a low-coupon deep-discount bond and a high-coupon premium bond trading at similar clean yields require substantially different balance-sheet cash and overnight funding commitments.

Quoting grammar reflects deep regional market microstructure. Cash US Treasuries trade in fractional 32nds of a percentage point of par: '98-13' denotes 98 + (13 ÷ 32)% of par. Sub-ticks partition a 32nd into eighths (1/256th of 1% of par, or $39.0625 per $1,000,000 notional): a trailing '+' denotes half a 32nd (4/8ths, or 1/64th), while digits '2' and '6' on interdealer Central Limit Order Books (BrokerTec, Dealerweb) denote 2/8ths (1/128th) and 6/8ths (3/128ths), and odd digits '1', '3', '5', '7' denote granular 1/256th ticks in front-end 2-year notes. By contrast, Bunds, Gilts, Swiss Confederations, and JGBs quote in clean decimal percentages (e.g., 98.422), US IG corporates normally quote on yield spread (in basis points) over the benchmark OTR US Treasury, and HY distressed credits quote in decimal clean dollar prices—often 'trading flat' without accrued interest once default occurs.

Settlement conventions govern the exact anchor date t_settle at which legal title exchanges against cash via Delivery-versus-Payment (DvP) and up to which accrued interest is computed. Under the fundamental settlement identity, Invoice Proceeds = (N ÷ 100) × (P_clean + AI(t_settle)). Following regulatory harmonization, cash US Treasuries, US IG and HY corporate bonds, UK Gilts, and JGBs (which transitioned in May 2018) settle on a T+1 business-day cycle, whereas German Bunds, French OATs, Swiss Confederations, and Eurobonds generally settle T+2 pending European T+1 alignment. Notice the weekend carry asymmetry embedded in T+1 settlement: a US Treasury purchased on Wednesday settles Thursday (one calendar day later), whereas a Thursday trade settles Friday and earns three calendar days of coupon accrual—and incurs three days of repo interest—over the Friday-to-Monday span.

The operational gravity of settlement cycles surfaced across global credit desks during the May 28, 2024 SEC Rule 15c6-1 cutover that compressed US corporate, municipal, and agency bond settlement from T+2 to T+1. Prior to that Tuesday after Memorial Day, a US IG credit desk executing a classic spread trade—buying a new secondary corporate bond (T+2) while selling a benchmark US Treasury hedge (T+1)—had to adjust its Treasury settlement to 'skip-day' (T+2) or finance a one-day overnight repo bridge to avoid mismatched cash wires. While the May 2024 transition unified domestic USD corporate and Treasury settlement onto T+1, it simultaneously introduced acute cross-border friction for global desks trading Yankee vs. Reverse-Yankee EUR IG basis or FX-hedged portfolios: Asian and European asset managers faced compressed DTCC affirmation cutoffs at 9:00 PM ET on T+0 alongside T+2 standard spot FX settlement.

Practitioners watch carefully for two pricing traps around settlement boundaries: ex-dividend windows and settlement fails. Unlike US Treasuries and Bunds, UK Gilts enter an ex-dividend period seven business days prior to each coupon date; a buyer settling inside that seven-day window does not receive the upcoming coupon, so accrued interest flips negative and Dirty Price falls strictly below Clean Price. Second, when an off-the-run or heavily shorted issue becomes scarce in repo, sellers may fail to deliver on t_settle. Under Treasury Market Practices Group (TMPG) rules, a failing seller delivers later at the original trade invoice price (receiving no extra accrued interest for delayed days) and incurs an annualized fails charge floored at max(0, 3.00% − Fed Funds Target Floor). Consequently, general collateral vs. 'special' repo rates can trade deeply negative during acute collateral squeezes to avoid fail penalties.

In the Bondy workstation, translating raw interdealer quotes into exact funding wires happens seamlessly between the Bondy YAS Pricer and the Settlement Engine. Entering '98-13+' or '99-046' into the YAS price field immediately parses fractional 32nds and 256ths into six-decimal clean percentages, displaying per-tick dollar value alongside invoice proceeds. When structuring cross-market relative-value trades—such as buying a T+1 US corporate or Gilt against selling a T+2 German Bund—the Settlement Engine flags the one-day DvP mismatch, computes the exact overnight repo or FX swap tom-next carry adjustment in basis points, and verifies whether any Gilt leg sits inside its seven-business-day ex-dividend window. Approved tickets flow directly to the Portfolio Risk Ledger with exact wire amounts reconciled to Fedwire and Euroclear rounding standards.

## Key Institutional Formula

```text
P_decimal = Handle + (Ticks_32 ÷ 32) + (Eighths ÷ 256) | Invoice Wire = (Notional ÷ 100) × [P_decimal + AI(t_settle)]
```

## Worked Desk Example

Desk Scenario: Purchase $25,000,000 par of the 4.250% US Treasury Note due Nov 15, 2034 at a BrokerTec offer of '98-13+' on trade date Monday, June 29, 2026, for T+1 settlement Tuesday, June 30, 2026. 1. Fractional Quote Conversion: '98-13+' equals 98 + (13.5 ÷ 32) = 98 + (27 ÷ 64) = 98.421875 per $100 par, giving Clean Principal of $25,000,000 × 0.98421875 = $24,605,468.75 (where each '+' half-tick equals $3,906.25). 2. T+1 Accrued Interest: Coupon period May 15, 2026 to Nov 15, 2026 has 184 actual days; May 15 to June 30 spans 16 + 30 = 46 days (46 ÷ 184 = 0.25 exact), giving AI = $25,000,000 × (0.0425 ÷ 2) × 0.25 = $132,812.50 (0.531250 per $100 par). 3. Total DvP Settlement Wire: Dirty Price is 98.953125, requiring an exact Fedwire payment of $24,605,468.75 + $132,812.50 = $24,738,281.25. 4. Desk Takeaway: Financing the full $24,738,281.25 dirty wire overnight at 4.50% SOFR (ACT/360) costs $3,092.29 per day—nearly 0.79 half-ticks of daily funding hurdle.

## Did You Know?

US Treasury 32nds pricing traces back to colonial Spanish silver dollars ('pieces of eight'), which were physically divisible into halves, quarters, eighths, sixteenths, and thirty-seconds on early New York trading floors. Even after electronic order books pushed 2-year note granularity down to 1/256th of a point, Wall Street retained base-2 fractions rather than switching cash Treasuries to decimals.

## Key Takeaways

- Quote clean prices to isolate yield and spread movements from daily coupon accrual, but size repo funding against full dirty invoice proceeds.
- Master fractional 32nds math rapidly: 1/32nd equals $312.50 per $1M par, '+' (1/64th) equals $156.25, and '1' eighth-tick (1/256th) equals $39.0625.
- Align T+1 settlement (USTs, US corporates, Gilts, JGBs) against T+2 settlement (Bunds, Swiss Confederations, Eurobonds) when hedging cross-currency basis.
- Monitor UK Gilt seven-day ex-dividend windows (where Dirty Price < Clean Price) and TMPG repo fail penalties on scarce collateral.

## Mastery Check

**Q:** What decimal percentage of par corresponds to a US Treasury quote of 101-16?

- A. 101.16%
- B. 101.32%
- C. 101.50%
- D. 101.25%

<details><summary>Show Answer & Explanation</summary>

**Answer:** C — 16/32 equals 0.50, so 101-16 = 101.50% of par.

</details>

---
_Educational open-source textbook (CC BY 4.0) · Not investment advice._
