# Adult Income Dataset Analysis

## Overview
This Jupyter notebook (`my_422.ipynb`) contains a comprehensive machine learning project for predicting income levels using the Adult Income dataset. The notebook follows a complete data science workflow from data exploration to preprocessing.

## Dataset
- **Name**: Adult Income Dataset
- **Problem Type**: Binary Classification
- **Target Variable**: Income (≤$50K or >$50K)
- **Number of Features**: 14 features
- **Class Imbalance**: High imbalance in the target distribution (handled within the notebook)

## Project Workflow

### 1. **Data Loading & Initial Exploration**
   - Load dataset using pandas
   - Display basic dataset information (shape, features, data types)
   - Identify the classification problem structure
   - Overview of data points and feature types

### 2. **Class Imbalance Analysis**
   - Check distribution of target variable
   - Visualize imbalance using bar plots
   - Address imbalance issues

### 3. **Exploratory Data Analysis (EDA)**
   - Dataset shape and structure
   - Data types and information summary
   - Separation of numerical and categorical features

### 4. **Descriptive Statistics**
   - Numerical features: descriptive statistics, variance, and skewness
   - Categorical features: unique value counts and distributions
   - Visualizations:
     - Histograms for numerical features
     - Box plots for outlier detection
     - Bar plots for categorical feature distributions

### 5. **Data Preprocessing**
   - **Missing Value Imputation**:
     - Categorical features: filled with mode
     - Numerical features: filled with median
   - **Categorical to Numerical Encoding**:
     - Label Encoding applied to convert categorical features to numerical format
   
### 6. **Correlation Analysis**
   - Compute correlation matrix after encoding
   - Visualize correlations using heatmaps
   - Explore relationships between features

## Key Libraries
- `pandas` - Data manipulation and analysis
- `matplotlib` - Data visualization
- `seaborn` - Statistical data visualization
- `scikit-learn` - Machine learning utilities (LabelEncoder)

## Features in Dataset
- **Numerical Features**: age, fnlwgt, education-num, and others
- **Categorical Features**: workclass, education, marital-status, occupation, relationship, race, sex, native-country, and others

## Output Visualizations
- Histograms showing feature distributions
- Box plots for outlier identification
- Bar plots for categorical feature distributions
- Correlation heatmap showing feature relationships

## How to Use
1. Ensure you have the Adult Income dataset file: `adult income dataset - adult income dataset.csv`
2. Open the notebook in Jupyter or VS Code
3. Run cells sequentially to perform the complete analysis
4. View the generated visualizations and statistics

## Data Processing Steps
1. Load data and check for basic information
2. Identify and handle class imbalance
3. Separate numerical and categorical features
4. Perform EDA on both feature types
5. Handle missing values through imputation
6. Encode categorical features to numerical format
7. Analyze feature correlations

## Next Steps (if continuing the project)
- Feature scaling/normalization
- Train/test split
- Model selection and training
- Model evaluation and tuning
- Dealing with class imbalance (SMOTE, class weights, etc.)

## Notes
- The notebook handles both numerical and categorical data appropriately
- Missing values are detected and imputed based on data type
- Label Encoding is used for categorical-to-numerical conversion
- All visualizations are generated for better data understanding

---

**Project Type**: Machine Learning - Classification  
**Status**: Data Exploration & Preprocessing Complete
