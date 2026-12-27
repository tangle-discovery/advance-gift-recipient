# Neutral referee verdict — EFX advance-recipient theorem

Statement reviewed: the given Lean theorem (k people, n old goods, additive nonneg values, EFX old allocation; voluntary welfare-maximizing bundle trade along p; unenvied recipient r receives the future gift; biconditional EFX-test for all nonnegative extensions). Reviewed from the statement alone; no solution or sketch consulted.

**Overall verdict: TRUE.** All four high-risk parts hold. Short proofs below; ~100k adversarial computational checks agree (the two local test scripts and their logs are outside this distribution).

Notation: B_j = old bundle of person j; T i j = total i j = i's value for B_j; N_j = post-trade bundle of j = B_{p j} plus the gift iff j = r.

## Part 1 — welfare-maximizing voluntary p also admits an unenvied r: TRUE

- Existence of p: the voluntary set is nonempty (identity: T i i <= T i i) and finite (subset of k! permutations), so a welfare maximizer exists; condition 2 is satisfiable by choice.
- Existence of r: under p, build the **strict**-envy digraph on persons, edge i -> j iff T i (p j) > T i (p i). If every vertex had in-degree >= 1, a finite digraph contains a directed cycle i1 -> i2 -> ... -> i_t -> i1. Rotate the post-trade bundles along the cycle (q = p composed with the rotation rho, rho(i_s) = i_{s+1}): each member strictly gains (T_{i_s}(B_{p i_{s+1}}) > T_{i_s}(B_{p i_s}) >= T_{i_s}(B_{i_s}) by p's voluntarity), non-members unchanged; hence q is voluntary with strictly larger welfare — contradicting maximality. So the strict-envy graph is acyclic, some r has in-degree 0, i.e. forall i: T i (p r) <= T i (p i) — condition 3.
- This argument uses only nonneg additive values; it does **not** need the old-EFX hypothesis. Ties are harmless (weak envy makes no strict edge); it applies to **every** maximizer, so ties among maximizers cannot hurt.
- Hand-built attacks (all verified computationally): 2-cycle matrix T = [[0,10],[10,0]] (swap is the maximizer, no envy remains); 3-cycle T with rows (3,4,5),(5,3,4),(4,5,3) — identity has a full envy cycle, the rotation is voluntary with welfare 15 > 9, so a maximizer kills the cycle; 4-cycle (1,2,3,4),(4,1,2,3),(3,4,1,2),(2,3,4,1); all-ties and tie-heavy 2-person matrices. **No matrix where a maximizer lacks an unenvied r.** Exhaustive over all total matrices in {0,1,2}^{k*k} for k = 2, 3 (19,764 matrices) and 60k random matrices for k = 4, 5, 6 (values 0-9): every maximizer on every matrix admits an unenvied r.

## Part 2 — biconditional exactness: TRUE

**Necessity (=>):** instantiate `fair (n+1) v b` at envier i != r, envied j = r, good castSucc g with a g = p r. The deleted-bundle sum is exactly (T i (p r) - w i g) + v i (gift) and the own-bundle sum is T i (p i); the inequality rearranges to precisely `v i (Fin.last n) <= w i g + (T i (p i) - T i (p r))`. No other pair is invoked.

**Sufficiency (<=):** complete case analysis over (envier i, owner j, deleted good g'):
- (i != r, j = r, g' old g in B_{p r}): (T i (p r) - w i g) + v i gift <= T i (p i) is *equivalent* to the threshold for g — the only binding constraint, quantified over exactly the g with a g = p r.
- (i != r, j = r, g' = gift): leaves B_{p r}; need T i (p r) <= T i (p i) — condition 3, v-independent.
- (i != r, j != r, g' old): old EFX gives (B_{p j} - g) <=_i B_i (envied person p j); voluntarity gives B_i <=_i B_{p i}; chain.
- (i = r, any j, g' old): (B_{p j} - g) <=_r B_r <=_r B_{p r} <= N_r (gift nonneg).
- (i = j): nonnegativity.

Probe answers: **no**, EFX cannot fail at a pair (i, j) with j != r despite old EFX + voluntarity (the chain above dominates every such pair); **no**, the gift to r cannot make another pair fail — the gift enters only r's bundle and, when i = r, only *enlarges* i's own bundle; when i != r it touches neither side of any (i, j != r) comparison. Sufficiency uses conditions 1 and 3 only; welfare maximality (condition 2) is needed solely to guarantee an r satisfying 3 exists.

## Part 3 — degenerate inputs: TRUE (each verified computationally)

- **k = 1**: p = id, r = 0; RHS vacuous (no i != r); single-person EFX always holds (self-pairs, nonneg). Both sides true.
- **n = 0**: all old bundles empty, T = 0, every permutation voluntary with welfare 0, no strict envy; the gift alone in r's bundle — deleting it leaves the empty bundle <= any bundle. RHS vacuous, LHS always true.
- **r's old bundle empty** (no g with a g = p r): RHS vacuous, and the LHS is *unconditionally* true: the only good in r's bundle is the gift and deleting it leaves the empty bundle; all other pairs follow from old EFX chained with voluntarity. Consistent — not a failure mode.
- **Zero-valued gift**: yes, EFX still requires i not to envy r's *old* bundle — but that is exactly condition 3, which is v-independent and already guaranteed; the threshold is then 0 <= w i g + slack >= 0 (slack >= 0 by condition 3), automatically true. Consistent.
- **All-zero valuations, zero-valued old goods, maximal ties**: all conditions become weak inequalities among 0's; verified.

## Part 4 — consistency of the conjuncts: TRUE

b is uniquely determined by p and r through b (g.castSucc) = p.symm (a g) and b (Fin.last n) = r — a definition, so no conflict is possible. Conditions 1-3 are simultaneously satisfiable (Part 1); the biconditional holds for *any* (p, r) meeting 1 and 3 with b so defined. Hence the exists-block is satisfiable and its final conjunct is exact for the chosen witness.

## Two hardest steps and why they must hold

1. **Unenvied r under a maximizing voluntary trade.** A strict envy cycle among post-trade bundles can be rotated into a strictly better voluntary permutation: each cycle member's gain is strict (that is the envy edge), voluntarity chains through p's own voluntarity (strict gain >= own old bundle), and off-cycle welfare is unchanged. Maximality therefore forces the strict-envy digraph to be acyclic, and a finite digraph with all in-degrees >= 1 must contain a cycle — contradiction. Hence an in-degree-0 vertex r exists.
2. **Exactness of the threshold.** Necessity is the single EFX instantiation at (i != r, r, g in B_{p r}), where the deleted-bundle sum is *exactly* (T i (p r) - w i g) + v i gift. Sufficiency is the exhaustive case split above in which every non-threshold pair is dominated by an old-EFX chained with voluntarity (j != r) or by condition 3 (gift deletion) — so the displayed inequalities are precisely the binding constraints, no more and no fewer. The quantifier structure matches: EFX quantifies over all goods of r's new bundle; old goods there are exactly {g : a g = p r}.

## Computational evidence

`efx_referee.py` (full theorem, mirrors the Lean definitions literally): exhaustive k = 1 (n <= 2), k = 2 (n <= 3, values {0,1,2}, all allocations, **all** maximizers, all unenvied r, all gift-value vectors {0..4}^k), k = 3 (n <= 2, all gift-value vectors {0,1,2}^3), n = 0 for k <= 3 — 12,832 hypothesis instances; randomized k = 3, n = 3 and k = 4, 5 (n <= 3, values 0-9) — 17,000 more. Zero mismatches of the biconditional; zero maximizers lacking an unenvied r. `efx_part1.py` (Part 1 isolated on arbitrary nonneg total matrices, no EFX assumption): exhaustive k = 2, 3 (19,764 matrices), random k = 4-6 (60,000 matrices) — every maximizer admits an unenvied r; the envy-cycle rotation was verified directly each time it triggered. Two earlier 'failures' were bugs in my own test helper (corrupted cycle extraction / reversed rotation direction), not in the theorem.
