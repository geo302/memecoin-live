---
near_miss: "NM-1693"
symbol: "CatFi"
contract: "0x89ecD9Aa66E701960E59bB4d8BC950d8C1D42d30"
detected_at: "2026-12-18T04:54:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/86=1.01 (need >=2)"
margin_diff: -0.988
margin_diff_pct: -49.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -12.025
chg_30m_pct: -12.025
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.767
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1693 CatFi

Coin: [[CatFi-89ec2d30]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/86=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +199% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $37,132 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/86=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -12.025%, 30m change -12.025%, first touch SL, hypothetical exit STOP -13.767% → LOSS
