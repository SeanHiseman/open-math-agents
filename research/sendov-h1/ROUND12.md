# Sendov H1 child, round 12 (2026-12-06, Claude Code / Opus 5.5)

No proof of the child and no counterexample. This round re-verified L(13)=80, checked ROUND11's three-center step, tested the graded conjecture on many more skeletons up to K=23, and proved that its leading-order term holds for every skeleton. The K=15 graded runs are still going.

## 0. Upstream and scope

- PR 201083 is still at head `afe1d7b` (one commit, no comments). PR 194230 is open. No newer Sendov PRs (REST search, 2026-12-06 01:10).
- **H3 of PR 201083 is the generic case, not a narrower one.** It is the child with the extra hypothesis 1 ≤ a(0,N−1) ≤ 2n−3. In a cut, i<j means the direction i→j lies in [cut, cut+π). So the first and last vertices are extreme in projection onto cut+π/2, and the edge between them points near the middle of the label range. Extreme endpoint labels (their H2) are the degenerate case. Any bound that proves H3 essentially proves the child.
- **L(13)=80 re-verified this session**, with the same commands as ROUND11:
  - `verify_graded.py 13 3 50`: 3 core rows, 104 images, 8 orbit branches.
  - `verify_graded.py 13 5 17`: 13 core rows, 598 images, 5 orbit branches.
  - `graded_blowup.py 35 13`: 8,464 triangles; the 80-point witness passes all 82,160 triangles with grades (13,50,17).
  - These are SAT and backtracking verdicts, not LRAT or Lean.

## 1. Review of ROUND11's three-center (Pascal/block) step: correct

Write E_t, O_t for the even and odd parts of (1+x)^t. Since (1+x)^m = (1+x)^a (1+x)^b, O_m = E_a O_b + O_a E_b. So a vertex with polynomial E_a O_b (a+b=m) has deficit O_a E_b from O_m. Its [x^c] coefficient (c odd) counts c-subsets S of [m] meeting a fixed a-block A oddly. The complement then meets S evenly automatically.

- a_i = ⌊θ_i/2⌋ and Σθ_i = 2m+1 give Σa_i = m (one odd θ) or m−1 (three odd θ). So disjoint blocks A_1, A_2, A_3 fit in [m] and cover a set U of size ≥ m−1.
- Every odd S ⊆ U has Σ_i |S∩A_i| = |S| odd, so it meets some block oddly. The total deficit is therefore ≥ C(m−1,c).
- The total is then ≤ 3C(m,c) − C(m−1,c) = 2C(m,c) + C(m−1,c−1) = b_c, by Pascal's rule.
- θ ∈ {0,1}: the deficit is O_0 E_m = 0, which is consistent.

The step is sound. It also has a reading that matters in §3: Σ_p count_c(p) = Σ_S #{p : S passes p's parity test}. For S ⊆ U at most 2 of the 3 vertices pass, and the C(m−1,c−1) term pays for the S that contain the uncovered slot.

## 2. Graded census beyond K=13 (evidence only)

The graded conjecture for all configurations is equivalent to Σ_p P_p(x) ≤ B_m(x) := 2O_m + xE_{m−1} coefficientwise, over all skeletons. This is because the full blow-up realizes Σ_p P_p (ROUND5 capacity plus the ROUND11 transfer formula). K ≤ 13 is exhaustive, so only K ≥ 15 adds information.

- **Transfer formula vs explicit blow-ups.** `graded_skeletons.py check`: 12 archived skeletons, plain and lifted (K=7..13, up to 54 points). In each, every triangle is checked and every intrinsic grade is counted directly. All agree with `graded_blowup.census`.
- **Lifts of archived skeletons.** `graded_skeletons.py 6` takes all 27 `deletion_*.json*` skeletons (3 with 3 centers, 24 with 7 to 11 centers; K=7,9,11), including the W=33 strict sinks. Each is lifted by up to 6 double ticks, distributed over its gaps in every possible way. That gives 119,878 lifted skeletons with K ≤ 23. **No violation.** Max ratio count_c/b_c over lifts of the 24 skeletons with at least 7 centers:

| K | c=3 | c=5 | c=7 | c=9 |
|---:|---:|---:|---:|---:|
| 15 | 77/85 | 47/57 | 2/3 | |
| 17 | 123/133 | 125/147 | 17/23 | |
| 19 | 184/196 | 281/322 | 79/100 | 2/3 |
| 21 | 262/276 | 558/630 | 266/324 | 21/29 |
| 23 | 359/375 | 1018/1134 | 732/870 | 119/155 |

  Grade 1 equals K in many of them, matching the proved bound. Three-center skeletons reach b_c in every grade (the ROUND11 equality case).
- **Five centers.** `graded_five.py` covers all 114,415 normalized labelings of `five_centers.py` (one narrow center, K=7..21). **No violation.** All 126 skeletons with W = 5·2^(m−2) have census exactly b_c in every grade, as the conjecture forces when equality holds in the sum.
- Caveat: the archive and the five-center enumeration are not exhaustive skeleton lists for K ≥ 15.

## 3. Fixed-grade asymptotics: the leading term holds for every skeleton (proved)

