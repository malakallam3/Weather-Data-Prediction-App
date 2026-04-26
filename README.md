# Weather Data Prediction App

## Overview
This project is a machine learning-based weather prediction application that analyzes historical global temperature data and predicts **Land and Ocean Average Temperature** using regression techniques.

The notebook performs data preprocessing, exploratory data analysis, model training, and prediction using a **Random Forest Regressor** to estimate temperature trends based on historical climate features.

## Features
- Data cleaning and preprocessing of historical weather data
- Feature engineering using year-based indexing
- Correlation analysis with heatmaps
- Baseline model comparison using Mean Squared Error (MSE)
- Weather prediction using Random Forest Regression
- Model evaluation on training and testing data

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
The model uses a historical weather dataset containing features such as:

- Land Average Temperature  
- Land Maximum Temperature  
- Land Minimum Temperature  
- Land and Ocean Average Temperature (Target)

The preprocessing stage includes:
- Removing uncertainty-related columns
- Handling missing values
- Extracting year and month from date data
- Feature selection and indexing

## Machine Learning Workflow

### 1. Data Preprocessing
- Load and clean raw weather data
- Drop irrelevant and uncertainty columns
- Convert date fields into usable features
- Remove null values

### 2. Exploratory Data Analysis
- Generate correlation matrix
- Visualize relationships between temperature features

### 3. Model Training
A Random Forest Regressor is used inside a pipeline with:
- SelectKBest for feature selection
- StandardScaler for normalization
- RandomForestRegressor for prediction

### 4. Evaluation
Model performance is evaluated using:
- Baseline Mean Squared Error
- Training MSE
- Testing MSE

## Installation

Clone the repository:

```bash
git clone https://github.com/malakallam3/weather-data-prediction-app.git
cd weather-data-prediction-app
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Usage

Run the notebook:

```bash
jupyter notebook Weather_Data_Prediction_App.ipynb
```

Execute the cells sequentially to:
- Preprocess the data
- Train the model
- Evaluate predictions

## Project Structure

```bash
├── Weather_Data_Prediction_App.ipynb
├── weather_data.csv
└── README.md
```

## Future Improvements
- Add time-series forecasting models (ARIMA, LSTM)
- Deploy as an interactive web app using Streamlit
- Improve feature engineering for climate trend analysis
- Add visual prediction dashboards

## Results
The Random Forest model demonstrates the ability to learn relationships between historical land temperatures and predict global land-ocean average temperatures with low error.

## License
This project is licensed under the MIT License.