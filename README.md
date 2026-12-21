# Public Van Arrival Gap Analysis

## Project Overview
This project analyzes and predicts public van arrival gaps on the Mandian to Dhamtour route using Data Science and Machine Learning techniques.

The main objective is to understand van arrival patterns, analyze factors affecting arrival gaps, and develop machine learning models to predict the time difference between consecutive van arrivals.

## Dataset Description
- Total Records: 75
- Usable ML Records: 60
- Route: Mandian to Dhamtour
- Data Collection: Manual observation
- Observation Period: November–December 2026

### Dataset Features
- Date
- Day
- Route
- Bus ID
- Departure Time
- Arrival Time
- Departure Gap (Minutes)
- Arrival Gap (Minutes)
- Travel Duration (Minutes)
- Traffic Conditions
- Weather Conditions
- Waiting Passenger Count

## Data Preprocessing
The dataset was processed using Python and Pandas.

The preprocessing steps included:
- Handling missing values
- Converting date and time columns
- Calculating arrival and departure gaps
- Checking invalid and negative values
- Preparing data for machine learning

## Exploratory Data Analysis
The following visualizations were created:

- Arrival Gap Distribution
- Average Arrival Gap by Date
- Correlation Heatmap
- Passenger Count vs Arrival Gap
- Arrival Gaps by Weather Conditions
- Arrival Gaps by Traffic Conditions

## Machine Learning Models
Three machine learning algorithms were implemented:

1. Linear Regression
2. Decision Tree
3. Random Forest

## Model Evaluation
Models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared Score (R²)

Random Forest achieved the lowest MAE among the three machine learning models in the final comparison.

The results also showed that the models did not outperform the mean baseline, indicating that more observations and improved features are needed.

## Dashboard and Prediction
An interactive dashboard was developed to display:
- Arrival gap distribution
- Model performance comparison
- Actual vs predicted values
- Project summary

A prediction interface was also created to estimate arrival gaps based on user-provided inputs.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Streamlit

## Project Files
- `DS_Project.ipynb` – Complete project notebook
- `dataset.xlsx` – Project dataset
- `Project_Report.pdf` – Final project report
- `Project_Presentation.pptx` – Project presentation
- `random_forest_model.pkl` – Saved machine learning model
- `requirements.txt` – Required Python libraries
- `README.md` – Project documentation

## Conclusion
This project demonstrates how Data Science and Machine Learning can be applied to analyze public van arrival patterns and estimate arrival gaps.

The project includes data preprocessing, exploratory data analysis, machine learning model development, model evaluation, and an interactive dashboard.
