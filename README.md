## Trader Behavior Analysis Under Market Sentiment

### Objective
The objective of this project is to analyze the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader performance using historical trade data from Hyperliquid.

### Datasets
- Historical trader-level trade data from Hyperliquid
- Bitcoin Fear & Greed Index dataset

### Methodology
- Converted and aligned trade timestamps with daily market sentiment data
- Aggregated trades at a trader-day level to compute performance metrics
- Analyzed trader profitability, win rate, and trading activity across different sentiment regimes
- Visualized average performance metrics by market sentiment

### Key Insights
- Traders tend to achieve higher average profitability during Fear and Extreme Fear phases, indicating contrarian strategies perform better in emotionally driven markets.
- Greed and Extreme Greed phases show increased trading activity, but this does not translate into higher returns, suggesting overtrading behavior.
- Neutral market sentiment is associated with more stable win rates, reflecting disciplined trading conditions.
- Increased trade frequency does not necessarily improve profitability, emphasizing the importance of trade quality over quantity.

### Tools & Technologies
- Python
- Pandas
- Matplotlib
- Jupyter Notebook
