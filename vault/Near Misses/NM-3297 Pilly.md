---
near_miss: "NM-3297"
symbol: "Pilly"
contract: "0x13a91469d872b271cba9C385A2ed7a0e54A138DE"
detected_at: "2026-12-21T22:15:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/56=1.23 (need >=2)"
margin_diff: -0.768
margin_diff_pct: -38.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.943
max_drawdown_pct: -3.579
chg_30m_pct: 7.02
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.901
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3297 Pilly

Coin: [[Pilly-13a938de]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/56=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $36,372 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/56=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.943%, max drawdown -3.579%, 30m change 7.02%, first touch neither, hypothetical exit F6_TIME 4.901% → WIN
