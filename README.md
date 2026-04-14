# InSDN Dataset ML Exploration
Group 4
group members:
23BCE10385: RITIK MANGAWA,
23BCE10389: SWASTI BANSAL,
23BCE10409: ANSH SINGH,
23BCE10416: SOUMYODIP BHATTACHARYA,
23BCE10418: FAROOQUE AZAM,
23BCE10422: PRIYA SAHU,


This repository contains a machine learning notebook for exploring and modeling the InSDN dataset. It includes dataset loading, cleaning, EDA, visualization, preprocessing, and model comparison.

## Contents

- `1-pt.ipynb` - main notebook with the ML workflow
- `requirements.txt` - Python dependencies
- `InSDN_DatasetCSV/` - dataset CSV files:
  - `metasploitable-2.csv`
  - `Normal_data.csv`
  - `OVS.csv`

## What is included

- Data loading and merging of the three CSV files
- Data cleaning and missing value handling
- Exploratory data analysis and plots
- Correlation analysis
- Train/test split
- ML pipelines with standardization
- Model comparison for several classifiers
- Ensemble model evaluation

## Setup

1. Create and activate a virtual environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## How to use

1. Open `1-pt.ipynb` in Jupyter Notebook or JupyterLab.
2. Run the notebook cells from top to bottom.
3. Review the model comparison output and plots.

## Notes

- The notebook uses a binary label conversion: `Normal = 0`, `Attack = 1`.
- The dataset is loaded from the `InSDN_DatasetCSV` folder.
