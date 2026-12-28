---
near_miss: "NM-5117"
symbol: "Happyfeet"
contract: "0xbd757855f76ccc7092523495c0f34be79914a723"
detected_at: "2026-12-26T11:37:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/55=1.47 (need >=2)"
margin_diff: -0.527
margin_diff_pct: -26.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.551
max_drawdown_pct: 0.0
chg_30m_pct: 3.551
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.267
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5117 Happyfeet

Coin: [[Happyfeet-bd75a723]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/55=1.47 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185.1% (need +50..+300), 1h +185.1% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $38,030 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/55=1.47 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.551%, max drawdown 0.0%, 30m change 3.551%, first touch neither, hypothetical exit F6_TIME 1.267% → WIN
