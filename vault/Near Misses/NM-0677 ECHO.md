---
near_miss: "NM-0677"
symbol: "ECHO"
contract: "0xcd3b780329b14a62D0e1dbe243135F3C23481541"
detected_at: "2026-12-14T00:36:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/51=1.73 (need >=2)"
margin_diff: -0.275
margin_diff_pct: -13.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.367
max_drawdown_pct: -0.367
chg_30m_pct: -0.367
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.34
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0677 ECHO

Coin: [[ECHO-cd3b1541]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/51=1.73 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +601% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.51 (need >=0.82)
- [[Rule F3]] PASS: liq $25,363 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/51=1.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.367%, max drawdown -0.367%, 30m change -0.367%, first touch neither, hypothetical exit F6_TIME -2.34% → LOSS
