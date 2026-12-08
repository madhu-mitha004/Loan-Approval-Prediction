# Loan Approval Prediction

## Project overview
This folder contains the loan approval dataset supplied for the project, a PowerPoint presentation, and a Jupyter Notebook starter workflow for exploring the data and training classification models.

## Files
- `loan_approval_dataset.csv` — supplied dataset (4,269 rows and 13 columns).
- `Loan_Approval_Prediction.ipynb` — notebook covering data inspection, cleaning, exploratory data analysis, visualizations, Logistic Regression, Decision Tree, and evaluation metrics.
- `Project_Presentation.pptx` — supplied project presentation.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.

## How to run
1. Install Python and Jupyter Notebook (or use Google Colab).
2. Keep the notebook and CSV in the same folder.
3. Install required packages if needed:
   `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`
4. Open `Loan_Approval_Prediction.ipynb` and run the cells from top to bottom.

## Dataset notes
The CSV contains 4,269 rows and 13 columns. The target column is `loan_status`. The notebook strips extra spaces from column names and text values, excludes `loan_id` from model training, and uses an 80/20 stratified train/test split.

The supplied presentation mentions Logistic Regression, Decision Tree, and accuracy figures. The notebook does not assume those figures; it calculates evaluation metrics from the model run. Use only the results produced by your own execution.

## Important accuracy and authorship note
This notebook is a reproducible starter workflow prepared using the dataset and presentation supplied in this conversation. It does not prove that every step was completed during the original internship. Review, run, understand, and edit it to match the work you actually performed before publishing it on GitHub or describing it on a resume.

## Dataset source
The supplied presentation labels the dataset source as Kaggle. Verify the original Kaggle dataset page and its attribution/license before publishing the dataset publicly.
