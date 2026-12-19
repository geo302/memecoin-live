---
near_miss: "NM-0160"
symbol: "ZKNOX"
contract: "0xF09A4B5e6ffa075E7f2Ab366268ef0b1828d0C1e"
detected_at: "2026-12-05T23:46:38-05:00"
failed_check: "F3"
failed_detail: "liq $24,390 (need >=$30,000; filter (c) >=$20,000 ok)"
margin_diff: -5610
margin_diff_pct: -18.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 330.905
max_drawdown_pct: -98.829
chg_30m_pct: -98.829
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.791
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0160 ZKNOX

Coin: [[ZKNOX-f09a0c1e]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $24,390 (need >=$30,000; filter (c) >=$20,000 ok)

## All checks
- [[Rule F1]] PASS: 5m +63.44% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 4.29 (need >=0.82)
- [[Rule F3]] FAIL: liq $24,390 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 203/96=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 330.905%, max drawdown -98.829%, 30m change -98.829%, first touch SL, hypothetical exit STOP -22.791% → LOSS
