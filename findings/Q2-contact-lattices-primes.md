# Q2 — Where the lattice side and the prime side meet in the original archive

**Status:** answered on one path (localization and mechanism), with declared limits. Internal addendum Q2 v1.1 (Italian), ratified 2 Dec 2026. Claims C220–C251.

**Credit.**
- **Hiroyuki Nashida**'s guidebook r9 (§12.2, pp. 85–86, and §12.3; Zenodo link UNVERIFIED, identified by its SHA-256: see SOURCES.md) asks, for the shortened proof, whether the quantities of the predicted-divisibility side and those of the gain and lower-bound side are linked by an identity after unfolding definitions (his U69), and finds that they are linked by the inequality `le_divisibilityBound`. His question is what led us to compare our reading of archive A with the shortened proof (§4).
- **Robin Zhang**'s note (hexagon:2611.00809v2, 22 Nov 2026, §4.5, pp. 50–51) already describes, for archive A, the general mechanism: the lattice is rescaled by a fractional ideal, local gains are compared with the prime-side sums, and a quantity τ_𝔭 accounts for the cost of restricting the lattice. For the rational primes p specified on p. 51 (unramified in E, of the inert type selected in his §3, in the range where the lower bound for valuations of period values is used), with 𝔭 a prime of K above p and c complex conjugation, his inequality reads: Σ_{j=1}^{m} g_{j,𝔭} − τ_𝔭 ≥ Σ_{j=1}^{m} Σ_{t∈T_𝔭} Σ_{ν≥1, ν odd} (a_t/p^ν − w_{j, c·Frob_𝔭^ν·τ_t})₊ − R_𝔭. The author states that most of his text from §2 on was written with an AI model reading the Lean code of A. Whether his g_{j,𝔭} and τ_𝔭 correspond to the gain and τ of `LinkG_at`, and to the joining step in `linkG_at_core`, is UNKNOWN. The localization in the Lean source and the reading of that joining step (§2) are ours.
- **James Shore**'s dataset `rh-proof-dependencies` v0.2.1 (`cone-decls`, `constants.csv.gz`) is what lets us say which declarations belong to the dependency graph of the final theorems.

What follows is our own reading of archive A at `7cbf7a0`, and a check of the shortened proof at `leanprover-community/riemann-hypothesis@22d546e5`. We claim no novelty or priority.

## 1. The question

The two estimates of the argument meet in an abstract inequality (`ch_top`; see [D1](D1-two-estimates.md)). Below that abstract layer, is there a declaration in A where a quantity of the lattice side and a quantity of the prime side are actually linked, and how is the link made?

We counted a link as found only if it is proved on the path of the final theorems (not received as a hypothesis), and if the step that joins the two sides was read in the proof (L3c).

## 2. What we found in A

**Where.** On the path of the final theorems, the input `LinkG` is supplied by `GlobalTheory.Top.closed_linkG_of_duty` [C221, C222] (the variant `GlobalTheory.Top.link_g` is not in the dependency graph [C223]), and is proved down to `linkG_at_core` [C232, C233]. The statement `LinkG_at` [C220] has two parts that matter here:
- a **lattice** part: at each place w away from the level prime, a local containment of the lattice `NuLat`, with an exponent given by a quantity τ_w;
- a **prime** part: at each place over an inert prime within the prescribed window, the prime-side local sums, minus allowed losses, are bounded by Σ gain − τ_w.

The quantity directly shared by the two parts is **τ**. The gain also reaches the lattice side through a distinct route, via the slopes of the lattice N (see [D1](D1-two-estimates.md)).

**What the prime-side sum is.** The "von Mangoldt class sum" of A is a truncated p-adic count, a sum over odd i of (a_T/p^i − weight)⁺ [C224]; it is not the von Mangoldt function itself.

**How the data are coordinated.** `gain` and τ are raw fields of the data [C225]. The property `ParametersFill` [C226, C227], a field of the family structure [C228], identifies them with explicit expressions `gainP`, `tauP` [C229, C230] (the gain only at places in the support, for primes in the prescribed classes, and for the indices of the lifts), built on the same p-adic orbit data as the prime-side sum `askP` [C231]. The expressions have the same form as the prime-side sum or a related one, with shifted parameters; they are not the same formula.

