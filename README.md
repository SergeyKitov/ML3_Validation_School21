# ML3 — Model Validation and Feature Selection

Compare validation schemes for future listings. The notebook covers time-series splits, feature selection, and grid, random, and Optuna search for an Elastic Net model.

## Experiment results

The saved experiment reports a test MAE of **1,393.24** and a test R² of **0.0017**. The near-zero R² shows that this configuration has limited predictive value on the test data.

## Run locally

Data: [Two Sigma Connect: Rental Listing Inquiries](https://www.kaggle.com/competitions/two-sigma-connect-rental-listing-inquiries/data). Place `train.json` and `test.json` in `datasets/`. The notebook defines the regression target from the listing data.

From the repository root, create a Python environment, install dependencies, and open the notebook:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open [`src/validation.ipynb`](src/validation.ipynb) and run the cells in order. Raw data and cell outputs are omitted from this public snapshot. The reported metrics are from the saved local experiment.

Educational project from my School 21 data science track.
