# Rolling Factor Exposure & Risk Attribution

## Overview
This project analyzes the market exposure and risk profile of a momentum-based equity strategy using regression-based attribution and rolling beta analysis.

The goal is to evaluate not only how the strategy performed, but also how its relationship to the broader market changed over time.

## Methodology

### Strategy Construction
- Large-cap U.S. equities are ranked using trailing 12-month momentum
- The top-ranked stocks are selected each month
- Portfolio returns are calculated using equal-weight monthly rebalancing

### Static Attribution
- Strategy returns are regressed against SPY returns
- The regression estimates:
  - Monthly alpha
  - Market beta
  - R-squared
  - t-statistics

### Rolling Exposure Analysis
- Rolling 12-month regressions are used to estimate time-varying beta and alpha
- This helps identify whether strategy exposure is stable or changes across market environments

## Charts

### Strategy vs SPY
![Strategy vs SPY](charts/strategy_vs_spy.png)

### Rolling Market Beta
![Rolling Beta](charts/rolling_beta.png)

### Rolling Monthly Alpha
![Rolling Alpha](charts/rolling_alpha.png)

## Key Insights
- Strategy returns showed strong performance relative to SPY over the sample period
- Rolling beta highlights that market exposure is not constant through time
- Rolling alpha helps assess whether excess returns are persistent or concentrated in specific periods
- Regression-based attribution provides a cleaner view of whether returns are driven by market exposure or strategy-specific behavior

## Limitations
- Small large-cap stock universe
- No transaction costs or slippage
- Potential survivorship bias
- Single-factor market attribution using SPY only

## Future Improvements
- Add additional explanatory factors such as QQQ, IWM, value, quality, or sector proxies
- Expand the stock universe
- Incorporate transaction costs
- Compare rolling exposures across multiple strategies

## Technologies Used
- Python
- pandas
- NumPy
- matplotlib
- yfinance
- statsmodels
