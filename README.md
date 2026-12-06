# 📊 Monthly Sales Forecasting using SARIMAX

## 📌 Project Overview
This project focuses on analyzing historical monthly sales data and predicting future sales using **Time Series Forecasting**. A SARIMAX (Seasonal AutoRegressive Integrated Moving Average with Exogenous Variables) model is implemented using Python and Statsmodels to generate a 12-month sales forecast.

The project also evaluates model performance using Mean Absolute Error (MAE) and visualizes predictions with confidence intervals.

## 🎯 Objectives
- Prepare and clean historical sales data.
- Perform time series data analysis.
- Build and train a SARIMAX forecasting model.
- Generate a 12-month future sales forecast.
- Evaluate model performance using MAE.
- Visualize actual and predicted sales with confidence intervals.

## 🛠️ Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn

## 📂 Project Structure
```text
Monthly-Sales-Forecasting/
│
├── Sales_Forecasting_SARIMAX.ipynb
├── monthly_sales.csv
├── sales_forecast_12_months.csv
└── README.md
```

## 📈 Project Workflow

1. **Data Loading:** Load the monthly sales dataset using Pandas.
2. **Data Preprocessing:** Convert dates into datetime format and prepare the required `ds` and `y` columns.
3. **Train-Test Split:** Divide the dataset chronologically into training and testing sets.
4. **Model Training:** Train a seasonal SARIMAX model.
5. **Model Evaluation:** Calculate Mean Absolute Error (MAE).
6. **Future Forecasting:** Predict sales for the next 12 months.
7. **Visualization:** Plot historical sales, predicted sales, and confidence intervals.
8. **Export Results:** Save forecast results as a CSV file.

## 📊 Model Evaluation
The model is evaluated using:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted sales.

A lower MAE indicates better forecasting performance.

## 📉 Forecasting
The project generates a 12-month future sales forecast and displays:
- Historical sales trends.
- Predicted future sales.
- 95% confidence intervals.

## 📁 Dataset
The project includes a sample monthly sales dataset containing 96 observations from January 2018 to December 2025.

**Note:** The included dataset contains synthetic sample data created for educational and demonstration purposes.

## ⚙️ Installation and Execution

**1. Clone the repository**
```bash
git clone https://github.com/your-username/Monthly-Sales-Forecasting.git
```

**2. Navigate to the project folder**
```bash
cd Monthly-Sales-Forecasting
```

**3. Install the required libraries**
```bash
pip install pandas numpy matplotlib statsmodels scikit-learn
```

**4. Open Jupyter Notebook**
```bash
jupyter notebook
```

**5. Open and run**
`Sales_Forecasting_SARIMAX.ipynb`

Run all cells sequentially to train the model and generate the forecast.

## 🚀 Expected Outcome
- A trained SARIMAX forecasting model.
- Model evaluation using MAE.
- A 12-month future sales prediction.
- Forecast visualization with confidence intervals.
- Exported forecast results in CSV format.

## 👩‍💻 Author
Created as a Python Time Series Forecasting project for learning and practical implementation.

---

⭐ If you find this project useful, consider giving the repository a star!
