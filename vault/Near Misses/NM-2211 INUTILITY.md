---
near_miss: "NM-2211"
symbol: "INUTILITY"
contract: "0x64b3c49675be72B58A2896940ea5dA7869fE0421"
detected_at: "2026-12-19T07:50:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/67=1.09 (need >=2)"
margin_diff: -0.91
margin_diff_pct: -45.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.457
max_drawdown_pct: 0.0
chg_30m_pct: 31.457
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.854
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2211 INUTILITY

Coin: [[INUTILITY-64b30421]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/67=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $41,265 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/67=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.457%, max drawdown 0.0%, 30m change 31.457%, first touch TP, hypothetical exit TP 28.854% → WIN
