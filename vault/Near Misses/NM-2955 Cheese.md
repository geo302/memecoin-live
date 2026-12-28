---
near_miss: "NM-2955"
symbol: "Cheese"
contract: "0xA9AC5fc3Ea2b95A1Fd4D174D38C9eda736c77D51"
detected_at: "2026-12-20T22:06:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/57=1.23 (need >=2)"
margin_diff: -0.772
margin_diff_pct: -38.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.458
max_drawdown_pct: -0.133
chg_30m_pct: 1.458
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.551
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2955 Cheese

Coin: [[Cheese-a9ac7d51]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/57=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $36,990 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/57=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.458%, max drawdown -0.133%, 30m change 1.458%, first touch neither, hypothetical exit F6_TIME -0.551% → LOSS
