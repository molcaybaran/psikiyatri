# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a **data-only repository** for a genetic variant classification competition (Turkish: "psikiyatri"). It contains CSV training datasets in the `EĞİTİM (TRAIN) SETLERİ/` directory. There is no application server, web UI, or backend service—only data files to be processed with Python data science tooling.

### Datasets

| File | Rows | Domain |
|------|------|--------|
| `YARISMA_TRAIN_MASTER.csv` | 2931 | Master training set |
| `YARISMA_TRAIN_KANSER.csv` | 388 | Cancer-related variants |
| `YARISMA_TRAIN_PAH.csv` | 372 | PAH (Pulmonary Arterial Hypertension) |
| `YARISMA_TRAIN_CFTR.csv` | 111 | CFTR gene (Cystic Fibrosis) |

Each CSV has 353 columns: `Variant_ID`, ~343 numeric features (`AL_*`, `EK_*`), 6 categorical features (`CAT_*`), 2 amino acid features (`AA_*`), and a binary `Label` (0=benign, 1=pathogenic).

### Development environment

- **Python 3.12** is available system-wide.
- Key libraries installed via pip: `pandas`, `numpy`, `scikit-learn`, `xgboost`, `lightgbm`, `matplotlib`, `seaborn`, `jupyter`.
- The pip install location is `~/.local/bin`; ensure `PATH` includes it (`export PATH="$HOME/.local/bin:$PATH"`).
- To start Jupyter: `jupyter lab --no-browser --port=8888`.

### Gotchas

- The dataset directory name contains Turkish characters and spaces: `EĞİTİM (TRAIN) SETLERİ/`. Always quote this path when referencing it in shell commands.
- Categorical columns (`CAT_1`–`CAT_6`, `AA_1`, `AA_2`) are string-typed and need encoding (e.g., `LabelEncoder`) before use with most ML models.
- Numerical features contain NaN values; imputation (e.g., median fill) is required.
- No lint, test, or build commands exist in this repo since there is no application code. Future agents adding Python scripts should set up linting (e.g., `ruff`) and testing (e.g., `pytest`) as needed.
