---
near_miss: "NM-0507"
symbol: "FATCAT"
contract: "0xb230A5E697aD2Faaa67E3D9F6BDc20acDcc9412e"
detected_at: "2026-12-12T16:46:31-05:00"
failed_check: "F1"
failed_detail: "5m +500% (need +50..+300), 1h +500% (need <= +3500)"
margin_diff: 200.0
margin_diff_pct: 66.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.916
chg_30m_pct: -1.571
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.52
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0507 FATCAT

Coin: [[FATCAT-b230412e]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +500% (need +50..+300), 1h +500% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +500% (need +50..+300), 1h +500% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $23,455 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/27=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.916%, 30m change -1.571%, first touch neither, hypothetical exit F6_TIME -3.52% → LOSS
