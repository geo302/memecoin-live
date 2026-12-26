---
near_miss: "NM-1075"
symbol: "BROK"
contract: "0x81A8c5b69F111a6f35ed8adEeAc263cD5868dC79"
detected_at: "2026-12-16T10:02:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/83=1.07 (need >=2)"
margin_diff: -0.928
margin_diff_pct: -46.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.987
chg_30m_pct: -3.987
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.888
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1075 BROK

Coin: [[BROK-81a8dc79]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/83=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +199% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $34,751 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/83=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.987%, 30m change -3.987%, first touch neither, hypothetical exit F6_TIME -5.888% → LOSS
