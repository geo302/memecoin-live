---
near_miss: "NM-4322"
symbol: "Yobu"
contract: "0x81D2Dc25DAEad89A7a5C17B1a6179D4F682B6D5c"
detected_at: "2026-12-24T12:40:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/71=1.10 (need >=2)"
margin_diff: -0.901
margin_diff_pct: -45.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.208
max_drawdown_pct: 0.0
chg_30m_pct: 10.208
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.026
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4322 Yobu

Coin: [[Yobu-81d26d5c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/71=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +239% (need +50..+300), 1h +239% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $43,849 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/71=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.208%, max drawdown 0.0%, 30m change 10.208%, first touch neither, hypothetical exit F6_TIME 8.026% → WIN
