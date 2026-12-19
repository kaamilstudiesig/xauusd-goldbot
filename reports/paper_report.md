# Paper trading report

Last run: 2026-12-19T01:10:59.961021+00:00 | last bar 2026-12-18 21:45:00+00:00 | basis 0.00 spot=3653.98 last_bar_close=3655.56
Equity: 9,963.47 (closed -36.53, open +0.00)

## Route status (backtest + paper, recency-weighted)
                route  weight  w_avg_r  eff_n   w_t       status
          daily_trend     1.0    0.324   11.0  0.73       active
     daily_trend_long     0.0    0.951   14.2  1.80       shadow
      london_breakout     0.0    0.133  108.3  1.76       shadow
       trend_breakout     0.0    0.170  140.7  1.05       shadow
       mean_reversion     0.0    0.328   14.2  0.75       shadow
london_breakout+macro     0.0    0.204   79.1  2.36 flag_promote
 trend_breakout+macro     0.0    0.156  111.9  0.84       shadow
    daily_trend+macro     0.0    0.446   12.5  1.10       shadow
       trend_pullback     0.0   -0.080  149.1 -0.71       shadow
             zone_v18     0.0    0.686    5.0  0.83       shadow

## Closed trades by route
                                 trades  win_rate  avg_r  total_r      pnl
portfolio route                                                           
False     daily_trend+macro           1     1.000  0.276    0.276   13.787
          london_breakout             9     0.778  0.349    3.141  157.528
          london_breakout+macro       8     0.875  0.518    4.147  207.746
          trend_breakout             15     0.333  0.281    4.208  203.407
          trend_breakout+macro       13     0.308  0.189    2.461  114.713
          zone_v18                    5     0.400  0.753    3.766  187.561
True      daily_trend                 2     0.500 -0.365   -0.729  -36.532

## Open positions
               route  portfolio                entry_time  side    entry          sl  tp        pnl
trend_breakout+macro      False 2026-10-30 04:00:00+00:00    -1 3992.903 4022.321288 NaN 199.408273
   daily_trend+macro      False 2026-10-30 20:00:00+00:00    -1 3882.699 4043.289012 NaN   2.217137
      trend_breakout      False 2026-12-18 10:00:00+00:00    -1 3651.370 3678.557971 NaN  -8.001209
trend_breakout+macro      False 2026-12-18 10:00:00+00:00    -1 3651.370 3678.557971 NaN  -7.972464

Total closed trades: 53. Judge routes after 100+ trades, not after a month.