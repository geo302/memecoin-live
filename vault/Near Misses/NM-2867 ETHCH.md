---
near_miss: "NM-2867"
symbol: "ETHCH"
contract: "0xE461c2744D8E2F78EdE2E75cf5605F5536740Fdf"
detected_at: "2026-12-20T16:41:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/76=1.17 (need >=2)"
margin_diff: -0.829
margin_diff_pct: -41.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.337
max_drawdown_pct: 0.0
chg_30m_pct: 3.337
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.291
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2867 ETHCH

Coin: [[ETHCH-e4610fdf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/76=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $40,080 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/76=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.337%, max drawdown 0.0%, 30m change 3.337%, first touch neither, hypothetical exit F6_TIME 1.291% → WIN
