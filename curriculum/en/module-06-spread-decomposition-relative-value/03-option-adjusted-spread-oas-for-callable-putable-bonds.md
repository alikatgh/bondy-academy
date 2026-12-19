# Option-Adjusted Spread (OAS) for Callable & Putable Bonds

**Module 06:** Spread Decomposition & Relative Value  
**Level:** Desk Quant · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `YAS`](https://bondy.aulenor.com/app/)

> Stripping out embedded option cost via binomial interest-rate trees.

---

Z-Spread includes BOTH credit/liquidity compensation AND the compensation for any embedded option (like an issuer call). Comparing a callable bond's Z-Spread directly to a non-callable bullet bond makes the callable look falsely cheap.

Option-Adjusted Spread (OAS) models interest-rate volatility via a binomial/trinomial rate tree, values the embedded option, and solves for the pure credit spread net of option value: OAS = Z-Spread − Option Cost.

For an option-free bullet bond, Option Cost = 0, so OAS = Z-Spread. For a callable bond, Option Cost > 0 ⇒ OAS < Z-Spread. For a putable bond (investor owns the put), OAS > Z-Spread.

## Key Institutional Formula

```text
OAS = Z-Spread − Embedded Option Cost (in bps)
```

## Worked Desk Example

Callable IG bond has Z-Spread = +135 bps and embedded call option cost = 28 bps at 85bp rate vol. Pure credit compensation OAS = +107 bps.

## Mastery Check

**Q:** For a callable corporate bond, how does Option-Adjusted Spread (OAS) compare to Z-Spread?

- **A.** OAS is lower than Z-Spread
- **B.** OAS is higher than Z-Spread
- **C.** OAS always equals G-Spread
- **D.** OAS is always negative

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **A.** OAS is lower than Z-Spread

The investor is short the call option, so Z-Spread includes option compensation; stripping it out leaves OAS = Z-Spread − Call Cost < Z-Spread.

</details>
