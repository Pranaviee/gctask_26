# Concrete Compressive Strength Prediction using AdaBoost

## Project Overview

This project implements a **multivariate regression model** to predict concrete compressive strength using the **AdaBoost algorithm**. The model predicts the compressive strength (in MPa) of concrete based on its mixture components and age.

## Dataset

### Concrete Compressive Strength Dataset
- **Source**: Prof. I-Cheng Yeh, Department of Information Management, Chung-Hua University
- **Number of Instances**: 1,030
- **Number of Features**: 8 input variables + 1 target variable

### Features (Input Variables)
1. **Cement** (kg in m³ mixture)
2. **Blast Furnace Slag** (kg in m³ mixture)
3. **Fly Ash** (kg in m³ mixture)
4. **Water** (kg in m³ mixture)
5. **Superplasticizer** (kg in m³ mixture)
6. **Coarse Aggregate** (kg in m³ mixture)
7. **Fine Aggregate** (kg in m³ mixture)
8. **Age** (Days: 1-365)

### Target Variable
- **Concrete Compressive Strength** (MPa)

## Project Workflow

### 1. Data Preprocessing
- **Duplicate Detection**: Identified 25 duplicate rows with identical features and target values
- **Outlier Analysis**: Analyzed outliers using boxplots and scatter plots
- **Data Handling**: Removed complete duplicates while preserving important features like Age
- **Data Cleaning**: No missing values detected in the dataset

### 2. Exploratory Data Analysis (EDA)
- Visualized feature distributions using histograms
- Analyzed relationships between features and target variable
- Created scatter plots and box plots to identify outliers and patterns
- Plotted target curve to understand non-linear relationships

### 3. Train-Validation-Test Split
The dataset was split as follows:
- **Training Set**: 70% (1,030 → ~721 samples)
- **Validation Set**: 15% (~154 samples)
- **Test Set**: 15% (~154 samples)

Split methodology:
```
First split: 70% train, 30% temporary
Second split: 50-50 split of temporary into validation and test
```

### 4. Model Implementation

#### Custom AdaBoost Regressor (From Scratch)
Implemented a custom AdaBoost R2 algorithm with the following components:

**Key Components**:
- **Weak Learner**: Decision Tree Regressor with max_depth=1 (decision stumps)
- **Weight Initialization**: Uniform weights for all data points
- **Iterative Training**: Weights are updated based on prediction errors
- **Error Calculation**: Normalized absolute error
- **Coefficient Computation**: Uses weighted error to compute weak learner coefficient
- **Final Prediction**: Weighted combination of weak learner predictions

**Algorithm Steps**:
1. Initialize equal weights for all samples
2. Train a decision stump on weighted training data
3. Calculate normalized prediction error
4. Compute weak learner coefficient
5. Update sample weights: higher weights for misclassified samples
6. Repeat until convergence or max iterations

### 5. Model Optimization

**Hyperparameter Tuning**:
- Tested M values (number of weak learners): [5, 10, 20, 40, 60, 80, 100, 150, 200, 500, 1000, 5000, 10000]
- **Optimal M Value**: 200
- **Selection Criteria**: R² score saturated at M=200 on validation set

**Results on Different Sets**:
- **Custom AdaBoost R² Score (Test Set)**: Competitive performance with lower bias
- **Sklearn AdaBoostRegressor R² Score (Test Set)**: Higher generalization

### 6. Model Comparison

#### Custom Implementation vs Sklearn
- **Sklearn AdaBoostRegressor**: 
  - Higher generalization capability
  - Uses linear loss function
  - Shows higher bias on data points with target values in range 35-50 MPa

- **Custom Implementation**:
  - Lower bias on predictions
  - Better performance on outliers
  - More transparent algorithmic steps

## Key Findings

1. **Feature Importance**: Age is a crucial feature for predicting concrete strength despite having outliers
2. **Non-linearity**: Concrete strength shows a highly non-linear relationship with mixture components
3. **Experimental Variance**: Some identical feature sets have different target values, indicating measurement variance
4. **Optimal Ensemble Size**: Performance plateaus at M=200 weak learners
5. **Bias-Variance Trade-off**: Custom implementation achieves better bias-variance balance for this specific dataset

## Files Structure

```
GC_Task26/
├── code.ipynb                 # Main Jupyter notebook with implementation
├── dataset/
│   ├── Concrete_Data.xls      # Dataset file
│   └── Concrete_Readme.txt    # Original dataset documentation
└── README.md                  # This file
```

## Technologies Used

- **Python 3.x**
- **Libraries**:
  - pandas: Data manipulation and analysis
  - numpy: Numerical computations
  - scikit-learn: Machine learning algorithms and metrics
  - matplotlib: Data visualization

## How to Run

1. Ensure all dependencies are installed:
   ```
   pip install pandas numpy scikit-learn matplotlib openpyxl
   ```

2. Open the Jupyter notebook:
   ```
   jupyter notebook code.ipynb
   ```

3. Run all cells sequentially to:
   - Load and preprocess the data
   - Perform exploratory analysis
   - Train the custom AdaBoost model
   - Compare with sklearn implementation
   - Generate performance visualizations

## Performance Metrics

- **R² Score**: Coefficient of determination
- **Scatter Plots**: Visual comparison of predicted vs actual values
- **Trend Analysis**: Log-scale visualization of R² improvement with increasing M values

## Author Notes

This project demonstrates the implementation of ensemble learning techniques (AdaBoost) from scratch, highlighting:
- Understanding of gradient boosting fundamentals
- Custom machine learning algorithm implementation
- Comparison with established libraries
- Practical hyperparameter optimization techniques
