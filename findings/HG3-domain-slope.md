# HG3 — How the original archive bounds the slope of the domain lattice

**Status:** answered on one path, with declared limits. Internal addendum Huang–G3 v1.1 (Italian), ratified 1 Dec 2026. Claims C181–C219.

**Credit.**
- **Chenxin Huang** (hexagon:2611.00833, §4.4.6–4.4.7) identified the difficulty examined here. In his reading of the argument, the lower bound for the slopes of the lattices of sections needs a quantitative arithmetic Hilbert–Samuel theorem at a fixed degree (his Hypothesis 4.4.7): the asymptotic theorem does not suffice, because the variety, its dimension and the field vary with x.
- **Robin Zhang** (hexagon:2611.00809v2) already describes the structure of the domain lattice (§4.1, pp. 29–30): algebraic automorphic forms on a definite unitary group, a finite double quotient, coefficients in the integral Weyl module generated from the highest-weight vector by divided-power operators. His §4.3 (pp. 34–42) guided our search in the source.
- **James Shore**'s dataset `rh-proof-dependencies` v0.2.1 (`cone-decls`) is what lets us say which declarations the final theorems use.

What follows is our own check of archive A at `7cbf7a0`. We claim no novelty or priority: we do not know whether others have described the same mechanism.

## 1. The question

How does A bound from below the slope of the lattice of forms on the domain side of the slope comparison, and does it use an asymptotic bound, a bound at a fixed degree, or something else?

## 2. What we found in A

**Hilbert–Samuel, as used downstream.** `Prov.HS` [C186, C187] is the conjunction of nine arithmetic Hilbert–Samuel statements. In our reading of their statements, each conclusion compares intersection numbers, or an intersection number with an arithmetic volume defined as a `limsup` [C188, C189]. None of the nine is a bound at a fixed degree with explicit error.

**The asymptotic slope bound is not in the dependency graph.** A states and proves an asymptotic lower bound for the mean slope of lattices of sections, `HilbertSamuel.SlopeLowerBound` (for every ε, for all large n) [C181]. Neither the statement, its proof, its conditional assembly nor the statement it is derived from is in the dependency graph of the final theorems [C182–C185].

**The domain lattice.** `(D.fm u).lat 0` is a Hermitian lattice in a structure `MemberForms` [C190, C191], whose embedded basis spans the subspace `A.Mu0` of vector-valued functions on a finite set of classes [C192]. It is linked formally to the lattice of the divisibility comparison: `MramL` is its preimage in the space of `Nu u` [C212–C214]. Its slope and maximal slope enter `Places_at`, together with the slopes of `Nu u` and the lengths of the map M → N [C215–C217], and are bounded in `SlopesM_at` [C218, C219].

**An exact formula.** `ColSlopeEq` states an **equality**: the slope of `lat 0` is an explicit term in log T_u plus a sum of standard slopes indexed by τ [C193–C195]. A standard slope is −log det(G)/r, where G is the Gram matrix of an integral basis of the Weyl module of the corresponding weight for the Fock inner product, normalized by the squared norm of the highest-weight vector (`MuStd`, `stdGram`) [C196].

**Explicit bounds.** `StdSlopeLow` bounds a standard slope below by −(|ν|·log N + log c_ν), and `HookBound` gives 1 ≤ c_ν ≤ (ν₀ + N)^(N(N−1)/2) [C197, C198]. Both are proved in A [C199–C201]; `standard_slope_lower` is proved from a lower bound for a Gram matrix, Gram duality and the nabla basis of the dual Weyl module.

**Assembly.** `familySlopeLowerOpen_of_std` combines three distinct inputs, `StdSlopeLow`, `HookBound` and `ColSlopeEq` [C202, C203]; `lower_slope_inequality_family` applies it to the whole family [C204–C207]. The result, `SlopeLow`, is an explicit lower bound for the slope of `lat 0` in terms of the column data, with no limit and no threshold in the degree [C208, C209]. Downstream, for each numerical constant Cn there is C such that, for every datum D satisfying `SlopeLowerOpenPart D` (the hypothesis supplied by the step above) and every x ≥ max(Cn, 1), the conclusion holds [C210, C211]. The weights are tied to x, but the bound holds at every admitted weight.

## 3. What this establishes

**Supported (medium–high confidence).** On the path examined, the lower bound for the slope of the source lattice of the comparison comes from an exact formula, the Gram determinant of Weyl modules, and a combinatorial bound on hook lengths, and it is uniform in x. The explicit derivation examined here does not invoke a quantitative Hilbert–Samuel theorem among its direct inputs; whether such a result is needed upstream remains unverified. Within these limits, the difficulty described in Huang's Hypothesis 4.4.7 does not arise on this path.

**Inference (medium confidence).** Huang's route goes through holomorphic forms on Shimura varieties of positive dimension, where sections of line bundles on flag varieties call for Hilbert–Samuel. A works with forms on a finite set of classes (Zhang, §4.1): the base has dimension zero and only the fibre remains, and sections of a line bundle on a flag variety are a Weyl module (Borel–Weil), whose slope can be computed exactly. The identification with Borel–Weil is ours, from names and structure; it is not stated in the source. The finiteness of the set of classes does not by itself imply that every geometric difficulty in the fibres disappears.

**Open question.** Zhang names the initial lattices M_α as the object of the covolume bounds (p. 34) and writes that A bounds their mean slope "using the arithmetic Hilbert–Samuel formula" (pp. 41–42). We would like to understand which role Hilbert–Samuel plays with respect to the exact computation above: for instance for M′_α, for the maximal slope, or for heights. This is a question, not a correction: the two descriptions may concern different lattices or different levels of the same construction.

**Not established.**
- That no dependency upstream of `standard_slope_lower`, `hook_length_bound` or `column_lattice_exact_slope` uses Hilbert–Samuel: `cone-decls` lists declarations, not edges.
- The correspondence between Zhang's M̃_α, M_α, M′_α and the lattices formalized in A.
- That Hilbert–Samuel is unnecessary in the whole construction. Only one path was examined.

We did not rebuild the Lean code.
