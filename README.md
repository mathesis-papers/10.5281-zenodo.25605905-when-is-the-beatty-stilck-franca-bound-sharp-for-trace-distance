# When is the Beatty–Stilck França bound sharp for trace distance?

**Authors:** Haobo Ma, Wenlin Zhang

For the open problem of Beatty and Stilck França (Sec. IV.A, p. 15, after Eq. (62), arXiv:2402.16477v2), we prove that order-one transport with pure-state trace distance attains its dual bound in finite dimension exactly when the states share a positive semidefinite remainder and the remaining mass moves in pairs with swapped amplitudes. Each swap uses one unit vector in the strictly positive spectral subspace of the difference and one in the strictly negative spectral subspace. For distinct states, an optimal plan with just one moving pair exists exactly when their difference has rank two. With one pure state, equality holds exactly when the states commute or their joint support has dimension at most two.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25605906](https://doi.org/10.5281/zenodo.25605906)
- Concept DOI: [https://doi.org/10.5281/zenodo.25605905](https://doi.org/10.5281/zenodo.25605905)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [beatty-stilck-franca-2024-eq62-trace-ground](https://mathesis-omega-research.apps.chrono-ai.fun/papers/beatty-stilck-franca-2024-eq62-trace-ground?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). When is the Beatty–Stilck França bound sharp for trace distance?. Mathesis, version 1. https://doi.org/10.5281/zenodo.25605906

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/eb2df226a001db96b9811a09f8b2bf89eee48a1d/D5/S3/Quantum/QuantumChannels/CouplingWassersteinEquality.lean#L892) | No public receipt |
| Proposition (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/eb2df226a001db96b9811a09f8b2bf89eee48a1d/D5/S3/Quantum/QuantumChannels/CouplingWassersteinEquality.lean#L892) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/eb2df226a001db96b9811a09f8b2bf89eee48a1d/D5/S3/Quantum/QuantumChannels/CouplingWassersteinEquality.lean#L892) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/eb2df226a001db96b9811a09f8b2bf89eee48a1d/D5/S3/Quantum/QuantumChannels/CouplingWassersteinEquality.lean#L892) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/eb2df226a001db96b9811a09f8b2bf89eee48a1d/D5/S3/Quantum/QuantumChannels/CouplingWassersteinEquality.lean#L892) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
