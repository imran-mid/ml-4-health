# ml-4-health

## Cornell Tech ML for Health INFO5375 project

Machine Learning for Health (ML4Health) project exploring depression screening using NHANES 2021–2023 data.

This repository contains exploratory data analysis and modeling notebooks for studying moderate-or-greater depressive symptoms (PHQ-9 ≥ 10) using demographic and lifestyle variables from NHANES.

---

## 📌 Project Overview

The long-term goal of this project is to evaluate whether additional behavioral features (e.g., diet) improve depression risk prediction beyond baseline demographic characteristics.

This first notebook focuses on:

- Loading NHANES Depression (DPQ) and Demographics (DEMO) modules
- Constructing PHQ-9 total scores
- Defining a binary depression screening outcome (PHQ-9 ≥ 10)
- Producing initial descriptive statistics and visualizations

This repository will grow throughout the semester as we add modeling and evaluation notebooks.

---

## 📂 Project Structure

```bash
ml-4-health/
│
├── data/                # NHANES XPT input files (not committed if large)
├── notebooks/           # Jupyter notebooks
│   └── 01_eda_depression_demographics.ipynb
├── figures/             # Saved PNG outputs
├── environment.yml      # Conda environment
├── requirements.txt     # pip/venv environment
└── README.md
```

## 🧪 Data

This project uses publicly available NHANES 2021–2023 data from the CDC.

Required files in the `data/` directory:

- `DPQ_L.xpt` — Depression Screener (PHQ-9)
- `DEMO_L.xpt` — Demographics

Data source:  
[https://wwwn.cdc.gov/nchs/nhanes/](https://wwwn.cdc.gov/nchs/nhanes/)

---

## ⚙️ Environment Setup

You may use either Conda or venv.

---

### Option 1 --> Conda

```bash
conda env create -f environment.yml
conda activate ml4health
jupyter lab
```

You may use `jupyter notebook` instead of `jupyter lab` if preferred.

### Option 2 —-> Python venv

macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Windows (PowerShell)

```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter lab
```

## Running Notebook #1

From the project root (ml-4-health), open:

- notebooks/01_eda_depression_demographics.ipynb

This notebook:

- Loads `data/DPQ_L.xpt`
- Loads `data/DEMO_L.xpt`
- Merges on `SEQN`
- Constructs PHQ-9 total score
- Creates binary label (PHQ-9 ≥ 10)
- Produces 3 report-ready plots

Generated outputs:

- `figures/phq9_hist.png`
- `figures/prevalence_overall.png`
- `figures/prevalence_by_group.png`

## Current Outputs (EDA)

The first notebook produces:

1. Distribution of PHQ-9 total scores
2. Overall prevalence of moderate-or-greater depression
3. Depression prevalence by demographic subgroup

These outputs are used for the project proposal and initial dataset understanding.

## Next Steps (Planned)

Future notebooks will include:

- Dietary feature engineering
- Baseline demographic-only model
- Incremental model comparison
- Subgroup performance analysis
- Evaluation metrics (AUROC, AUPRC, calibration)

### Notes

- Survey weights are currently not applied (to be considered in future analysis).
- Missing data handling is documented within notebooks.
- All paths are relative for reproducibility.

## Troubleshooting

If Jupyter cannot find your environment kernel:

```bash
python -m ipykernel install --user --name ml4health
```

Then select the kernel manually inside Jupyter.

If you see issues reading .xpt files:

- Ensure pandas is installed
- Confirm files are inside the data/ directory.

## Use of AI

- `Readme.md` generated with AI
- Code used in `notebooks` includes AI generated code.
