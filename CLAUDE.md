# CLAUDE.md - AI Assistant Guide

This file provides context for AI assistants working with the **Hands-On Data Analysis with Pandas (2nd Edition)** repository.

## Project Overview

This is an educational textbook companion repository by Stefanie Molin ([@stefmolin](https://github.com/stefmolin)), published by Packt (April 29, 2021). It contains Jupyter notebooks, datasets, Python scripts, and a local package used throughout a 12-chapter book on data analysis with pandas.

**This is not a software library or web application.** There is no test suite to run, no build step, and no server to start. The primary artifacts are Jupyter notebooks meant to be executed interactively.

## Repository Structure

```
/
├── requirements.txt          # Pinned Python dependencies
├── ch_01/ - ch_12/           # Chapter directories (notebooks + data)
├── solutions/                # Exercise solutions mirroring chapter structure
├── visual-aids/              # Local Python package (visual_aids) installed via pip
├── appendix/                 # Appendix notebook
└── _img/                     # Images for README
```

### Chapter Layout (repeated pattern)

Each chapter directory follows this structure:

```
ch_NN/
├── README.md                 # Chapter description and notebook list
├── N-descriptive_name.ipynb  # Sequential content notebooks
├── exercises.ipynb           # End-of-chapter exercises
└── data/                     # CSV, JSON, SQLite files used in notebooks
```

### Chapter Summary

| Dir     | Topic |
|---------|-------|
| `ch_01` | Intro to data analysis, stats foundations, environment setup |
| `ch_02` | Pandas DataFrames basics, data structures |
| `ch_03` | Data wrangling, API data collection, cleaning, reshaping |
| `ch_04` | Aggregation, merging, time series, rolling calculations |
| `ch_05` | Visualization with pandas and matplotlib |
| `ch_06` | Seaborn plots, customization, presentation-ready charts |
| `ch_07` | Financial analysis (Bitcoin/stocks) using the `stock-analysis` package |
| `ch_08` | Rule-based anomaly detection on simulated login data |
| `ch_09` | Machine learning intro with scikit-learn |
| `ch_10` | Model optimization, cross-validation, hyperparameter tuning |
| `ch_11` | ML-based anomaly detection (revisits ch_08 data) |
| `ch_12` | Resources for further learning (open-ended exercises, no solutions) |

## Environment Setup

**Python version:** 3.7.1 or 3.8 (not 3.9+, due to dependency incompatibilities)

```bash
# Create a virtual environment (Python 3.7 or 3.8)
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install all dependencies (requires git to be installed)
pip install -r requirements.txt

# Launch JupyterLab
jupyter lab
```

**Verify setup:**
```bash
cd ch_01
python check_environment.py
```
Or open `ch_01/checking_your_setup.ipynb` in JupyterLab.

### Key Dependencies (pinned in requirements.txt)

| Package | Version | Purpose |
|---------|---------|---------|
| pandas | 1.2.0 | Core data manipulation |
| numpy | 1.19.2 | Numerical computing |
| matplotlib | 3.3.2 | Base visualization |
| seaborn | 0.11.0 | Statistical visualization |
| scikit-learn | 0.23.2 | Machine learning |
| scipy | 1.5.2 | Scientific computing |
| statsmodels | 0.11.1 | Statistical modeling |
| sqlalchemy | 1.3.19 | Database access |
| jupyterlab | 3.0.4 | Notebook environment |
| requests | 2.24.0 | HTTP/API calls |

**External packages (installed from GitHub at `@2nd_edition` tag):**
- `login-attempt-simulator` — Used in ch_08 and ch_11 to simulate attack data
- `ml-utils` — ML utilities used in ch_09 and ch_10
- `stock-analysis` — Stock/Bitcoin analysis package used in ch_07

**Local package:**
- `./visual-aids` — Installed as `visual_aids`, provides stats, ML, and finance visualizations used across chapters

## Python Scripts

| File | Purpose |
|------|---------|
| `ch_01/check_environment.py` | Validates Python version and all package installations |
| `ch_04/window_calc.py` | Demonstrates pandas pipe + window calculations |
| `ch_06/color_utils.py` | Color manipulation helpers for seaborn |
| `ch_06/viz.py` | Regression residual plots and KDE utilities |
| `ch_08/simulate.py` | CLI script to generate login attack simulation data |
| `ch_11/simulate.py` | Similar simulation for ch_11 |
| `ch_11/merge_logs.py` | Merges simulated log files for analysis |

### Running `ch_08/simulate.py`

```bash
cd ch_08
python simulate.py --days 30 --seed 42
```

Supports `--days`, `--start_date`, `--seed`, and `--paths` arguments (uses `argparse`).

## The `visual_aids` Package

Located in `visual-aids/`, this local package is installed via `pip install ./visual-aids`.

| Module | Contents |
|--------|---------|
| `stats_viz.py` | Anscombe's quartet, KDE plots, distribution visualizations |
| `ml_viz.py` | Confusion matrix, ROC curve visualizations |
| `finance_viz.py` | Financial analysis visualizations |
| `sim_viz.py` | Simulation result visualizations |
| `utils.py` | Image manipulation (grayscale, color replacement) |

Data files in `visual-aids/visual_aids/data/`:
- `DatasaurusDozen.tsv`
- `market_segmentation_cluster_example.csv`
- `sample_roc_curves.csv`

## Notebook Naming Conventions

- **Content notebooks:** `N-descriptive_name.ipynb` (e.g., `1-pandas_data_structures.ipynb`)
- **Exercise notebooks:** `exercises.ipynb` (one per chapter)
- **Solution notebooks:** In `solutions/ch_NN/`, named `solutions.ipynb` or `exercise_N.ipynb`

## Code Conventions

- **Python style:** PEP 8, with docstrings on all functions using `Parameters` and `Returns` sections
- **No type hints** — Codebase targets Python 3.7 compatibility
- **Logging:** Scripts use Python's `logging` module with a standard `FORMAT` string and module-level logger
- **CLI scripts:** Use `argparse` for command-line argument parsing
- **No test framework** — Educational repo; validation is done via `check_environment.py` and notebook execution
- **Imports in notebooks:** Typically all imports at the top of the first code cell

## `.gitignore` Patterns

```
.ipynb_checkpoints    # Jupyter auto-saves
__pycache__/          # Python bytecode
*images/              # Generated image directories
*egg-info             # Package build artifacts
*.png                 # Image files
*.dot                 # Graphviz files
```

## Solutions

Solutions for chapters 1–11 are in `solutions/`. Chapter 12 has no solutions (open-ended exercises). Solutions mirror the chapter directory structure.

## Cloud Execution

This repository supports cloud-based execution without local setup:
- **Binder:** Pre-configured environment, no setup needed
- **Google Colab:** Open any notebook directly from GitHub
- **nbviewer:** Read-only rendered view of notebooks

## Development Workflow Notes

- **No CI/CD** — No GitHub Actions, Travis CI, or other automation
- **No linting config** — No `flake8`, `black`, or `mypy` configuration files
- **Data files are committed** — CSV, JSON, and SQLite files live in `ch_NN/data/` directories
- **Generated files are gitignored** — PNG outputs, `.ipynb_checkpoints/`, etc.
- **Branch for this session:** `claude/claude-md-mm3vj4f5105kmu3x-bZDEY`

## Key Things to Know When Making Changes

1. **Notebook cell outputs** — When editing notebooks, consider whether to clear or preserve outputs. Committed notebooks in this repo often include outputs.
2. **Pinned versions** — `requirements.txt` uses exact `==` pins. Be cautious about upgrading — many combinations break with Python 3.9+ or newer library versions.
3. **Data dependencies** — Notebooks load data from relative paths like `../data/` or `./data/`. Maintain this relative structure.
4. **External packages** — `stock-analysis`, `login-attempt-simulator`, and `ml-utils` are pinned to the `@2nd_edition` git tag. Do not upgrade casually.
5. **No imports of `visual_aids` from outside a running notebook/script** — It must be installed first via `pip install ./visual-aids`.
6. **Chapter 8 and 11 simulation scripts** must be run before the corresponding notebooks if the data files don't already exist.
