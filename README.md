# Bitcoin Market Sentiment × Trader Performance Analysis

## Overview
This project explores the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader performance on Hyperliquid, a decentralized perpetuals exchange. The goal is to uncover hidden patterns in trader behavior across different market conditions and deliver insights that can drive smarter trading strategies.

---

## Datasets

### 1. Bitcoin Fear & Greed Index
- Date range: February 2018 to May 2025
- Rows: 2,644
- Columns: date, value (0–100), classification (Extreme Fear / Fear / Neutral / Greed / Extreme Greed)

### 2. Hyperliquid Historical Trader Data
- Date range: May 2023 to May 2025
- Rows: 211,224 total trades | 84,685 closing trades
- Unique accounts: 32
- Coins traded: 246
- Columns: Account, Coin, Execution Price, Size Tokens, Size USD, Side, Timestamp IST, Start Position, Direction, Closed PnL, Transaction Hash, Order ID, Crossed, Fee, Trade ID

---

## Project Structure

```
├── dataset.zip                            # Contains both datasets (fear_greed_index.csv + historical_data.csv)
├── market_sentiment_analysis.ipynb        # Main analysis notebook
├── fig1_sentiment_overview.png            # Fear & Greed index overview charts
├── fig2_performance_sentiment.png         # Trader performance by sentiment
├── fig3_coin_temporal.png                 # Coin-level and temporal patterns
├── fig4_account_profiling.png             # Account-level performance profiling
├── fig5_contrarian_stats.png              # Contrarian signals and statistical tests
├── fig6_feature_importance.png            # Random Forest feature importance
└── README.md
```

---

## How to Run

### Option 1 — Google Colab (Recommended)
1. Upload `dataset.zip` to Colab
2. Run the extraction cell at the top:
```python
import zipfile
with zipfile.ZipFile("/content/dataset.zip", "r") as z:
    z.extractall("/content/")
```
3. Run all cells in order

### Option 2 — Local Jupyter Notebook
1. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```
2. Update file paths in the loading section:
```python
fg = pd.read_csv("fear_greed_index (1).csv", parse_dates=["date"])
df = pd.read_csv("historical_data.csv")
```
3. Run all cells in order

---

## Libraries Used

| Library | Purpose |
|---|---|
| pandas | Data loading, cleaning, merging |
| numpy | Numerical operations |
| matplotlib | Chart plotting |
| seaborn | Heatmaps and advanced visuals |
| scipy | Statistical tests (Kruskal-Wallis, Spearman, Point-Biserial) |
| scikit-learn | Random Forest feature importance |

---

## Analysis Sections

### 1. Data Loading and Cleaning
- Loaded both datasets and parsed timestamps
- Merged trader data with Fear & Greed index on date
- Filtered to closing trades only (Close Long and Close Short) for PnL analysis
- Created win/loss flag and net PnL column (Closed PnL minus Fee)

### 2. Exploratory Data Analysis
- Distribution of sentiment categories across 7 years
- Top coins by trade volume
- Direction breakdown (Open Long, Close Long, Open Short, Close Short)
- PnL statistics across all closing trades

### 3. Trader Performance by Sentiment (Fig 2)
- Win rate per sentiment category
- Median net PnL per closing trade
- Trade count per sentiment
- PnL distribution violin plots
- Close Long vs Close Short win rate comparison
- Binned scatter of median PnL vs FG score

### 4. Coin-Level and Temporal Patterns (Fig 3)
- Win rate heatmap across top 10 coins and 5 sentiment categories
- Monthly trade volume stacked bar chart
- Median PnL by coin
- 7-day rolling median PnL over time with sentiment zone shading

### 5. Account-Level Profiling (Fig 4)
- Total net PnL per account
- Win rate vs total PnL bubble chart (bubble size = avg trade size, color = avg FG)
- Sharpe proxy per account
- Sentiment exposure comparison of top 5 vs bottom 5 earners

### 6. Contrarian Signals and Statistical Tests (Fig 5)
- Cumulative PnL of Close Long trades grouped by sentiment
- Fear & Greed autocorrelation for lags 1 to 30 days
- Average and total fee per sentiment category
- Kruskal-Wallis, Spearman, and Point-Biserial statistical tests

### 7. Random Forest Feature Importance (Fig 6)
- Trained on 84,685 closing trades to predict win vs loss
- Features: FG value, Size USD, Fee, Coin, Direction, Size Tokens
- 200 trees, max depth 8

---

## Key Findings

- Traders achieve the highest win rate during Fear (88.6%) and the lowest during Greed (76.1%)
- Median PnL per trade is highest during Extreme Fear ($7.75) and lowest during Greed ($3.68)
- The top 5 earning accounts concentrated 45% of their trades during Fear periods
- The bottom 5 losing accounts concentrated 39% of their trades during Greed periods
- Cumulative PnL of long trades opened during Extreme Fear reached $1.4 million, outperforming all other sentiment categories
- Fear & Greed autocorrelation at lag-1 is 0.955, meaning sentiment is highly persistent and predictable
- All 3 statistical tests returned p-values near zero, confirming the sentiment-performance relationship is statistically significant
- FG value is the single most important feature for predicting trade outcome (26.3% importance in Random Forest)
- Total fee drag across all closing trades was $118,806, a significant hidden cost for active traders
- Overall win rate of 83.5% across all 32 accounts is far above typical retail trader performance

---

## Statistical Test Results

| Test | Statistic | p-value | Result |
|---|---|---|---|
| Kruskal-Wallis (PnL ~ Sentiment) | H = 733.91 | p = 1.58e-157 | Significant |
| Spearman (FG vs Net PnL) | r = -0.0298 | p = 3.93e-18 | Significant |
| Point-Biserial (FG vs Win/Loss) | r = -0.0456 | p = 3.41e-40 | Significant |

---

## Trading Strategy Implications

- Buy during Fear, not Greed — the data consistently shows better returns when entering positions during fearful market conditions
- Avoid FOMO — trading during Greed produces the worst median PnL and lowest win rates
- Sentiment persists — once fear or greed begins, it typically lasts weeks, giving traders time to plan entries without rushing
- Coin selection matters — not all coins respond the same way to sentiment. Quality coins like BTC, ETH and SOL show more consistent profitability across conditions
- Fee management is critical — at $118K in total fees, reducing transaction costs through fewer but higher quality trades significantly improves net returns
- Win rate is not everything — focus on trade size and consistency, not just winning percentage

---

## Author
Neha Shukla
```
