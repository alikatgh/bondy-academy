# Convexity: The Second-Order Curvature Advantage

**Module 04:** Interest Rate Risk: Duration, DV01 & Convexity  
**Level:** Desk Quant · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `RISK`](https://bondy.aulenor.com/app/)

> Why linear duration understates rallies, overstates selloffs, and how callable bonds turn negatively convex.

---

Duration is a straight tangent line to a curved price-yield graph. For small moves (±5 bps), duration is accurate. For large moves (±100–200 bps), you must add the second-order Convexity term: +½ × Convexity × (Δy)².

Option-free bonds possess POSITIVE convexity: regardless of whether yields rise or fall, (Δy)² is positive, so convexity always improves your actual P&L relative to the linear duration estimate.

Callable bonds and agency MBS exhibit NEGATIVE convexity near their strike/call price: as yields drop, price appreciation caps out near the call price while downside remains uncapped.

## Key Institutional Formula

```text
ΔP / P ≈ (−ModDur × Δy) + (0.5 × Convexity × Δy²)
```

## Worked Desk Example

30Y bond with ModDur = 16.5, Convexity = 360. For Δy = +1.00% (+100 bps): Duration = −16.50%, Convexity = +0.5 × 360 × (0.01)² = +1.80%. Net change ≈ −14.70% (180 bps better than linear duration!).

## Mastery Check

**Q:** For an option-free 30Y Treasury experiencing a +100 bps yield jump, how does positive convexity affect price change vs. the linear duration estimate?

- **A.** Makes the loss larger
- **B.** Cushions the loss (smaller price drop)
- **C.** Has zero effect above 50 bps
- **D.** Reverses duration sign

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **B.** Cushions the loss (smaller price drop)

Positive convexity adds +½ × C × (Δy)² > 0, softening price declines when yields jump and amplifying gains when yields fall.

</details>
