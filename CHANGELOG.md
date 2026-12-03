# Changelog

## Unreleased

- Attribution to H. Nashida's guidebook r9, read in full on 3 Dec 2026. `SOURCES.md`: the r9 entry now lists the points on the shortened proof that the guidebook already documents. `findings/Q2-contact-lattices-primes.md`: the points on S documented by Nashida on `lsernau/grh-lean` (r9 §12.2–§12.3) are credited to him; ours are only the check on the community copy and the comparison with archive A. `verify/claims.csv`: the source of C247–C251 now also cites r9 §12.2–§12.3 (statements, levels and checks unchanged). `registers/ERRORS.md`: the attribution error and its cause (partial reading of r9) recorded. `SOURCES.md`: the Zenodo link of r9 marked UNVERIFIED. No claim changed.
- New finding `findings/Q2-contact-lattices-primes.md`: where the lattice side and the prime side meet in archive A, below the abstract inequality. In `LinkG_at`, through the shared quantity τ (the gain reaches the lattice side also via the slopes of N), joined in `linkG_at_core`; the data are coordinated by `ParametersFill`. Comparison with the shortened proof, prompted by H. Nashida's question U69 (guidebook r9, §12.2): there the gain is defined directly and linked to `divisibilityBound` by a term-by-term comparison. 32 claims added (C220–C251), including 5 on the community repository of the shortened proof (new archive `S-lc` in `verify/sources.json`). Q2 added to the register; Nashida's guidebook r9 added to SOURCES.md.
- Corrections after an external adversarial review by a third AI model (Google Gemini, 2 Dec 2026). `registers/ERRORS.md`: the rule on absence from the dataset qualified (source declarations vs generated constants), and the error recorded. `METHOD.md`: scope of `constants.csv.gz` (the export contains the dependency cone at kernel-constant granularity plus four constants outside it; it is not an inventory of the archive); re-check of the 13 absence claims among C096–C114 against `constants.csv.gz` (none of the names occurs); new limit on the unreviewed extraction script. `findings/HG3-domain-slope.md`: heading "not used" reworded as "not in the dependency graph". No claim changed.
- New finding `findings/HG3-domain-slope.md`: how archive A bounds from below the slope of the domain lattice. The difficulty was identified by C. Huang (hexagon:2611.00833, Hyp. 4.4.7); the structure of the domain lattice is described by R. Zhang (hexagon:2611.00809v2, §4.1). In A the bound comes from an exact formula (Gram determinant of Weyl modules) and a hook-length bound, uniform in x; the asymptotic bound `SlopeLowerBound` is not in the dependency graph. 39 claims added (C181–C219). HG3 added to the register.
- New finding `findings/N1-square-root-scale.md`: where the square-root scale comes from, at the level of an accounting of powers of x. The mechanism was identified in the shortened proof by H. Nashida (guidebook r7, §14); we checked the corresponding balance in archive A. 15 claims added (C166–C180). N1 updated in the register (Partly answered, accounting level). Nashida's guidebook added to SOURCES.md.
- METHOD.md §4: link to C. Yıldırım's Polymath message on `constants.csv.gz` added to the acknowledgment.
- METHOD.md and SOURCES.md: Shore's `constants.csv.gz` added as the source for structure fields and other generated constants (same L3a evidence, finer granularity); example `D7.T_win`. Pointed out by C. Yıldırım.
- New finding `findings/U5-M4-and-TheoremFSharp.md`: Rubinstein's Proposition M4 (zeta paper v2) compared with `TheoremFSharp`; the conclusion of `TheoremFSharp` follows from M4 through `FrameLA1` (deduction from the statements, not formalized in Lean). 22 claims added (C144–C165). U5 added to the register.
- METHOD: granularity of Shore's `cone-decls` (generated constants such as structure projections are folded into their source declaration; absence of their own name is not evidence). Four claims added (C140–C143).
- New finding `findings/D1a-linkdiv-in-the-lower-branch.md` (first analysis by H. Nashida; partly replicated): which conjuncts of `LinkDIV_at` the lower estimate uses.
- The step from `joint_a_ramified_holds` to `Data.SlopeIneq` through `Frame_at` documented; `IdentU` correction in D1 (observation by H. Nashida).
- 17 claims added (C123–C139). D1.a and N1 updated in the register; our public question marked as answered.

## First public release: 27 Nov 2026

Release candidate `39df2d1` ratified by the coordinator, after review by both models (G P4/91–P4/96).

### Preparation

- First version of the repository: README, METHOD, the D1 finding (the two estimates and the path from the Sha bounds to the final theorem), registers, sources.
- `verify/`: 122 claims, `verify.py` with PASS/FAIL/UNVERIFIED outcomes, offline unit tests.
- Review G P4/91 applied: exit codes 0/1/2/3 with tests; `--refresh`; documented limits (commit pinned by URL, cache keyed by URL); new evidence level DOC for declarations and text at a line, separate from L3a; `verified_predicate` and `interpretation` columns; three claims added (C120–C122); CONTRIBUTING.md; links in SOURCES.md and questions/.
- Review G P4/93 applied: dataset size now checked; docstring aligned with the documented limits; CONTRIBUTING aligned with the project's procedure for public replies; direct link to our public question.
- Based on internal documents ratified by the coordinator on 27 Nov 2026 (addendum D1 v1.7; Italian report v1.3).
