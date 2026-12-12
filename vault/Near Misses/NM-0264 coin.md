---
near_miss: "NM-0264"
symbol: "你好"
contract: "0xdD3dEc00Ba692bA189Ab42d8E2DC2DB27f9A9777"
detected_at: "2026-12-08T05:44:15-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.205
margin_diff_pct: -25.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.303
max_drawdown_pct: 0.0
chg_30m_pct: 7.303
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.178
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0264 coin

Coin: [[coin-dd3d9777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +60.35% (need +50..+300), 1h +248% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $21,535 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 96/44=2.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.303%, max drawdown 0.0%, 30m change 7.303%, first touch neither, hypothetical exit F6_TIME 5.178% → WIN
