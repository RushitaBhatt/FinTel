# 📈 FinTel — Stock Forecasting Application

[![CI](https://github.com/RushitaBhatt/FinTel/actions/workflows/ci.yml/badge.svg)](https://github.com/RushitaBhatt/FinTel/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

FinTel is a Java-based stock forecasting application for Indian equities. It allows users to search for stocks, explore historical market prices, and view short-term price predictions generated using Linear Regression.

## ✨ Features

- **Stock Search:** Search for Indian companies using company names or stock symbols.
- **Ticker Resolution:** Resolves company names to Yahoo Finance-compatible Indian stock tickers.
- **Historical Market Data:** Fetches approximately one month of historical stock prices.
- **Price Forecasting:** Uses a Linear Regression model to generate predictions for the next five business days.
- **Interactive Dashboard:** Displays historical and predicted stock prices through a web interface.
- **Forecast Explanation:** Provides a rationale section describing the model's prediction direction.
- **News Integration:** Retrieves recent Google News headlines related to the selected company.

## 🛠️ Tech Stack

- **Language:** Java
- **Frontend:** HTML, CSS, JavaScript
- **Server:** Java HTTP Server
- **Data Source:** Yahoo Finance
- **News:** Google News
- **Model:** Linear Regression

## 📸 Screenshots

| Dashboard | Stock Search |
|---|---|
| ![Dashboard](screenshots/fintel-dashboard.png) | ![Stock search](screenshots/stock-search.png) |

| Prediction | Analysis |
|---|---|
| ![Prediction](screenshots/stock-prediction.png) | ![Analysis](screenshots/stock-analysis.png) |

## ⚙️ Getting Started

### Prerequisites

- Java Development Kit (JDK) installed
- Internet connection

Check your Java installation:

```bash
java -version
javac -version
```

### Installation

1. Clone the repository:

```bash
git clone https://github.com/RushitaBhatt/FinTel.git
```

2. Navigate to the project directory:

```bash
cd FinTel
```

3. Compile the Java application:

```bash
javac -d out src/FinTelServer.java
```

4. Start the server:

```bash
java -cp out FinTelServer
```

5. Open your browser:

```text
http://localhost:8080
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/search?query=HDFC` | Search for a stock |
| GET | `/predict?ticker=Reliance` | Retrieve historical data and price predictions |

## 📂 Project Structure

```text
FinTel/
├── src/
│   └── FinTelServer.java
├── public/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── out/
├── Dockerfile
└── README.md
```


## ⚠️ Limitations

- Predictions are generated using Linear Regression and historical price data.
- Short-term predictions cannot account for every market event or external factor.
- Forecasts are estimates, not guaranteed future prices.
- The application is intended for educational and informational purposes, not financial decision-making.

## 🔮 Future Improvements

- Add more forecasting algorithms.
- Compare prediction accuracy across different models.
- Introduce user watchlists and saved stocks.
- Add more financial indicators.
- Improve historical data visualization.

## 🤝 Contributing

Contributions and suggestions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for setup and guidelines. Fork the repository, create a feature branch, and submit a pull request.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

**Developed by [Rushita Bhatt](https://github.com/RushitaBhatt)**
