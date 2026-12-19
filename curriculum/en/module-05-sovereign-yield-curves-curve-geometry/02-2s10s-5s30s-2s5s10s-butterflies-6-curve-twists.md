# 2s10s, 5s30s, 2s5s10s Butterflies & 6 Curve Twists

**Module 05:** Sovereign Yield Curves & Curve Geometry  
**Level:** Desk Quant · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `GC`](https://bondy.aulenor.com/app/)

> Bull/Bear Steepeners, Bull/Bear Flatteners, and Belly Butterfly curvature.

---

Principal Component Analysis (PCA) shows that ~98% of sovereign curve variance is explained by three factors: Level (parallel shift, ~85%), Slope (2s10s / 5s30s steepening or flattening, ~10%), and Curvature (2s5s10s butterfly, ~3%).

The four non-parallel slope regimes are: Bull Steepener (front end rallies faster on rate cuts), Bear Steepener (long end sells off on inflation/deficit fears), Bull Flattener (long end rallies on recession/flight-to-safety), and Bear Flattener (front end sells off on central bank hikes).

A 2s5s10s butterfly = 2 × y(5Y) − y(2Y) − y(10Y) measures whether the 5Y belly is cheap (high positive fly) or rich relative to the wings.

## Key Institutional Formula

```text
Slope (2s10s) = (y_10Y − y_2Y) × 100 bps  |  Fly (2s5s10s) = (2·y_5Y − y_2Y − y_10Y) × 100 bps
```

## Worked Desk Example

US curve at 2Y = 4.12%, 5Y = 4.28%, 10Y = 4.46%: 2s10s = +34 bps; 2s5s10s Fly = (8.56 − 4.12 − 4.46) × 100 = −2 bps (belly slightly rich).

## Mastery Check

**Q:** The Federal Reserve delivers surprise rate hikes, pushing 2Y yields up +35 bps while 10Y yields rise only +10 bps. What curve move is this?

- **A.** Bull Steepener
- **B.** Bear Steepener
- **C.** Bull Flattener
- **D.** Bear Flattener

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **D.** Bear Flattener

Yields rose (Bear) and 2s10s narrowed by 25 bps (Flattener) ⇒ Bear Flattener.

</details>
