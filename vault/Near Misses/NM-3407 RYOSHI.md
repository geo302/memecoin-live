---
near_miss: "NM-3407"
symbol: "RYOSHI"
contract: "0x8784550ED9B241b5b7B89816BF4DeF4417dce8ce"
detected_at: "2026-12-22T04:40:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/54=1.24 (need >=2)"
margin_diff: -0.759
margin_diff_pct: -37.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.964
max_drawdown_pct: 0.0
chg_30m_pct: 24.177
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.133
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3407 RYOSHI

Coin: [[RYOSHI-8784e8ce]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/54=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $34,320 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/54=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.964%, max drawdown 0.0%, 30m change 24.177%, first touch TP, hypothetical exit TP 40.133% → WIN