**The joining step (read in the proof).** In `linkG_at_core`, both parts are obtained after the same rewriting of τ through `ParametersFill` [C234, C235]:
- the lattice part from the containment `NuServed`, stated with `tauP`;
- the prime part from `Conclusion1` [C236, C237].

**The prime side.** `Conclusion1` (prime-side sums ≤ Σ gainP − tauP) is reduced, orbit by orbit of the Frobenius step, to an inequality between explicit expressions. Its proof combines an identity (askP + Mn = γ_p·a) [C238], an inequality obtained from identities and estimates, a lower bound on the density of the served orbits (an input of the family), and constant arithmetic. For large primes it also uses an exchange lemma on cyclic orbits of even order [C239, C240]; the small-prime branch uses the non-negativity of Mn in place of the exchange argument.

**The lattice side.** The constraint p^⌈τ⌉ is built into the local construction: at served places, a vector is in `NuLat` locally if and only if its image is in `NP` [C241], and `NP` is cut out by p^⌈τ⌉·M [C242]. A descent argument transfers the containment to the global lattice [C243, C244].

## 3. Reading (inference, medium confidence)

The two estimates are not compared only at the end: their constructions are coordinated upstream. The lattice is built locally so as to carry a quantitative constraint (p^⌈τ⌉); the gain, built on the same p-adic data as the prime-side sum, covers that constraint.

| Layer | What we found |
|---|---|
| Construction | coordination of the data (`ParametersFill`); local lattice model (`NP`) |
| Local proof | identity, inequalities, orbit combinatorics (large primes), descent |
| Upstream hypotheses | quantitative properties of the orbits (an input of the family) |
| Existence of the data | where the family fields (`ParametersFill`, the local lattice model) are supplied on the path |

We have not shown that the last two layers exhaust the mathematical content upstream.

There are two distinct routes from the gain and τ to the lattice side: τ through the local containment (this note), and the gain through the slopes of the lattice N ([D1](D1-two-estimates.md), branch 1).

## 4. Comparison with the shortened proof

Checked by ChatGPT (G) at `leanprover-community/riemann-hypothesis@22d546e5`, starting from Nashida's U69. On `lsernau/grh-lean@72fead1`, Nashida had already documented the local lemma `localPrimeSum_add_le_mul_tsum_partnerTerm_add` and the inequality `le_divisibilityBound` (r9, §12.2), and the definition of `gain` through `localPrimeSum` and the role of the inert primes (r9, §12.3). The two points below on S are therefore his. Ours are only the check of the same declarations on the community copy `leanprover-community/riemann-hypothesis@22d546e5` (claims C247–C251, with the line numbers of that copy) and the comparison with A.

- In S, `gain` is defined **directly** through local prime sums (`localPrimeSum`) [C247, C248], not as a field later identified with an expression.
- `divisibilityBound` [C249] is linked to the gain by a term-by-term comparison of series (`localPrimeSum_add_le_mul_tsum_partnerTerm_add`) [C250], aggregated over places in `le_divisibilityBound` [C251], which bounds `divisibilityBound` from below by gain/m minus explicit correction terms.

| | A | S |
|---|---|---|
| Definition of the gain | field coordinated through `ParametersFill` | direct expression |
| Data compared | weights, partners, orbits | weights, partners, diagrams |
| Local mechanism | coordination of the data and inequalities per orbit | term-by-term comparison of series |
| Final relation | inequality | inequality |

Inference (medium confidence): both constructions coordinate arithmetic quantities and predicted divisibility locally, through different formalisms. That the two mechanisms are mathematically equivalent is not shown. This does not answer U69 (an identity after unfolding definitions, in S): it offers the comparison with A.

## 5. What this does not show

- Where, on the path, the family fields that carry the coordination are supplied. The constructions we found (namespace `Inhab`, e.g. `recF_ex`, `latDefsZero`) are not in the dependency graph [C245, C246]; their absence establishes that these declarations are not in the covered dependency graph; it does not identify where the data are supplied.
- Where the lower bound on the density of the orbits comes from.
- The internal proofs of the constant arithmetic.
- Whether the mechanism is necessary, or new.

All statements rest on archive A as published, on the community repository of the shortened proof at `22d546e5` (archive `S-lc`, §4) and on Shore's export; we have not compiled the archives.
