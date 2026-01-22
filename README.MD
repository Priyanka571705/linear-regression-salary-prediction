
# Linear Regression — Placement Package Prediction

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-%20-blue?logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-%20-orange?logo=scikit-learn&logoColor=white) ![matplotlib](https://img.shields.io/badge/matplotlib-%20-blue?logo=matplotlib&logoColor=white) ![seaborn](https://img.shields.io/badge/seaborn-%20-blueviolet?logo=seaborn&logoColor=white) ![VSCode](https://img.shields.io/badge/VS%20Code-%20-007ACC?logo=visual-studio-code&logoColor=white)

Professional summary
--------------------
This project demonstrates a simple linear regression workflow to predict campus placement packages based on CGPA. It is implemented as a reproducible Jupyter notebook that covers data loading, exploratory plots, train/test split, model training, prediction and visual evaluation.

Repository contents
-------------------
- `placement_data.csv` — dataset used for training and demonstration.
- `Linear_Regression_Data.ipynb` — annotated Jupyter notebook with code cells and visualizations.

Key features
------------
- End-to-end example: data ingestion, visualization, model training and evaluation.
- Interactive prediction prompts to test the model with custom CGPA values.
- Visual comparison of actual vs. predicted values and regression line plot.

Technical details
-----------------
- Language: Python 3.8+
- Primary libraries: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `jupyter`
- Model: `sklearn.linear_model.LinearRegression`

Developer quickstart
--------------------
1. Clone the repository and open the project folder:

```bash
git clone https://github.com/Priyanka571705/linear-regression-salary-prediction
cd Data-Science-project/Linear_Regression_Data
```

2. Create and activate an environment (Windows example) and install dependencies:

```bash
python -m venv venv
venv\Scripts\activate
pip install --upgrade pip
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

3. Launch the notebook and run cells sequentially:

```bash
jupyter notebook Linear_Regression_Data.ipynb
```

Reproducibility & extension notes
--------------------------------
- The notebook runs from raw CSV and performs inline preprocessing and modeling; for production reuse, extract data-transform and model code into modules (e.g., `src/data.py`, `src/model.py`).
- Pin dependencies via `pip freeze > requirements.txt` or provide `environment.yml` for Conda.

Recommended next steps
----------------------
- Add `requirements.txt` with pinned versions.
- Create a small module for preprocessing and unit tests for transformation logic.
- Save representative plots to `reports/` (PNG/SVG) and add an executive summary (`SUMMARY.md`).

Files of interest
-----------------
- Notebook: [Linear_Regression_Data.ipynb](Data-Science-project/Linear_Regression_Data/Linear_Regression_Data.ipynb)
- Dataset: [placement_data.csv](Data-Science-project/Linear_Regression_Data/placement_data.csv)

License
-------
Refer to the repository root for license information. This project is provided for learning and demonstration.

Need help?
----------
I can generate a `requirements.txt`, export example plots to `reports/`, or extract preprocessing into a reusable module — which would you like next?

