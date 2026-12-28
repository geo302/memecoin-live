---
near_miss: "NM-2838"
symbol: "FROGBOY"
contract: "0xd621979F42C4cBa08bd87A46A1F96804C363d933"
detected_at: "2026-12-20T15:13:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/64=1.11 (need >=2)"
margin_diff: -0.891
margin_diff_pct: -44.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.249
max_drawdown_pct: 0.0
chg_30m_pct: 37.249
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.813
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2838 FROGBOY

Coin: [[FROGBOY-d621d933]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/64=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $36,792 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/64=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.249%, max drawdown 0.0%, 30m change 37.249%, first touch TP, hypothetical exit TP 22.813% → WIN
