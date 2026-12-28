---
near_miss: "NM-3364"
symbol: "Pilly"
contract: "0xb566A2FF93820351B0d3889EfE274Ff68bdeE014"
detected_at: "2026-12-22T02:19:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/50=1.26 (need >=2)"
margin_diff: -0.74
margin_diff_pct: -37.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 73.633
max_drawdown_pct: 0.0
chg_30m_pct: 73.633
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 50.181
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3364 Pilly

Coin: [[Pilly-b566e014]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/50=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +128% (need +50..+300), 1h +128% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $32,972 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/50=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 73.633%, max drawdown 0.0%, 30m change 73.633%, first touch TP, hypothetical exit TP 50.181% → WIN
