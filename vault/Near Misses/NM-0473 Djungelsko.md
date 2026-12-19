---
near_miss: "NM-0473"
symbol: "Djungelsko"
contract: "0x16d538747f4836b8fc870832cce90aAa52B4709d"
detected_at: "2026-12-12T11:51:39-05:00"
failed_check: "F1"
failed_detail: "5m +527% (need +50..+300), 1h +527% (need <= +3500)"
margin_diff: 227.0
margin_diff_pct: 75.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.68
chg_30m_pct: -6.68
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.528
hypothetical_outcome: "LOSS"
smart_wallet_count: 21
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0473 Djungelsko

Coin: [[Djungelsko-16d5709d]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +527% (need +50..+300), 1h +527% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +527% (need +50..+300), 1h +527% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $23,862 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 61/29=2.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.68%, 30m change -6.68%, first touch neither, hypothetical exit F6_TIME -8.528% → LOSS
