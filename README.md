# David Christie & Kristina Stefanitsis

Independent mathematical and computational researchers advancing open frontiers in quantum error correction, combinatorial design, coding theory, extremal combinatorics, optimization, circuit complexity, and micro-CT imaging.

Every published result is accompanied by deterministic C++20 / reproducible verification code, machine-readable witnesses, and cryptographic SHA-256 manifests.

---

## Research Highlights

| Venue / Domain | Reported Results |
| :--- | :--- |
| **qLDPC Challenge** (`unitaryfoundation/qldpc-challenge`) | **44 reported entries** — weight-6 Pareto-frontier qLDPC codes, unrestricted CSS codes (up to `[[630, 70, 16]]` and `[[640, 80, 15]]`), exact-distance certifications, and 5 distance refutations |
| **Covering Array Tools** (`coveringarraytools.org`) | **10 new upper bounds** across strengths 2, 3, and 4 — including `CA(93; 2, 18, 8)`, `CA(122; 2, 29, 9)`, `CA(112; 3, 17, 4)`, `CA(183; 4, 13, 3)`, and `CA(418; 2, 34, 16)` |
| **OpenBounds** | New covering-array upper bound (`ca-t2-k10-v5-upper`) and active binary / constant-weight code constructions |
| **Quantavane Prestige 100** | Slot #97 (`1a-upper`) Sidon autocorrelation upper bound (`C_1a = 1.502742728...`) |

Verification status: Some qLDPC PR workflows await maintainer approval. The Quantavane witness was reported as locally checked and awaits independent replay; a lower 1a-upper result has been submitted separately.

---

## Research Boards & Open Frontiers

- **Quantum Error Correction (qLDPC & CSS Codes):** Weight-6 qLDPC Pareto-frontier constructions, unrestricted CSS codes, exact-distance certification, and distance refutations.
- **Covering Arrays:** Strength-2, strength-3, and strength-4 covering array upper bounds (`coveringarraytools.org` and OpenBounds).
- **Coding Theory & Constant-Weight Codes:** Binary codes and constant-weight code lower bounds.
- **Ramsey Theory & Extremal Graph Theory:** Classical and multicolor Ramsey bounds (`R(5,5)`, `R(3,3,3,3)`, `R(4,4,4)`, `R(3,3,5)`, `R(4,6)`, `R(4,7)`, `R(3,10)`), Cayley constructions, and Turán / Zarankiewicz extremal graphs.
- **Additive Combinatorics:** Schur numbers (`S(6)`), weak Schur numbers (`WS(5)`), Van der Waerden numbers (`W(2,7)`), and Sidon sets.
- **Algebraic & Finite-Geometry Structures:** Hadamard matrices (`H(3452)`), planar and cyclic difference sets (Singer constructions), Big APN functions (`n = 8`), mutually orthogonal Latin squares (`3-MOLS(10)`), Latin transversals (Ryser's conjecture), and order-7 bimagic squares.
- **Matrix Multiplication & Tensor Rank:** Bilinear matrix-multiplication tensor decompositions.
- **Optimization & Autocorrelation Inequalities:** Sidon autocorrelation bounds (`1a-upper`) and continuous optimization benchmarks.
- **Boolean Circuit Complexity:** Pure C++20 circuit synthesis and lower-bound verification.
- **Fluid Dynamics & Formal Verification:** Navier–Stokes / Stokes analysis and Lean formalization.
- **Quantum Foundations:** Deterministic C++20 analysis of NIST 2015 Bell-test datasets.
- **Micro-CT Scroll Imaging (Vesuvius Challenge):** Deterministic C++20 3D volumetric micro-CT ink detection, calibration, and verification across Herculaneum papyrus scrolls.

---

## Verification Standard

All released artifacts are built for independent, offline verification:
- Standalone witnesses and exact-distance / algebraic checkers
- Deterministic C++20 implementations (`-std=c++20 -O3`)
- Complete SHA-256 checksum manifests
