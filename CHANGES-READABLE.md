# Readable revision record (`eta-pair-onsite-odlro`)

## Manuscript source & placement
- **No `.tex` source in repo**: `eta-pair-onsite-odlro` is a replay-only repository; the manuscript source (`main.tex`, `proofs.tex`, `obstructions.tex`, `integral.tex`, `values.tex`, `refs.bib`) was located in `C:/dev/SuperMatics/science` at git commit `2ee80e803f` (`science/papers/koma-onsite-odlro/src/`), matching `README.md` (`commit 2ee80e803f`) and the Zenodo preprint PDF (`D:/dev/scratch/ceiling-20261118/PUBLISH/koma-onsite/main.pdf`, SHA-256 `de42666e36ef48e75a0ca6005bfcd6905eceed597c96241936a9d2eb77ad267`).
- Because this repository does not contain the manuscript `.tex` directory, the revised manuscript, figures, and compiled PDF are staged locally inside the untracked `_readable/` directory (`_readable/paper/main.tex` -> `_readable/main.pdf`) and not committed to the replay repo, while `README.md`, `docs/eta_pair_schematic.png`, `docs/eta_pair_spectral_and_series.png`, and `CHANGES-READABLE.md` are tracked in the repo per `CONTRACT.md`.

## What moved where
- Added **Overview** (Section 1) with a plain-language summary of the question, main result, and scope/limitations (`engineered pair-hopping Hamiltonian`, not plain repulsive Hubbard or unphased ordinary hopping).
- Added **Results at a glance** (`Table 1`, `tab:results`) summarizing Theorem 1, Lemma 2, Lemma 3, the certified random-walk bound, the two cut-reflection obstructions, and open regimes with explicit conditions, status, and source locators.
- Reorganized the main text cleanly into **Section 2 (Introduction)**, **Section 3 (Model and main result)**, and **Section 4 (Proof idea and quantitative ingredients)**.
- Kept `Theorem~\ref{thm:main}` and all mathematical constants (`values.tex`: $m_\Lambda^2 \ge 3/1000$, $\beta dg \ge 10^4$, coupling cap $10^{-4}$, infinite-volume $\mathcal{I}_3^2 < 0.489$ and large-$L$ finite-volume $I_{d,L}^2 \le 0.489$) **verbatim**; relocated the full proofs and counterexamples (`proofs.tex`, `obstructions.tex`, `integral.tex`) verbatim into **Appendices A–E** (`\appendix`).
- Updated `README.md` with a plain-language summary, both figures (`docs/eta_pair_schematic.png`, `docs/eta_pair_spectral_and_series.png`), and a compact results table at the top while keeping all existing replay, Lean, AI-disclosure, and citation sections intact.

## Figures and sources
1. `docs/eta_pair_schematic.png` (and `_readable/paper/figures/reflection_schematic.pdf`): **Cut-reflection geometry and proof architecture**. Schematic of the even-torus bond-bisecting reflection $R: x_1 \mapsto 1 - x_1$, cut-gauge CAR twist, matched half-charge projector decomposition $\Pi' = \sum_b p_b \theta(p_b)$, four-step proof pipeline, and reflection obstructions. Sourced from `paper/main.tex`, `proofs.tex` (Appendix A–C), `obstructions.tex` (Appendix D), and `integral.tex` (Appendix E).
2. `docs/eta_pair_spectral_and_series.png` (and `_readable/paper/figures/spectral_and_series.pdf`): **One-sided spectral kernel and exact cubic random-walk series**. Panel A plots exact $f(s) = 2(s - 1 + e^{-s})/s^2$, its positive-gap lower bound $(1 + s/2)^{-1}$, and its negative-gap tangent $1 - s/3$ from Lemma 3 (`proofs.tex`). Panel B plots the exact rational partial sums $S_N = \sum_{n=1}^N a_n$ ($1 \le N \le 256$) generated directly by `replay/certify_integral.py` alongside the certified cap $49/100$ and final $\mathcal{I}_3^2 < 0.489$ bound (`integral.tex`).

## Verification & verbatim check
- `python _readable/paper/figures/make_figures.py` regenerated both PDF figures and PNGs (`1252x757` for `docs/eta_pair_schematic.png` and `1317x537` for `docs/eta_pair_spectral_and_series.png`, both $\le 1400$ px wide).
- `cd _readable/paper && SOURCE_DATE_EPOCH=1795132800 tectonic -X compile main.tex --keep-logs --outdir ..` compiled cleanly to 15 pages (before: 11 pages in `koma-onsite/main.pdf`, now 15 pages with Overview, Results table, two figures, and Appendices A–E), 0 undefined references, 0 overfull/underfull hbox warnings.
- Final PDF (`_readable/main.pdf`) SHA-256: `9c41d2d880ebb781a069933f433a863878c44df94abfc92c4da0fcf44f554ea7`.
- Verbatim check against baseline `main.tex`, `proofs.tex`, `obstructions.tex`, `integral.tex`, `values.tex`, and `refs.bib`:
  Command:
  `python -c "import re, pathlib; old=pathlib.Path('_readable/baseline/main.tex').read_text(); new=pathlib.Path('_readable/paper/main.tex').read_text(); pat=re.compile(r'\\\\begin\\{(theorem|lemma|proposition|corollary|definition|remark|proof)\\}.*?\\\\end\\{\\1\\}', re.S); a=[re.sub(r'\\s+',' ',m.group(0)).strip() for m in pat.finditer(old)]; b=[re.sub(r'\\s+',' ',m.group(0)).strip() for m in pat.finditer(new)]; print('main.tex:', len(a), len(b), a==b); [print(fn+':', pathlib.Path(f'_readable/baseline/{fn}').read_text()==pathlib.Path(f'_readable/paper/{fn}').read_text()) for fn in ('proofs.tex','obstructions.tex','integral.tex','values.tex','refs.bib')]"`
  Output: `main.tex: 1 1 True`, `proofs.tex: True`, `obstructions.tex: True`, `integral.tex: True`, `values.tex: True`, `refs.bib: True`.
- Local replay check (`python check.py` and `python certify_integral.py` in `replay/`): **PASS**.
- Visual inspection of rendered pages (`page-01.png`, `page-02.png`, `page-05.png`) and `docs/eta_pair_schematic.png`: clean layout, cut line behind Crossing seams box, zero overlaps or clipping.
