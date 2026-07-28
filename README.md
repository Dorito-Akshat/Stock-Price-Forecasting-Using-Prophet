\# 📈 Indian Stock Price Forecasting using Facebook Prophet



A time-series forecasting project that predicts future stock prices of selected Indian companies using \*\*Facebook Prophet\*\*, historical market data from \*\*Yahoo Finance\*\*, and Python.



This project demonstrates an end-to-end forecasting workflow including data collection, preprocessing, model training, evaluation, and visualization.



\---



\## 📌 Project Overview



Stock price forecasting is a challenging problem due to market volatility and changing trends. This project applies Facebook Prophet, a forecasting library developed by Meta, to model historical stock prices and generate future forecasts for selected Indian stocks.



The project includes:



\- Historical data collection using Yahoo Finance

\- Data preprocessing and cleaning

\- Time-series forecasting with Prophet

\- Forecast visualization

\- Model evaluation using MAPE and RMSE

\- Forecast plots for each stock



\---



\## 🎯 Objective



The objective of this project is to build a robust forecasting pipeline capable of:



\- Downloading historical stock data automatically

\- Forecasting future closing prices

\- Evaluating forecasting performance

\- Visualizing predicted trends

\- Demonstrating practical applications of time-series forecasting in finance



\---



\## 📊 Stocks Analyzed



\- Adani Green Energy

\- Adani Energy Solutions

\- Reliance Infrastructure

\- Bajaj Electricals Ltd.



\---



\## 🛠️ Technologies Used



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Facebook Prophet

\- yfinance

\- Scikit-learn



\---



\## ⚙️ Methodology



\### 1. Data Collection



Historical daily stock prices are downloaded directly from Yahoo Finance using the `yfinance` library.



\### 2. Data Preprocessing



\- Missing values handled using forward/backward fill

\- MultiIndex columns handled for compatibility with newer versions of yfinance

\- Empty datasets skipped safely



\### 3. Train-Test Split



The dataset is divided into training and testing periods for model evaluation.



\### 4. Forecasting



Facebook Prophet is trained separately for each stock using:



\- Trend modeling

\- Automatic changepoint detection

\- Seasonality estimation



\### 5. Model Evaluation



Performance is evaluated using:



\- Mean Absolute Percentage Error (MAPE)

\- Root Mean Squared Error (RMSE)



\---



\## 📈 Results



| Stock | MAPE (%) | RMSE |

|--------|---------:|------:|

| Adani Green Energy | \*\*3.98\*\* | 79.10 |

| Adani Energy Solutions | \*\*3.07\*\* | 41.55 |

| Reliance Infrastructure | \*\*3.62\*\* | 7.12 |

| Bajaj Electricals Ltd. | \*\*11.79\*\* | 126.77 |



\### Observations



\- Prophet performed well on most stocks with MAPE below 5%.

\- Reliance Infrastructure achieved the lowest RMSE.

\- Bajaj Electricals showed relatively higher forecasting error, likely due to increased price volatility.

\- The project demonstrates Prophet's effectiveness for capturing long-term trends while highlighting limitations for highly volatile stocks.



\---



\## 📷 Forecast Visualizations



\### Adani Green Energy



!\[Adani Green Energy Forecast](images/Adani\_Green\_Energy\_forecast.png)



\---



\### Adani Energy Solutions



!\[Adani Energy Solutions Forecast](images/Adani\_Energy\_Solutions\_forecast.png)



\---



\### Reliance Infrastructure



!\[Reliance Infrastructure Forecast](images/Reliance\_Infra\_forecast.png)



\---



\### Bajaj Electricals



!\[Bajaj Electricals Forecast](images/Bajaj\_Electricals\_Ltd\_forecast.png)



\---



\## 📂 Project Structure



```

Stock-Price-Forecasting-Using-Prophet/

│

├── notebook/

│   └── Stock Price Forecasting Using Prophet.ipynb

│

├── images/

│   ├── Adani\_Green\_Energy\_forecast.png

│   ├── Adani\_Energy\_Solutions\_forecast.png

│   ├── Reliance\_Infra\_forecast.png

│   └── Bajaj\_Electricals\_Ltd\_forecast.png

│

├── requirements.txt

├── README.md

└── .gitignore

```



\---



\## ▶️ Installation



Clone the repository



```bash

git clone https://github.com/yourusername/Stock-Price-Forecasting-Using-Prophet.git

```



Install the dependencies



```bash

pip install -r requirements.txt

```



Run the notebook



```bash

jupyter notebook

```



Open:



```

Stock Price Forecasting Using Prophet.ipynb

```



\---



\## 🚀 Future Improvements



\- Incorporate technical indicators (RSI, MACD, Moving Averages)

\- Compare Prophet with ARIMA, LSTM, and XGBoost models

\- Include macroeconomic and news sentiment features

\- Develop an interactive forecasting dashboard using Streamlit

\- Automate periodic model retraining



\---



\## 👨‍💻 Author



\*\*Akshat Gupta\*\*



B.Com (Hons.)  

Shri Ram College of Commerce (SRCC)  

University of Delhi



\---



\## ⭐ If you found this project interesting, consider giving the repository a star!

