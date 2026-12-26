# Reactive Power Marginal Price Calculator

[![MATLAB](https://img.shields.io/badge/MATLAB-R2019b%2B-orange)](https://www.mathworks.com/products/matlab.html)
[![MATPOWER](https://img.shields.io/badge/MATPOWER-AC%20OPF-blue)](https://matpower.org/)
[![System](https://img.shields.io/badge/Test%20System-39--Bus-success)](https://github.com/mahdigholizadeh/Reactive-pPower-LMP-Calculator)
[![License](https://img.shields.io/badge/License-Research%20Attribution-purple)](LICENSE)

> **Statistical analysis of Reactive Power Locational Marginal Price (RLMP) behavior at off-peak and peak operating points in a 39-bus power system.**

This MATLAB project performs stochastic AC optimal power flow studies, extracts active- and reactive-power marginal prices, and compares their empirical distributions across single buses, multiple buses, and the complete system.

<div align="center">

**ALMP** = marginal cost of active power<br>
**RLMP** = marginal cost of reactive power<br>
**Operating points** = perturbed off-peak and peak loads

</div>

---

## Table of Contents

- [Scientific Objective](#scientific-objective)
- [Repository Contents](#repository-contents)
- [Methodology](#methodology)
- [Model and Solver Configuration](#model-and-solver-configuration)
- [Scenario Generation](#scenario-generation)
- [Statistical and Visual Analysis](#statistical-and-visual-analysis)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configurable Parameters](#configurable-parameters)
- [Outputs and Interpretations](#outputs-and-interpretations)
- [Reproducibility Guidance](#reproducibility-guidance)
- [Citation](#citation)
- [License](#license)

---

## Scientific Objective

The project investigates whether the stochastic behavior of nodal reactive-power prices changes significantly between loading regimes.

For every converged Monte Carlo operating point, the script records:

| Quantity | MATPOWER field | Typical unit | Interpretation |
|---|---|---:|---|
| Active locational marginal price (ALMP) | `LAM_P` | `$/MWh` | Marginal active-power cost at a bus |
| Reactive locational marginal price (RLMP) | `LAM_Q` | `$/MVArh` | Marginal reactive-power cost at a bus |
| Off-peak ALMP/RLMP | — | — | Lower-load operating regime |
| Peak ALMP/RLMP | — | — | Higher-load operating regime |
| Congestion state | Branch flow vs. `RATE_A` | MVA | Used for bus selection and congestion diagnostics |

The principal statistical questions are:

1. Are RLMP distributions approximately normal at either operating point?
2. How do mean, dispersion, skewness, and kurtosis vary with load?
3. Does congestion change the selected analysis bus?
4. How does the empirical RLMP shape differ across individual buses?
5. Is there a statistically visible relationship between ALMP and RLMP?
6. How does the standardized joint ALMP/RLMP trajectory evolve in the complex plane?

---

## Repository Contents

| File | Role |
|---|---|
| [`PEC_mahdigholizadeh_LMP.m`](PEC_mahdigholizadeh_LMP.m) | Main Monte Carlo AC-OPF and statistical analysis program |
| [`case39_gh.m`](case39_gh.m) | Modified 39-bus New England MATPOWER case |
| [`mahdigholizadeh_PSE_Project_Report_EN.pdf`](mahdigholizadeh_PSE_Project_Report_EN.pdf) | English project report |
| [`mahdigholizadeh_PSE_Project_Report_FA.pdf`](mahdigholizadeh_PSE_Project_Report_FA.pdf) | Persian project report |
| [`LICENSE`](LICENSE) | Research attribution license |

---

## Methodology

### 1. Base-network conditioning

Before simulation, the script:

- Loads `case39_gh`.
- Maps branch terminal buses to MATPOWER bus indices.
- Assigns thermal `RATE_A`, `RATE_B`, and `RATE_C` values to branches without ratings.
- Uses voltage-level and generator-headroom rules for branches and GSU transformers.
- Merges parallel branch groups into equivalent impedance and combined thermal ratings.
- Corrects inverted generator P/Q and bus-voltage bounds.
- Widens degenerate variable bounds.
- Uses an AC-OPF natural-flow fallback when an unrated branch remains.

### 2. Congestion-aware bus selection

Three `circuit_breaker` modes are supported:

| Mode | Bus behavior |
|---:|---|
| `0` | Exploration pass selects the bus most frequently associated with congestion |
| `1` | Most-congested bus is detected again for each scenario |
| `2` | Uses the manually configured `bus_idx` throughout the run |

The script can separately track up to five buses in `node_set`, as well as:

- the dynamically or manually selected single bus;
- the mean ALMP/RLMP across all buses for each scenario.

### 3. Stochastic operating points

For each iteration, the script:

1. Draws a common random-load factor.
2. Constructs an off-peak and peak base scale.
3. Applies independent ±5% area factors.
4. Scales both `PD` and `QD`.
5. Runs AC OPF twice: once for off-peak and once for peak loading.
6. Retains the result only if both solves converge.

The load scaling is:

\[
sf_{\text{off}}=0.70+0.05(2r-1)
\]

\[
sf_{\text{peak}}=1.00+0.05(2r-1)
\]

with a correlated daily-load factor and additional area-specific perturbations.

### 4. Marginal-price extraction

For a converged solution, the script reads:

\[
\text{ALMP}_{i,k}=\texttt{LAM\_P}_{i,k}
\]

\[
\text{RLMP}_{i,k}=\texttt{LAM\_Q}_{i,k}
\]

where \(i\) denotes the scenario and \(k\) denotes the bus or node set.

### 5. Robust distribution filtering

Visualizations use a Tukey IQR fence:

\[
[Q_1-k\,IQR,\;Q_3+k\,IQR]
\]

The script currently uses \(k=3\), a wider *far-out* fence that preserves secondary price clusters while suppressing extreme observations.

> Filtering is used for some visualizations; raw converged values remain available in the pre-allocated arrays.

---

## Model and Solver Configuration

- **Engine:** [MATPOWER](https://matpower.org/)
- **Power-flow model:** AC current-balance formulation
- **Primary OPF solver:** MIPS
- **Fallback/reference solver:** MIPS
- **Power-flow algorithm:** Newton-Raphson
- **Branch flow limit type:** apparent power (`S`)
- **Bus voltage and generator limit enforcement:** enabled in the relevant OPF and solver settings
- **Warm start:** DC-OPF-assisted start is enabled

Key MATPOWER options include:

```matlab
'model', 'AC'
'opf.ac.solver', 'MIPS'
'pf.alg', 'NR'
'opf.flow_lim', 'S'
'opf.violation', 1e-6
'mips.feastol', 1e-6
'mips.gradtol', 1e-6
'mips.comptol', 1e-6
```

Solver behavior and result success should be verified for your MATLAB/MATPOWER environment because numerical convergence can vary with software versions and operating-system toolchain components.

---

## Scenario Generation

The default production run is:

```matlab
num_scenarios = 50000;
```

Each scenario is a paired off-peak/peak problem. The script scales both active and reactive demand, but does not model all real-time market processes such as reserve co-optimization, uncertainty forecasts, renewables, or unit commitment.

The default load envelope is approximately:

- **Off-peak:** 70% mean load ±5% global variation ±5% area variation
- **Peak:** 100% mean load ±5% global variation ±5% area variation
- **Mid-point:** 85% with an off/peak spread of 15 percentage points

The implementation applies area factors in addition to the base scale:

\[
PD' = PD \times sf \times (1+\Delta_a)
\]

\[
QD' = QD \times sf \times (1+\Delta_a)
\]

where \(\Delta_a\) is uniformly sampled from \([-0.05,+0.05]\).

---

## Statistical and Visual Analysis

The script prints and plots:

### Summary statistics

- Mean
- Standard deviation
- Skewness
- Kurtosis
- Pearson correlation between ALMP and RLMP

### Distribution analysis

- Empirical histogram versus normal PDF
- Q-Q plots
- Kernel density estimates
- Standardized ALMP/RLMP density overlays
- ALMP/RLMP correlation scatter plots with linear trend lines

### Spatial analysis

- Five-node RLMP density comparison
- Standardized multi-node shape comparison
- System-average ALMP and RLMP distributions

### Complex-plane analysis

The joint standardized price vector is evaluated as:

\[
Z=\frac{ALMP-\mu_{ALMP}}{\sigma_{ALMP}}
+i\frac{RLMP-\mu_{RLMP}}{\sigma_{RLMP}}
\]

This representation enables visual comparison of the coupled active/reactive price trajectory.

---

## Installation

### Requirements

- MATLAB R2019b or newer recommended
- MATLAB **Statistics and Machine Learning Toolbox**
- MATPOWER compatible with your MATLAB release
- Sufficient RAM and CPU time for the configured scenario count

The script uses:

- `runopf`
- `mpoption`
- `loadcase`
- `define_constants`
- `histogram`
- `ksdensity`
- `qqplot`
- `corrcoef`
- `skewness`
- `kurtosis`

### 1. Install MATPOWER

```text
https://matpower.org/
```

Follow the MATPOWER installation instructions, then add it to the MATLAB path:

```matlab
addpath(genpath('/path/to/matpower'));
savepath;
```

On Windows, the equivalent can be performed through **MATLAB → Set Path**.

### 2. Clone this repository

```bash
git clone https://github.com/mahdigholizadeh/Reactive-pPower-LMP-Calculator.git
cd Reactive-pPower-LMP-Calculator
```

### 3. Open MATLAB

Set the repository folder as the MATLAB working directory so `loadcase('case39_gh')` resolves the local case file.

---

## Quick Start

In MATLAB:

```matlab
addpath(pwd);
ALMPANDRLMP
```

The script is intentionally interactive and opens multiple figures. A normal run prints per-scenario progress and a convergence summary.

For a first verification run, reduce the default workload:

```matlab
num_scenarios = 100;
```

Then replace it with the intended sample size for final analysis:

```matlab
num_scenarios = 50000;
```

---

## Configurable Parameters

### Bus selection

```matlab
circuit_breaker = 2;
bus_idx = 8;
node_set = [3 4 7 20 24];
```

`bus_idx` is the conventional bus-row index, not necessarily a raw bus-ID number. `node_set` also contains row indices.

### Load perturbation

```matlab
mid_peak = 0.85;
delta_peak = 0.15;
spread = 0.05;
area_spread = 0.05;
```

### Monte Carlo sample count

```matlab
num_scenarios = 50000;
exploration_scenarios = 30;
```

### Plot filtering

```matlab
filter_outliers(data, 3);
```

Use `k=1.5` for a conventional outlier fence or `k=3` for the wider far-out threshold used by this project.

---

## Outputs and Interpretations

### Console outputs

- Network dimensions
- Branch-rating and parallel-branch corrections
- Converged-scenario count
- Moments for all reported price categories
- ALMP/RLMP Pearson correlation
- Per-node moments
- System-average moments

### MATLAB figures

1. Histograms versus normal distributions
2. Q-Q plots
3. Standardized ALMP/RLMP KDE plots
4. ALMP/RLMP correlation scatter plots
5. Five-node RLMP comparisons
6. Standardized node overlays
7. System-average distributions
8. Complex-plane ALMP/RLMP trajectories

The figures are suitable for visual inspection and can be exported directly from MATLAB. The script does not currently write price matrices or images to disk automatically.

---

## Reproducibility Guidance

For a reproducible scientific run:

1. Record the MATLAB and MATPOWER versions.
2. Record the git commit or release version.
3. Initialize MATLAB's random-number stream explicitly.
4. Record `num_scenarios`, load ranges, node indices, and solver settings.
5. Report the number of converged and discarded scenarios.
6. State whether IQR filtering was applied and the value of `k`.
7. Export or save raw price matrices before plotting if they will be shared.
8. Report convergence failures instead of silently excluding failed OPFs.

Example random-stream setup:

```matlab
rng(2026, 'twister');
```

Place this before the first `rand` call in `ALMPANDRLMP`.

---

## Citation

If this repository or its implementation contributes to a publication, thesis, report, dataset, or derived software, cite both the repository and the relevant commit or tagged release.

```bibtex
@software{gholizadeh_reactive_rlmp_39bus,
  author       = {Mahdi Gholizadeh},
  title        = {{Reactive Power Marginal Price Calculator:
                   Statistical Analysis of RLMP Behavior in a 39-Bus System}},
  year         = {2026},
  url          = {https://github.com/mahdigholizadeh/Reactive-pPower-LMP-Calculator},
  note         = {MATLAB implementation and 39-bus MATPOWER case}
}
```

Plain-text citation:

```text
M. Gholizadeh, "Reactive Power Marginal Price Calculator:
Statistical Analysis of RLMP Behavior in a 39-Bus System,"
GitHub repository, 2026.
https://github.com/mahdigholizadeh/Reactive-pPower-LMP-Calculator
```

For scientifically valid reuse, disclose any modifications to the case, scenario scales, solver settings, filtering, or statistical procedure.

---

## License

This project is distributed under a custom **Research Attribution License**.

Permitted uses include private, educational, commercial, and research use. **Academic or scientific use is valid only if the work gives clear attribution to this repository** and identifies the used code, commit, or release.

See [`LICENSE`](LICENSE) for the full terms.