# PRODIGY_ML_01 – House Price Prediction

## Machine Learning Internship – Task 1

This project is part of my Machine Learning Internship at **Prodigy InfoTech**.

### Objective
Build a Linear Regression model to predict house prices based on key property features:
- **Square Footage:** `GrLivArea`
- **Number of Bedrooms:** `BedroomAbvGr`
- **Number of Bathrooms:** `FullBath`
- **Number of Bathrooms:** `HalfBath`
- 
### Dataset
- **File:** `train.csv`
- **Source:** House Prices – Advanced Regression Techniques (Kaggle)
- **Target Variable:** `SalePrice`

### Technologies Used
- Python
- Jupyter Notebook
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn

### Project Workflow
1. Load and explore the dataset.
2. Clean data and handle missing values.
3. Select relevant features (`GrLivArea`, `BedroomAbvGr`, `FullBath`).
4. Split the dataset into training (80%) and testing (20%) sets.
5. Train the Multiple Linear Regression model.
6. Generate house price predictions on unseen test data.
7. Evaluate model performance using regression metrics.

### Model Evaluation
- **MAE:** `36018.563138363446`
- **MSE:** `2810942965.2180653`
- **R² Score:** `0.6335301929422245`

### Repository Contents
- `PRODIGY_ML_01.ipynb` – Jupyter Notebook containing the complete code, analysis, and visualizations.
- `train.csv` – Dataset used for training and testing the model.

### How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/deepikachauhan731-sketch/PRODIGY_ML_01
   ```
2. Open `PRODIGY_ML_01.ipynb` in Jupyter Notebook or VS Code and run all cells.

### Learning Outcome
Gained hands-on experience with Multiple Linear Regression, feature selection, data preprocessing, train-test splitting, and evaluating regression models in Python.

**Internship Organization:** Prodigy InfoTech
