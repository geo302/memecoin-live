---
near_miss: "NM-2143"
symbol: "SPEED"
contract: "0x5E4de752Fbe9c68B69dF823f1bBaB3A0EE1C1c3C"
detected_at: "2026-12-19T04:40:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/61=1.11 (need >=2)"
margin_diff: -0.885
margin_diff_pct: -44.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.648
max_drawdown_pct: -14.597
chg_30m_pct: 24.648
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.288
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2143 SPEED

Coin: [[SPEED-5e4d1c3c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/61=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $38,384 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/61=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.648%, max drawdown -14.597%, 30m change 24.648%, first touch SL, hypothetical exit STOP -16.288% → LOSS
