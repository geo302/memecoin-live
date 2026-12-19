---
near_miss: "NM-1160"
symbol: "ZackD"
contract: "0xB85d20ac865EFA2efb9072CAE68f33a536dD3B71"
detected_at: "2026-12-16T16:44:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/71=1.03 (need >=2)"
margin_diff: -0.972
margin_diff_pct: -48.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.891
max_drawdown_pct: 0.0
chg_30m_pct: 17.894
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.398
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1160 ZackD

Coin: [[ZackD-b85d3b71]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/71=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $32,043 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/71=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 25.891%, max drawdown 0.0%, 30m change 17.894%, first touch TP, hypothetical exit TP 23.398% → WIN
