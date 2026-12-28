# DEBRIEF-math-erdos1062

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solution of the second part of Erdős Problem #1062 (the density of fork-free sets is irrational)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 4. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Let f(n) be the largest size of a subset of {1, ..., n} in which no element divides two distinct other elements. How large can f(n) be? Does f(n)/n tend to a limit, and is the limit irrational? The claim covers the second question: the limit exists and is irrational.

Source: https://www.erdosproblems.com/1062 (posed: Erdős; Lebensold gave bounds between 0.6725 n and 0.6736 n).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/1062.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `e77bdc9905e65e2c3d2946846c5d484d54536e08`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claim

**Mira Leung**, using Gemini, named in the project's metadata as an AI coding agent, with human-directed problem selection, review and verification, submitted 2026-12-11 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000004.

By its README the development proves an exact formula for f(n) through an upper bound over a grid of powers of 2 and 3 and a matching construction, computes the limiting density, and then proves that density irrational through a long chain of Diophantine approximation, with files named for Roth and for a subspace theorem. The project is the subdirectory erdos-1062 of the repository; the count of Lean files is for that subdirectory, and it is by far the largest of this person's three projects on this board.

Artifacts, pinned:

- a public repository: github.com/miraleung/formal-conjectures-proofs at commit 798fdcdd43327c4e27dc3955d86882a850cde1f6 (2026-12-22); licence Apache-2.0 by its README; terms not read; 257 Lean files; no lakefile at the root

Status on the problem page as of 2026-12-28: listed as open, with a Lean formalisation recorded; not marked accepted by the site.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.
4. **Only the second of the problem's two questions is formalised and claimed** (EG4): a named reader states whether the claimed exact formula answers the problem's first question as posed, and whether the second part is the whole of what Erdős asked there

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos1062.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
