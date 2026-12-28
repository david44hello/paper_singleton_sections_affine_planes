<!-- LIVE-LINKS-START -->
**Checked by two separate proof checkers: Lean 4 and nanoda. Statements compared with Comparator.**

All main theorems of the paper are proved using only Lean's three standard axioms, with no external results assumed.

| Check | What it tells the reader | Result |
| --- | --- | --- |
| Lean 4 | Lean's kernel checked the proofs. | Passed |
| nanoda | An independent kernel checked the exported proofs of the main theorems. | Passed |
| Comparator | The theorems that are proved are exactly the ones stated in the comparison file. | Passed |

Blog & proof news: https://mathpreprints.org/u/davegoel/lean/repo/paper_singleton_sections_affine_planes/
<!-- LIVE-LINKS-END -->

Theorem numbers as in version 1 of the paper.

# The k-Plane Visibility Conjecture Holds for Compact Sets of Packing Dimension at Most n-k+2
<!-- version 1.00 - State what is proved, how the statements are written and how to check them. -->

Dave Goel · [Version 1 of the paper](https://doi.org/10.5281/zenodo.25705665)

For a compact set `K` in `ℝⁿ` and a `k`-dimensional linear subspace `V`, the singleton section set `S_V(K)` consists of the points `x` of `K` for which the plane `x + V` meets `K` only at `x`. "Almost every `V`" refers to the rotation-invariant probability measure on the Grassmannian `G(n,k)`.

## What is proved

| Paper | Lean | Statement |
| --- | --- | --- |
| Theorem 1.2 | `KPlane.theorem_1_2` | For `1 ≤ k < n` and every compact `K`, `dim_H S_V(K) ≤ (n - k + dim_P K)/2` for almost every `V`. |
| Theorem 1.3, first part | `KPlane.theorem_1_3` | For `3 ≤ k < n` there is `ε > 0`, depending only on `n` and `k`, such that for every compact `K`, `dim_H S_V(K) ≤ n - k/2 - ε` for almost every `V`. |
| Theorem 1.3, second part | `KPlane.theorem_1_3_five` | For `n = 5`, `k = 3` and every compact `K`, `dim_H S_V(K) ≤ 5 - 3/2 - 1/125 = 3.492` for almost every `V`. |

These three statements are the ones in the [comparison file](RegistryChallenge.lean). The library also proves the [consequences](KPlaneVisibility/Corollaries.lean) that the paper names: the `k`-plane visibility conjecture for compact sets with `dim_P K ≤ n - k + 2`, the conjecture for `k = 2`, the general bound `n - k/2`, and the minimum of the two bounds, also for three-planes in `ℝ⁵`.

No result of the literature is assumed. Frostman's lemma, the uniformization theorem of Jankov and von Neumann, and the characterization of packing dimension by countable covers are proved in the [third-party files](THIRD_PARTY.md) that are included.

## How the statements are written

All definitions stand in [one file](KPlaneVisibility/Defs.lean). Hausdorff dimension is Mathlib's `dimH`. Packing dimension is defined there through packing measures, with values in `[0, ∞]`. The measure on `G(n,k)` is the image of the Haar probability measure of the orthogonal group `O(n)`. Lean proves that it is [a probability measure and invariant under rotations](KPlaneVisibility/Grassmannian.lean).

## What is not in Lean

The main theorems are proved in full. Some intermediate results of the paper are in Lean only in the form that the main theorems use:

- Theorem 5.1: only the consequence of the case `L = 0` that Section 4 uses. With `m = n - k`, it excludes the exponent `m + k/2` for `3 ≤ k ≤ 2m` ([`excl_low_hard`](KPlaneVisibility/ExclLowHard.lean)). The estimate for all Schwartz functions is not in Lean.
- Theorem 7.1: only the bound that Section 8 uses, for tests on singleton sections whose average has ball exponent close to `n` ([`high_projection`](KPlaneVisibility/HighProjection.lean)). The formula for all exponents and for general families of measures is not in Lean.
- Lemmas 2.1 and 5.2: only as estimates for Gaussian pairings at dyadic scales ([`pairing_bound`](KPlaneVisibility/Pairing.lean), [`low_annulus`](KPlaneVisibility/LowAnnulus.lean)), Lemma 5.2 for `L = 0`.

The results that the paper reports from the literature and from private correspondence, for example the sharpness of the conjectured bound, are not formalized. The proofs do not use them.

Several steps are proved in another way than in the paper. The [guide](WHAT_TO_READ.md) describes the differences, and the [claim map](CLAIM_MAP.tsv) leads from the paper's statements to the Lean theorems.

## How to verify

Install [Lean](https://lean-lang.org/install/) through `elan`. Then run in this folder:

```sh
scripts/check.sh
```

The script fetches Mathlib's compiled files, builds everything from the sources and checks the axioms. Its last line is `PASS Build, source scan and mapped declaration audit.` To compare the statements with the proved theorems, run `lake comparator` afterwards.

Copyright (C) Dave Goel 2026–now. All rights reserved for the new Lean files and documentation. Third-party files keep their own terms. See [LICENSE](../LICENSE) and [NOTICE](../NOTICE).
