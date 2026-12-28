---
near_miss: "NM-4263"
symbol: "Christ"
contract: "0x43c6B509baFf87c7239D82C3363DBeF40F9e22Cd"
detected_at: "2026-12-24T08:43:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/58=1.26 (need >=2)"
margin_diff: -0.741
margin_diff_pct: -37.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.854
max_drawdown_pct: 0.0
chg_30m_pct: 25.854
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.362
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4263 Christ

Coin: [[Christ-43c622cd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/58=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +223% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $42,418 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/58=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.854%, max drawdown 0.0%, 30m change 25.854%, first touch TP, hypothetical exit TP 23.362% → WIN
