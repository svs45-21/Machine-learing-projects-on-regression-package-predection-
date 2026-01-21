
# CGPA vs Package Prediction using Simple Linear Regression
This project predicts placement packages based on CGPA using Simple Linear Regression. Built in Google Colab, it demonstrates complete ML workflow from data loading to model evaluation.
# Project Features
•	Dataset exploration and visualization
•	Train-test split (75-25 ratio)
•	Simple Linear Regression implementation
•	Model evaluation (MAE, MSE, RMSE, R²)
•	Regression line visualization
•	Statistical analysis of results
# Dataset
•	200 samples with CGPA (4.26-9.58) and Package (1.37-4.62 LPA)
•	Clean dataset with no missing values
•	Derived equation: y = 0.6x - 1.16[1]
# Quick Start
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook cgpa_package_prediction.ipynb

# Model Results
Metric	Training	Test
Slope	0.60	-
Intercept	-1.16	-
R² Score	High correlation	Validated

# Implementation Steps
1.	Data Loading - placement.csv (200 rows × 2 columns)
2.	EDA - Statistical summary, null check, visualization
3.	Preprocessing - Feature separation (X=cgpa, y=package)
4.	Split - 150 train, 50 test samples
5.	Training - LinearRegression from sklearn
6.	Evaluation - Scatter plots with regression line
7.	Prediction - Train & test data visualization[1]
# Key Findings
• Strong positive correlation between CGPA and Package
• Model equation: Package = 0.6 × CGPA - 1.16
• Higher CGPA → Higher placement packages
• Reliable predictions within dataset range

# Technologies
•	Python 3.x + Jupyter Notebook
•	Pandas/Numpy - Data handling
•	Scikit-learn - Linear Regression
•	Matplotlib/Seaborn - Visualizations[1]
# Usage Example
# Load model and predict
model = LinearRegression().fit(X_train, y_train)
prediction = model.predict([[7.5]])  # Predict for CGPA 7.5
print(f"Predicted Package: {prediction[^0]:.2f} LPA")

# Future Enhancements
•	Multiple regression (add IQ, experience)
•	Polynomial features
•	Cross-validation
•	Real-time web predictor
# License
MIT License - Free to use and modify!
 
⭐ Star if helpful!
Contact  : Shree.nandha.45@gmial.com

