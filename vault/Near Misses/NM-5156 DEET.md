---
near_miss: "NM-5156"
symbol: "DEET"
contract: "0xa33faCEB0F71Db15272b3304b4816A8F4E46e3bB"
detected_at: "2026-12-26T13:49:45-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.74 (need >=0.82)"
margin_diff: -0.077
margin_diff_pct: -9.39
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.781
chg_30m_pct: -15.781
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.448
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5156 DEET

Coin: [[DEET-a33fe3bb]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.74 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +296% (need +50..+300), 1h +296% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.74 (need >=0.82)
- [[Rule F3]] PASS: liq $20,591 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/21=2.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.781%, 30m change -15.781%, first touch SL, hypothetical exit STOP -17.448% → LOSS
