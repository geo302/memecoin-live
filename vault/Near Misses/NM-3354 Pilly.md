---
near_miss: "NM-3354"
symbol: "Pilly"
contract: "0x7288da05e7567b51bBFB87353f4b9990188a7214"
detected_at: "2026-12-22T01:39:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/52=1.33 (need >=2)"
margin_diff: -0.673
margin_diff_pct: -33.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.207
max_drawdown_pct: 0.0
chg_30m_pct: 47.207
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.709
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3354 Pilly

Coin: [[Pilly-72887214]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/52=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +190% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $37,362 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/52=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 47.207%, max drawdown 0.0%, 30m change 47.207%, first touch TP, hypothetical exit TP 29.709% → WIN
