---
near_miss: "NM-1304"
symbol: "EPIK"
contract: "0xBD4fbe5dCD80e653ce127E11A2EB8c7DBD2CCc04"
detected_at: "2026-12-17T03:50:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/77=1.08 (need >=2)"
margin_diff: -0.922
margin_diff_pct: -46.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.714
max_drawdown_pct: 0.0
chg_30m_pct: 0.714
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.281
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1304 EPIK

Coin: [[EPIK-bd4fcc04]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/77=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $36,130 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/77=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.714%, max drawdown 0.0%, 30m change 0.714%, first touch neither, hypothetical exit F6_TIME -1.281% → LOSS
