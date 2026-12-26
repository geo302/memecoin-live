---
near_miss: "NM-0713"
symbol: "Punch"
contract: "0x343c00467996369306f1d3100947e5c5903b6a23"
detected_at: "2026-12-14T10:50:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 899/732=1.23 (need >=2)"
margin_diff: -0.772
margin_diff_pct: -38.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.571
max_drawdown_pct: -45.837
chg_30m_pct: -45.837
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.353
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0713 Punch

Coin: [[Punch-343c6a23]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 899/732=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +72.8% (need +50..+300), 1h +369% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.20 (need >=0.82)
- [[Rule F3]] PASS: liq $100,873 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 899/732=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 11.9%, LP locked 0% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 2.571%, max drawdown -45.837%, 30m change -45.837%, first touch SL, hypothetical exit STOP -15.353% → LOSS
