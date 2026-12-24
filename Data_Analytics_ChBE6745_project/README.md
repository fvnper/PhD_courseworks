# Predicting Effluent Phosphorus in Activated-Sludge Wastewater Treatment

Machine-learning models that predict the phosphorus concentration leaving the
secondary clarifier of a municipal wastewater treatment plant, using more than
200 process variables measured between 2015 and 2019. The project also
identifies which process measurements matter most, to guide the facility's
future monitoring.

> **Data availability:** the plant's operating data is not public, so it is
> **not included** in this repository. The notebooks are published with their
> saved outputs: plots, model scores and feature rankings. Outputs that
> displayed rows of the raw data have been removed. See [Data](#data) for the
> files the code expects.

## Why it matters

Phosphorus discharged into rivers drives algal blooms, so treatment plants must
keep effluent phosphorus below a strict regulatory limit (0.1 mg/L at this
site). The activated-sludge process uses microbes to remove phosphorus
biologically, but it is unstable. At this plant the effluent phosphorus
sometimes exceeds the limit for days or weeks at a time. The aims were to:

1. Build a model that predicts effluent phosphorus (Secondary Clarifier 1
   Effluent S-OPO4-P) from the other process measurements.
2. Find the features with the most influence, to inform where the plant
   should measure more often.

## Approach

```mermaid
flowchart TD
    A[Raw measurements<br/>~60k readings, 216 variables] --> B[01 Data prep: baseline]
    A --> C[04 Data prep: improved]
    B --> D[50 features with 500+ values<br/>3σ outlier removal]
    D --> E[02 Linear regression<br/>mean / median / KNN imputation]
    D --> F[03 Kernel ridge regression<br/>mean+noise / interpolation]
    C --> G[Features grouped by sampling frequency<br/>daily · semiweekly · weekly]
    G --> H[05 KRR, forward selection, LASSO]
    G --> I[06 Decision tree, gradient boosting]
```

**Baseline.** The raw long-format readings were pivoted into one row per date
and one column per variable. Below-detection readings (e.g. `<1.00`) were set
to their detection limit, and data before July 2016 was dropped because it
was sparse. Following a 10× rule of thumb, the 50 features with at least 500
values were kept, and outliers beyond 3σ were removed. Missing values were then
filled in several ways before fitting linear regression and kernel ridge
regression (KRR) with a random train/test split.

**What the baseline taught us**
- Scores changed a lot with the random seed, and a random split leaks
  information between neighbouring days in a time series.
- Heavy imputation, especially linear interpolation, can create correlations
  that aren't really there.
- Removing outliers feature by feature assumes the features are independent,
  which they aren't.

**Improved model.** Instead of dropping sparse features, all features were
grouped by how often the plant measures them: daily (32 features), semiweekly
(48) and weekly (24). Weekly features were set aside as too sparse. Only light
time-based interpolation was used, no outliers were removed, and the data was
**split chronologically** so that whole high-phosphorus episodes fall in either
training or testing. The models compared were KRR (with hyperparameter search
and forward feature selection), LASSO, a decision tree and gradient-boosted
trees.

## Results

**Improved models, daily feature set, chronological split**

| Model | Train R² | Test R² | Test MAE | Test RMSE |
|---|---|---|---|---|
| Decision tree | 0.62 | 0.27 | 0.66 | 1.03 |
| Gradient-boosted trees | 0.88 | **0.43** | 0.68 | 0.90 |
| Kernel ridge (RBF) | 0.49 | 0.37 | 0.61 | 0.63 |
| LASSO | 0.48 | **0.42** | **0.58** | **0.58** |

- **LASSO gives the best balance.** It has the lowest test errors and nearly
  the best R², with the smallest gap between training and test scores.
- **The tree models overfit.** Gradient boosting reaches 0.88 R² on the
  training data but only 0.43 on the test data. Pruning or stronger
  regularisation would be the next step.
- **The baseline's higher scores are misleading.** Baseline KRR with
  interpolated data scored a test R² of about 0.8, but only because the split
  was random and the interpolation filled gaps using neighbouring days. The
  chronological split gives a more realistic estimate.

<p align="center">
  <img src="figures/baseline_krr_parity.png" width="85%" alt="Baseline kernel ridge parity plots for two gap-filling methods">
</p>

<p align="center">
  <img src="figures/lasso_vs_krr_daily_parity.png" width="85%" alt="Parity plots for LASSO and KRR on the daily features">
</p>

<p align="center">
  <img src="figures/decision_tree_vs_gradient_boost_parity.png" width="85%" alt="Parity plots for the decision tree and gradient-boosted trees">
</p>

### Most influential features

Single-feature KRR test R² identified the strongest predictors:

| Daily features | Semiweekly features |
|---|---|
| Primary Influent S-OPO4 | Fermenter VFA to Anaerobic Zones (lb) |
| Primary Influent TP-P | Primary Effluent Lime Dose |
| Primary Effluent Total VFA | VFA Tank Discharge VFA as COD |
| Influent Total VFA | VFA Tank Discharge sCOD |
| Primary Effluent TSS | AB #1 MLSS |

Incoming phosphate and volatile fatty acids (VFA), the carbon source that the
phosphorus-removing bacteria depend on, dominate. This is consistent with how
enhanced biological phosphorus removal works. Permutation importance from the
tree models also ranks phosphate load and VFA highest. Several key VFA features
are measured only twice a week, so measuring them **daily** is a natural first
change to the facility's monitoring.

<p align="center">
  <img src="figures/permutation_importance.png" width="70%" alt="Permutation feature importance for the tree models">
</p>

## Repository structure

```
├── notebooks/
│   ├── 01_data_prep_baseline.ipynb
│   ├── 02_baseline_linear_regression.ipynb
│   ├── 03_baseline_kernel_ridge.ipynb
│   ├── 04_data_prep_improved.ipynb
│   ├── 05_improved_linear_krr_lasso.ipynb
│   └── 06_improved_nonlinear_decision_tree.ipynb
├── figures/           # plots used in this README
└── requirements.txt
```

Each notebook is annotated step by step and can be read on GitHub without
running it.

## Data

The data comes from a municipal wastewater treatment facility and is not
publicly available, so it is not included. The code expects two files:

| File | Contents |
|---|---|
| `jun2015_feb2019.csv` | Long format, one row per reading: `VariableNumber`, `MeasurementDate` (M/D/YYYY), `MeasuredValue`. Values below the detection limit appear as text, e.g. `<1.00`. |
| `wastewater_variables_legend.csv` | `VariableNumber` and `VariableName`, mapping each variable number to its name |

The target variable is **Secondary Clarifier 1 Effluent S-OPO4-P (S)**.

**Dates are shifted.** For confidentiality, every date in this repository has
been moved by the same fixed offset: printed dates, file names, the cutoff
date and this README. Plots whose axes showed calendar dates have been
removed. The time spans and intervals between dates are unchanged. To run the
notebooks on the original data, rename the file and change the cutoff date in
notebooks 01 and 04 to match.

## Running the code

If you have the data files, create the folders the notebooks use, place the
two files in `data/raw/`, and run the notebooks in order from the `notebooks/`
folder:

```bash
mkdir -p data/raw data/processed/baseline data/processed/improved
pip install -r requirements.txt
jupyter notebook notebooks/
```

`01` writes `data/processed/baseline/data_mod.csv`, which `02` and `03` read.
`04` writes the daily, semiweekly and weekly files to
`data/processed/improved/`, which `05` and `06` read. The `.gitignore` excludes
the `data/` folder, so the data cannot be committed by accident.

## Limitations and next steps

- All scores come from a single chronological split. Rolling-origin
  (walk-forward) cross-validation would give more reliable comparisons.
- Time-series methods, such as lagged features or ARIMA/LSTM models, could
  capture the process dynamics directly.
- Pruning the decision trees, or tuning the regularisation of the boosted
  trees, should reduce overfitting.

## Team

ChBE 4745/6745 (Fall 2022), Group 4, Georgia Institute of Technology:
Lisa Brown, Blake Lindner (group lead), Kumru Kocaman, Surbhi Kumar,
Suchir Ural and Haoqun Zhao.

**My contributions (Surbhi Kumar):** baseline data preparation, the baseline
linear-regression model, and the improved decision-tree and gradient-boosting
models.
