---
near_miss: "NM-3290"
symbol: "Pickles"
contract: "0xAf804c67c1809deB5866772838672c99b47f0701"
detected_at: "2026-12-21T21:55:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 1739/1270=1.37 (need >=2)"
margin_diff: -0.631
margin_diff_pct: -31.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -38.006
chg_30m_pct: -24.174
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.062
hypothetical_outcome: "LOSS"
smart_wallet_count: 35
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3290 Pickles

Coin: [[Pickles-af800701]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 1739/1270=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.51% (need +50..+300), 1h +622% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 7.56 (need >=0.82)
- [[Rule F3]] PASS: liq $33,099 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 1739/1270=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -38.006%, 30m change -24.174%, first touch SL, hypothetical exit STOP -14.062% → LOSS
