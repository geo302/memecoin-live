---
near_miss: "NM-1885"
symbol: "nima"
contract: "0x398c571feF7bA6670440bA70459908356407fAC9"
detected_at: "2026-12-18T15:44:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/59=1.49 (need >=2)"
margin_diff: -0.508
margin_diff_pct: -25.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.125
max_drawdown_pct: -10.069
chg_30m_pct: 0.955
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.85
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1885 nima

Coin: [[nima-398cfac9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/59=1.49 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +286% (need +50..+300), 1h +629% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.33 (need >=0.82)
- [[Rule F3]] PASS: liq $26,271 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/59=1.49 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.125%, max drawdown -10.069%, 30m change 0.955%, first touch SL, hypothetical exit STOP -11.85% → LOSS
