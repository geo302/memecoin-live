---
near_miss: "NM-0397"
symbol: "BOX"
contract: "0x011B9590E17199a91D7f78601a8A937C68ff10eC"
detected_at: "2026-12-10T17:28:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 819/438=1.87 (need >=2)"
margin_diff: -0.13
margin_diff_pct: -6.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.152
max_drawdown_pct: -23.309
chg_30m_pct: -11.693
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.62
hypothetical_outcome: "LOSS"
smart_wallet_count: 58
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0397 BOX

Coin: [[BOX-011b10ec]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 819/438=1.87 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +61.52% (need +50..+300), 1h +997% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 8.92 (need >=0.82)
- [[Rule F3]] PASS: liq $37,290 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 819/438=1.87 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 100% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 23.152%, max drawdown -23.309%, 30m change -11.693%, first touch SL, hypothetical exit STOP -17.62% → LOSS
