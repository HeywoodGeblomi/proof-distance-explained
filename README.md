# How far apart are two proofs?

> **Folded and archived.** This repository has been folded into [HeywoodGeblomi/proof-distance-lean](https://github.com/HeywoodGeblomi/proof-distance-lean), which is now the front door for this work. This repository is archived (read-only) and kept as the record; nothing in it was deleted or changed apart from this note.

This is a plain-English note on a small experiment. The technical details live in a companion private repo, [proof-distance-lean](https://github.com/HeywoodGeblomi/proof-distance-lean). The idea comes from a preprint by Nikolaos Nikolaou, [*How Far Apart Are Two Proofs?*](https://arxiv.org/abs/2611.31811) (arXiv:2611.31811).

## The short version

We took two proofs of the same lemma and asked how far apart they are. The answer depends on how you look.

At the axiom level, they look identical. Both proofs of `growthTwoToOne`, and both proofs of `aTie`, depend on the same three Lean axioms: `propext`, `Classical.choice`, and `Quot.sound`.

If you only count the constants each proof mentions directly, they look very different. The Jaccard distance is 0.277 for `growthTwoToOne` and 0.953 for `aTie`.

If you follow the full chain of dependencies, they look almost the same again. Each proof pulls in roughly 1,900 shared core Lean constants, and the distance drops to about 0.0005. How deep you follow the dependencies decides the answer.

## The numbers

Jaccard distance is one minus the share of items that appear in both sets: 0 means the sets are the same, 1 means they share nothing.

| lemma | compared | Jaccard distance |
|---|---|---|
| growthTwoToOne | axioms | 0 |
| growthTwoToOne | direct constants | 0.277 (46 vs 35) |
| growthTwoToOne | full dependency chain | 0.0005 |
| aTie | axioms | 0 |
| aTie | direct constants | 0.953 (42 vs 3) |
| aTie | full dependency chain | 0.0005 |

The proofs themselves come from [a-to-ratio-lean](https://github.com/HeywoodGeblomi/a-to-ratio-lean) at commit `c9bc7a4`. Proof A is the original `decide` proof already in that repo. Proof B is a second proof we wrote, using Lean's `decide +kernel` option. We did not change a-to-ratio-lean.

The high direct-constant distances are mostly bookkeeping, not a new mathematical idea. `decide +kernel` tucks the decidability machinery into one auxiliary lemma (`_proof_1_1`). That makes the two proof terms look very different if you only count what they mention on the surface, especially for `aTie`, where proof B's term is almost just a pointer to that lemma (3 constants versus 42). Once you follow the dependencies through that lemma, you land back in the same machinery, and the distance nearly vanishes.

## Honest caveats

This is a first, plain measure, not a finished comparison. Each lemma has one hand-made pair: proof B was written by us, because a-to-ratio-lean has only one proof per lemma. The work uses Lean 4.35.0 and no Mathlib. We did not run the preprint's tests of the properties a measure needs before it is safe to optimize against.

## What the preprint says about this kind of measure

The preprint's closest measure to our "full dependency chain" number is Dependency-Jaccard (§4.3): the Jaccard distance between the transitive dependency closures of two proofs. In the paper's kernel study, that measure scores 9.5 out of 10 on the ten properties the author argues a measure needs before it is safe to optimize against (Table 3). It gets a full mark on the first nine properties and a half-mark on the tenth, informal applicability. No measure in that table scores a perfect 10. (In the Lean/Mathlib replication the same measure scores 9/10; see Table 8.)

The technical companion, with the Lean extractor, raw output, and commands to reproduce the numbers, is the private repo [proof-distance-lean](https://github.com/HeywoodGeblomi/proof-distance-lean).
