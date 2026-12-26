---
near_miss: "NM-2206"
symbol: "INUTILITY"
contract: "0x1D8ae3AeBb6E21331E9101f584F11fE8F7568670"
detected_at: "2026-12-19T07:34:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 128/76=1.68 (need >=2)"
margin_diff: -0.316
margin_diff_pct: -15.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.102
max_drawdown_pct: 0.0
chg_30m_pct: 29.102
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.045
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2206 INUTILITY

Coin: [[INUTILITY-1d8a8670]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 128/76=1.68 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +799% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.05 (need >=0.82)
- [[Rule F3]] PASS: liq $30,429 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 128/76=1.68 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.102%, max drawdown 0.0%, 30m change 29.102%, first touch TP, hypothetical exit TP 22.045% → WIN
