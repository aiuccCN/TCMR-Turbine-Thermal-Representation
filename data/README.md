# Data Governance and Benchmark Manifests (`data/`)

This directory documents the data schema, deadband archive governance rules, and benchmark summary structure used in the TCMR study.

## 1. Controlled Benchmark Dataset (Section 4.1)

- **54 Identifiable Configurations:** Generated under exact native-breakpoint zero-order-held (ZOH) thermal propagation across varied time constants $\tau$, steady-state gains $K$, deadband thinning ratios, and noise levels to benchmark parameter recovery across 5 coding methods + full-input reference.
- **10 Stress Configurations:** Constant-input, weak-excitation, unmodeled slow-pole, and positive/negative initial-anchor offset configurations carrying explicit unidentifiable flags (`60` stress records across full input and 5 coding methods).

## 2. Field DCS Historian Archive Schema (Sections 4.2-4.4)

Field experiments analyze four months (April-August 2017) of deadband-compressed DCS records from an in-service 1000 MW ultra-supercritical coal-fired steam turbine:

- **20 Multivariate Statistical & Forecasting Tags (`V1`-`V20`):** Spanning governing valve position (`V1`), HP/IP/LP steam temperatures and pressures (`V2`-`V6`, including IP exhaust steam input `V5: DCS2.20MAB50CT022`), bearing/pedestal vibrations (`V7`-`V12`), condenser/vacuum auxiliaries (`V13`-`V15`), lube/jacking oil pressures (`V16`-`V18`), gland seal pressure (`V19`), and leakoff steam temperature (`V20: DCS2.20MAW60CT001`) over the 220,320-point 1-min reference span.
- **Dual-Channel Casing Metal Temperatures:** Native stored archive timestamps for upper (`DCS2.20MAB50CT061`, 1834 unique records) and lower (`DCS2.20MAB50CT062`, 1639 unique records) IP rear casing temperatures across April-August 2017.

## 3. TCMR Physical Data-Governance Rules

1. **Native Timestamp Attachment:** Raw sensor tables are never aligned by row index; outputs are scored strictly at stored raw timestamps without scoring interpolated targets.
2. **Zero-Order-Held Breakpoint Integration:** Steam input advances across native stored breakpoints rather than smoothed or differenced predictor series.
3. **Amplitude & Level Preservation:** Window mean levels $\ell_w$ and physical motif scaling coefficients $c_{wk}$ are retained in recorded archive units; zero-fluctuation windows retain $\ell_w$ without artificial shape normalization.
4. **Continuous Cross-Stage State Propagation:** Fast and slow states $(y_j, z_j)$ initialize once at the first raw record and propagate continuously across stage transitions, estimation boundaries, and adjacent months without manual state resets.

## Access Policy

- Anonymized controlled-benchmark summary tables and window-level audit manifests will be deposited in this directory upon completion of peer review.
- Raw power-plant DCS historian files are subject to utility confidentiality agreements and may be requested after publication subject to utility data-sharing approval.
