---
near_miss: "NM-0469"
symbol: "CHKS"
contract: "0xB50CD0bA0421Fdbfa10aec8ed69C9Be3F0fBB722"
detected_at: "2026-12-12T11:21:17-05:00"
failed_check: "F1"
failed_detail: "5m +493% (need +50..+300), 1h +493% (need <= +3500)"
margin_diff: 193.0
margin_diff_pct: 64.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.261
chg_30m_pct: -0.261
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.236
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0469 CHKS

Coin: [[CHKS-b50cb722]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +493% (need +50..+300), 1h +493% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +493% (need +50..+300), 1h +493% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $23,302 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 67/31=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.261%, 30m change -0.261%, first touch neither, hypothetical exit F6_TIME -2.236% → LOSS
