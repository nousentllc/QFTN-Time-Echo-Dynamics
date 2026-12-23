# Out-of-Time-Ordered Echoes in a Quantum-Fractal Tensor Network Framework

## Research guide

Reviewed 23 December 2026 · [Source revision 0ddfcb658](https://github.com/nousentllc/QFTN-Time-Echo-Dynamics/tree/0ddfcb65885d3c6d8e22a92aa6f7eaea94a832b6)

### Manuscript and publication

[QFTN time-echo dynamics](OTOC%20-%20Time-Reversal%20Echo%20Dynamics.tex) is available as manuscript source. The [catalog](MANUSCRIPTS.md) records the gap in compiled coverage.

### Findings and implications

The study asks whether higher-order echo measurements can distinguish changes in effective dimension across scales.

### Verification and Lean coverage

The argument maps published observables to a proposed model. This repository contains no Lean proof files.

### Negative results and counterexamples

Time-reversal interference can arise without the hypothesized self-similarity.

### Open questions

Which scale dependence would reject the hypothesis under matched noise and system size?

### Versions and reproduction

Compare the echo definition with the proposed scaling law and record which parameters come from an external experiment. [Recorded file identities](manuscript_inventory_2026-12-13.json)

## Manuscripts and source preservation · 13 December 2026

The historical editable monograph is present. No corresponding compiled PDF was found in the inspected main tree; different historical PDFs in the broader QFTN archive are not asserted to be an exact build of this TeX.

[PDF and manuscript catalog](MANUSCRIPTS.md) · [Machine-readable inventory](manuscript_inventory_2026-12-13.json). This reconciliation updates custody and navigation; it does not report a fresh scientific or Lean verification.


**Author:** Justin Candler  
**Affiliation:** Nous Enterprises LLC  
**Date:** January 16, 2026  
**License:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 (CC BY-NC-SA 4.0)

This repository contains the LaTeX source of the theoretical monograph:

> **Out-of-Time-Ordered Echoes in a Quantum-Fractal Tensor Network Framework**  
> Integrating Theory with Google’s OTOC(2) Experiments

The work presents a comprehensive unification of Google Quantum AI’s 2025 OTOC(2) “Quantum Echoes” experiment (on the 103-qubit Willow processor) with the Quantum-Fractal Tensor Network (QFTN) paradigm. It demonstrates how time-reflection symmetry and multi-scale interference constrain fractal entropy dissipation, reformulate pointer-state geometry using Fubini–Study metrics and Berry curvature corrections, integrate running spectral dimension into temporal entanglement, and extend RG/EFT with fractional operators culminating in proposed polyadic supersymmetry.

## Key Results & Contributions

- **Multi-scale master equation** yielding stretched-exponential and power-law coherence decay, quantitatively matching OTOC(2) signals and slow fractal modes.
- **Curvature-corrected pointer states** as fixed points of an echo superoperator, incorporating Berry curvature penalties in the Fubini–Study metric.
- **Running spectral dimension** $d_s(t)$ in time-domain entanglement curves, predicting two-regime decay consistent with EEG coherence and suggesting criticality at $d_s \approx 2$ for maximal memory retention.
- **Extended RG/EFT** with fractional time derivatives and echo corrections, revealing emergent polyadic supersymmetry underlying multi-arm interference.
- **Fractal Hamiltonians** producing towers of Berry phases that cancel under echoes, with entanglement entropy bounds scaling as $L^{D_f}$ (fractal-dimension area law).
- **Cross-domain universality** — linking quantum processor echoes to CMB log-periodic patterns, EEG long-lived coherence, and potential quantum gravitational signals.

The framework offers testable predictions for higher-order OTOC measurements, Berry curvature routing as a geometric control strategy, and multi-echo protocols in neural cultures.

## Repository Contents

- `OTOC - Time-Reversal Echo Dynamics.tex` — Complete LaTeX source (main document)
- [References.bib](References.bib) contains the bibliography.

## How to Compile

1. Ensure you have a modern TeX distribution (TeX Live 2024+ or MikTeX recommended).
2. Install required packages (most are standard; XeLaTeX/LuaLaTeX preferred for fontspec).
3. Run:

xelatex "OTOC - Time-Reversal Echo Dynamics.tex"
bibtex "OTOC - Time-Reversal Echo Dynamics"
xelatex "OTOC - Time-Reversal Echo Dynamics.tex"   # twice

Or use `latexmk -xelatex` for automatic handling.

Related Work & Contact
This monograph builds on and cites foundational works in quantum chaos, fractal geometry, decoherence, and quantum gravity. For questions, corrections, or collaboration:

## Citation

If you find this work useful, please cite as:

```bibtex
@techreport{candler2026qftn,
author       = {Candler, Justin},
title        = {Out-of-Time-Ordered Echoes in a Quantum-Fractal Tensor Network Framework},
institution  = {Nous Enterprises LLC},
year         = {2026},
month        = {January},
note         = {Draft monograph, January 16, 2026},
url          = {https://github.com/NousEntLLC/qftn-otoc-echoes}
}
