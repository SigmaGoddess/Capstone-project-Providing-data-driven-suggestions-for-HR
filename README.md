# Salifort Motors - HR Analytics Project

This project analyzes a human resources dataset to understand which factors are associated with employee turnover at Salifort Motors and to build predictive models for attrition.

The notebook was developed using the PACE framework: Plan, Analyze, Construct, and Execute.

## Project Goal

- Explore and clean the HR dataset.
- Analyze relationships between satisfaction, workload, evaluations, tenure, and employee turnover.
- Train classification models to predict whether an employee will leave the company.
- Compare linear and tree-based models.
- Extract conclusions and recommendations for talent retention.

## Key Notebook Sections

1. **Data import and loading**
   - Imports libraries for analysis, visualization, and modeling.
   - Loads the `HR_capstone_dataset.csv` file.

2. **Exploration and cleaning**
   - Reviews data types, missing values, and duplicates.
   - Renames columns for clarity.
   - Detects outliers in the tenure variable (`tenure`).

3. **Exploratory analysis**
   - Distribution of employees who stayed and employees who left.
   - Relationships between monthly hours, number of projects, evaluation, satisfaction, and tenure.
   - Comparisons by department and salary.
   - Correlations between numeric variables.

4. **Predictive modeling**
   - Prepares categorical variables.
   - Logistic regression model.
   - Tree-based models: `DecisionTreeClassifier` and `RandomForestClassifier`.
   - Evaluation with metrics such as accuracy, precision, recall, F1, and AUC.

5. **Interpretation and recommendations**
   - Feature importance analysis.
   - Conclusions about workload, satisfaction, and turnover.
   - Recommendations to improve retention.

## Suggested Requirements

The notebook mainly uses:

- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `xgboost`
- `pickle`

## How to Download the Data from Kaggle

The original dataset can be downloaded from Kaggle:

**HR Analytics and Job Prediction**  
https://www.kaggle.com/datasets/mfaisalqureshi/hr-analytics-and-job-prediction

### Option 1: Manual download

1. Open the Kaggle dataset link.
2. Sign in to your Kaggle account.
3. Click **Download**.
4. Extract the downloaded file and copy `HR_comma_sep.csv` into this project folder.
5. If you want to run the notebook as-is, rename the file to `HR_capstone_dataset.csv` or update the path in the notebook.

### Option 2: Download with the Kaggle API

1. Install Kaggle tools:

```bash
pip install kaggle
```

2. In your Kaggle account, create an API token from **Account > API > Create New API Token**.
3. Save the `kaggle.json` file in the appropriate folder:
   - Windows: `C:\Users\<your_user>\.kaggle\kaggle.json`
4. Download the dataset with this command:

```bash
kaggle datasets download -d mfaisalqureshi/hr-analytics-and-job-prediction
```

5. Unzip the file and place `HR_comma_sep.csv` in the project folder.

## Project Structure

- `Activity_ Course 7 Salifort Motors project lab.ipynb` - main analysis and modeling notebook.
- `README.md` - project summary and data download guide.

## Notes

- The notebook assumes the data file is available locally.
- If you change the CSV name or location, update the path in the data loading cell.