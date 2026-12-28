---
near_miss: "NM-1789"
symbol: "CHEPE"
contract: "0xa4FaE844FCAd47917A1cc7e620905B61C141b7Cc"
detected_at: "2026-12-18T11:10:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/53=1.23 (need >=2)"
margin_diff: -0.774
margin_diff_pct: -38.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.139
max_drawdown_pct: -2.439
chg_30m_pct: 20.139
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.76
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1789 CHEPE

Coin: [[CHEPE-a4fab7cc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/53=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $35,809 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/53=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.139%, max drawdown -2.439%, 30m change 20.139%, first touch neither, hypothetical exit TIME_30M 17.76% → WIN
