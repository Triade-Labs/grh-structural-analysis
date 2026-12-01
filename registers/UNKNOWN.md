# Open questions (UNKNOWN)

These are the questions we cannot settle with the data we have. An item closes only on new evidence, and every closure is recorded in CHANGELOG.md.

| ID | Question | Status |
|---|---|---|
| U-ORIG | Are the four candidate mechanisms IN1–IN4 original? (IN1 common-space factorisation of theta integrals with non-vanishing via Rallis; IN2 comparison of arithmetic volumes through injections with subexponential loss; IN3 logarithmic bound on the maximal slope of the Lie bundle; IN4 mean-slope inequality with corank control) | Open. Specialist question |
| U-L4 | Is any ingredient indispensable, i.e. not removable by rewriting? | Open. Our method cannot decide it |
| U-MIRROR | Is the analysed mirror identical to the archive published on the author's site? | Matches the community's `original` branch; not compared with the author's site |
| D1.a | What role does the divisibility (`LinkDIV`) play in the branch that produces the lower estimate (`latF`, `frameRealF_of''`)? | **Partly answered** (H. Nashida, replicated in part by us): only conjuncts 0, 4, 5, which do not contain the divisibility constant, are used there. Their mathematical content is not yet read; arithmetic independence of the two branches is not established. See findings/D1a-linkdiv-in-the-lower-branch.md |
| U5 | Is Rubinstein's Proposition M4 (zeta paper v2, §III.11) the same statement as `TheoremFSharp`? | **Answered in one direction**: the conclusion of `TheoremFSharp` follows from M4 through `FrameLA1` for all data admitted by the Lean statement, with the same normalization of slopes (deduction from the statements, not formalized in Lean; assumes M4). Whether M4 covers configurations that no frame data satisfy is not decided. See findings/U5-M4-and-TheoremFSharp.md |
| D1.b | Where do `QuotientSlopeBoundsWith` and `LossBounds` come from? | Open |
| D1.c | Are the mass and volume inputs where the covolume bound enters? | Inference, medium–low confidence |
| U12 | Are the cohomological techniques of the original and of the shortened proof the same? | Open. Both contain a global weighted sum over finite sets of primes (see below); the same summation form does not imply the same mechanism |
| U12.b | Do the original and the shortened proof have the same main inequality? | Not established. According to Nashida (r8, §8.3–8.4), the constant c₁ has the same value provided the prime d is the same; the main term has the same form, but it is averaged over different sets with different weights, and equality of values was not verified. "Same architecture, not the same inequality" is a structural summary, not a proof of non-equivalence |
| N1 | Why the constraint m ≤ 2√x (Nashida, §7.6)? | **Partly answered (accounting level).** In both proofs the gain grows like m; after division by the gain, one error contribution is bounded above by a term of order m (up to factors involving ε) and another by a term of order x/m; the proofs control both with a window m ≈ √x. For S this is H. Nashida's analysis (guidebook r7, §14); for A we checked it on the source (`GrowthSizeBound`, `proposition_size_bound`). Not established: that the window is necessary, that the term quadratic in m has the same origin in A and S, and why the data can reach m ≈ √x. See findings/N1-square-root-scale.md |
| HG3 | How does the original archive bound from below the slope of the domain lattice, given that Huang (hexagon:2611.00833, Hyp. 4.4.7) indicates a quantitative arithmetic Hilbert–Samuel theorem at a fixed degree as necessary? | **Answered on one path.** By an exact formula (Gram determinant of Weyl modules) and a hook-length bound, explicit and uniform in x; the asymptotic slope bound `SlopeLowerBound` is not in the dependency graph. Open: upstream independence from Hilbert–Samuel; role of Hilbert–Samuel in Zhang's §4.3; correspondence with Zhang's lattices. See [findings/HG3-domain-slope.md](../findings/HG3-domain-slope.md) |

Global weighted sums over primes:
- in the original, `UpperTheory.Top.VVle` (archive A, `Development/AutomorphicArithmetic/CharacterBoxes/ExistsPageN.lean:12–49`);
- in the shortened proof, Σ_{l∈T} rowBudget(l)·log l ≤ B₀ for every finite set T of primes, via `exists_length_shaOdd_le` (`lsernau/grh-lean@72fead1`, `grh-compact/src/New/Selmer/FitTwistsExist.lean:38–54`).

These references are not yet in `claims.csv`.
