# CSCI 109A (COMPSCI 1090A) — Group 13 Project

**From Degree to Employment: Early-Career Outcomes of Data and AI Graduates**  
Harvard University · Fall 2026  
**Members:** Souchitra Vongsomphou, Hrayr Kostanyan, Paulo Alves de Oliveira Junior, William Conlon

---

## Research Questions & Dataset

Using the NSF **National Survey of College Graduates (NSCG) 2023** public-use microdata (`n = 1,461` 2018–2022 bachelor's and master's graduates in computer science, statistics, operations research, or applied mathematics in the U.S. labor force):

1. **Primary question:** How well do characteristics known at graduation predict whether a graduate is *at risk* of missing a full-time, degree-related job (part-time, full-time outside their field, or unemployed) in February 2023? Models are tuned and selected on survey-weighted out-of-fold PR-AUC using nested cross-validation and a one-standard-error simplicity rule before a single evaluation on the held-out 20% test set.
2. **Secondary question:** Do master's graduates hold full-time, degree-related jobs more often than bachelor's graduates with similar backgrounds?

---

## Repository Layout & Deliverables

- `cs1090a_ms4_main_group13.ipynb` — Main end-to-end Milestone 4 analysis notebook (EDA, prototype & weight-overlap diagnostics, 19 model/re-balancing configurations across 7 families, 1-SE selection, calibration, held-out test evaluation, permutation importance, fairness audit, and secondary degree comparison).
- `cs1090a_ms4_report_group13.pdf` / `cs1090a_ms4_report_group13.docx` — Final Milestone 4 report (submission PDF and Word source).
- `cs1090a_ms4_presentation_group13.pptx` — Final Milestone 4 slide deck (15 slides, aligned with the notebook and report).
- `archive/` — Earlier Milestone 4 v1 drafts (`cs1090a_ms4_report_group13_v1.docx`, `cs1090a_ms4_presentation_group13_v1.pptx`).
- `notebooks/nscg_data/nscg_clean.csv` — Cleaned analysis dataset (`n = 1,461`). Raw NSCG archives (`college_grads_2023.zip`, `pcg23Public/`) are gitignored due to GitHub file-size limits and can be re-downloaded/regenerated with `notebooks/milestone2.ipynb`.
- `notebooks/` — Earlier milestone and exploratory notebooks (`milestone2.ipynb`, `milestone3.ipynb`, `milestone4_paulo.ipynb`, `nscg_analysis.ipynb`).
- `pyproject.toml`, `uv.lock`, `requirements.txt` — Locked Python dependencies (`Python >=3.12,<3.14`).

---

## Environment Setup & Reproducibility

### 1. Install dependencies

Using [`uv`](https://docs.astral.sh/uv/) (recommended):

```bash
uv sync
```

Or with `pip` in a Python 3.12–3.13 virtual environment:

```bash
pip install -r requirements.txt
```

### 2. Regenerate cleaned data (optional)

`notebooks/nscg_data/nscg_clean.csv` is committed in the repository. To rebuild it from the public NSCG 2023 microdata, run `notebooks/milestone2.ipynb`.

### 3. Run the Milestone 4 notebook

Open `cs1090a_ms4_main_group13.ipynb` in JupyterLab/VS Code and run **Restart Kernel and Run All Cells**, or execute it from the command line at the repository root:

```bash
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 cs1090a_ms4_main_group13.ipynb
```
