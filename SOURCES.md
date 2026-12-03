# Sources

## Code

| Name | Repository | Version | Role |
|---|---|---|---|
| A (original) | [`CocoSgt/riemann-hypothesis-lean`](https://github.com/CocoSgt/riemann-hypothesis-lean/tree/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4) (mirror of L. Alpöge's archive; author's announcement: https://alpo.ge/remark.pdf) | `7cbf7a0c32fca1badf05931879a37c3f8a2b03b4` | Primary source of the findings |
| A, community copy | [`leanprover-community/riemann-hypothesis`](https://github.com/leanprover-community/riemann-hypothesis), branch `original` | `40e56bab` | Agrees with the mirror on 174,793 `.lean` files (same paths and hashes) |
| S (shortened proof) | [`lsernau/grh-lean`](https://github.com/lsernau/grh-lean/tree/72fead1) (L. Sernau) | `72fead1` | Used only for comparison |
| S, community repository | [`leanprover-community/riemann-hypothesis`](https://github.com/leanprover-community/riemann-hypothesis/tree/22d546e5c8797ac7da5bd6ef5a606b9238b93332), branch `main` | `22d546e5c8797ac7da5bd6ef5a606b9238b93332` | Used only for the comparison in findings/Q2 |

## Dependency dataset

J. Shore, [`rh-proof-dependencies`](https://github.com/james-shore/rh-proof-dependencies) v0.2.1, `cone-decls.txt.gz`: 804,912 names of project declarations used by the kernel proof terms of the five final theorems.
- SHA-256 `b0c968a99cd89ab1aa8db9d4af2f69722810903181d6f6094553e3420b02f297`, published in the repository's [`SHA256SUMS`](https://github.com/james-shore/rh-proof-dependencies/blob/70fbb2fc21fed8de3c02d9f6df0b6067bf22e879/SHA256SUMS) (commit `70fbb2fc`).
- Downloaded by `verify/verify.py` from the v0.2.1 release; see `verify/sources.json`.
- Same release, `constants.csv.gz`: every kernel constant in the export (1,484,733 rows; 61,941,660 bytes), with `in_cone`, `thm_mask` and `depth`. SHA-256 `2964f5236046325ac7884906cb9517b0aa582330dd48a07eef291cb579444820`, as published in the same `SHA256SUMS`. Used by hand for structure fields (METHOD.md §2 and §4); not downloaded by `verify.py`.

## Third-party certifications (not replicated by us)

- Archive A: the final theorem is Mathlib's `RiemannHypothesis` and uses only the three standard axioms. Source: joint statement by Lean FRO and the Mathlib Initiative, 21 Nov 2026, as reported by others. We have not consulted it ourselves.
- Shortened proof S: independent build and kernel checks reported at https://math.mit.edu/~drew/shortgrh/ (A. Sutherland) and https://mrubinst.github.io/grh-lean-compact-check/ (M. Rubinstein). Reported by others; we have not consulted these pages directly.

## Expositions and notes (all declare some AI assistance)

- M. Rubinstein, *The Alpöge–Claude proof of the Riemann hypothesis explained for the Riemann zeta function*, v2, 22 Nov 2026, https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/.
- R. Zhang, *A preliminary note on Alpöge's proposed proof of the generalized Riemann hypothesis*, hexagon:2611.00809v2, 22 Nov 2026, 76 pages; also on the author's page at ihes.fr/~rzhang. Our copy: PDF SHA-256 `81b11a64cb4d1085a1ad91231febde6b0cceb290492db79228ae685335842a22`. The author states that most of the text from §2 on was written with an AI model reading the Lean code of A. Read in full on 3 Dec 2026 by both models; it was first used only for selected sections. Credited in findings/N1, D1, U5, Q2 and HG3.
- C. Huang, *An Arakelov-theoretic perspective on the Alpöge–Claude argument on RH, after Calegari–Dimitrov–Tang*, hexagon:2611.00833 (platform v1, 23 Nov 2026; PDF stamped v3).
- H. Nashida, *What does the main inequality (⋆) assert?*, r8, 27 Nov 2026, CC BY 4.0, https://zenodo.org/records/24575852.
- H. Nashida, *"Why is the Riemann hypothesis true?" The overall structure of the Sernau shortened proof — a guidebook to what is understood and what is not*, r7, 30 Nov 2026, CC BY 4.0, https://zenodo.org/records/24685460. Reads `lsernau/grh-lean@72fead1` (300,000-line edition). Used for §14 (the number of lifts m and the exponent 1/2).
- H. Nashida, same guidebook, r9, 2 Dec 2026, CC BY 4.0, https://zenodo.org/records/24685460 (the same record is given above for r7; that this link leads to r9 is UNVERIFIED, as Zenodo could not be reached from our tools on 3 Dec 2026; the identity of our copy rests on its PDF SHA-256 `a5658ba38d7b9b033577bc4bb2eb437f1123737a77fe83865bafee8203ab2154`). Read in full on 3 Dec 2026 (it was first used only for §12.2, U69, which led to the comparison in findings/Q2). For the shortened proof the guidebook already documents, among other things: the roles of the dividing factor c_B (§10.2, §10.3, §10.5); the normalisation at the trivial twist and the degenerate case of the seesaw identity (§3.3.4, App. C); the exponent 1/2 coming only from the 1/m term (§6.4, §14); `le_divisibilityBound` as an inequality, and U69 (§12.1–§12.2); the role of the inert primes and the definition of `gain` through `localPrimeSum` (§12.3); c₁ = −1 − c_CS (§6.5, §13); the parameters of `star_inequality` (§8.1); the remark, quoting Rubinstein's outline v1.5.7, that the product formula by itself only compares size with denominators (§8.3). Where our notes overlap with these points, the guidebook is the source.
- A. Brenner, *The Riemann Hypothesis via Multiplicity Chains: An Exposition and Lean 4 Companion to the Alpöge–Claude Proof*, 27 Nov 2026.
- rh-lean-roadmap (`docs/src/book/main.tex`, commit `c7755c1`).

## Community

G.R.H. Polymath, https://rh-polymath.zulipchat.com (registration required).
