
# Sales Forecasting 

## 📌 Project Overview
This project focuses on forecasting future sales based on historical retail transaction data.By analyzing past patterns, the model
helps businesses optimize inventory management, improve supply chain efficiency, and evaluate the impact of promotional campaigns.

## 🎯 Key Objectives
* Conduct time-series analysis on retail sales data.
* Account for key components: **trend**, **seasonality**, and **promotions**.
* Build and evaluate time-series forecasting models (SARIMAX / Prophet / LSTM).
* Compare actual vs. forecasted sales performance using standard evaluation metrics.

## 🛠️ Project Structure
```````````````````````````````````````````````````````````````````````
├── data/                  # Raw and processed datasets
├── notebooks/             # Jupyter notebooks for EDA and modeling
│   └── Sales Forecasting Project.ipynb
├── models/                # Saved model checkpoints
├── requirements.txt       # Project dependencies
└── README.md              # Project documentation
`````````````````````````````````````````````````````````````````````````

## 📊 Methodology & Pipeline
 1. **Data Preprocessing & EDA:**
   * Handled missing values, timestamps, and date formatting.
   * Analyzed seasonal patterns (daily/weekly/yearly) and upward/downward trends.
 2. **Feature Engineering:**
   * Integrated exogenous variables such as promotion indicators (Is_Promotion) and weekend indicators.
 3. **Model Selection:**
   * **SARIMAX** (Seasonal AutoRegressive Integrated Moving Average with eXogenous factors) to capture seasonality and promotional impacts.
 4. **Evaluation:**
   * Split dataset chronologically into **Train** (80%) and **Test** (20%) sets.
   * Performance evaluated using **RMSE** (Root Mean Squared Error) and **MAE** (Mean Absolute Error).

## 🚀 Getting Started
### Prerequisites
Make sure you have Python 3.8+ installed along with the required libraries:
```````````````````````````````````````````````````````````````
pip install numpy pandas matplotlib statsmodels scikit-learn
```````````````````````````````````````````````````````````````
### Running the Notebook
 1. Clone or download this repository.
 2. Open Jupyter Notebook or VS Code.
 3. Run Sales Forecasting Project.ipynb sequentially to generate data, train the model, and plot results.

## 📈 Results & Visualizations
### Model Performance Metrics
The model was evaluated on a held-out test set (147 days) with the following results:

* **Mean Absolute Error (MAE):** `28.66` units
* **Root Mean Squared Error (RMSE):** `36.40` units

### Key Insights
* **Trend & Seasonality Capture:** The SARIMAX model effectively captured the overall upward sales trend as well as weekly/yearly cyclical patterns.
* **Promotional Impact:** Exogenous promotional indicators (`Is_Promotion`) successfully informed the model of expected demand spikes, aligning closely with test set actuals.
*

## 💡 Future Enhancements
 * Incorporate holiday calendars and external economic factors.
 * Compare SARIMAX performance against Deep Learning models (e.g., LSTM or Temporal Fusion Transformers).
 * Deploy as an interactive dashboard using Streamlit or Gradio.



