# Real-Time E-Commerce Demand Scraper & Analyzer

## 📝 Overview

This project is a Python-based data pipeline designed to scrape product information from various e-commerce websites in real-time. It then processes, cleans, and analyzes this data to understand consumer demand and market trends. The collected data is stored in a Google Sheet for easy access and further analysis.

---

## ✨ Key Features

* **Multi-Platform Web Scraping**: Gathers product data from major online retailers like Amazon, eBay, and Walmart.
* **Dynamic Data Pipeline**: Fetches and processes data on the fly to ensure up-to-date insights.
* **Data Cleaning & Preprocessing**: Implements robust procedures to handle missing values, convert data types, and standardize formats. This includes:
    * Filling missing `Search_Count` and `Ordered_Quantity` with median values.
    * Handling various currency formats and converting prices to a uniform currency (INR) for consistent analysis.
    * Cleaning and converting product `Rating` to a numeric format.
* **Outlier Detection**: Uses the Interquartile Range (IQR) method to identify and remove outliers from the dataset.
* **Feature Engineering**: Creates a `Demand Score` by combining `Search_Count`, `Ordered_Quantity`, and `Price` to quantify product popularity.
* **Data Normalization**: Scales numerical features to a common range for effective analysis.
* **Exploratory Data Analysis (EDA)**: Generates visualizations to uncover trends, such as top-searched products and price distributions.
* **Cloud Integration**: Saves the scraped and cleaned data directly to a Google Sheet for accessibility and collaboration.

---

## 🛠️ Technologies Used

* **Python**: Core programming language.
* **Pandas**: For data manipulation and analysis.
* **BeautifulSoup**: For parsing HTML and XML documents.
* **Requests**: For making HTTP requests to websites.
* **ScraperAPI**: To handle proxies and avoid getting blocked while scraping.
* **gspread**: To interact with Google Sheets.
* **oauth2client**: For Google API authentication.
* **Matplotlib & Seaborn**: For data visualization.

---

## 🚀 Setup and Usage

### Prerequisites

* Python 3.12
* Jupyter Notebook or JupyterLab
* A Google Cloud Platform (GCP) project with the Google Drive and Google Sheets APIs enabled.
* A ScraperAPI key.

---

### Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/btharun03/ecommerce-demand-prediction.git
    cd ecommerce-demand-prediction
    ```

2.  **Install the required Python libraries**:
    ```bash
    pip install requests gspread oauth2client pandas matplotlib seaborn beautifulsoup4
    ```

3.  **Set up Google API Credentials**:
    * Follow the instructions [here](https://docs.gspread.org/en/latest/oauth2.html) to create a service account and download your `credentials.json` file.
    * Place the `credentials.json` file in the root directory of the project.
    * Share your Google Sheet with the client email found in your `credentials.json` file.

4.  **Configure ScraperAPI**:
    * Open the Jupyter Notebook (`ecommerce_realtime_demand_prediction.ipynb`).
    * In the second cell, replace `"your_scraper_api_key"` with your actual ScraperAPI key.

### Running the Project

1.  **Launch Jupyter Notebook**:
    ```bash
    jupyter notebook
    ```

2.  **Open and run the notebook**:
    * Open the `ecommerce_realtime_demand_prediction.ipynb` file.
    * Execute the cells in order to scrape the data, clean it, perform analysis, and save it to your Google Sheet.

---

## 📊 Exploratory Data Analysis (EDA)

The notebook includes several visualizations to help understand the data:

* **Top 10 Most Searched Products**: A bar chart showing the products with the highest search counts.
* **Price Distribution**: A histogram displaying the distribution of product prices after normalization.
* **Boxplot of Numerical Features**: A boxplot to visualize the distribution of `Search_Count`, `Ordered_Quantity`, and `Price` and to detect outliers.

---

## 📈 Future Work

* **Machine Learning Model**: Implement a predictive model to forecast product demand based on the collected data. This will involve selecting appropriate features, training various regression models, and evaluating their performance.
* **Advanced Scraping**: Enhance the web scrapers to handle more complex websites and extract additional data points (e.g., customer reviews, product specifications).
* **Dashboarding**: Create an interactive dashboard (e.g., using Dash or Streamlit) to visualize the real-time demand data and analysis.

---
