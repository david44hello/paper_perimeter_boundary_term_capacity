Folded into A Positive Fraction of Every Drum's Modes Obeys Pólya's (1954) Conjecture, and So Do All Riesz Means from Order 19/20, https://doi.org/10.5281/zenodo.25660977

# Perimeter Gives the Exact Boundary Term of Heat Trace and Riesz Means Precisely When Interior Cracks Have Negligible Capacity

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-26)  
**Permanent record:** https://mathpreprints.org/QVTJG.JHSFC  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25661665  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25661664

## Abstract

On a bounded Lipschitz domain the Dirichlet heat trace and the Riesz means ∑_j (E − λ_j)_+^σ of the Dirichlet eigenvalues λ_j, for every order σ > 0, have two-term asymptotics in which the second term is proportional to the surface area. We determine when this boundary term is correct for an open set U ⊂ ℝ^d, d ≥ 2, of finite positive volume and finite perimeter, without any regularity of its boundary. First we prove a one-sided result for every such set. As the energy tends to infinity or the time to zero, the amount by which the volume term exceeds the Riesz mean or the heat trace is, to leading order, at least the term given by the perimeter. Then we prove that it is asymptotically equal to this term if and only if the interior cracks of U have negligible capacity. By interior cracks at scale h we mean the part of the complement of U where the average of 1_U over a centered Gaussian of width h is at least 1/2 + τ, which can contain more than literal cracks. The condition is that for every fixed 0 < τ < 1/2 this part has capacity o(h) as h ↓ 0, where capacity is taken for the quadratic form ∫(|v|² + h²|∇v|²). The same condition characterizes equality for the heat trace, for the heat content and for the Riesz mean of each positive order, so equality for one of them implies equality for all. Convex sets satisfy it. Removing a closed flat disk of codimension one from the interior of a set changes neither volume nor perimeter, but the resulting set violates it. For sequences of domains whose boundary size, measured by averaged translations, is asymptotically the same at every fixed scale, convergence to the corresponding sharp value at one positive energy and one positive order implies it at all positive energies and orders. We do not obtain a sharp second term for the number of eigenvalues itself, which is the case σ = 0. For every fixed set as above, however, and all fixed b > 1 and 0 < ε < 1/2, a positive fraction of the ranks j in [N, bN], for all large N, have eigenvalues λ_j above the prediction of Weyl's law for the larger rank obtained from j by adding 1 − ε times the predicted perimeter correction to the counting function.

## Contents

- `paper/perimeter_boundary_term_capacity_v1.pdf`: the paper (v1, 13 pages).
- `paper/perimeter_boundary_term_capacity_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-26 16:45:44 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981707** (`2026-12-26 16:53:14 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
