---
near_miss: "NM-3434"
symbol: "솔라나"
contract: "0xb7daB0b415b8Eaed92f028a698fee781f5b5Be00"
detected_at: "2026-12-22T05:54:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/78=1.19 (need >=2)"
margin_diff: -0.808
margin_diff_pct: -40.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.4
max_drawdown_pct: -1.543
chg_30m_pct: 10.4
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.214
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3434 coin

Coin: [[coin-b7dabe00]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/78=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +215% (need +50..+300), 1h +215% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $39,433 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/78=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.4%, max drawdown -1.543%, 30m change 10.4%, first touch neither, hypothetical exit F6_TIME 8.214% → WIN
