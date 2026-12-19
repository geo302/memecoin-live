---
near_miss: "NM-0705"
symbol: "FRONTIER"
contract: "0xae7505FFb8120B4aa7123A4c65CcB97938D13470"
detected_at: "2026-12-14T06:40:40-05:00"
failed_check: "F1"
failed_detail: "5m +553% (need +50..+300), 1h +553% (need <= +3500)"
margin_diff: 253.0
margin_diff_pct: 84.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.897
max_drawdown_pct: -5.724
chg_30m_pct: -5.025
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.906
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0705 FRONTIER

Coin: [[FRONTIER-ae753470]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +553% (need +50..+300), 1h +553% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +553% (need +50..+300), 1h +553% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $24,212 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 68/34=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.897%, max drawdown -5.724%, 30m change -5.025%, first touch neither, hypothetical exit F6_TIME -6.906% → LOSS
