# Paper trading report

Last run: 2026-12-16T07:58:04.144078+00:00 | last bar 2026-12-16 07:30:00+00:00 | basis 0.00 spot=3677.55 last_bar_close=3681.19
Equity: 9,963.47 (closed -36.53, open +0.00)

## Route status (backtest + paper, recency-weighted)
                route  weight  w_avg_r  eff_n   w_t       status
          daily_trend     1.0    0.324   11.0  0.73       active
     daily_trend_long     0.0    0.951   14.2  1.80       shadow
      london_breakout     0.0    0.103  115.7  1.38       shadow
       trend_breakout     0.0    0.172  142.7  1.06       shadow
       mean_reversion     0.0    0.328   14.2  0.75       shadow
london_breakout+macro     0.0    0.170   84.7  1.99       shadow
 trend_breakout+macro     0.0    0.159  113.6  0.85       shadow
    daily_trend+macro     0.0    0.446   12.5  1.10       shadow
       trend_pullback     0.0   -0.080  149.1 -0.71       shadow
             zone_v18     0.0    1.885    3.0  2.15 flag_promote

## Closed trades by route
                                 trades  win_rate  avg_r  total_r      pnl
portfolio route                                                           
False     daily_trend+macro           1     1.000  0.276    0.276   13.787
          london_breakout             7     0.714  0.261    1.826   91.084
          london_breakout+macro       6     0.833  0.472    2.832  141.468
          trend_breakout             14     0.286  0.296    4.143  200.105
          trend_breakout+macro       12     0.250  0.200    2.396  111.423
          zone_v18                    3     0.667  1.934    5.802  292.052
True      daily_trend                 2     0.500 -0.365   -0.729  -36.532

## Open positions
               route  portfolio                entry_time  side    entry          sl  tp        pnl
trend_breakout+macro      False 2026-10-30 04:00:00+00:00    -1 3992.903 4022.321288 NaN 199.408273
   daily_trend+macro      False 2026-10-30 20:00:00+00:00    -1 3882.699 4043.289012 NaN   2.217137

Total closed trades: 45. Judge routes after 100+ trades, not after a month.