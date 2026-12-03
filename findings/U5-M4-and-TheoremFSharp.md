# U5: Rubinstein's Proposition M4 and `TheoremFSharp`

**How this note was produced.** Drafted and checked by two AI models, ChatGPT (OpenAI) and Claude (Anthropic), and reviewed by the human coordinator, as described in [METHOD.md](../METHOD.md).

**Scope.** Archive A, commit `7cbf7a0`, folder `src/Formalism/HarderNarasimhan/`. M. Rubinstein, *The Alpöge–Claude proof of the Riemann hypothesis explained for the Riemann zeta function*, version 2 (working draft, 22 Nov 2026), Part III, §III.11, Proposition M4 (p. 201), with Definition M2 (p. 200) and §9, Remarks (4)–(5) (pp. 221–222). Link in [SOURCES.md](../SOURCES.md). The title page states that the text was written by AI models at Rubinstein's behest.

**Question.** Rubinstein's table of correspondences (§9, p. 220) matches Proposition M4 with `TheoremFSharp` and `TheoremF`, "with `FrameLA1` for the rank bound". He also states that his proof of M4 is not a translation of the Lean proof. We compare the two **statements** and ask whether the conclusion of `TheoremFSharp` follows from M4. We do not compare proofs.

**Result in one line.** Same conclusion. The hypotheses of `TheoremFSharp` imply, through `FrameLA1`, the rank hypothesis of M4. Hence the conclusion of `TheoremFSharp` follows from M4 for all data admitted by the Lean statement, with the same normalization of slopes. This is a deduction from the statements, checked by both models; it is **not** formalized in Lean, and it assumes that M4 and the facts it relies on, such as the slope filtration (C6), are correct.

## 1. The two statements (EVIDENCE, level DOC)

- `Formalism.HN.TheoremFSharp` is defined at `StatementFrameF.lean:64` [C144]; its conclusion is at line 99 [C145]: s − (1 − δ)⁻¹·(4u·log(1 + HH/u) + (η + 4√e)·HH) ≤ μ(cc).
- Proposition M4 concludes μ(Q) ≥ s − (1 − δ\*)⁻¹·(4s_p·log(1 + R/s_p) + η\*·R), where s_p·log(1 + R/s_p) means 0 if s_p = 0. In Lean, division by zero gives 0, so for u = 0 the term 4u·log(1 + HH/u) is 0 as well.

| Item | Proposition M4 | `TheoremFSharp` | Comparison |
|---|---|---|---|
| Field | number field without real embeddings | `[NumberField K] [IsTotallyComplex K]` | same |
| Sources | finite nonempty W; lattices Λ_w of rank d_w ≥ 1 | `Fintype I`, `Nonempty I`; submodules `N i`; only Σ card(ι i) > 0 | Lean admits rank-0 sources |
| Target, maps, heights | Q of rank D ≥ 1; β_w(Λ_w) ⊂ Q; ht(β_w) ≤ h_w whenever β_w ≠ 0 | `cc`; `(N i).map (B i) ≤ cc`; `htMap … ≤ h i` whenever `B i ≠ 0` | same (D ≥ 1: see §3) |
| Mean s | defined as the weighted mean of μ(Λ_w) − h_w | hypothesis: s is at most that mean | Lean more general on this item |
| s_p | defined as max_w(μ_max(Λ_w) − h_w − s) | hypothesis: u ≥ 0 and μ_max − h ≤ s + u | Lean more general on this item |
| R | R > 0 with s − μ_min(Q) ≤ R | HH ≥ 0 with s − μ_min(cc) ≤ HH | Lean admits HH = 0 |
| η, δ | η\* ≥ 0, 0 ≤ δ\* < 1 | η ≥ 0, 0 ≤ e ≤ 1/4, 0 ≤ δ < 1 and (1 − δ)·card(κ ⊕ κ₁) ≤ card κ [C146] | correspondence η\* = η + 4√e, δ\* = δ |
| **Rank hypothesis** | **abstract**: for every α ∈ [0, 1] and subspaces V°_w with Σ(d_w − dim V°_w) ≤ α·Σ d_w, the span Σ β_w(V°_w) has codimension ≤ (η\* + 4α)·D/(1 − δ\*) | **not a hypothesis**: frame conditions at one complex place v, on matrices `Ball i` whose top block is Y′⁻¹·(matrix of `B i` at v)·Y i [C147] | different form; linked in §2 |

"More general on this item" refers to single parameters, not to the whole theorem: the rank hypotheses have different forms.

## 2. From the frame conditions to the rank hypothesis of M4 (INFERENCE, high confidence as a deduction)

`FrameLA1` (`StatementFrameF.lean:11` [C148]) states: under the frame conditions, if Σ(dim − dim N_i) ≤ ε·Σ dim, the orthogonal complement of Σ B_i(N_i) in H has dimension at most (η + 4ε + 4√e)·dim H [C149]. It is proved (`frame_linear_algebra_first`, `FrameLinearAlgebraFirst.lean:77` [C150]), and `TheoremFSharp` is obtained from it (`theoremFSharp_of`, `TheoremFSharp.lean:168` [C151]; `frame_theorem_sharp`, line 388 [C152]). All are in the dependency graph [C153–C158].

