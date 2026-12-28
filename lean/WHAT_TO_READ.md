# Guide to the proof
<!-- version 1.00 - Describe the definitions, the two proofs and the checks. -->

Read the [definitions](KPlaneVisibility/Defs.lean) and the [comparison file](RegistryChallenge.lean) first. They are about 100 lines and contain everything that the main theorems say.

The comments above the compared theorems name all hypotheses. All other comments of the library, also those at the head of a file, are short descriptions. They do not always repeat each hypothesis. What is proved is the Lean statement below the comment.

## Coordinates

Almost every `k`-plane is the graph `V_A = {(u, Au)}` of an `m × k` matrix `A`, where `m = n - k`. The map `P_A(u, v) = v - Au` has kernel `V_A` and takes the place of the orthogonal projection onto the complement of `V`. [Transfer](KPlaneVisibility/Transfer.lean) shows that a statement for Lebesgue-almost every matrix gives the statement for almost every plane, and [PermTransfer](KPlaneVisibility/PermTransfer.lean) reduces to matrices with entries in `[-1, 1]` by permuting the coordinates of `ℝⁿ`.

## Differences from the paper

- The mollifiers are Gaussians. The pairing `J` of the projected source with the projected test is a double integral of a Gaussian.
- Finite differences of the pairing over dyadic scales replace the subtraction of Taylor polynomials in Lemma 2.1. [SeqBound](KPlaneVisibility/SeqBound.lean) is the elementary lemma on sequences behind this. They also take the place of the Fourier annuli in Lemma 5.2.
- Section 8 needs the conditional projections of Section 7 only when the average has ball exponent close to `n`. There a determinant argument with several independent directions ([HighStart](KPlaneVisibility/HighStart.lean)) and repeated use of the pairing estimate in the quotient by a line ([HighProjection](KPlaneVisibility/HighProjection.lean)) replace the general Theorem 7.1.
- In Section 9 the three comparisons of cell masses are written as inequalities between the masses at all scales, up to sets whose mass decays like a power of the scale.

## Theorem 1.2

1. [Selection](KPlaneVisibility/Selection.lean): if many singleton sections are large, there is a measurable family of Frostman measures on them.
2. [Pairing](KPlaneVisibility/Pairing.lean): the pairing estimate in the place of Lemma 2.1, for Gaussians at dyadic scales and a given correlation exponent of the projected test. The bounds for the source at almost every matrix are in [SourceAE](KPlaneVisibility/SourceAE.lean).
3. [BoxTheorem](KPlaneVisibility/BoxTheorem.lean): the two comparisons of Section 3 for a set with a bound on its box counts.
4. [Packing](KPlaneVisibility/Packing.lean): from box counts to packing dimension by countable covers.
5. [Theorem12](KPlaneVisibility/Theorem12.lean): the printed statement.

## Theorem 1.3, first part

[StrictBox](KPlaneVisibility/StrictBox.lean) is the compactness argument of Section 4. It is enough to exclude each possible local dimension `d` of the average in `[m + k/2, m + k]`:

- the lower end, in [LowEasy](KPlaneVisibility/LowEasy.lean) for `2m < k` (this includes `m = 1`) and in [ExclLowHard](KPlaneVisibility/ExclLowHard.lean) for `k ≤ 2m`. The second case uses the annular estimate of Section 5, [LowAnnulus](KPlaneVisibility/LowAnnulus.lean). It is the consequence of Theorem 5.1 that Section 4 needs. Theorem 5.1 itself is not stated in Lean;
- the values in between, in [ExclMid](KPlaneVisibility/ExclMid.lean), Theorem 6.1;
- the upper end, in [ExclHigh](KPlaneVisibility/ExclHigh.lean), Theorem 8.1.

## Theorem 1.3, second part

[FiveRegular](KPlaneVisibility/FiveRegular.lean) gives uniform ball exponents close to `4.984` for the average and close to `1.984` for the projected tests, from Lemma 9.1 ([VaryingSource](KPlaneVisibility/VaryingSource.lean)) and [LowAnnulusFive](KPlaneVisibility/LowAnnulusFive.lean). A fibration ([FiveDefs](KPlaneVisibility/FiveDefs.lean)) describes the matrices that are fixed on a line or on a plane of the horizontal three-space. The three comparisons are in [FirstComp](KPlaneVisibility/FirstComp.lean), [SecondComp](KPlaneVisibility/SecondComp.lean) and [Entropy](KPlaneVisibility/Entropy.lean). The counts with lines and with planes are in [LineCount](KPlaneVisibility/LineCount.lean) and [PlaneCount](KPlaneVisibility/PlaneCount.lean). [FiveFinal](KPlaneVisibility/FiveFinal.lean) combines them.

## What the checks mean

Lean's kernel checks every proof. The [axiom report](PrintAxioms.lean) shows on which axioms the main theorems rest: propositional extensionality, classical choice and the soundness of quotients, the three standard axioms of Lean. The comparison file repeats the definitions and the three statements with open proofs. Comparator checks that the library proves exactly these statements. It cannot compare a Lean statement with the text of the paper. For that, read the definitions and the statements.

The project uses Lean 4.37.1 and Mathlib 4.37.1. See [third-party code](THIRD_PARTY.md) for the included files of others.
