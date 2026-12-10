# Erdős 60 — C4 supersaturation (WATCHPOST)

## Problem (one line)

Erdős–Simonovits C4 supersaturation: in a graph on `n` vertices with more
edges than the extremal number for C4, the number of C4 subgraphs is at
least `c·√n` for some absolute `c > 0`.

## Conjectures.io

- https://conjectures.io/problems/erdos60-erdos-60

**Locked bounty: $1,161.66** (as displayed Dec 10; bounties float with TAO
and lock at submission).

**Nothing here is submitted or claimed on conjectures.io.** Sven signs up
later himself; any claim needs his explicit per-action approval.

## Exact statement (from the catalog)

`∃ c > 0, ∀ᶠ n, ∀ G : SimpleGraph (Fin n), extremalNumber n (cycleGraph 4) < G.edgeFinset.card → c * √n ≤ #{C4 subgraphs}`

## Status — DO NOT ATTACK YET

**WATCHPOST, not an attack.** JenW1N submitted a **counterexample** task:
Lean VERIFIED Nov 13, 2026, manual review UNREVIEWED, reward INELIGIBLE,
locked bounty $1,161.66, proof not published. Either a genuine refutation
or a frozen-statement defect — not determinable from public data.

This repo opens as an attack **only if review rejects** that submission.
If review accepts, the problem is closed (disproved) and this repo stays a
record of the watch, not a proof attempt.

## If it reopens

The fc `he_ma_yang` special case (proved in the literature for
`n = q²+q+1`, sorry in fc) is a separate formalization target and the
natural first step — it is a proved special case, not the full statement.
The full statement still needs the general supersaturation argument.

## Files

- `Erdos60.lean` — scaffold root, containing only a scaffold marker (see its header).
- `research/60-WATCHPOST.md` — what to watch, what the review outcome
  means, and the attack shape if it reopens.
- `formalization.yaml` — DRAFT Palomar metadata (fill repo/commit on tap).
- `lakefile.toml`, `lean-toolchain` — v4.35.0-rc2, Mathlib v4.35.0-rc2.
