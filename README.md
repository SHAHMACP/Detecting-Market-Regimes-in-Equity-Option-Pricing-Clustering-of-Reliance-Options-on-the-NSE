# Detecting Market Regimes in Equity Option Pricing
### Clustering and Classification of Reliance Options on the NSE

## 📌 Project Overview

Financial markets continuously transition between different market conditions, commonly referred to as **market regimes**. These regimes may be characterized by bullish, bearish, sideways, high-volatility, or low-volatility market behaviour.

This research project aims to identify and classify distinct market regimes in the Indian equity derivatives market using historical option-chain data of **Reliance Industries Limited (RELIANCE)** traded on the National Stock Exchange (NSE).

The study explores the application of unsupervised machine learning techniques to discover hidden patterns in option market data and supervised classification algorithms to classify the identified market regimes.

By analysing option-related characteristics such as implied volatility, open interest, trading volume, moneyness, and underlying asset movements, the project seeks to understand how option market behaviour changes across different market conditions.

## 🎯 Research Objectives

- Analyse historical equity option-chain data of Reliance Industries traded on NSE.
- Identify meaningful market patterns using statistical analysis and feature engineering.
- Apply clustering algorithms to discover distinct market regimes.
- Interpret the identified clusters in terms of market conditions and volatility behaviour.
- Develop classification models to predict market regimes.
- Evaluate and compare the performance of different clustering and classification techniques.
- Investigate the relationship between option market characteristics and underlying stock market movements.

## 📊 Dataset Description

The study uses historical option-chain data of Reliance Industries Limited from the NSE.

The dataset includes relevant option contract information such as:

| Feature | Description |
|---|---|
| Date | Trading date |
| Expiry Date | Option contract expiration date |
| Strike Price | Specified exercise price |
| Option Type | Call (CE) or Put (PE) |
| Open Price | Opening option price |
| High Price | Highest option price |
| Low Price | Lowest option price |
| Close Price | Closing option price |
| Open Interest (OI) | Outstanding option contracts |
| Change in OI | Change in outstanding contracts |
| Volume | Number of contracts traded |
| Implied Volatility (IV) | Market-implied expected volatility |
| Underlying Value | Price of the underlying Reliance stock |

*The final feature set will depend on data availability and preprocessing.*

## ⚙️ Methodology

The proposed research methodology consists of the following stages:

### 1. Data Collection
- Collect historical Reliance equity option-chain data from NSE.
- Organize option contracts based on trading dates, expiry dates, strike prices, and option types.
- Integrate corresponding underlying stock price information.

### 2. Data Preprocessing
- Handle missing values and duplicate observations.
- Identify and treat anomalous values.
- Convert data types and standardize relevant features.
- Perform data filtering and consistency checks.

### 3. Exploratory Data Analysis (EDA)
- Analyse option price movements.
- Examine open interest and trading volume patterns.
- Investigate implied volatility behaviour.
- Study relationships between option characteristics and underlying stock movements.
- Visualize market behaviour across different trading periods.

### 4. Feature Engineering
Potential features include:

- Moneyness
- Implied Volatility
- Open Interest
- Change in Open Interest
- Trading Volume
- Option Returns
- Underlying Stock Returns
- Historical Volatility
- Time to Expiry
- Option Greeks (Delta, Gamma, Theta and Vega), where available or computable.

### 5. Market Regime Identification Using Clustering

Unsupervised learning techniques will be explored to identify hidden patterns and group observations into distinct market regimes.

**Proposed algorithms:**
- K-Means Clustering
- Hierarchical Clustering
- Gaussian Mixture Models (GMM)

**Evaluation metrics:**
- Silhouette Score
- Davies–Bouldin Index
- Calinski–Harabasz Index

### 6. Market Regime Classification

The cluster-generated regime labels will be used as target variables for supervised classification.

**Proposed algorithms:**
- Random Forest Classifier
- Support Vector Machine (SVM)
- XGBoost Classifier
- Decision Tree Classifier

**Evaluation metrics:**
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### 7. Interpretation and Evaluation

- Interpret the identified clusters based on underlying stock returns and volatility characteristics.
- Compare market behaviour across identified regimes.
- Evaluate classification performance using chronological train-test splitting.
- Examine the contribution of different option-related features to regime classification.

## 🛠️ Technologies and Libraries

| Category | Tools |
|---|---|
| Programming Language | Python |
| Development Environment | Jupyter Notebook / Google Colab |
| Data Manipulation | NumPy, Pandas |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Gradient Boosting | XGBoost |
| Statistical Analysis | SciPy, Statsmodels |

## 📁 Project Structure

```text
Reliance-Options-Market-Regime-Detection/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_Data_Collection.ipynb
│   ├── 02_Data_Preprocessing.ipynb
│   ├── 03_Exploratory_Data_Analysis.ipynb
│   ├── 04_Feature_Engineering.ipynb
│   ├── 05_Clustering.ipynb
│   ├── 06_Regime_Interpretation.ipynb
│   └── 07_Classification.ipynb
│
├── models/
│
├── results/
│   ├── visualizations/
│   └── evaluation/
│
├── references/
│
├── requirements.txt
│
└── README.md
```

## 📈 Expected Outcomes

- Identification of distinct market regimes in Reliance equity options.
- Understanding of option market characteristics under different market conditions.
- Comparison of clustering algorithms for market regime identification.
- Development of machine-learning models for market regime classification.
- Identification of important features influencing regime classification.
- Insights into the relationship between equity option behaviour and underlying market movements.

## 📚 Related Research

The project draws inspiration from existing research on option pricing, implied volatility, clustering, and financial market regime detection.

1. Lai (2022) – *Detecting Stock Market Regimes from Option Prices.*
2. Gradojevic and Kukolj (2022) – *Unlocking the Black Box: Non-parametric Option Pricing Before and During COVID-19.*
3. Liew and Siu (2010) – *A Hidden Markov Regime-Switching Model for Option Valuation.*
4. Shaikh and Padhi (2014) – *Stylized Patterns of Implied Volatility in India: A Case Study of NSE Nifty Options.*
5. Bucci and Ciciretti (2022) – *Market Regime Detection via Realized Covariances.*

## 🔬 Research Significance

Unlike conventional stock-price-based market analysis, this study focuses on the information embedded in equity option contracts to investigate market behaviour.

By combining clustering and classification techniques, the research aims to explore whether option-chain characteristics can reveal distinct market regimes and provide a systematic framework for understanding changing market conditions.

## ⚠️ Disclaimer

This repository is intended solely for academic and research purposes. The analysis does not constitute financial or investment advice. Identified market regimes and classification outputs should not be interpreted as guaranteed predictions of future market movements.

## 👩‍💻 Author

**Shahma C.P.**

Research Interests:
- Applied Mathematics
- Financial Data Analytics
- Machine Learning
- Computational Modelling
- Statistical Learning

---

*This repository documents an ongoing research project. Methodologies, experiments, results, and conclusions will be updated as the research progresses.*
