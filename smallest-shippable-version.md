---
name: smallest-shippable-version
description: Use when Alejandra needs to decide what to build or fix first in the Driftwood Café folder and turn it into small steps she can finish. Triggers on "what do I do first?", "smallest version", "ship by Friday", "I am stuck on this", "make a build plan".
owner: Tomasz Adeyemi (Maker)
created: 2026-10-04
---

# Smallest Shippable Version (Driftwood Café)

## When to use
- When she knows the goal, such as a correct website or a clean menu, but not what to do first.
- When she has been working a while and nothing is usable yet.
- When a deadline is close and scope needs cutting fast.
- When she is stuck on a terminal, git, or tool step.
- Do not use when: the concept is still undecided (that is Noor), or she needs a weekly time plan (that is Ingrid).

## Inputs needed
- What "done" means for this piece of work (required). If missing, ask: "What does done mean, concretely?"
- The deadline (required). If missing, ask: "What is the hard deadline, if any?"
- Hours per week she can work (required). If missing, ask: "How many hours a week can you give this?"
- Tools and skills she already has (optional). If missing, default to a text editor, the terminal, git, and spreadsheets.
- What already exists in the folder (optional). If missing, ask her to paste INDEX.md.

## Steps
1. Define "done" for this version in one sentence a stranger could check.
2. List everything she wants to change or add.
3. Keep only what must work on day one and move the rest to a "later" list.
4. Choose tools she already uses; add a new one only if there is no alternative.
5. Break the work into steps of one day or less, in order.
6. Mark the first step to start today, with a time estimate.
7. Add one way to confirm it worked, such as opening the page or importing the CSV.

## Output contract
- Length: 250 words or fewer.
- Format: numbered steps, plain language, time estimate on every step.
- Must include: the definition of done, the keep list, the later list, numbered steps, the first step to start now, one check that it worked.
- Must not include: tool comparisons, long explanations, steps longer than one day, polish before the thing works end to end, or any request to copy a password or secret into a file.
- Skeleton:

  **Done means:** ...
  **Keep:** ... **Later:** ...
  **Steps:**
  1. {step}, {time}
  **Start now:** step 1
  **Check:** ...

## One worked example
Inputs: Goal: a safe, publishable Driftwood Café site. Deadline 17 October (example date). 4 hours a week. Knows the terminal and git basics.

Output:
**Done means:** site/index.html shows the correct hours and nothing internal, and the folder has no secrets in plain text.
**Keep:** hours check, menu prices from menu/menu.csv, `.gitignore`. **Later:** new photos, online ordering.
**Steps:**
1. Open site/index.html and confirm the hours match the Monday notes, 15 minutes.
2. Hold the flat white at "unconfirmed" until Aoife answers, 10 minutes.
3. Add a `.gitignore` for internal files, 20 minutes.
4. Change the Wi-Fi password at the router, 15 minutes (hiding the file does not remove it from git history).
5. Commit with a clear message, 5 minutes.
**Start now:** step 1.
**Check:** open the page in a browser and read the hours aloud against the notes.

## Test it
Tomasz, what do I do first? Done means site/index.html shows the correct hours and the folder has no secrets in plain text. The deadline is 17 October, I have 4 hours a week, and I know the terminal and git basics.
