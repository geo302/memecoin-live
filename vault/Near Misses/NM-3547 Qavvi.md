---
near_miss: "NM-3547"
symbol: "Qavvi"
contract: "0x7E9fA9ed1fb36CE35F9f01559b0d9595FF01d6f9"
detected_at: "2026-12-22T13:23:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/58=1.22 (need >=2)"
margin_diff: -0.776
margin_diff_pct: -38.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.424
max_drawdown_pct: 0.0
chg_30m_pct: 48.424
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 45.485
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3547 Qavvi

Coin: [[Qavvi-7e9fd6f9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/58=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $36,230 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/58=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.424%, max drawdown 0.0%, 30m change 48.424%, first touch TP, hypothetical exit TP 45.485% → WIN
