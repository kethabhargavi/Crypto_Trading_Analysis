# Crypto Trading Performance Analysis Using Market Sentiment

## Overview

This project analyzes the relationship between market sentiment and cryptocurrency trading performance. By combining historical trading data with sentiment indicators, the objective is to identify how different market emotions influence profitability, win rates, and overall trading outcomes.

## Objective

The primary goals of this analysis are:

* Examine trader performance across different sentiment regimes.
* Measure profitability using key trading metrics.
* Identify patterns between market sentiment and trading success.
* Generate actionable insights for improving trading strategies.

## Dataset

The analysis uses two datasets:

1. Historical Trading Data

   * Trade information
   * Position details
   * Profit and Loss (PnL)
   * Trade direction

2. Market Sentiment Data

   * Extreme Fear
   * Fear
   * Neutral
   * Greed
   * Extreme Greed

The datasets were merged using date-based matching to associate each trade with the corresponding market sentiment.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab

## Methodology

### Data Preparation

* Loaded and inspected datasets.
* Handled missing and inconsistent values.
* Standardized date formats.
* Merged trading and sentiment datasets.

### Exploratory Data Analysis

* Calculated average profit per trade.
* Computed total profit by sentiment category.
* Analyzed win rates across sentiment levels.
* Compared long and short trading performance.
* Examined profit distributions.

### Visualizations

The following visual analyses were performed:

* Average Profit by Market Sentiment
* Win Rate by Market Sentiment
* Total Profit by Market Sentiment
* Long vs Short Performance Analysis
* Profit Distribution by Sentiment

## Key Findings

### Average Profit per Trade

| Sentiment     | Average Profit |
| ------------- | -------------: |
| Extreme Fear  |           1.89 |
| Fear          |         128.29 |
| Neutral       |          27.09 |
| Greed         |          53.99 |
| Extreme Greed |         205.82 |

### Insights

* Extreme Greed generated the highest average profit per trade (205.82).
* Fear sentiment also demonstrated strong profitability (128.29).
* Extreme Fear produced the weakest trading performance (1.89).
* Market sentiment showed a clear relationship with trading outcomes.
* Both highly optimistic and highly pessimistic market conditions created distinct trading opportunities.

## Business Recommendations

1. Incorporate sentiment indicators into trading decision-making processes.
2. Increase caution during Extreme Fear periods due to lower profitability.
3. Monitor Fear and Extreme Greed conditions for potential high-return opportunities.
4. Combine sentiment analysis with technical indicators for improved trade selection.

## Conclusion

This analysis demonstrates that market sentiment has a significant impact on cryptocurrency trading performance. Traders achieved the highest profitability during Extreme Greed conditions, while Extreme Fear periods resulted in the lowest returns. These findings highlight the importance of incorporating sentiment-driven insights into trading strategies.

## Repository Contents

* Crypto_Trading_Analysis.ipynb — Complete analysis notebook
* README.md — Project documentation
* Visualizations generated during analysis

## Author

Bhargavi Ketha

B.Tech, Computer Science and Engineering (2026)

Aspiring Data Scientist | Machine Learning Enthusiast | Python Developer
