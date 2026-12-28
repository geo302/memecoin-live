---
near_miss: "NM-0498"
symbol: "MONTY"
contract: "0x109B19D8edb2Fe90E36509C8cc58BE453296b04b"
detected_at: "2026-12-12T15:25:53-05:00"
failed_check: "F1"
failed_detail: "5m +529% (need +50..+300), 1h +529% (need <= +3500)"
margin_diff: 229.0
margin_diff_pct: 76.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.957
max_drawdown_pct: -18.579
chg_30m_pct: 1.957
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.191
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0498 MONTY

Coin: [[MONTY-109bb04b]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +529% (need +50..+300), 1h +529% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +529% (need +50..+300), 1h +529% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $23,851 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/29=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.957%, max drawdown -18.579%, 30m change 1.957%, first touch SL, hypothetical exit STOP -20.191% → LOSS
