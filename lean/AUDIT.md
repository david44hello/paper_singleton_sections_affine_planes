# Kernel axiom audit

Lean reported dependencies for 31 distinct declarations in 26 mapped rows of CLAIM_MAP.tsv. Rows without a declaration: 0.

The permitted kernel axioms are `propext`, `Classical.choice` and `Quot.sound`. CLAIM_MAP.tsv describes the scope of each statement.

| Lean declaration | CLAIM_MAP.tsv lines | Kernel axioms |
| --- | --- | --- |
| `KPlane.ae_goodSource` | 12 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.box_theorem` | 14 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.combined_bound` | 8 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.combined_bound_five` | 9 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.conjecture_of_packingDim_le` | 5 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.conjecture_two` | 6 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.entropy` | 24 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.excl_high` | 21 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.excl_low_easy` | 16 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.excl_low_hard` | 18 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.excl_mid` | 19 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.first_comparison` | 24 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.five_contradiction` | 27 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.five_regular` | 23 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.general_bound` | 7 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.high_projection` | 20 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.instIsProbabilityMeasureGrassmannian` | 10 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.line_count` | 25 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.line_select` | 25 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.low_annulus` | 17 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.map_rotate_grassmannian` | 10 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.pairing_bound` | 11 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.plane_count` | 26 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.plane_select` | 26 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.second_comparison` | 24 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.selection` | 13 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.strict_box` | 15 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.theorem_1_2` | 2 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.theorem_1_3` | 3 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.theorem_1_3_five` | 4 | `Classical.choice`, `Quot.sound`, `propext` |
| `KPlane.varying_source` | 22 | `Classical.choice`, `Quot.sound`, `propext` |
