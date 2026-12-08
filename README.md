# TCMR-Turbine-Thermal-Representation

**Interpretable representation of steam turbine casing thermal responses by integrating temporal motifs with staged mechanism models**

> **Double-Anonymized Peer-Review Notice:** This repository provides the project metadata, verified configuration manifests, and code/data directory specifications accompanying the manuscript currently under double-anonymized peer review. Author names, institutional affiliations, and grant acknowledgments are intentionally withheld from repository files during review and will be added upon publication.

---

## Overview

Monitoring thermal transients in thick-walled steam turbine casings relies on distributed control system (DCS) archives recorded under deadband compression and asynchronous timestamps. Because metal heat storage filters convective steam excitation, equal-amplitude steam-temperature fluctuations produce distinct casing temperature trajectories depending on duration and prior thermal history. Purely geometric waveform compression overlooks this dynamic filtering, whereas decomposing metal temperatures directly confounds current steam excitation with stored heat. Furthermore, sparse deadband cooling records and redundant motif dictionaries admit multiple compatible parameter tuples and sparse codes, making single-point attribution unreliable.

**Thermal-response-constrained Motif Representation (TCMR)** links steam-temperature temporal motifs quantitatively to dual-channel (upper and lower) casing thermal actions while bounding terminal state drift and explicitly auditing parameter and coding multiplicity:

1. **Native-Breakpoint Staged Slow-State Propagation (`M4`):** Evaluates zero-order-held (ZOH) linear thermal transitions across unequal deadband intervals via augmented matrix exponentials without uniform-grid interpolation artifacts, coupling a fast casing response with a slow internal thermal storage state across *steam-on* and *low-valve-pressure* (shutoff) stages.
2. **Fixed-Support Endpoint-Constrained Motif Coding:** Selects up to $s_{\max}=4$ active medoid segments via Orthogonal Matching Pursuit (OMP) from a $K=16$ Partitioning Around Medoids (PAM) dictionary of observed waveforms, then solves a strictly convex quadratic program (enumerating at most 16 Karush-Kuhn-Tucker active sets) that minimizes joint input and dual-channel reference-kernel error subject to per-channel OMP terminal error bounds.
3. **Six-Term Additive Thermal Decomposition:** Decomposes measured casing temperatures at native archive timestamps into historical state continuation, window mean-level action, model equilibrium constant, per-motif thermal contributions, coding-induced response error, and full-input model residual.
4. **Paired Parameter-Set (`I2`) and Equivalent-Code Multiplicity Audit:** Evaluates motif contribution signs and pairwise magnitude orderings simultaneously across finite acceptable shutoff-branch parameter sets ($\Theta_{\mathrm{up}}, \Theta_{\mathrm{lo}}$) and audits dominant-motif uniqueness across a 2518-candidate equivalent-code pool.

---

## Key Quantitative Benchmarks

| Evaluation Dimension | Baseline / Comparison | TCMR Result | Key Finding |
|---|---|---|---|
| Controlled parameter recovery (54 configs) | Median $\tau$ error: `3.4136%` (OMP) | **`0.6472%`** (max `1.6263%`) | Endpoint bounds curb terminal drift and sharpen dynamic parameter recovery |
| Reference-kernel terminal accuracy (2001 windows) | Unconstrained response-weighted coding (`0.1430` / `0.1143`) | **`0.0858` / `0.0681`** (`-40.00%` / `-40.39%`) | Cuts upper/lower terminal RMSE at a `0.95%` full-window trade-off (`0.1476 -> 0.1490`) |
| Fixed-code parameter multiplicity (`I2` vs. `I1`) | Marginal intervals (`I1`) across acceptable tuples | **`+210`** confirmed pairwise orderings (`0` midpoint errors) | Retains fixed-code dominant motif in `99.79%` (upper) and `99.50%` (lower) of windows |
| Joint parameter + coding multiplicity (2518 pool) | Equivalent codes at $\rho = 0\%$ tolerance | **`43.58%` / `43.65%`** unique dominant windows | Separates genuinely unique motif dominance from dictionary-redundancy sensitivity |
| Continuous shutoff-recovery tracking (2 full events) | Unified 1st-order `M0` & input-driven staged `M2` | **`0.9519` / `1.5303`** non-gap RMSE (May-June; recorded scale) | Tracks multi-week cooling/reheating continuously and isolates sensor gaps / post-shutoff rebounds |

---

## Repository Structure

```text
TCMR-Turbine-Thermal-Representation/
├── README.md                     # Project overview, benchmarks, and release policy
├── requirements.txt              # Python scientific computing dependencies
├── configs/
│   └── tcmr_manifest.json        # Verified hyperparameters, reference kernels, M4 parameters & stage rules
├── code/
│   └── README.md                 # Module specifications for ZOH propagation, KKT coding & multiplicity audits
└── data/
    └── README.md                 # DCS tag directory, data-governance protocol & controlled benchmark schema
```

---

## Data and Code Availability

- **Configuration Manifests & Specifications:** All experimental hyperparameters, discretization grids, stage-switching thresholds, steam-on reference kernels, best-fit `M4` parameters, and acceptable-set tolerances are archived in [`configs/tcmr_manifest.json`](configs/tcmr_manifest.json).
- **Source Scripts & Anonymized Benchmark Summaries:** Full Python implementation scripts and anonymized window-level benchmark summaries will be released in `code/` and `data/` upon completion of peer review, and are available to editors and reviewers upon request through the journal editorial office during review.
- **Field DCS Historian Records:** Raw 1000 MW power-plant DCS historian records are governed by utility confidentiality agreements and are available upon reasonable request subject to utility data-sharing approval.
