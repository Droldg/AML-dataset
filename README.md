# Applied Machine Learning: Young-Adult Migration on Zealand

This Applied Machine Learning project investigates whether historical migration, demographic, housing, income and employment characteristics can predict a decline in the net migration rate among 20–29-year-olds in the following year.

The proposed use case is an early-warning tool to support municipal planning and further investigation. A decline means that the rate decreases; it does not necessarily mean that net migration becomes negative.

## Main notebook

[`final_model_comparison.ipynb`](final_model_comparison.ipynb) is the code submission accompanying the report. It contains data checks, feature and target definitions, model training, validation-based hyperparameter tuning, final refitting, test evaluation and combined model inspection.

The notebook runs from the master CSV alone. It does not require the individual notebooks or precomputed result files. Outputs, tables and figures are saved in the notebook.

## Running the project

1. Download or clone the repository.
2. Install the Python libraries:

   ```bash
   python -m pip install pandas numpy matplotlib scikit-learn==1.9.1
   ```

3. Open `final_model_comparison.ipynb` in VS Code or Jupyter and run all cells in order, using the repository folder as the working directory.

The notebook uses `zealand_master.csv` from the same folder. If it is unavailable locally, a fixed version is loaded from the public GitHub repository. The analysis was checked with Python 3.13 and scikit-learn 1.9.1.

## Data and methods

The master dataset contains 656 municipality-year observations for 41 municipalities, covering 2010–2025. It combines Statistics Denmark tables [FLY66](https://www.statbank.dk/FLY66), [BEFOLK3](https://www.statbank.dk/BEFOLK3), [BOL101](https://www.statbank.dk/BOL101), [INDKP101](https://www.statbank.dk/INDKP101) and [RAS200](https://www.statbank.dk/RAS200).

The modelling sample contains 574 observations and nine predictors. Feature years are split chronologically:

| Split | Feature years | Observations |
|---|---|---:|
| Training | 2011–2019 | 369 |
| Validation | 2020–2021 | 82 |
| Test | 2022–2024 | 123 |

Each observation predicts the following year's outcome. The six models are Multiple Linear Regression, Ridge, Lasso, KNN classification, Decision Tree and Random Forest. Majority Class and Historical Trend are the common classification baselines. No Change is an additional reference for numerical regression errors.

Configurations are selected using validation F1 for decline. Final models are refitted on 451 training-plus-validation observations, retaining their selected settings. Evaluation includes Accuracy, Precision, Recall, F1, ROC-AUC, confusion matrices and yearly results. The regression models also report MAE, RMSE and R².

## Repository files

| File or folder | Contents |
|---|---|
| `final_model_comparison.ipynb` | Complete shared modelling workflow and report tables |
| `linear_regression.ipynb` | Individual regression modelling notebook |
| `knn.ipynb` | Individual KNN classification notebook |
| `decision_tree.ipynb` | Individual Decision Tree and Random Forest notebook |
| `zealand_master.csv` | Master dataset used by the models |
| `zealand_master.xlsx` | Excel version of the dataset |
| `results/` | Individual and combined result exports |
