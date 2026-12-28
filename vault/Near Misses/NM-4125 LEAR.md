---
near_miss: "NM-4125"
symbol: "LEAR"
contract: "0x65d27E44c5FE2C981a84314a19548CB7c394a49b"
detected_at: "2026-12-24T01:31:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/53=1.21 (need >=2)"
margin_diff: -0.792
margin_diff_pct: -39.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.984
max_drawdown_pct: 0.0
chg_30m_pct: 34.391
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.094
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4125 LEAR

Coin: [[LEAR-65d2a49b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/53=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $37,916 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/53=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 45.984%, max drawdown 0.0%, 30m change 34.391%, first touch TP, hypothetical exit TP 43.094% → WIN
