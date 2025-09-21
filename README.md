# Medical Insurance Cost Prediction

## Overview
This project predicts medical insurance costs using a machine learning model based on demographic and health-related features. The dataset used is `insurance.csv`, and the workflow is implemented in the Jupyter notebook `Medical+Insurance+Cost+Prediction.ipynb`.

## Dataset
- **File:** `insurance.csv`
- **Features:**
  - `age`: Age of the primary beneficiary
  - `sex`: Gender of the beneficiary (male/female)
  - `bmi`: Body mass index
  - `children`: Number of children/dependents covered by insurance
  - `smoker`: Smoking status (yes/no)
  - `region`: Residential area in the US (northeast, northwest, southeast, southwest)
  - `charges`: Individual medical costs billed by health insurance

## Project Workflow
1. **Data Loading & Exploration:**
   - Load the dataset and inspect its structure.
   - Check for missing values and basic statistics.
   - Visualize distributions of features (age, sex, bmi, region, etc.).
2. **Data Preprocessing:**
   - Encode categorical variables (`sex`, `smoker`, `region`) into numerical values.
   - Split the data into features (`X`) and target (`y`).
   - Train-test split (80% train, 20% test).
3. **Model Building:**
   - Use Linear Regression from scikit-learn to model the relationship between features and insurance charges.
   - Train the model on the training set.
4. **Evaluation:**
   - Predict on both training and test sets.
   - Evaluate model performance using R² score.
5. **Prediction:**
   - Predict insurance cost for new/sample input data.

## Requirements
- Python 3.x
- Libraries:
  - numpy
  - pandas
  - matplotlib
  - seaborn
  - scikit-learn

## How to Run
1. Open `Medical+Insurance+Cost+Prediction.ipynb` in Jupyter Notebook or VS Code.
2. Run all cells sequentially to reproduce the analysis and predictions.
3. Modify the sample input data in the last section to predict insurance costs for different individuals.

## Results
- The notebook provides R² scores for both training and test sets, indicating the model's performance.
- Visualizations help understand the data distribution and feature importance.

## Author
- RAHUL SHARMA

## License
This project is for educational purposes.
