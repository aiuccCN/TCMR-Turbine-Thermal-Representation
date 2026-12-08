# TCMR Source Module Specifications (`code/`)

This directory hosts the implementation modules for **Thermal-response-constrained Motif Representation (TCMR)**. Full source scripts are scheduled for public release upon completion of peer review (and available to editors/reviewers upon request during review).

## Planned Module Layout

| Module | Equations / Section | Responsibility |
|---|---|---|
| `zoh_propagation.py` | Eqs. (6)-(11), Section 3.1 | Exact native-breakpoint zero-order-held (ZOH) two-state transition propagation via $4 \times 4$ augmented state-input matrix exponentials across unequal deadband intervals $\Delta_n$. |
| `pam_dictionary.py` | Eqs. (12)-(14), Section 3.2 | Time-weighted window demeaning, RMS normalization, and Partitioning Around Medoids (PAM) selection of $K=16$ actual steam-temperature medoid segments (`170-min`, $N=680$ grid). |
| `endpoint_qp_kkt.py` | Eqs. (15)-(20), Section 3.2 | Orthogonal Matching Pursuit (OMP) $s_{\max}=4$ support selection followed by exact 16-active-set KKT enumeration for the per-channel endpoint-constrained convex quadratic program ($\lambda=100$). |
| `staged_m4_estimator.py` | Section 3.1 & Section 4.3 | Stage classification at 1-min resolution, 13,041-pair logarithmic grid scan ($\tau_f \le \tau_s \in [1, 28800]\text{ min}$) with non-negative gain constraints, SLSQP refinement, and acceptable parameter-set ($\Theta_j$) construction. |
| `additive_decomposition.py` | Eqs. (21)-(26), Section 3.3 | Six-term exact linear thermal decomposition into historical continuation $H_j(t)$, window input level $L_j(t)$, model constant $B_{0,j}(t)$, per-motif actions $C_{jk}(t)$, coding error $e_{\mathrm{code},j}(t)$, and model residual $r_{\mathrm{model},j}(t)$. |
| `multiplicity_audit.py` | Eqs. (27)-(33), Section 3.3 | Single-point (`I0`), marginal-interval (`I1`), and paired robust (`I2`) parameter-set attribution rules, together with the 2518-candidate equivalent-code dominance audit across relative loss tolerances $\rho \in \{0\%, 1\%, 2\%, 5\%\}$. |
| `controlled_benchmarks.py` | Section 4.1 | Synthetic two-channel ZOH benchmark generator covering 54 identifiable dynamic configurations and 10 rank-deficient / weak-excitation stress configurations. |

## Reproducibility Notes

- All hyperparameters and physical reference constants consumed by these modules are defined in [`../configs/tcmr_manifest.json`](../configs/tcmr_manifest.json).
- Matrix exponentials and KKT linear solves use double-precision (`float64`) arithmetic in NumPy/SciPy without stochastic training variance in the core TCMR pipeline.
