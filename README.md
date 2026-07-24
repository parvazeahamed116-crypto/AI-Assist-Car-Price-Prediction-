AI Assist Car Price Prediction

Overview

AI Assist Car Price Prediction is a Machine Learning-based web application that predicts the market value of used cars using vehicle specifications. The application automates the complete machine learning pipeline, including data preprocessing, feature engineering, exploratory data analysis (EDA), model training, evaluation, model comparison, and real-time price prediction through an interactive Streamlit interface.

This project provides an intelligent, user-friendly solution for estimating used car prices using machine learning techniques.

Features

- Real-time Car Price Prediction
- Interactive Exploratory Data Analysis (EDA)
- Automated Data Cleaning and Preprocessing
- Feature Engineering
- Multiple Machine Learning Models
- Automatic Best Model Selection
- Model Performance Comparison
- Performance Metrics Visualization
- Interactive Streamlit Dashboard
- Prediction Reports

Technologies Used

- Python
- Streamlit
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Plotly
- Joblib

Project Structure

```text
ai-assist-car-price-prediction/
│
├── assets/
├── data/
│   ├── raw/
│   └── processed/
├── docs/
├── images/
├── logs/
├── models/
├── pages/
├── reports/
├── src/
├── tests/
├── streamlit_app.py
├── run_full_pipeline.py
├── requirements.txt
└── README.md
```

Installation

Clone the repository

```bash
git clone https://github.com/parvazeahamed116-crypto/ai-assist-car-price-prediction.git
```

Navigate to the project directory

```bash
cd ai-assist-car-price-prediction
```

Create a virtual environment

Windows

```bash
python -m venv venv
```

Linux/macOS

```bash
python3 -m venv venv
```

Activate the virtual environment

Windows

```bash
venv\Scripts\activate
```

Linux/macOS

```bash
source venv/bin/activate
```

Install the required dependencies

```bash
pip install -r requirements.txt
```

Running the Machine Learning Pipeline

```bash
python run_full_pipeline.py
```

Running the Streamlit Application

```bash
streamlit run streamlit_app.py
```

If Streamlit is not recognized

```bash
python -m streamlit run streamlit_app.py
```

The application will be available at

```text
http://localhost:8501
```

Machine Learning Workflow

1. Data Collection
2. Data Cleaning
3. Data Preprocessing
4. Exploratory Data Analysis
5. Feature Engineering
6. Model Training
7. Model Evaluation
8. Hyperparameter Tuning
9. Model Comparison
10. Best Model Selection
11. Real-Time Prediction
12. Streamlit Deployment

Machine Learning Models

- Linear Regression
- Ridge Regression
- Lasso Regression
- ElasticNet
- Decision Tree Regressor
- Random Forest Regressor
- Extra Trees Regressor

Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score
- Adjusted R²
- Mean Absolute Percentage Error (MAPE)
- Cross Validation Score

How to Use

1. Launch the Streamlit application.
2. Enter the required vehicle details.
3. Click the Predict Price button.
4. View the estimated car price and model insights.

Future Enhancements

- Deep Learning Models
- Explainable AI (SHAP and LIME)
- Vehicle Image Upload
- Live Market Price Integration
- REST API Support
- Cloud Deployment
- Mobile-Friendly Interface

Author

Parvaze Ahamed

GitHub:
https://github.com/parvazeahamed116-crypto

Repository:
https://github.com/parvazeahamed116-crypto/ai-assist-car-price-prediction

License

This project is intended for educational and learning purposes.
