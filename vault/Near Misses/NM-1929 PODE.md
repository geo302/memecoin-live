---
near_miss: "NM-1929"
symbol: "PODE"
contract: "0xfc3cdB2B7eD0144d300c31a23F12f734155ec76f"
detected_at: "2026-12-18T18:01:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/77=1.09 (need >=2)"
margin_diff: -0.909
margin_diff_pct: -45.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.253
max_drawdown_pct: 0.0
chg_30m_pct: 11.253
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.05
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1929 PODE

Coin: [[PODE-fc3cc76f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/77=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +242% (need +50..+300), 1h +242% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $42,274 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/77=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.253%, max drawdown 0.0%, 30m change 11.253%, first touch neither, hypothetical exit TIME_30M 9.05% → WIN
