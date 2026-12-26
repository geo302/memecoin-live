---
near_miss: "NM-4321"
symbol: "Jesus"
contract: "0xe8e0ab37ACE6759aF5Aa4870B225FA6BC10328B8"
detected_at: "2026-12-24T12:29:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/49=1.31 (need >=2)"
margin_diff: -0.694
margin_diff_pct: -34.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 55.379
max_drawdown_pct: 0.0
chg_30m_pct: 55.379
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.215
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4321 Jesus

Coin: [[Jesus-e8e028b8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/49=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +133% (need +50..+300), 1h +133% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $36,301 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/49=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 55.379%, max drawdown 0.0%, 30m change 55.379%, first touch TP, hypothetical exit TP 23.215% → WIN
