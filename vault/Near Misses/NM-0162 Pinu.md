---
near_miss: "NM-0162"
symbol: "Pinu"
contract: "0x5bAb1D745393f00343b4F9d3aFA287d4CeBE5B6a"
detected_at: "2026-12-06T01:04:08-05:00"
failed_check: "F1"
failed_detail: "5m +16.13% (need +50..+300)"
margin_diff: -33.87
margin_diff_pct: -67.74
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 106.5
max_drawdown_pct: -14.921
chg_30m_pct: 29.522
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.56
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0162 Pinu

Coin: [[Pinu-5bab5b6a]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +16.13% (need +50..+300)

## All checks
- [[Rule F1]] FAIL: 5m +16.13% (need +50..+300)
- [[Rule F2]] PASS: vol1h/liq 6.56 (need >=0.82)
- [[Rule F3]] PASS: liq $20,267 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 379/169=2.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 106.5%, max drawdown -14.921%, 30m change 29.522%, first touch SL, hypothetical exit STOP -14.56% → LOSS