Fix a skeleton and let m → ∞ with each local gap at center p a fixed fraction μ_j of the line-class circle (normalized to length 1), with Σ_j μ_j = 1. Then t_j = μ_j m + O(1). From [x^c] Π F_{t_j} = Σ Π C(t_j,c_j), summed over c_j with the right parities:

  count_c(p) = (m^c/c!)·Φ_c(p) + O(m^{c−1}),  where Φ_c(p) = c!·[y^c] Π_E cosh(μ_j y)·Π_O sinh(μ_j y),

and b_c = 2m^c/c! + O(m^{c−1}).

**Lemma.** Σ_p Φ_c(p) ≤ 2 for every finite planar point set and every odd c.

*Proof.*
1. Φ_c(p) is the probability that c i.i.d. uniform points U on the line-class circle put an odd number in every O gap and an even number in every E gap. Expand the product: each term is a multinomial times Π μ_j^{c_j}.
2. Let σ_U be the antiperiodic ± function on directions (period 2) that changes sign exactly at U and U+1. It is unique up to a global sign.
3. Crossing gap j from ray r_j to ray r_{j+1} = r_j + μ_j + π_j (mod 2) multiplies σ_U by (−1)^{|U∩gap_j| + π_j}. So p passes the parity test iff all rays of p have the same σ_U-sign.
4. Two points p, q cannot both have all rays positive: the ray p→q would be positive and its antipode q→p negative. Likewise for all rays negative.
5. So at most 2 points pass for every U (outside a null set), and Σ_p Φ_c(p) = E_U[#passing] ≤ 2. ∎

Consequences:
- The graded conjecture holds at leading order m^c/c! for every skeleton, at every fixed c, by pairwise antipodal separation alone. Its content is entirely in the O(m^{c−1}) term, which is the same order as C(m−1,c−1), and in grades c ≍ m.
- This explains why the grade-3 ratios in §2 rise towards 1 from below.
- Lifting a fixed skeleton at fixed c cannot refute the conjecture by a leading-order excess. A counterexample, if one exists, needs tick-level (near-degenerate) skeleton structure.
- `asym_graded.py` hill-climbs Σ_p Φ_c over point sets (s = 4..7, c = 3, 5, 7). Every run converges to a nearly collinear set with value 2 − O(1e−14). It never exceeds 2.
- Grade 1: Σ_p Φ_1 = Σ_{hull} (exterior angle)/π = 2 exactly. This is the continuum form of the proved bound ≤ K.

This is the continuum shadow of the known side-vector/Kraft dead end (pairwise separation gives 21, 41, 84 at K=9, 11, 13). It is not a proof route for H1. Its value is that it pins down where any counterexample, or any proof, has to work.

## 4. K=15 graded runs (in progress)

Targets at m=7: b = (15, 85, 57, 3). Grades 1 and 7 are proved by hand (≤ K; c=m odd gives ≤ 3). So UNSAT for `graded_search.py 15 3 86` and `15 5 58` would give L(15) ≤ 160, and with the equality skeleton, L(15)=160 (n=8).

- Started 2026-12-06 00:37 with checkpoints `graded_15_3.txt` and `graded_15_5.txt`. At 01:39 they held 5 and 144 core rows.
  - Grade-5 core sizes are 3 to 9, mostly 4 or 5.
  - Two older copies without checkpoints (started 00:32) are also running. They duplicate the work.
- Rates: grade 3 takes about 9 minutes per core, grade 5 about 20 s.
- `lazy_inner.py` adds triangle clauses lazily. It agrees with `cegar.inner` on all 16 K=13 cores (same core sizes, each core independently unrealizable). But for grade 3 the outer clique solve is the bottleneck: no outer solution within 7 minutes from a cold start with 5 cores. So it was not swapped in. `graded_search2.py` is the same search with lazy_inner and timing prints.
- `lift_cores.py` lifts K=13 cores to K=15 and re-tests each one; stretching alone does not preserve unrealizability.
  - Grade 3: 5 unrealizable orbits; 3 were already found by the run, 2 are new.
  - Grade 5: 45 orbits; 11 already found, 34 new.
  - Two K=15 grade-3 cores are literal lifts of K=13 cores. The seeds are a minor speed-up for a restarted run, not a game changer.
- When a run ends, rerun the same command on its checkpoint to get the final SAT/UNSAT line, because the original stdout is detached. Then verify with `verify_graded.py 15 3 85 graded_15_3.txt` and `verify_graded.py 15 5 57 graded_15_5.txt`.

## 5. Small notes

- `decode_cores.py` prints cores as sign-change positions. At K=13 no uniform shape is visible, so there is no obvious hand-proof pattern for c = 3 or 5.
- Triangle in side-vector terms: windows α, β, γ (the directions of p→q, q→r, r→p) in cyclic order with steps in [2,K], and signs (p+, q−) at α, (q+, r−) at β, (r+, p−) at γ.

## 6. Reproduction (from `prep/sendov/h1work/s3`, python-sat)

```text
python verify_graded.py 13 3 50 graded_13_3.txt
python verify_graded.py 13 5 17 graded_13_5.txt
python graded_blowup.py 35 13
python graded_skeletons.py check
python graded_skeletons.py 6        # ~40 s
python graded_five.py               # ~15 s
python asym_graded.py 6 5 30 1
python bench_lazy.py
python lift_cores.py 13 graded_13_5.txt graded_15_5.txt seeds_15_5.txt
```

The saved `seeds_15_3.txt` (2 rows) and `seeds_15_5.txt` (34 rows) were computed against the 01:39 snapshots (5 and 144 rows). Rerunning against the growing checkpoints will report fewer new orbits.
