---
near_miss: "NM-2131"
symbol: "XQC"
contract: "0xdCbFE010eA58F70bC6321eCe47583E152563f2ee"
detected_at: "2026-12-19T04:04:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/87=1.09 (need >=2)"
margin_diff: -0.908
margin_diff_pct: -45.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.923
max_drawdown_pct: 0.0
chg_30m_pct: 24.923
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.449
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2131 XQC

Coin: [[XQC-dcbff2ee]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/87=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $39,153 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/87=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.923%, max drawdown 0.0%, 30m change 24.923%, first touch TP, hypothetical exit TP 22.449% → WIN
