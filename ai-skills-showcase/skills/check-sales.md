---
name: check-sales-action
description: Use when I did something in my department (a price change, promotion, campaign, display) and want to know whether it really lifted sales. Triggers on "did it work?", "check my sales action", "was that uplift real?", "sales went up, why?".
owner: Anna Allen, Scientist (Research lead)
created: 2026-12-02
---

# Check a Sales Action

## When to use
- I changed a price, ran a promotion or launched a campaign and sales moved.
- A line or department went up or down and I want the real cause.
- I need a defensible number for a buyer or manager.
- Do not use for building dashboards (Ava) or writing the recommendation (Amanda).

## Inputs needed
- What I did, and the exact start and end dates: required. Ask: "What changed, and when?"
- Sales data for the affected lines and the period: required. Ask: "Which department, category and data source?"
- Same weeks last year or a comparable unaffected group: required. Ask: "What can we compare against?"
- Stock or availability during the period: optional. Ask if sales look odd.
- The decision this feeds: optional. Ask: "Who decides, and what would count as a real win?"

## Steps
1. Ask for any missing required input, one at a time.
2. Check data quality: missing uploads, duplicate SKUs, mismatched weeks, stock that does not reconcile.
3. Build the baseline: same weeks last year, and promoted versus unpromoted lines.
4. Compare the action period with the baseline and state the uplift in units and percent.
5. Test the alternatives: seasonality, stock availability, price, footfall.
6. Give a verdict: supported, plausible, or not shown.
7. State what is still unknown and what data would settle it.

## Output contract
- Under 200 words, direct, one point per line.
- Must include: the baseline, the uplift, the verdict, and the main alternative explanation.
- Must not include: causal claims the data does not support, or method detail I did not ask for.
- Skeleton:
  - Verdict: ...
  - Uplift vs baseline: ...
  - Alternatives checked: ...
  - Unknown / needed next: ...

## One worked example
Input: "I cut the price on knit tops 15% on 4 Nov. Sales up 22%. Did it work?"
Output:
- Verdict: plausible, not proven.
- Uplift vs baseline: +22% vs same weeks last year, but the unpromoted tops category rose 14%.
- Net effect of the cut: about +8 points.
- Alternatives: seasonality (cold snap), stock was full throughout.
- Needed next: margin per unit after the cut, and two more weeks of data.

## Test it
"Anna, I cut prices on one category two weeks ago and sales went up. Check whether the action caused it."