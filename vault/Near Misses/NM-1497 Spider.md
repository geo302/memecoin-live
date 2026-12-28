---
near_miss: "NM-1497"
symbol: "Spider"
contract: "0x245dAE405DBEA9Dbf3BBd869b4208bda0685AE7F"
detected_at: "2026-12-17T15:15:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/96=0.99 (need >=2)"
margin_diff: -1.01
margin_diff_pct: -50.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.717
chg_30m_pct: -9.717
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.505
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1497 Spider

Coin: [[Spider-245dae7f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/96=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +190% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $38,214 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/96=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.717%, 30m change -9.717%, first touch SL, hypothetical exit STOP -11.505% → LOSS
