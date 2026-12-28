---
near_miss: "NM-4976"
symbol: "LIBRE"
contract: "0x3B55bf2E1D277b9cf8b13Dbd07Dc5261EF9e15B0"
detected_at: "2026-12-26T02:52:08-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.40 (need >=0.82)"
margin_diff: -0.425
margin_diff_pct: -51.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 116.326
max_drawdown_pct: 0.0
chg_30m_pct: 115.25
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.332
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4976 LIBRE

Coin: [[LIBRE-3b5515b0]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.40 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +137% (need +50..+300), 1h +137% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.40 (need >=0.82)
- [[Rule F3]] PASS: liq $32,593 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 33/3=11.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 116.326%, max drawdown 0.0%, 30m change 115.25%, first touch TP, hypothetical exit TP 25.332% → WIN
