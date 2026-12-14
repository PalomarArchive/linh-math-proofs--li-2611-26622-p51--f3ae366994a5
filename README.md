# A Divergent-Series Counterexample to the Shrinking Pyjama Problem

**Author:** Linh V. H. Le (ORCID: [0009-0009-4743-5806](https://orcid.org/0009-0009-4743-5806))  
**Zenodo Archive (Concept DOI):** [https://doi.org/10.5281/zenodo.24963009](https://doi.org/10.5281/zenodo.24963009)  
**Source Problem:** [arXiv:2611.26622](https://arxiv.org/abs/2611.26622)  
**Read:** [Overview](proof-overview.pdf) · [Research Note](NOTE.pdf) · [Review Guide](REVIEW_GUIDE.md)

In Section 5 of Quasipolynomial pyjamas (arXiv:2611.26622), Sida Li asked (Problem 5.1) whether for every sequence (ε_n)_{n=1}^∞ of positive real numbers with ∑_{n=1}^∞ ε_n = ∞, there exists a finite set {ψ_1, ..., ψ_N} of unit-norm complex numbers whose rotated pyjama stripes E_{ψ_n}(ε_n) cover C. We answer this question in the negative by constructing a positive non-increasing sequence (ε_n)_{n=1}^∞ with ∑_{n=1}^∞ ε_n = ∞ such that ⋃_{n=1}^N E_{ψ_n}(ε_n) ≠ C for every N ≥ 1 and every choice of unit-norm directions ψ_1, ..., ψ_N ∈ C.

- **Axioms.** Every verified theorem depends only on Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`). There is no `sorry`, no `native_decide`, and no custom axiom in any proof module (`Defs.lean`, `Solution.lean`, and helper modules); `Challenge.lean` holds `sorry` stubs by design as the challenge specification.
- **Versions.** Lean `v4.35.0` (`leanprover/lean4:v4.35.0`) and Mathlib `56a005855ea17e0b0958f73ec801ae140b0a1679`.
- **Size.** 5 Lean modules (2,638 lines total), including the 151-line standalone specification [`Challenge.lean`](Challenge.lean).

## What is proved

The formal statement is fixed in [`Challenge.lean`](Challenge.lean) (151 lines, SHA-256 `81d46576483d24b9…`), which imports only Mathlib and contains the definitions, sanity anchors, and target theorem statement(s). What a human reviewer must check is only `Challenge.lean` and the Mathlib definitions it uses; Lean's kernel checks everything else.

| declaration | role | module |
|---|---|---|
| `Li2611.answer` | exported answer / definition | [`Challenge.lean`](Challenge.lean) / [`Solution.lean`](Solution.lean) |
| `Li2611.main_target` | main verified theorem | [`Challenge.lean`](Challenge.lean) / [`Solution.lean`](Solution.lean) |

**Dictionary to the paper:**

| Lean | Paper |
|---|---|
| `Li2611.pyjamaStripe` | Rotated pyjama stripe E_θ(ε) = {z ∈ C : ∃ k ∈ Z, |Re(θ z) - k| < ε} |
| `Li2611.IsPositiveDivergentSeq` | Sequence (ε_n) of positive real numbers with ∑ ε_n = ∞ |
| `Li2611.AdmitsFinitePyjamaCover` | Existence of a finite set {ψ_1, ..., ψ_N} ⊂ S^1 with ⋃_{n=1}^N E_{ψ_n}(ε_n) = C |
| `Li2611.ShrinkingPyjamaProblem` | Problem 5.1 of arXiv:2611.26622: every positive divergent sequence admits a finite pyjama cover |
| `Li2611.trapezoid` | 1-periodic continuous trapezoid v_{2δ}(t) |
| `Li2611.uSmooth` | Fejér-convolved trapezoid trigonometric polynomial u_{δ,L}(t) |
| `Li2611.planarAvg` | Square planar average M_T(F) = (2T)^{-2} ∫_{-T}^T ∫_{-T}^T F(x + i y) dx dy |
| `Li2611.counterSeq` | Explicit non-increasing block sequence (ε_n) with block lengths n_r = 2^r · 9^{K_{r-1}} and half-widths δ_r = 1 / (24 n_r) |
| `Li2611.WChain` | Inductive smoothed uncovered-region product W_r(z) across blocks 1..r |
| `Li2611.counterSeq_no_finite_pyjama_cover` | Theorem 1: (ε_n) admits no finite cover of C by rotated pyjama stripes |
| `Li2611.main_target` | Negative resolution of Problem 5.1 (¬ ShrinkingPyjamaProblem with answer := false) |

**Scope:** Proves ¬ ShrinkingPyjamaProblem (with answer := false), i.e., there exists a positive non-increasing sequence (ε_n) with divergent sum admitting no finite cover of C by rotated pyjama stripes E_{ψ_n}(ε_n). Checked using only standard Lean axioms (propext, Quot.sound, Classical.choice).

**Mechanization boundary:** The entire mathematical result (Theorem 1, Lemmas 2–4, and the negative resolution ¬ ShrinkingPyjamaProblem) is fully mechanized in Lean across Defs.lean, FejerTrapezoid.lean, PlanarMean.lean, and Solution.lean, using only standard axioms (propext, Quot.sound, Classical.choice).

See [`REVIEW_GUIDE.md`](REVIEW_GUIDE.md) for the verbatim specification, module map, and full trust-base audit.

## Verification status

| check | result |
|---|---|
| Lean kernel & Comparator | PASS — verified with `lake build`, `leanchecker`, and `lake comparator --paranoid` (`0` `sorry` in proof modules; axioms: `propext`, `Quot.sound`, `Classical.choice`). |
| Static anti-cheating scan | PASS (`files=5 violations=0`) — comment-stripped scan for `sorry`, `admit`, `axiom`, `native_decide`, `implemented_by`, `extern`, `unsafe`, `opaque`, `partial def`, and metaprogramming (`Challenge.lean` target stubs exempt from `sorry` only). |
| Frozen specification digests | `Challenge.lean` `81d46576483d24b9…`, `Defs.lean` `489c5ffe45fba5d7…` (full SHA-256 in [`REVIEW_GUIDE.md`](REVIEW_GUIDE.md)). |
| GitHub Actions preflight | [`.github/workflows/palomar-preflight.yml`](.github/workflows/palomar-preflight.yml) runs Palomar Mechanical Preflight on `main`. |
| Companion computational sanity check | PASS — [`scripts/verify_alt.py`](scripts/verify_alt.py) (finite/numerical checks accompanying the paper proof, not a formal proof; requires `pip install numpy sympy`). |

## How to verify

**Prerequisites:**
- **Lean / elan:** Install [elan](https://github.com/leanprover/elan) (automatically selects `leanprover/lean4:v4.35.0` from `lean-toolchain`). Allow ~7 GB of disk space for the prebuilt Mathlib `.olean` cache.
- **Comparator (optional full replay):** On Linux, `lake comparator --paranoid` uses `bubblewrap` (`bwrap`, e.g. `sudo apt install bubblewrap`).
- **Python 3.10+:** Install required packages: `pip install numpy sympy`.

```bash
git clone https://github.com/linh-math-proofs/li-2611-26622-p51
cd li-2611-26622-p51
lake exe cache get   # fetch prebuilt Mathlib .olean files
lake build
lake env lean --stdin <<< $'import Solution\n#print axioms Li2611.main_target'
lake comparator --paranoid   # independent kernel & spec-equivalence check (Linux + bwrap)
python3 -m pip install numpy sympy
python3 scripts/verify_alt.py
```

## Repository layout

| path | what |
|---|---|
| [`proof-overview.pdf`](proof-overview.pdf) | Short standalone Overview of the result, obstruction, and proof mechanism |
| [`NOTE.pdf`](NOTE.pdf) / [`NOTE.tex`](NOTE.tex) | Complete self-contained Research Note (PDF and LaTeX source) |
| [`Challenge.lean`](Challenge.lean) | **Trusted specification** (standalone problem definitions, sanity anchors, and target theorem) |
| [`Defs.lean`](Defs.lean) | Shared definitions imported by proof modules (matching the definitions in `Challenge.lean`) |
| [`Solution.lean`](Solution.lean) | Top-level Lean 4 proof assembly |
| [`FejerTrapezoid.lean`](FejerTrapezoid.lean), [`PlanarMean.lean`](PlanarMean.lean) | Supporting Lean 4 proof modules |
| [`comparator.json`](comparator.json) | Comparator target declarations and permitted axiom list |
| [`formalization.yaml`](formalization.yaml) | Machine-readable formalization metadata (Palomar / Mathlib initiative schema v0.4) |
| `lean-toolchain`, `lakefile.toml`, `lake-manifest.json` | Pinned Lean toolchain and Mathlib dependency versions |
| [`REVIEW_GUIDE.md`](REVIEW_GUIDE.md) | Human review guide: verbatim specification, module map, anti-cheating scan, and trust base |
| [`scripts/verify_alt.py`](scripts/verify_alt.py) | Independent standalone verification script(s) |
| [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE) | Citation metadata and Apache-2.0 license |

## Trust base

You trust:
- the Lean `v4.35.0` kernel;
- Mathlib (`56a005855ea1`) and its pinned dependencies in `lake-manifest.json`;
- [`Challenge.lean`](Challenge.lean) (or the top-level theorem statements) and the Mathlib definitions it uses.

All proof modules are compiled from source and checked by Lean's kernel.

## Notes

- **AI assistance.** The proof search, computational verification, Lean formalization, and exposition were developed with extensive assistance from AI language models. AI systems are not authors; the author takes full responsibility for the released work.

## License

This repository is licensed under the Apache License, Version 2.0 (SPDX: `Apache-2.0`); see [`LICENSE`](LICENSE).

## Citation

Citation metadata is also provided in [`CITATION.cff`](CITATION.cff):

```bibtex
@misc{le_2026_li_2611_26622_p51,
  author       = {Linh V. H. Le},
  title        = {A Divergent-Series Counterexample to the Shrinking Pyjama Problem},
  year         = {2026},
  doi          = {10.5281/zenodo.24963009},
  url          = {https://doi.org/10.5281/zenodo.24963009}
}
```
