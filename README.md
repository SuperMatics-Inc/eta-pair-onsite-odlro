# Thermal eta-pair order: replay supplement
Research record: [Thermal eta-pair order at exact half filling with on-site repulsion](https://supermatics.io/research/koma-onsite).

Davis Rens, SuperMatics Inc. ([ORCID](https://orcid.org/0000-0001-5839-5197)).

This repository accompanies the preprint [Thermal eta-pair order at exact half filling with on-site repulsion](https://doi.org/10.5281/zenodo.24364883). The archived software release is [10.5281/zenodo.24364885](https://doi.org/10.5281/zenodo.24364885). The DOI links resolve after the records are published.

The paper proves positive-temperature staggered on-site $\eta$-pair off-diagonal long-range order (ODLRO) in Koma's finite-range pair-hopping model in $d \ge 3$ dimensions with weak repulsive on-site Hubbard ($\lambda/(dg) \le 10^{-4}$), nearest-neighbour density ($v/g \le 10^{-4}$), and signed anisotropic $\pi$-flux hopping ($k/g \le 10^{-4}$) interactions at low positive temperature ($\beta dg \ge 10^4$). Using a matched half-charge projector decomposition across a torus reflection cut and an asymmetric one-sided spectral bound that handles negative canonical double commutators, the proof holds directly in both the exact half-filled canonical ensemble ($Q=0$) and the centered grand-canonical ensemble without invoking ensemble equivalence. It establishes ODLRO for this engineered pair-hopping Hamiltonian ($m_\Lambda^2 \ge 3/1000$), not thermal superconductivity for the plain repulsive Hubbard model, and two explicit obstructions mark where an uncompensated chemical potential or unphased ordinary hopping breaks the cut-reflection form. The finite-system numerical checks here are not, by themselves, a proof of thermodynamic long-range order.

![Cut-reflection geometry and proof architecture](docs/eta_pair_schematic.png)

![One-sided spectral kernel and exact cubic random-walk series](docs/eta_pair_spectral_and_series.png)

| Result | Condition | Status | Source |
| --- | --- | --- | --- |
| Staggered pair ODLRO ($m_\Lambda^2 \ge 3/1000$, $P^*P$ top eigenvalue $\ge (3/2000)N - 1/2$, $\liminf \lambda_{\max}/N \ge 3/2000$) | $d\ge 3$, $g>0$, $0\le v/g,\lambda/(dg)\le 10^{-4}$, $k/g\le 10^{-4}$, $\beta dg\ge 10^4$, $L\ge L_0(d)$ | **proved** | Preprint Theorem 1 |
| Projected Gaussian domination ($\mathcal Z_\Pi(h) \le \mathcal Z_\Pi(0)$) | $\Pi \in \{\mathbf{1}_{Q=0}, 1\}$, $\beta>0$, $g>0$, $v\ge 0$, real $\lambda,\kappa_j$ | **proved** | Preprint Lemma 2 |
| One-sided spectral bound ($G \le B + \frac{1}{2}\sqrt{\beta B c_+}$, $c_- \le 6B/\beta$) | Hermitian $A$ with one-side projected weights $w_m$ | **proved** | Preprint Lemma 3 |
| Exact 256-term random-walk sum $< 49/100$ & $\mathcal I_d^2 < 0.489$ | $d\ge 3$, exact integer counts + analytic tail | **certified / proved** | `replay/certify_integral.py` & Appendix E |
| Cut-reflection obstructions ($\mu\ne 0$ full trace; ordinary hopping $t\kappa_j\ne 0$) | Full trace ($\mu\ne 0$); 2-site cluster at small $\beta$ | **proved** | Preprint Propositions 4–5 |
| Order in plain Hubbard, unphased hopping $t\ne 0$, or outside box | Outside $\pi$-flux / pair-hopping regime | **open** | Preprint Section 1 & Appendix D |

## Replay

From `replay/`, run `python check.py` with NumPy installed and `python certify_integral.py`. The first tests finite CAR matrices numerically; the second uses exact integer and rational arithmetic for the integral bound and its mutant checks.

With the toolchain in `replay/lean-toolchain`, `lake exe cache get` followed by `lake build` checks `KomaCore.lean` using the pinned manifest. This formalizes selected algebraic inequalities, not the reflection-positivity or infrared-bound proof. See the paper for the full hypotheses and arguments.

The replay code and Lean source are licensed under Apache-2.0. The paper is distributed separately. The source snapshot is from manuscript commit `2ee80e803f`.

AI agents contributed proofs, certificates, code, Lean sources and manuscript drafts and edits under the author's direction and review.

## How to cite

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24364883.svg)](https://doi.org/10.5281/zenodo.24364883)

For citation, see the associated Zenodo records: [Thermal eta-pair order at exact half filling with on-site repulsion](https://doi.org/10.5281/zenodo.24364883); [Supplement to Thermal eta-pair order at exact half filling with on-site repulsion](https://doi.org/10.5281/zenodo.24364885).

See [CITATION.cff](CITATION.cff) for citation metadata.
