---
near_miss: "NM-0467"
symbol: "PUMPMAS"
contract: "0xa5e24ECA9018b4b0E9Ac472BCEf90451f56740Ce"
detected_at: "2026-12-12T11:06:31-05:00"
failed_check: "F1"
failed_detail: "5m +509% (need +50..+300), 1h +509% (need <= +3500)"
margin_diff: 209.0
margin_diff_pct: 69.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -4.428
chg_30m_pct: -4.428
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.321
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0467 PUMPMAS

Coin: [[PUMPMAS-a5e240ce]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +509% (need +50..+300), 1h +509% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +509% (need +50..+300), 1h +509% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $23,620 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 65/32=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -4.428%, 30m change -4.428%, first touch neither, hypothetical exit F6_TIME -6.321% → LOSS
