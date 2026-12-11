# Paper trading report

Last run: 2026-12-11T20:41:58.662107+00:00 | last bar 2026-12-11 20:15:00+00:00 | basis 0.00 spot=3721.35 last_bar_close=3718.36
Equity: 9,963.47 (closed -36.53, open +0.00)

## Route status (backtest + paper, recency-weighted)
                route  weight  w_avg_r  eff_n     w_t       status
          daily_trend     1.0    0.324   11.0    0.73       active
     daily_trend_long     0.0    0.951   14.2    1.80       shadow
      london_breakout     0.0    0.087  120.9    1.19       shadow
       trend_breakout     0.0    0.219  147.6    1.36       shadow
       mean_reversion     0.0    0.328   14.2    0.75       shadow
london_breakout+macro     0.0    0.152   88.9    1.81       shadow
 trend_breakout+macro     0.0    0.216  118.0    1.16       shadow
    daily_trend+macro     0.0    0.446   12.5    1.10       shadow
       trend_pullback     0.0   -0.080  149.1   -0.71       shadow
             zone_v18     0.0    2.994    2.0 1335.24 flag_promote

## Closed trades by route
                                 trades  win_rate  avg_r  total_r      pnl
portfolio route                                                           
False     daily_trend+macro           1     1.000  0.276    0.276   13.787
          london_breakout             6     0.667  0.199    1.197   59.423
          london_breakout+macro       5     0.800  0.441    2.203  109.887
          trend_breakout             12     0.333  0.513    6.161  303.804
          trend_breakout+macro       10     0.300  0.441    4.414  214.749
          zone_v18                    2     1.000  2.994    5.988  301.626
True      daily_trend                 2     0.500 -0.365   -0.729  -36.532

## Open positions
               route  portfolio                entry_time  side    entry          sl          tp        pnl
trend_breakout+macro      False 2026-10-30 04:00:00+00:00    -1 3992.903 4022.321288         NaN 199.408273
   daily_trend+macro      False 2026-10-30 20:00:00+00:00    -1 3882.699 4043.289012         NaN   2.217137
            zone_v18      False 2026-12-11 13:00:00+00:00    -1 3718.501 3739.196735 3656.413796   0.174218

Total closed trades: 38. Judge routes after 100+ trades, not after a month.