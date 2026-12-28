---
near_miss: "NM-0150"
symbol: "Blep"
contract: "0x9244b5C166eF773629a4B3e3F060d5E8ec2f34BD"
detected_at: "2026-12-05T14:03:47-05:00"
failed_check: "F1"
failed_detail: "5m +6299% (need +50..+150)"
margin_diff: 6149.0
margin_diff_pct: 4099.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.34
max_drawdown_pct: -38.779
chg_30m_pct: 26.827
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -26.741
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0150 Blep

Coin: [[Blep-924434bd]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +6299% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +6299% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $30,592 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 44/11=4.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 53.34%, max drawdown -38.779%, 30m change 26.827%, first touch SL, hypothetical exit STOP -26.741% → LOSS
