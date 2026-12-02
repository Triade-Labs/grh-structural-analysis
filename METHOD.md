# Method

## 1. Kinds of statement

Every statement in the documents falls into one of three kinds:

- **EVIDENCE**: something observed in a source, cited with archive, commit, file and line, or with a bibliographic reference. Where it can be checked mechanically, it has a claim ID in `verify/claims.csv` (for example `[C013]`).
- **INFERENCE**: what we conclude from the evidence. It always carries a confidence level (high, medium, low), and it is never promoted to evidence later.
- **UNKNOWN**: what cannot be decided with the data we have. Open items are listed in [registers/UNKNOWN.md](registers/UNKNOWN.md).

Names alone are not evidence: the archive contains different declarations with the same short name. Every claim therefore uses fully qualified names, or a file and line.

## 2. Three levels of evidence about dependencies

| Check | What it establishes | Automated |
|---|---|---|
| **DOC** A declaration, or a given text, is at the cited file and line | The source says what we quote, at the cited commit. Nothing about dependencies or meaning | Yes |
| **L3a** The name is in J. Shore's dataset `cone-decls` (v0.2.1) | The declaration belongs to the **dependency graph** of the five final theorems. Absence means it is not in the graph, relative to that dataset and the theorems it covers. The dataset lists **source declarations**: constants that Lean generates, such as structure projections, are counted under the source declaration that produced them (shared auxiliary lemmas follow their own rule; see Shore's README). For such constants, the absence of their own name in `cone-decls` is not evidence (see §4); check them in Shore's `constants.csv.gz`, which lists every kernel constant in the export, structure fields included, with its own `in_cone` flag and theorem mask. The export contains the dependency cone at kernel-constant granularity (1,484,729 constants with `in_cone = true`), together with four constants outside the cone. It is not an inventory of all constants of the archive, so absence there has the same meaning as absence from `cone-decls`, at finer granularity. Both files give the same kind of evidence (membership in the dependency graph) at different granularity. | Yes for `cone-decls`; manual checks for `constants.csv.gz` |
| **L3b** The call is read in the source | There is a textual link between two declarations at a given line | Partly: the script checks that the text is present; what the call does is our reading |
| **L3c** The proof is read | We understand the mathematical mechanism, within the limits of our analysis | No |

Belonging to the dependency graph is not the same as being a step of the argument. A declaration can be referenced without carrying any mathematical weight. H. Nashida draws the same distinction (note r8, §7.5; see SOURCES.md). In our texts, L3a is always worded as "in the dependency graph", never as "used as a step".

We never claim **indispensability**: that a declaration could not be removed by rewriting the proof. Our data cannot establish it.

Each row of `verify/claims.csv` separates `verified_predicate` (exactly what the script checks) from `interpretation` (our reading). A PASS confirms the predicate only.

## 3. How a result is produced

1. One model reads the source and drafts the result.
2. The other model checks it against the source or the dataset, and raises **all** of its objections at once.
3. Every change triggers a new full reading.
4. The human coordinator ratifies the result, or does not.
5. Every public text, this repository included, follows the same steps, plus the coordinator's explicit authorization. Silence never counts as consent.

## 4. Known limits

- We have not compiled the archives. Formal validity rests on third-party checks (SOURCES.md).
- Shore's dataset is built from the archive published by the author. We analyse a mirror (archive A in SOURCES.md), which agrees with branch `original` of `leanprover-community/riemann-hypothesis` on 174,793 `.lean` files (same paths and hashes). We have not compared it directly with the archive on the author's site.
- **Granularity of the dataset.** `cone-decls` folds each project constant into the source declaration that produced it (Shore's README, "Method", at commit `70fbb2f`). A structure field used in a proof in the graph may therefore not be listed under its own name: `Ranks.m_add_three_le_k` is used in `GlobalTheory.SqTower.tower_alt_bis`, which is in the graph, but only the structure `Formalism.BasicNotions.Ranks` is listed (claims C140–C143). Presence of the parent does not tell which of its fields are used. Our absence claims (C096–C114) concern definitions and theorems, not generated constants. **Addendum (29 Nov 2026):** the dataset also provides `constants.csv.gz` (1,484,733 kernel constants, with `in_cone`, `thm_mask` and `depth`), which lists such fields under their own name. There, `Formalism.BasicNotions.Ranks.m_add_three_le_k` and `Formalism.BasicNotions.D7.T_win` have `in_cone = true` and `thm_mask = 31`, i.e. they are in the dependency graph of all five final theorems. We thank C. Yıldırım for pointing to this file (Polymath, `overall structure`, [message of 29 Nov 2026](https://rh-polymath.zulipchat.com/#narrow/channel/658828-overall-structure/topic/An.20outline.20of.20the.20shorter.20lean.20proof/with/644522390), Zulip registration required). **Re-check (2 Dec 2026),** prompted by an external adversarial review of this repository by a third AI model (Google Gemini), which pointed out that these claims had not been re-checked against `constants.csv.gz` and that the rule in `registers/ERRORS.md` was stated without this qualification: the 13 absence claims among C096–C114 concern source declarations (definitions and theorems written in the source); none of the 13 names occurs in `constants.csv.gz`, either as a full name or as the last component of another constant's name. Other earlier absence claims have not been re-checked systematically. Membership in the graph still does not show that a declaration is mathematically indispensable.
- **The extraction.** `cone-decls` and `constants.csv.gz` come from the same export by Shore. We have checked their published hashes (`SHA256SUMS`) and spot-checked names against the source, but we have not reviewed the extraction script; a defect in it would affect both files. Absence claims rest on the correctness of that export. This limit was also raised by the Gemini review.
- Our search of the literature is not exhaustive. "Not found" does not mean "new".
- Two AI models can share knowledge, assumptions and errors. Their agreement lowers the risk of unnoticed mistakes, but it is not independent validation.
- None of us is a professional mathematician.
