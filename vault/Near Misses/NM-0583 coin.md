---
near_miss: "NM-0583"
symbol: "きなこ"
contract: "0xfe1A43925BAa7d32538B636dbc553a666f0214D8"
detected_at: "2026-12-13T04:56:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/44=1.82 (need >=2)"
margin_diff: -0.182
margin_diff_pct: -9.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -11.941
chg_30m_pct: -0.285
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.685
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0583 coin

Coin: [[coin-fe1a14d8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/44=1.82 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +112% (need +50..+300), 1h +570% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.49 (need >=0.82)
- [[Rule F3]] PASS: liq $25,027 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/44=1.82 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -11.941%, 30m change -0.285%, first touch SL, hypothetical exit STOP -13.685% → LOSS
