# The n-k+1 Dimension Bound for Singleton k-Plane Sections Holds for Every Compact Set of Packing Dimension at Most n-k+2

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v2` (2026-12-28)  
**Permanent record:** https://mathpreprints.org/WHRFG.JNCXG  
**Preprint (Zenodo, v2):** https://doi.org/10.5281/zenodo.25714198  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25705664

## Abstract

For a compact set K ⊂ ℝⁿ and a k-dimensional linear subspace V, let S_V(K) be the set of points x ∈ K for which the affine plane x + V meets K only at x. Yuming He, in private correspondence, recently conjectured that, for 2 ≤ k < n, the Hausdorff dimension of S_V(K) is at most n-k+1 for almost every V. We prove this conjecture for every compact set K of packing dimension at most n-k+2. More precisely, for all 1 ≤ k < n and every compact K we prove that dim_H S_V(K) ≤ (n-k + dim_P K)/2 for almost every V, where dim_P is the packing dimension. For arbitrary compact sets this contains the earlier general bound n-k/2. For every 3 ≤ k < n we improve that bound by a positive amount that depends only on n and k. For three-planes in ℝ⁵, where the conjectured bound is 3 and the bound n-k/2 is 3.5, we obtain 3.492 for every compact set. For compact sets of larger packing dimension, the conjecture remains open in general.

## Contents

- `paper/singleton_sections_affine_planes_v2.pdf`: the paper (v2, 29 pages).
- `paper/singleton_sections_affine_planes_v2.tex`: its LaTeX source.
- `lean/`: the Lean 4 formalization.
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.
- The Lean 4 files and the documentation of this repository: Copyright (C) Dave Goel 2026–now. All rights reserved.
- Third-party Lean files listed in `NOTICE` and `lean/THIRD_PARTY.md` retain their original Apache License, Version 2.0 terms (see `lean/third_party/`).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1-lean`** — [`timestamps/v1-lean/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_singleton_sections_affine_planes/blob/main/timestamps/v1-lean/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1-lean/SHA256SUMS.txt`](https://github.com/david44hello/paper_singleton_sections_affine_planes/blob/main/timestamps/v1-lean/SHA256SUMS.txt) (137 files: lean/) | RFC 3161 (DigiCert): `2026-12-28 11:31:04 UTC` (verified) | Bitcoin (OpenTimestamps): submitted (pending block confirmation)
- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_singleton_sections_affine_planes/blob/main/timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](https://github.com/david44hello/paper_singleton_sections_affine_planes/blob/main/timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-28 07:45:50 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981967** (`2026-12-28 08:29:13 UTC`)
- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_singleton_sections_affine_planes/blob/main/timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](https://github.com/david44hello/paper_singleton_sections_affine_planes/blob/main/timestamps/v2/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-28 13:12:14 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982005** (`2026-12-28 13:25:17 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
