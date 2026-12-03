# Deletion–Contraction Recurrences for Local Flows and Tensions on Non-Orientable Surfaces (`ORB-PHYS-76` / `ARXC-30110`)

[![Verify Lean 4](https://github.com/sntntHb/nonorientable-surface-flows-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/nonorientable-surface-flows-lean4/actions/workflows/verify.yml)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24704398.svg)](https://doi.org/10.5281/zenodo.24704398)
[![Unsolved Science PR #3177](https://img.shields.io/badge/unsolved--science-PR%20%233177-blue)](https://github.com/Okidoki9903/unsolved-science/pull/3177)

- **Zenodo Archive (v1.0.0):** [https://doi.org/10.5281/zenodo.24704398](https://doi.org/10.5281/zenodo.24704398) ([Record 24704398](https://zenodo.org/records/24704398))
- **Concept DOI (all versions):** [https://doi.org/10.5281/zenodo.24704397](https://doi.org/10.5281/zenodo.24704397)

A **self-contained pure Lean 4 (`v4.36.0`) core formalization** and standalone mathematical paper resolving **ORB-PHYS-76** from **OpenProblemBench** (`ARXC-30110`, [`arXiv:2610.11118v1`](https://arxiv.org/abs/2610.11118v1)): universal deletion–contraction recurrences and initial conditions for nowhere-identity local $`\Gamma`$-flows $`q_\Gamma`$ and local $`\Gamma`$-tensions $`p_\Gamma`$ on arbitrary cellularly embedded graphs on orientable and non-orientable surfaces for **every finite group $`\Gamma`$** (both abelian and non-abelian).

---

## Main Theorems Verified in Lean 4

In [`NonOrientableFlows.lean`](NonOrientableFlows.lean) (10,932 lines, 1,360 audited declarations, zero external imports, zero `sorry`, zero `native_decide`, standard axioms `[propext, Classical.choice, Quot.sound]` only):

- **Thompson Euler-Genus Obstruction (`thompson_obstruction`):** Explicitly constructs two 2-edge bouquets (`torusBouquet` vs `kleinBouquet`) whose edge-0 contractions carry identical Euler-genus packaged data yet distinct $`\mathbb{Z}_3`$-flow counts ($`2 \neq 0`$), proving that no universal deletion–contraction recurrence computing $`q_\Gamma`$ or $`p_\Gamma`$ can exist on Thompson's Euler-genus packaged domain alone.
- **Orientability-Aware Packaging (`OriPackaged`) & Signed-Genus Polynomial $`T_\pm`$ (`T_pm_dc`, `T_pm_edgeless`, `T_pm_duality`):** Augments vertex and face blocks with corner orientation gauges (`ePlus`) and non-orientable contraction flags (`blockNo`), establishing universal deletion–contraction across every edge type (ordinary edges, bridges, untwisted loops, and twisted loops) and exact topological duality.
- **Universal Flow & Tension Recurrences (`q_Gamma_dc`, `q_Gamma_edgeless`, `p_Gamma_dc`, `p_Gamma_edgeless`, `p_Gamma_eq_q_Gamma_dual`):**
  $$q_\Gamma(P) = |\Gamma|^{2 - \mu(e)}\, q_\Gamma(P/e) - q_\Gamma(P\setminus e), \qquad p_\Gamma(P) = |\Gamma|^{2 - \eta(e)}\, p_\Gamma(P\setminus e) - p_\Gamma(P/e), \qquad p_\Gamma(P) = q_\Gamma(P^*)$$
  with edgeless base values determined by Frobenius–Schur indicators $`\nu_2(\chi) \in \{-1, 0, +1\}`$ of $`\mathrm{Irr}(\Gamma)`$.
- **GLRV Agreement (`glrv_agreement_q`, `glrv_agreement_p`):** Exact equality with the Goodall–Litjens–Regts–Vena state-sum enumerations for every embedded map.

---

## Repository Contents

- [`NonOrientableFlows.lean`](NonOrientableFlows.lean) — Pure Lean 4 (`v4.36.0`) formalization.
- [`explore_flows.py`](explore_flows.py) — Exact GLRV state-sum vs `q_Gamma`/`p_Gamma` check across 15 maps and 7 finite groups.
- [`test_full_polynomial.py`](test_full_polynomial.py) — Full $`T_\pm`$ state-sum vs deletion–contraction check (forward & reverse edge orders + nontrivial packaged children).
- [`stress_test.py`](stress_test.py) — Exhaustive edge-order permutations (24/24/6 orders across 8 groups including $`S_4`$) and 20 random mixed trajectories.
- [`paper/nonorientable_flows.tex`](paper/nonorientable_flows.tex) — Standalone LaTeX manuscript.
- [`lean-toolchain`](lean-toolchain), [`CITATION.cff`](CITATION.cff), [`.zenodo.json`](.zenodo.json), [`LICENSE`](LICENSE).

## Verification

```bash
lean NonOrientableFlows.lean
python explore_flows.py
python test_full_polynomial.py
python stress_test.py
```

## License

MIT License — see [`LICENSE`](LICENSE).
