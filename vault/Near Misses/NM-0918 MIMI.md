---
near_miss: "NM-0918"
symbol: "MIMI"
contract: "0xe39214562AF933BCAc2DfCDAE20DbDF079f5c4d9"
detected_at: "2026-12-15T21:15:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/60=1.18 (need >=2)"
margin_diff: -0.817
margin_diff_pct: -40.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.923
max_drawdown_pct: 0.0
chg_30m_pct: 21.923
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.509
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0918 MIMI

Coin: [[MIMI-e392c4d9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/60=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $32,925 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/60=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.923%, max drawdown 0.0%, 30m change 21.923%, first touch TP, hypothetical exit TP 19.509% → WIN
