# Automated Cryptocurrency Price Tracking System

## 📌 Project Overview

This Python-based system automates the retrieval of real-time cryptocurrency data using the CoinMarketCap API. It fetches the latest market data for various cryptocurrencies, processes the information, and stores it in a structured format for analysis and visualization.

## 🔗 API Source

- [CoinMarketCap API - Latest Cryptocurrency Listings](https://pro-api.coinmarketcap.com/v1/cryptocurrency/listings/latest)  
- **Note**: You need to create a free account on CoinMarketCap to obtain a **unique API key**. Replace the placeholder in the script with your key to fetch data successfully.

## 🛠️ Technologies Used

- **Python**: Programming language used for scripting.
- **Requests**: Library for making HTTP requests to fetch cryptocurrency data.
- **Pandas**: Data manipulation and analysis library.
- **Matplotlib/Plotly**: Libraries for data visualization (if included in your project).


## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/saikrishna-999/Automated-Cryptocurrency-Price-Tracking-System.git
   cd Automated-Cryptocurrency-Price-Tracking-System
2. Install the required libraries:
      pip install -r requirements.txt
3. Open crypto_price_tracker.py and replace 'YOUR_API_KEY' with your CoinMarketCap API key.
4. Execute the script:
   python crypto_price_tracker.py
5. The output will be saved as historical_data.csv in the project directory.

## 📊 Sample Output
----------------
The CSV file contains the following columns:

- Timestamp       : Date and time of data retrieval.
- Cryptocurrency  : Name of the cryptocurrency.
- Price (USD)     : Current price in USD.
- Market Cap      : Market capitalization in USD.
- Volume (24h)    : Trading volume in the last 24 hours.

## 🔄 Future Enhancements
----------------------
- Implement automated data retrieval at regular intervals (e.g., using cron jobs or task schedulers).
- Integrate additional data sources for more comprehensive analysis.
- Develop a web interface or dashboard for real-time monitoring and visualization.
'


