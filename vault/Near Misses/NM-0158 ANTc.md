---
near_miss: "NM-0158"
symbol: "ANTc"
contract: "0xaAba783cd34E3C970Ca1Fd054C34566A29835F50"
detected_at: "2026-12-05T20:04:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 642/459=1.40 (need >=2)"
margin_diff: -0.601
margin_diff_pct: -30.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.449
max_drawdown_pct: -2.228
chg_30m_pct: 38.902
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.57
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0158 ANTc

Coin: [[ANTc-aaba5f50]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 642/459=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +54.78% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 4.17 (need >=0.82)
- [[Rule F3]] PASS: liq $80,627 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 642/459=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 6.4%, LP locked 100% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 48.449%, max drawdown -2.228%, 30m change 38.902%, first touch TP, hypothetical exit TP 21.57% → WIN
