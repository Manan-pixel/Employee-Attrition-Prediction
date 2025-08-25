### Employee Attrition Analysis (Prototype)

This repository contains a prototype data science project exploring employee attrition using the IBM HR Analytics dataset. The analysis is implemented in a single Jupyter notebook and covers exploratory data analysis (EDA), feature preprocessing, model training with multiple classifiers, and evaluation using common metrics.

### Files

- `Data_Science_Project_22_Nov_Prototype.ipynb`: Main notebook with EDA, preprocessing, modeling, and evaluation.
- `IBM_Employee_Data.csv`: Input dataset expected by the notebook (place in the same directory).

### Key Features

- Descriptive statistics and visual EDA for numerical and categorical variables
- Class distribution and relationship plots (e.g., Attrition vs OverTime, JobSatisfaction)
- Label encoding for the target `Attrition` (Yes/No → 1/0)
- Multiple classification models: SVC, Decision Tree, Gaussian Naive Bayes, KNN, Random Forest, MLP (Neural Network)
- Outlier detection with Isolation Forest (prototype)
- Evaluation metrics: Accuracy, Precision, Recall, F1, ROC-AUC, Average Precision

### Requirements

Python 3.9+ is recommended.

Python packages used:

- numpy
- pandas
- seaborn
- matplotlib
- scikit-learn
- statsmodels

You can install them via:

```bash
pip install numpy pandas seaborn matplotlib scikit-learn statsmodels
```

### Getting Started

1. Ensure the dataset file is available as `IBM_Employee_Data.csv` in the same folder as the notebook.
2. Open the notebook:
   - JupyterLab: `jupyter lab`
   - Jupyter Notebook classic: `jupyter notebook`
   - VS Code: Open folder → open the `.ipynb` file
3. Run cells from top to bottom.

### Notebook Outline

- Data loading: `pd.read_csv('IBM_Employee_Data.csv')`
- Data overview: `.head()`, `.tail()`, `.describe()`, `.info()`
- Missing values check and categorical summaries
- EDA: Pie charts and bar charts for key categorical variables
- Target encoding for `Attrition`
- Model training with scikit-learn classifiers
- Model evaluation using multiple metrics

### Reproducibility Notes

- This is a prototype; random seeds may not be fixed for all models, so results can vary slightly per run.
- Ensure the dataset schema matches the IBM HR Analytics sample (1470 rows, ~35 columns) as used in the notebook.
