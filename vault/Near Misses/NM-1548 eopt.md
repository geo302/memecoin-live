---
near_miss: "NM-1548"
symbol: "e/opt"
contract: "0x0c24a1a5E6b6DD95dEF772CEfF675BE38c907d3B"
detected_at: "2026-12-17T18:10:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/67=1.16 (need >=2)"
margin_diff: -0.836
margin_diff_pct: -41.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.948
max_drawdown_pct: -1.635
chg_30m_pct: 14.061
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.803
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1548 eopt

Coin: [[eopt-0c247d3b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/67=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $36,732 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/67=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.948%, max drawdown -1.635%, 30m change 14.061%, first touch neither, hypothetical exit TIME_30M 11.803% → WIN
