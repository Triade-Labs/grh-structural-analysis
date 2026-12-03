# N1 — Where the square-root scale comes from (accounting level)

**Status:** partly answered, at the level of an accounting of powers of x. Internal addendum Q1 v1.2 (Italian), ratified 1 Dec 2026. Claims C166–C180.

**Credit.** The mechanism was identified in the shortened proof (S) by **Hiroyuki Nashida**, *"Why is the Riemann hypothesis true?" The overall structure of the Sernau shortened proof — a guidebook to what is understood and what is not*, r7, 30 Nov 2026, CC BY 4.0, https://zenodo.org/records/24685460, §14. His analysis of S showed us where to look in the original archive (A). What follows for A is our own check of the Lean source; what is said about S is his, not checked by us on the S source.

**Earlier description for A.** The same balance had already been described for archive A by **Robin Zhang**, *A preliminary note on Alpöge's proposed proof of the generalized Riemann hypothesis*, hexagon:2611.00809v2 (22 Nov 2026): the error contributions of sizes x/m and m and the choice m ≈ √x (§1.3, p. 10); the error bracket (eq. 4.11, p. 53); and the parameter windows, including x^(1/2−ε) ≤ m ≤ x^(1/2+ε/2) and xm ≤ k (§6.1 and Lemma 6.1, pp. 67–69). In his note the author states that most of the text from §2 on was written with an AI model reading the Lean code of A, and that he cannot guarantee its faithfulness to the code. What is ours for A is the check on the Lean source in §2, with its declarations and claims.

## 1. In S (Nashida, §14; not checked by us)

- The step from the main inequality (⋆) to the bound on the prime sum leaves a term proportional to 1/m, where m is the number of lifts (`primeRemainder_le`). With m ≥ √x it gives x^(−1/2+6ε). According to Nashida, the exponent 1/2 comes from this term alone, not from the matching of the main terms.
- On the lower-bound side, two quantities equal to m enter the cost of denominators: the number of single lifts and the number of low Hodge–Tate jumps per lift. They meet in a condition of the form C·m² ≤ x·log²b (`New.Selmer.sum_clearingBound_add_padicValNat_le`). Two more conditions of the same type appear elsewhere.
- Not understood, according to Nashida: whether there is a reason beyond the count of powers of x. The m of the upper bound and the m of the lower bound are the same number but count different families, and no statement links them one to one.

## 2. In A (our check, archive A at `7cbf7a0`)

Path: `UpperTheory.Comparison₂.core_gm` [C178] → `ch_core` [C176], which applies `proposition_size_bound` [C177, C172], which proves `GrowthSizeBound` [C169]:

> gain · (Gx − 4x^(1/2+ε)) ≤ Err + (small term) ⟹ Gx ≤ x^(1/2+(C+3)ε),

where Gx is the growth of the prime sum and the gain coefficient is Q = nT·m·b, linear in m [C173].

- **Window.** `SizeWindows` [C166, C167] uses x^(1/2−ε) ≤ m ≤ x^(1/2+ε/2).
- **Error.** The error is bounded by a bracket [C168, C170] that contains:
  - a term nT·aE, with aE ≤ 2xb. Divided by Q it is at most 2x/m, and the proof controls it using the lower end of the window [C174];
  - a term m·(2n·m·b·x^ε), quadratic in m [C171]. Divided by Q it is at most m·x^(O(ε)), and the proof controls it using the upper end of the window [C175].
- **Data.** The data prescribe √(x·δ₁) ≤ m ≤ 2√(x·δ₁) with δ₁ = x^(−ε/8), so m ≍ x^(1/2−ε/16) [C179, C180]. We read the statement, not the proof that such data exist.

## 3. What this establishes

**Supported, quantitatively.** In A (as already described by Zhang, and checked by us on the source), as in S according to Nashida:
- the gain grows like m;
- one error contribution, after division by the gain, is bounded above by a term of order m, up to factors involving ε;
- another is bounded above by a term of order x/m.

These are upper bounds used by the proof, not proved asymptotic equivalences.

The proof controls both using a window around m ≈ √x. In an idealised form: with m = x^α the two contributions are x^(1−α) and x^α, and min over α of max(1−α, α) is 1/2.

**Confidence:**
- high for the balance in A (checked on the source by both models of the Triade);
- medium–high for the claim that the mechanism is common to A and S, because for S we rely on Nashida's reading.

**Not established:**
- that the window is necessary: the code shows that it suffices for the bounds used, not that no other construction could do better;
- that the term quadratic in m has the same mathematical origin in A as the cost of denominators in S (UNKNOWN; the derivation of the error bracket in A, through `each_unit_bound_statement` and `errX5at_le`, was not read);
- why the construction can reach m ≈ √x (existence of the data not read);
- why the main terms coincide. That is a separate question, untouched here.

We did not rebuild the Lean code.
