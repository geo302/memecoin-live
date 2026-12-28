---
near_miss: "NM-2247"
symbol: "PQAI"
contract: "0x759047DeDb5E83eed08d3d305a9481a8EE3d8364"
detected_at: "2026-12-19T09:17:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/69=1.17 (need >=2)"
margin_diff: -0.826
margin_diff_pct: -41.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.756
max_drawdown_pct: 0.0
chg_30m_pct: 2.756
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.721
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2247 PQAI

Coin: [[PQAI-75908364]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/69=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $39,627 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/69=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.756%, max drawdown 0.0%, 30m change 2.756%, first touch neither, hypothetical exit F6_TIME 0.721% → WIN
