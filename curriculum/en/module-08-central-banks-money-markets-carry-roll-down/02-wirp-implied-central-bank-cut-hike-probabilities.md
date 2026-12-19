# WIRP: Implied Central Bank Cut & Hike Probabilities

**Module 08:** Central Banks, Money Markets & Carry / Roll-Down  
**Level:** Desk Quant · **Estimated Time:** 8 min · **Interactive Lab:** [Bondy `GTMM`](https://bondy.aulenor.com/app/)

> Extracting meeting-by-meeting probabilities from Fed Funds Futures and OIS swaps.

---

World Interest Rate Probability (WIRP) translates Fed Funds Futures and Overnight Index Swaps (OIS) into exact market-implied policy rates and 25 bp hike/cut probabilities for every upcoming FOMC, ECB, BoE, SNB, and BoJ meeting.

If the current effective Fed Funds rate is 4.33% and the post-meeting OIS rate prices 4.18%, the market implies −15 bps of easing — equal to a 60% probability of a 25 bp cut (15 / 25 = 60%).

Bond rallies happen not merely when central banks cut, but when actual cuts exceed the path already priced into WIRP!

## Key Institutional Formula

```text
P(25 bp Cut) = (Current Rate − Implied Meeting Rate) / 0.25%
```

## Worked Desk Example

Current policy rate = 4.25%; OIS implies 4.05% after next meeting. Priced move = −20 bps ⇒ 80% probability of a 25 bp cut.

## Mastery Check

**Q:** If OIS swaps price −12.5 bps for the upcoming FOMC meeting, what is the implied probability of a 25 bp rate cut?

- **A.** 12.5%
- **B.** 25%
- **C.** 50%
- **D.** 75%

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer:** **C.** 50%

12.5 bps / 25 bps = 50% implied probability of a 25 bp cut (and 50% hold).

</details>
