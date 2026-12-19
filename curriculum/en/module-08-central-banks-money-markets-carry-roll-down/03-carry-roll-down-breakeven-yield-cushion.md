# Carry & Roll-Down + Breakeven Yield Cushion

**Module 08:** Central Banks, Money Markets & Carry / Roll-Down  
**Level:** Desk Quant · **Estimated Time:** 9 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Quantifying how much yields can rise before your 1-year total return turns negative.

---

On an upward-sloping yield curve, holding a bond for 12 months generates TWO tailwinds if the curve stays unchanged: (1) Carry (yield earned above funding/cash) and (2) Roll-Down (the bond ages from e.g. 7Y to 6Y, rolling down to a lower yield and appreciating in price!).

Roll-Down return ≈ ModDur × (y_T − y_{T−1}). Total 1Y Carry + Roll tells you the expected excess return in a static-curve world.

Dividing Total Carry + Roll by Modified Duration gives the Breakeven Cushion in basis points: the exact amount yields can rise over the next year before wiping out your carry and roll gains.

## Key Institutional Formula

```text
Roll-Down ≈ ModDur × (y_T − y_{T−1})  |  Breakeven Cushion (bps) = Total Carry & Roll (bps) / ModDur
```

## Worked Desk Example

7Y bond (ModDur = 6.0y) has +45 bps Carry and +75 bps Roll-Down (12.5 bp curve slope × 6.0) = +120 bps total. Breakeven Cushion = 120 / 6.0 = +20 bps.

## Mastery Check

**Q:** A 5-year duration bond generates +100 bps of combined 1-year Carry & Roll-Down. How much can its yield rise over 1 year before total excess return hits zero?

- **A.** +5 bps
- **B.** +20 bps
- **C.** +50 bps
- **D.** +100 bps

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** +20 bps

Breakeven Cushion = +100 bps / 5.0y ModDur = +20 bps.

</details>