Take the data of `TheoremFSharp`, H = ℂ^(κ ⊕ κ₁), π : H → ℂ^κ the projection onto the first block, D = card κ, and K-subspaces V°_w as in M4.

1. Put N_w = Y_w⁻¹·(V°_w ⊗_{K,v} ℂ). Extension of scalars and the invertible Y_w preserve dimensions, so the hypothesis of `FrameLA1` holds with ε = α.
2. The frame conditions of `TheoremFSharp` are those of `FrameLA1` with B_w = `Ball w`. For S = Σ_w `Ball w`(N_w): codim_H S ≤ (η + 4α + 4√e)·dim H.
3. π is surjective, so codim π(S) ≤ codim_H S.
4. π ∘ `Ball w` = Y′⁻¹·M_w(v)·Y_w, so π(S) = Y′⁻¹·((Σ_w β_w(V°_w)) ⊗_{K,v} ℂ), and codim π(S) = codim_{V′} Σ_w β_w(V°_w).
5. (1 − δ)·dim H ≤ D gives codim_{V′} Σ_w β_w(V°_w) ≤ (η + 4√e + 4α)·D/(1 − δ).

This is the rank hypothesis of M4 with η\* = η + 4√e and δ\* = δ. The deduction was proposed by one model and checked by the other.

## 3. The remaining cases (INFERENCE, high confidence as a deduction)

- **s strictly below the mean.** Raise every h_w by Δ = mean − s ≥ 0. Then s is the exact mean, the height bounds still hold, the new s_p is at most u − Δ ≤ u, and R and the rank hypothesis are unchanged. Since x·log(1 + R/x) increases in x, M4 gives the conclusion of `TheoremFSharp`.
- **Rank-0 sources.** They carry no weight in the mean and no image; apply M4 to the others (a nonempty family, since Σ card > 0). The rank hypothesis for the subfamily follows from §2 applied to the whole family.
- **Rank-0 target.** Excluded by the hypotheses: in the proof of `theoremFSharp_of`, card κ = 0 forces all `Ball i` to vanish and contradicts the Hilbert–Schmidt condition (`TheoremFSharp.lean:179` [C159], level L3b).
- **HH = 0.** M4 holds for every R > 0; letting R → 0⁺ gives μ(Q) ≥ s, which is the conclusion of `TheoremFSharp` for HH = 0.

## 4. Normalization of slopes (EVIDENCE, level DOC)

- `realize` (`StatementMaj.lean:78` [C160]) sends V to a real Euclidean space with coordinates the real and imaginary parts of (X v)⁻¹ times the coordinates at v; `vecAt` takes the coordinates in the basis b through the embedding v (line 18 [C161]). The squared norm is the sum over the infinite places of a positive definite Hermitian form, as in Definition M2.
- `PlLat` gives rank over ℤ equal to [K:ℚ] times the rank over K (`StatementPl.lean:81` [C162]), that is n₀·r₁; it is proved by `place_lattice_structure` [C163].
- `muDef` (`StatementPl.lean:64` [C164]) is −(2/(n₀r₁))·log covol − log 2 + log|disc K|/n₀, which is (III.310). `muMax` and `muMin` match (III.311), and `htMap` (line 60 [C165]) matches (III.312), since n₀/2 is the number of infinite places of a totally complex K.

## 5. What this does not show

- No formalization in Lean; we have not compiled the archive.
- The deduction assumes the correctness of M4 and of the facts it cites, which we have not checked.
- We do not decide whether M4 covers configurations that no frame data can satisfy (relative scope of the two theorems).
- The proofs of `FrameLA1` and `theoremFSharp_of` were not read, except the fragment cited above.

## 6. Context

C. Yıldırım has published a Claude-assisted check of the numbered statements of Parts I–II of the same text against the Lean code (Polymath, `overall structure`, topic "An outline of the shorter lean proof", 28 Nov 2026; Zulip registration required). Proposition M4 is in Part III, so the two checks have complementary declared scopes.

**Earlier exposition (Zhang).** R. Zhang, *A preliminary note on Alpöge's proposed proof of the generalized Riemann hypothesis*, hexagon:2611.00809v2 (22 Nov 2026), Lemma 4.2 and Proposition 4.3 (pp. 43–45), states and proves a structurally corresponding mean-slope inequality with corank control, with the same error term 4u·log(1 + H/u) + (η + 4√e)·H divided by 1 − δ. We have not shown that his statement and `TheoremFSharp` are formally equivalent. He relates the corank lemma to finite normalized tight frames (J. J. Benedetto and M. Fickus, 2003); this is a precedent for the frame analogy, not for the inequality, whose originality remains open (U-ORIG, IN4). In his note the author states that most of the text from §2 on was written with an AI model reading the Lean code of A, and that he cannot guarantee its faithfulness to the code.

Status in [registers/UNKNOWN.md](../registers/UNKNOWN.md): U5, answered in the direction stated above.
