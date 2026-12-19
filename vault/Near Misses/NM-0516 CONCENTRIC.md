---
near_miss: "NM-0516"
symbol: "CONCENTRIC"
contract: "0x168010135520617Fc91b7C5B3ead43AE5ABab5a8"
detected_at: "2026-12-12T18:16:49-05:00"
failed_check: "F1"
failed_detail: "5m +540% (need +50..+300), 1h +540% (need <= +3500)"
margin_diff: 240.0
margin_diff_pct: 80.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.272
chg_30m_pct: -3.272
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.188
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0516 CONCENTRIC

Coin: [[CONCENTRIC-1680b5a8]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +540% (need +50..+300), 1h +540% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +540% (need +50..+300), 1h +540% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $23,928 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 62/31=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.272%, 30m change -3.272%, first touch neither, hypothetical exit F6_TIME -5.188% → LOSS
