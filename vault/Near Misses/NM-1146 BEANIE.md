---
near_miss: "NM-1146"
symbol: "BEANIE"
contract: "0xfE7B8c78fB11039E597E99fe3009C7F7641aB129"
detected_at: "2026-12-16T15:33:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/59=1.15 (need >=2)"
margin_diff: -0.847
margin_diff_pct: -42.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.75
max_drawdown_pct: 0.0
chg_30m_pct: 54.75
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.545
hypothetical_outcome: "WIN"
smart_wallet_count: 33
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1146 BEANIE

Coin: [[BEANIE-fe7bb129]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/59=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $33,509 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/59=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 54.75%, max drawdown 0.0%, 30m change 54.75%, first touch TP, hypothetical exit TP 36.545% → WIN
