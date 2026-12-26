---
near_miss: "NM-0565"
symbol: "CALYPSO"
contract: "0xd84Eec3BF40E6687cC25208aC905F45DfB39747f"
detected_at: "2026-12-13T01:47:12-05:00"
failed_check: "F1"
failed_detail: "5m +412% (need +50..+300), 1h +412% (need <= +3500)"
margin_diff: 112.0
margin_diff_pct: 37.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.356
chg_30m_pct: -6.356
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.211
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0565 CALYPSO

Coin: [[CALYPSO-d84e747f]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +412% (need +50..+300), 1h +412% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +412% (need +50..+300), 1h +412% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $21,918 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/29=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.356%, 30m change -6.356%, first touch neither, hypothetical exit F6_TIME -8.211% → LOSS
