---
near_miss: "NM-0156"
symbol: "ANTc"
contract: "0xaAba783cd34E3C970Ca1Fd054C34566A29835F50"
detected_at: "2026-12-05T16:39:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 565/482=1.17 (need >=2)"
margin_diff: -0.828
margin_diff_pct: -41.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 61.974
max_drawdown_pct: -20.928
chg_30m_pct: 43.312
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.494
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0156 ANTc

Coin: [[ANTc-aaba5f50]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 565/482=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.02% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 8.45 (need >=0.82)
- [[Rule F3]] PASS: liq $30,186 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 565/482=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 100% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 61.974%, max drawdown -20.928%, 30m change 43.312%, first touch SL, hypothetical exit STOP -22.494% → LOSS
