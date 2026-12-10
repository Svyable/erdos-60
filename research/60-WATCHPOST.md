# 60 watchpost — what to watch

## What happened

JenW1N submitted a counterexample to Erdős 60 on conjectures.io. The Lean
kernel VERIFIED it (Nov 13, 2026); manual review has not started; the reward
is INELIGIBLE pending review; the proof is not published. The locked bounty
is $1,161.66.

Every conjectures.io problem has both a proof task and a counterexample task
competing for one reward; first accepted answer takes it. A verified
counterexample that passes review closes the problem as disproved.

## What to watch

The single trigger is the **manual review outcome** on JenW1N's submission:

- **Review accepts** → the statement as formalized is false; the problem
  closes (disproved). This repo stays a record. No attack. (Note: it could
  still be a frozen-statement defect rather than a mathematical refutation
  — the distinction matters for whether the *intended* problem survives
  under a corrected statement, but the bounty is gone either way.)
- **Review rejects** → the problem reopens. The bounty unlocks and the
  proof task is live again. That is the day this repo becomes an attack
  repo.

Check the problem page and the results feed; the proof is unpublished, so
there is nothing to inspect until review moves.

## Attack shape (only if it reopens)

1. Pin the exact fc statement and the `extremalNumber` / C4-counting API —
   the catalog statement above is the contract.
2. First target: the fc `he_ma_yang` special case, proved in the literature
   for `n = q²+q+1` and sorry in fc. It is a proved special case and the
   natural beachhead; it does not close the full statement.
3. The full statement needs the general supersaturation argument (dependent
   random choice / convexity — the standard Erdős–Simonovits machinery).
   No part of that argument exists in our repos today.
4. Only then do `Challenge.lean` / `Solution.lean` / `comparator.json`
   land here. Do not write them first.

## What NOT to do

- Do not start Lean work while the review is pending: if the
  counterexample stands, the work is wasted.
- Do not treat the `he_ma_yang` special case as the bounty: it is a
  stepping stone, and a special-case proof does not close the catalog task
  unless the catalog task is exactly that special case (it is not).
