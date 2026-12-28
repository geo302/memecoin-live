---
near_miss: "NM-0223"
symbol: "COOL"
contract: "0x179861A476585A7afD9812EdD8FD2516d60C8777"
detected_at: "2026-12-07T20:04:04-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.211
margin_diff_pct: -25.73
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.207
max_drawdown_pct: -2.746
chg_30m_pct: 0.207
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.777
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0223 COOL

Coin: [[COOL-17988777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +80.15% (need +50..+300), 1h +208% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $20,155 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 90/44=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 0.207%, max drawdown -2.746%, 30m change 0.207%, first touch neither, hypothetical exit F6_TIME -1.777% → LOSS
