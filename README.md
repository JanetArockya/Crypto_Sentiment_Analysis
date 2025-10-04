# Bitcoin Market Sentiment vs Trader Performance Analysis

## 📖 Assignment Overview

Analysis of the relationship between market sentiment (Fear & Greed Index) and trader performance using Hyperliquid trading data to discover hidden patterns and generate trading insights.

## 📊 Data Summary

- **211,224 trades** from **32 traders** (May 2023 - May 2025)
- **2,644 days** of sentiment data (Feb 2018 - May 2025)
- **90.6% trader profitability rate**
- **Statistically significant correlations** found

## 📁 Project Structure

```
DS_Assignment/
├── data/
│   ├── historical_data.csv         # Trading data (211K trades)
│   └── fear_greed_index.csv       # Sentiment data (2.6K days)
├── notebooks/
│   └── crypto_sentiment_analysis.ipynb  # Main analysis
├── results/
│   └── comprehensive_analysis_summary.md
├── requirements.txt
└── README.md
```

## 🔍 Key Findings

| Sentiment | Avg Daily PnL | Win Rate | Daily Volume |
|-----------|---------------|----------|--------------|
| Fear | $5,328.82 | 36.4% | $767,182 |
| Extreme Greed | $5,161.92 | 38.6% | $236,626 |
| Extreme Fear | $4,619.44 | 33.0% | $715,527 |

**Significant Correlations Found:**
- Daily Trades vs Sentiment: r = -0.066 (p < 0.01)
- Daily Volume vs Sentiment: r = -0.078 (p < 0.001)

## 🚀 How to Run

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Open analysis:**
   ```bash
   jupyter notebook notebooks/crypto_sentiment_analysis.ipynb
   ```

3. **Run all cells** to reproduce the complete analysis

## 📈 Main Insights

1. **Fear periods** generate highest returns but with higher volatility
2. **Extreme Greed periods** show best win rates with moderate risk
3. **4 distinct trader clusters** identified with different strategies
4. **Contrarian strategy recommended**: Scale up during Fear, scale down during Greed

## 📋 Assignment Requirements Met

✅ Analyzed relationship between sentiment and trader performance  
✅ Discovered hidden patterns using statistical analysis  
✅ Generated actionable trading insights  
✅ Used both required datasets effectively  
✅ Applied advanced analytics (clustering, correlation analysis)  
✅ Created comprehensive visualizations and reports