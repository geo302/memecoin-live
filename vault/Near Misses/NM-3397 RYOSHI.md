---
near_miss: "NM-3397"
symbol: "RYOSHI"
contract: "0x3517E279Ab0321bedad593eE2a03A2E16C1a5282"
detected_at: "2026-12-22T04:04:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/75=1.08 (need >=2)"
margin_diff: -0.92
margin_diff_pct: -46.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.097
max_drawdown_pct: -6.068
chg_30m_pct: 3.097
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.056
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3397 RYOSHI

Coin: [[RYOSHI-35175282]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/75=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $37,452 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/75=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.097%, max drawdown -6.068%, 30m change 3.097%, first touch neither, hypothetical exit F6_TIME 1.056% → WIN
