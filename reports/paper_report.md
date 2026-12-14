# Paper trading report

Last run: 2026-12-14T22:18:41.811186+00:00 | last bar 2026-12-14 21:45:00+00:00 | basis 0.00 spot=3665.82 last_bar_close=3666.12
Equity: 9,963.47 (closed -36.53, open +0.00)

## Route status (backtest + paper, recency-weighted)
                route  weight  w_avg_r  eff_n   w_t       status
          daily_trend     1.0    0.324   11.0  0.73       active
     daily_trend_long     0.0    0.951   14.2  1.80       shadow
      london_breakout     0.0    0.103  115.7  1.38       shadow
       trend_breakout     0.0    0.195  145.0  1.21       shadow
       mean_reversion     0.0    0.328   14.2  0.75       shadow
london_breakout+macro     0.0    0.170   84.7  1.99       shadow
 trend_breakout+macro     0.0    0.187  115.6  1.00       shadow
    daily_trend+macro     0.0    0.446   12.5  1.10       shadow
       trend_pullback     0.0   -0.080  149.1 -0.71       shadow
             zone_v18     0.0    1.885    3.0  2.15 flag_promote

## Closed trades by route
                                 trades  win_rate  avg_r  total_r      pnl
portfolio route                                                           
False     daily_trend+macro           1     1.000  0.276    0.276   13.787
          london_breakout             7     0.714  0.261    1.826   91.084
          london_breakout+macro       6     0.833  0.472    2.832  141.468
          trend_breakout             13     0.308  0.396    5.153  251.873
          trend_breakout+macro       11     0.273  0.310    3.406  163.004
          zone_v18                    3     0.667  1.934    5.802  292.052
True      daily_trend                 2     0.500 -0.365   -0.729  -36.532

## Open positions
               route  portfolio                entry_time  side    entry          sl  tp        pnl
trend_breakout+macro      False 2026-10-30 04:00:00+00:00    -1 3992.903 4022.321288 NaN 199.408273
   daily_trend+macro      False 2026-10-30 20:00:00+00:00    -1 3882.699 4043.289012 NaN   2.217137
      trend_breakout      False 2026-12-14 16:00:00+00:00    -1 3668.906 3706.308618 NaN   3.718099
trend_breakout+macro      False 2026-12-14 16:00:00+00:00    -1 3668.906 3706.308618 NaN   3.704742

Total closed trades: 43. Judge routes after 100+ trades, not after a month.