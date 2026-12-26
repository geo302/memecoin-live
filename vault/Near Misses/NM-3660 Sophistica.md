---
near_miss: "NM-3660"
symbol: "Sophistica"
contract: "0x20bd6fb0C7d8aBD3F0a50B1d52BfaF4b8F591758"
detected_at: "2026-12-22T20:43:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/58=1.24 (need >=2)"
margin_diff: -0.759
margin_diff_pct: -37.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.075
max_drawdown_pct: 0.0
chg_30m_pct: 9.075
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.915
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3660 Sophistica

Coin: [[Sophistica-20bd1758]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/58=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $39,275 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/58=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.075%, max drawdown 0.0%, 30m change 9.075%, first touch neither, hypothetical exit F6_TIME 6.915% → WIN
