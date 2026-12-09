# Research status

**Version 1.0 · 8 December 2026**

| Assertion | Present evidence |
|---|---|
| Positive-characteristic bound for arbitrary regular sequences, all degrees strictly below the characteristic | Candidate proof presented; not established. The proposed construction of triangular identities for every regular sequence depends on the comparison below. |
| Monomial extraction and simultaneous Betti comparison | Classical implication from the full inductive data, including the triangular identities. The original regular sequence is fixed before the containing ideal is chosen. |
| Lex replacement and shorter regular sequences | Conditional on the existence of those data for every maximal regular sequence. Mermin–Murai gives the pure-powers step. Caviglia–Kummini transfers the assertion for every ideal of the fixed section to the original sequence. |
| Characteristic-zero statement | The two-prime argument is a classical implication from the positive-characteristic conjecture. OpenAI had already stated this conclusion in Corollary 1.2 of its Betti preprint. |
| Formal verification | Formal verification in Lean is in progress. The conjectured bound, including its hypotheses and the characteristic-zero consequence, has not been fully formally certified. |

## Principal unresolved mathematical comparison

At each nontrivial induction step fix the central simple algebra before choosing any finite right module. For every such module, every Sylow subgroup and every required projective plane, restrict the descended, idempotent-projected, alternating Tor class along the actual maps of the construction. Section 9 records these pullback identities in ordinary algebraic K-theory (source label `actualclass`).

Sections 4–5 supply a map of primary homotopy types, a specific path after pulling it back to the cover, and a finite-coefficient comparison natural under algebraic pullback. Section 10 uses these data to define a preimage of that particular class. To validate the induction, all of these maps must give the stated identity for the same class and cover. Comparing virtual ranks alone loses the Euler information used in Section 6. The group on the cover also determines the precision of the finite exponent.

An independent check of that chain would address the principal mathematical reservation. The numerical index congruence, the conditional homological transfer and finite examples do not resolve this reservation. The manuscript presents an AI-generated candidate proof. Specialist corrections are welcome.
