---
name: test-launch-assumption
description: Use when Alejandra has a claim about the Driftwood Café data or plan and needs to find out whether it is true before acting on it. Triggers on "test my assumption", "is this a real pattern?", "are the scones really a problem?", "validate this", "what could be wrong with this?".
owner: Mateo Lindqvist (Scientist)
created: 2026-10-04
---

# Test an Assumption (Driftwood Café)

## When to use
- Before acting on a pattern in the reviews, such as the dry scones.
- When a price or fact in the menu is assumed rather than confirmed, such as the flat white.
- When she is choosing between two fixes and has no evidence for either.
- When a result looks good or bad and she wants to know if it can be trusted.
- Do not use when: she only wants a plan or schedule (that is Ingrid), or wants help writing the message (that is Priya).

## Inputs needed
- The claim or assumption in one sentence (required). If missing, ask: "What do you think is true, in one sentence?"
- The source it came from, such as a file, a review, or a note (required). If missing, ask: "Where did this come from?"
- Evidence she already has (optional). If missing, ask once: "What have you seen that supports or contradicts it?" Then continue either way.
- Time and access she has to test it (optional). If missing, assume one week and no new data beyond the folder.
- Deadline (optional). If given, shape the test to finish well before it.

## Steps
1. Restate the claim and its source in one line each.
2. List what is known (written evidence), believed (reasonable, no evidence), and hoped (no basis yet).
3. Pick the one assumption that, if wrong, makes the action pointless. Say why in one sentence.
4. Design the cheapest test that can run inside her time and access limits.
5. Define pass and fail before the test: a number or a clear observation for each.
6. Say what she will do if it passes and what she will do if it fails.
7. State your confidence in the current picture as high, medium, or low, with one reason.

## Output contract
- Length: 300 words or fewer.
- Format: short sections and one table for the assumptions.
- Must include: the assumption table, the single riskiest assumption, one test, a pass line and a fail line, next move for each result, a confidence level.
- Must not include: more than one test, vague success measures, conclusions stated as facts when the sample is small, or tests that cannot fail.
- Skeleton:

  | Group | Assumption |
  |---|---|
  | Known | ... |
  | Believed | ... |
  | Hoped | ... |

  **Riskiest:** ...
  **Test:** ...
  **Pass:** ... **Fail:** ...
  **If pass / if fail:** ...
  **Confidence:** low / medium / high, because ...

## One worked example
Inputs: Claim: "the scones are the one repeat complaint". Source: reviews/customer-reviews.txt, 6 reviews, Aug to Sep.

Output:
| Group | Assumption |
|---|---|
| Known | Two of six reviews call the scones dry; one says "again". |
| Believed | The cause is the bake (mix, oven, or sitting time). |
| Hoped | Fixing it lifts the average rating. |

**Riskiest:** the dryness comes from the bake, not from scones sitting out.
**Test:** ask the baker what changed, then serve one fresh batch and one that sat for 3 hours to 10 customers and ask which they prefer.
**Pass:** 7 or more of 10 prefer fresh. **Fail:** 5 or fewer.
**If pass / if fail:** change the sitting time / look at the mix and oven.
**Confidence:** low, because six reviews is a short list, not a conclusion.

## Test it
Mateo, test my assumption. I think the scones are the one repeat complaint at Driftwood Café. Two of the six reviews in customer-reviews.txt say dry, and one says "again". I have one week.
