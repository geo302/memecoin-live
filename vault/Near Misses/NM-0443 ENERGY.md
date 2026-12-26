---
near_miss: "NM-0443"
symbol: "ENERGY"
contract: "0xd5A0Ee46b47F845f6D8110a5c93F0f1292B8dB07"
detected_at: "2026-12-11T22:33:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 446/306=1.46 (need >=2)"
margin_diff: -0.542
margin_diff_pct: -27.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 132.167
max_drawdown_pct: -21.348
chg_30m_pct: 97.359
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.905
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0443 ENERGY

Coin: [[ENERGY-d5a0db07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 446/306=1.46 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +61.26% (need +50..+300), 1h +1219% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 6.29 (need >=0.82)
- [[Rule F3]] PASS: liq $27,569 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 446/306=1.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 132.167%, max drawdown -21.348%, 30m change 97.359%, first touch SL, hypothetical exit STOP -22.905% → LOSS
