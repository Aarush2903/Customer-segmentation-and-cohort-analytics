# Running the Customer Segmentation Project

This guide explains how to run the customer segmentation and market basket analysis project from setup to final dashboard. The workflow uses notebooks for development, reusable Python modules in `src/`, tests from the project root, and a Streamlit app for the final demo layer [cite:105][cite:104][cite:106].

## Project workflow

Run the project in this order:

1. Create and activate a virtual environment [cite:105].
2. Install dependencies from `requirements.txt` [cite:105].
3. Place the raw Online Retail dataset inside `data/raw/` [cite:1].
4. Run the notebooks in sequence so each step produces inputs for the next one [cite:1].
5. Run tests from the repository root with `pytest` [cite:104][cite:108].
6. Launch the Streamlit app with `streamlit run app/streamlit_app.py` [cite:105].

## Folder assumptions

The guide assumes this project structure:

```text
customer-segmentation-starter/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── src/
├── app/
├── tests/
├── requirements.txt
└── README.md
```

The notebooks depend on a cleaned dataset produced during preprocessing, and the app depends on the reusable logic stored in `src/` [cite:1].

## Setup

Open a terminal in the project root and run:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows PowerShell, activate the environment with:

```bash
.venv\Scripts\Activate.ps1
```

After installation, copy the Kaggle dataset file into `data/raw/`. The starter notebooks were written to search that folder for a CSV or Excel file before they run [cite:1].

## Notebook order

Run the notebooks in this sequence:

1. `01_eda.ipynb` — schema checks, null analysis, revenue sanity checks, and quick business understanding [cite:1].
2. `02_preprocessing.ipynb` — cleans the dataset and saves `data/processed/online_retail_clean.csv` [cite:1].
3. `03_rfm_segmentation.ipynb` — builds recency, frequency, and monetary features, then creates customer segments [cite:1].
4. `04_cohort_analysis.ipynb` — creates monthly cohort retention tables and a heatmap [cite:1].
5. `05_market_basket.ipynb` — builds the basket matrix and association rules [cite:1].
6. `06_dashboard_prep.ipynb` — exports dashboard-ready CSV files for the app layer [cite:1].

A convenient way to start notebooks is:

```bash
jupyter notebook
```

Launch Jupyter from the project root so imports from `src/` and relative paths are easier to manage in a standard repository workflow [cite:106].

## Testing

Run tests from the project root:

```bash
pytest
```

This follows the typical Python testing workflow where `pytest` discovers tests in the `tests/` directory and executes them from the repository root [cite:104][cite:108].

## Streamlit app

After preprocessing or dashboard preparation is complete, start the app with:

```bash
streamlit run app/streamlit_app.py
```

Streamlit runs the script locally and serves the interface in a browser tab as part of its standard development workflow [cite:105]. In this project, the app is the demo layer for uploading data, previewing cleaned output, viewing RFM segments, and checking cohort results through the logic stored in `src/` [cite:1].

## Typical daily workflow

A normal development cycle looks like this:

- Add or update the raw dataset in `data/raw/` [cite:1].
- Run `02_preprocessing.ipynb` to refresh the cleaned dataset [cite:1].
- Run segmentation, cohort, and basket notebooks to regenerate analysis outputs [cite:1].
- Run `06_dashboard_prep.ipynb` to save dashboard CSV files [cite:1].
- Run `pytest` to validate core logic [cite:104][cite:108].
- Launch Streamlit for the final demo [cite:105].

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `FileNotFoundError` for dataset | No raw file in `data/raw/` | Copy the Kaggle file into `data/raw/` [cite:1] |
| `Run 02_preprocessing.ipynb first` | Cleaned dataset not created yet | Execute notebook 2 before later notebooks [cite:1] |
| `ModuleNotFoundError: src` | Jupyter launched from the wrong folder | Start Jupyter from the project root [cite:106] |
| Streamlit app shows no data | No file uploaded in the app | Upload the Online Retail file in the Streamlit interface [cite:1] |
| Tests not discovered | Running from the wrong directory | Run `pytest` from the repository root [cite:104] |

## Minimum command list

If the goal is just to get the project working end to end, these are the minimum commands:

```bash
cd customer-segmentation-starter
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Then run the notebooks in order, and finally:

```bash
streamlit run app/streamlit_app.py
```
