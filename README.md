NIFTY 50 Stock Market Data Analysis

Project Overview
This project focuses on analyzing historical stock market data of NIFTY 50 companies using Python.
The objective is to explore stock price movements, analyze market trends, measure stock volatility, 
and understand the relationship between risk and returns.

The project uses Exploratory Data Analysis (EDA), statistical techniques, 
and data visualization to identify patterns and gain insights into the performance of different companies listed in the NIFTY 50 index.

Project Objectives
- Analyze historical stock price movements of NIFTY 50 companies.
- Explore stock price distributions and market trends.
- Compare the normalized stock price performance of different companies.
- Calculate and analyze daily stock returns.
- Measure stock volatility to understand price fluctuations.
- Examine correlations between stock market variables.
- Analyze the relationship between risk and returns across companies.

Technologies & Libraries Used
- Python – Programming language.
- Pandas – Data cleaning, manipulation, and analysis.
- NumPy – Numerical computations.
- Matplotlib – Data visualization.
- Seaborn – Statistical data visualization.
- Jupyter Notebook – Interactive data analysis.

Dataset Description
The dataset contains historical stock market information for 50 NIFTY 50 companies.
It includes approximately 335,244 records and 19 columns.

Important Features:
- Date – Trading date.
- Symbol – Stock ticker symbol.
- Series – Stock series category.
- Prev Close – Previous closing price.
- Open – Opening stock price.
- High – Highest stock price during the trading session.
- Low – Lowest stock price during the trading session.
- Close – Closing stock price.
- VWAP – Volume Weighted Average Price.
- Volume – Total traded quantity.
- Turnover – Total trading turnover.
- Trades – Number of trades.
- Deliverable Volume – Quantity of shares delivered.
- Company – Company identifier.
- Industry – Industry classification.

Project Workflow
1. Data Collection and Integration
- Imported multiple CSV files using Pandas.
- Combined individual company datasets into a single DataFrame.
- Added company names to identify individual stock records.
2. Data Cleaning and Preprocessing
- Examined dataset structure using "df.info()" and "df.shape".
- Identified missing values.
- Handled missing values using forward filling.
- Converted the Date column into datetime format.
- Checked statistical summaries using "df.describe()".
3. Exploratory Data Analysis (EDA)
Performed various analyses to understand stock market behaviour:
- Analyzed closing price distributions.
- Identified price variations and outliers.
- Compared stock price movements across companies.
- Examined daily stock returns.
- Analyzed volatility across different companies.
4. Data Visualization
Used Matplotlib and Seaborn to create different visualizations:
- Histogram: Analyzed the distribution of closing stock prices.
- Box Plot: Identified price distributions and potential outliers.
- Line Plot: Compared normalized stock price movements across companies.
- Histogram of Daily Returns: Examined daily return distributions.
- Bar Chart: Compared volatility among companies.
- Correlation Heatmap: Studied relationships between stock market variables.
- Scatter Plot: Visualized the relationship between risk and returns.

Key Financial Metrics
1.Daily Returns
Calculated daily percentage returns for each company using the percentage change in closing prices.
2.Stock Volatility
Measured stock volatility using the standard deviation of daily returns to understand fluctuations in stock prices.
3.Normalized Stock Prices
Normalized stock prices by dividing each company's closing price by its initial closing price to compare relative performance.
4.Risk and Return Analysis
Calculated average daily returns and standard deviation of daily returns for each company to examine the relationship between risk and return.

Key Insights
- Compared historical stock price movements across NIFTY 50 companies.
- Examined differences in stock price distributions.
- Identified variations in daily returns.
- Compared stock volatility across different companies.
- Analyzed correlations between opening, closing, high, and low prices.
- Explored the relationship between stock risk and average returns.
