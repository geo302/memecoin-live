---
near_miss: "NM-0924"
symbol: "MIMI"
contract: "0x25d83B5F38B4bcc60550A3782D5D6543b25C1361"
detected_at: "2026-12-15T21:43:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/68=1.18 (need >=2)"
margin_diff: -0.824
margin_diff_pct: -41.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.143
max_drawdown_pct: 0.0
chg_30m_pct: 34.143
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.486
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0924 MIMI

Coin: [[MIMI-25d81361]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/68=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +152% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $33,254 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/68=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.143%, max drawdown 0.0%, 30m change 34.143%, first touch TP, hypothetical exit TP 31.486% → WIN
