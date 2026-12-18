# Paper trading report

Last run: 2026-12-18T17:38:47.752611+00:00 | last bar 2026-12-18 17:15:00+00:00 | basis 0.00 spot=3651.63 last_bar_close=3647.13
Equity: 9,963.47 (closed -36.53, open +0.00)

## Route status (backtest + paper, recency-weighted)
                route  weight  w_avg_r  eff_n   w_t       status
          daily_trend     1.0    0.324   11.0  0.73       active
     daily_trend_long     0.0    0.951   14.2  1.80       shadow
      london_breakout     0.0    0.124  111.6  1.65       shadow
       trend_breakout     0.0    0.170  140.7  1.05       shadow
       mean_reversion     0.0    0.328   14.2  0.75       shadow
london_breakout+macro     0.0    0.195   81.5  2.25 flag_promote
 trend_breakout+macro     0.0    0.156  111.9  0.84       shadow
    daily_trend+macro     0.0    0.446   12.5  1.10       shadow
       trend_pullback     0.0   -0.080  149.1 -0.71       shadow
             zone_v18     0.0    0.686    5.0  0.83       shadow

## Closed trades by route
                                 trades  win_rate  avg_r  total_r      pnl
portfolio route                                                           
False     daily_trend+macro           1     1.000  0.276    0.276   13.787
          london_breakout             8     0.750  0.336    2.690  134.702
          london_breakout+macro       7     0.857  0.528    3.697  184.977
          trend_breakout             15     0.333  0.281    4.208  203.407
          trend_breakout+macro       13     0.308  0.189    2.461  114.713
          zone_v18                    5     0.400  0.753    3.766  187.561
True      daily_trend                 2     0.500 -0.365   -0.729  -36.532

## Open positions
                route  portfolio                entry_time  side    entry          sl       tp        pnl
 trend_breakout+macro      False 2026-10-30 04:00:00+00:00    -1 3992.903 4022.321288      NaN 199.408273
    daily_trend+macro      False 2026-10-30 20:00:00+00:00    -1 3882.699 4043.289012      NaN   2.217137
      london_breakout      False 2026-12-18 09:00:00+00:00    -1 3666.182 3705.674645 3624.571  18.295902
       trend_breakout      False 2026-12-18 10:00:00+00:00    -1 3651.370 3678.557971      NaN  -1.037680
london_breakout+macro      False 2026-12-18 09:00:00+00:00    -1 3666.182 3705.674645 3624.571  18.250048
 trend_breakout+macro      False 2026-12-18 10:00:00+00:00    -1 3651.370 3678.557971      NaN  -1.033952

Total closed trades: 51. Judge routes after 100+ trades, not after a month.