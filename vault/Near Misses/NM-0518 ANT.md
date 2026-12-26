---
near_miss: "NM-0518"
symbol: "ANT"
contract: "0xb2800f79F91A9E0008aad1F633a04e4482af1047"
detected_at: "2026-12-12T18:36:51-05:00"
failed_check: "F1"
failed_detail: "5m +355% (need +50..+300), 1h +355% (need <= +3500)"
margin_diff: 55.0
margin_diff_pct: 18.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.139
max_drawdown_pct: 0.0
chg_30m_pct: 42.139
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.802
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0518 ANT

Coin: [[ANT-b2801047]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +355% (need +50..+300), 1h +355% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +355% (need +50..+300), 1h +355% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $20,252 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 50/25=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.139%, max drawdown 0.0%, 30m change 42.139%, first touch TP, hypothetical exit TP 27.802% → WIN
