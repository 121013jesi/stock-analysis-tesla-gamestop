Stock Price and Revenue Analysis – Tesla & GameStop
📌 Project Overview

This project analyzes and visualizes Tesla and GameStop stock prices alongside their quarterly revenue data. Using Python’s yfinance library for stock data and web scraping for revenue data, the project produces clear visualizations showing trends over time.

The main tasks follow the Coursera "Data Analysis with Python" final project structure.

🛠️ Features

Data Extraction

Tesla stock data via yfinance.

Tesla quarterly revenue data via web scraping.

GameStop stock data via yfinance.

GameStop quarterly revenue data via web scraping.

Data Cleaning

Date conversion to datetime format.

Sorting by date for proper plotting.

Removing formatting characters from revenue values.

Visualization

Dual-axis line plots showing:

Stock price (blue, left axis).

Revenue in millions USD (red, right axis).

Separate graphs for Tesla and GameStop.

📂 Project Structure
.
├── Untitled5.ipynb        # Jupyter Notebook with all code and outputs
├── README.md              # Project description (this file)

📋 Requirements

Install the following Python libraries before running the notebook:

pip install yfinance pandas matplotlib requests beautifulsoup4

▶️ How to Run

Open the notebook in Jupyter or Google Colab.

Run all cells to:

Download data.

Clean and prepare datasets.

Generate visualizations.

The graphs for Tesla and GameStop will be displayed inline.

📊 Graph Examples

Tesla Stock Price vs Revenue

Blue line: Tesla stock closing prices over time.

Red line: Tesla quarterly revenue.

GameStop Stock Price vs Revenue

Blue line: GameStop stock closing prices.

Red line: GameStop quarterly revenue.

📜 Acknowledgements

Stock data: Yahoo Finance

Revenue data: Extracted from company financial reports using BeautifulSoup.

Inspired by Coursera’s "Data Analysis with Python" project guidelines.
