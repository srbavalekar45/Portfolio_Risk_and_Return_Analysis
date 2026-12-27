# Portfolio Risk and Return Analysis (NSE)

Risk, return and portfolio optimisation for 8 NSE stocks from different sectors, using daily adjusted prices from 27 Dec 2021 to 24 Dec 2026 (Yahoo Finance via `yfinance`).

**Educational project only, not investment advice.**

## Method
- Annual return = mean daily return x 252; volatility = daily std x sqrt(252)
- Sharpe ratio with a risk-free rate of 6.11% (91-day T-bill, 23 Dec 2026)
- 5,000 random long-only portfolios (seed 42); exact max-Sharpe, minimum-risk and frontier solved with SciPy SLSQP
- Out-of-sample test: weights fitted on the first four years, tested on the last year

## Stock statistics
| | Sector | Annual return | CAGR | Volatility | Sharpe |
|---|---|---|---|---|---|
| RELIANCE | Energy | 5.3% | 2.7% | 22.5% | -0.04 |
| TCS | IT | -2.5% | -5.0% | 23.3% | -0.37 |
| HDFCBANK | Banking | 7.1% | 4.8% | 21.3% | 0.05 |
| HINDUNILVR | FMCG | 2.4% | 0.2% | 20.9% | -0.18 |
| SUNPHARMA | Pharma | 23.2% | 23.1% | 20.0% | 0.85 |
| MARUTI | Auto | 15.8% | 13.7% | 23.2% | 0.42 |
| LT | Infrastructure | 20.7% | 19.0% | 24.3% | 0.60 |
| TATASTEEL | Metals | 14.6% | 10.4% | 30.0% | 0.28 |

## Portfolios
| | Annual return | Volatility | Sharpe |
|---|---|---|---|
| Max Sharpe | 21.7% | 16.5% | 0.95 |
| Minimum risk | 10.0% | 13.0% | 0.30 |
| Equal weight | 10.8% | 14.1% | 0.33 |
| Best of 5,000 (Sharpe) | 20.5% | 16.6% | 0.87 |
| Safest of 5,000 | 10.5% | 13.1% | 0.33 |

## Findings

**1. Diversification cut risk sharply.** The eight stocks average 23.2% volatility, but an equal-weight mix of them has 14.1%. Daily correlations are low to moderate (0.11 to 0.45), so the stocks do not all fall on the same days.

**2. The stocks behaved very differently.** Sun Pharma had the highest return (23.2%) and the lowest volatility (20.0%), giving the best Sharpe ratio (0.85). TCS had a negative return (-2.5% a year on average, -5.0% compounded). Reliance, TCS and HUL all earned less than the 6.11% risk-free rate.

**3. The max-Sharpe portfolio is concentrated.** It holds 64% Sun Pharma, 26% L&T and 11% Maruti (Sharpe 0.95, against 0.33 for equal weight). Five stocks get nothing, including Tata Steel, whose 14.6% return came with the highest volatility (30.0%). This is a description of what worked in the past, not a sensible portfolio to hold.

**4. Minimum risk is not the best risk-adjusted choice.** It has the lowest volatility (13.0%) but a slightly lower Sharpe ratio (0.30) than equal weight (0.33).

**5. The optimised result did not hold up out of sample.** Weights fitted on the first four years had a Sharpe ratio of 1.15 in that period and -0.03 in the fifth year. They still did better than equal weight (-0.72), but returned 5.5%, below the risk-free rate. This is the most important finding: an optimiser's in-sample Sharpe ratio overstates what to expect.

**6. Random search only approximates the optimum.** The best of 5,000 random portfolios reached a Sharpe ratio of 0.87, against 0.95 from the SciPy solver.

![Correlation heatmap](correlation_heatmap.png)

![Efficient frontier](efficient_frontier.png)

## Out-of-sample test
| | Train return | Train Sharpe | Test return | Test volatility | Test Sharpe |
|---|---|---|---|---|---|
| Max Sharpe | 23.7% | 1.15 | 5.5% | 18.3% | -0.03 |
| Minimum risk | 12.8% | 0.54 | -3.3% | 15.4% | -0.61 |
| Equal weight | 14.8% | 0.64 | -5.3% | 15.8% | -0.72 |

## Limitations
- Past data does not predict the future.
- HUL demerged its ice cream business (ex-date 5 Dec 2025) and the price series appears not to adjust for it. The 5.0% fall that day includes roughly 1.7% of value moved to the new company, so HUL's annual return is understated by about 0.35 percentage points.
- Mean returns are very noisy estimates, and the optimiser puts large weights on whatever happened to do well.
- The eight stocks were picked today from large surviving companies (selection and survivorship bias).
- No transaction costs, taxes or rebalancing limits. Annualised figures assume constant daily weights.
- One risk-free rate is applied to all five years, although rates changed over the period.
- Volatility treats upside and downside moves alike, and correlations tend to rise in market falls.
- One test year is too short to prove that any method is better.

## Run it
Open `portfolio_analysis.ipynb` in Google Colab and choose Runtime > Run all. Locally: `pip install pandas numpy scipy matplotlib yfinance jupyter`.
