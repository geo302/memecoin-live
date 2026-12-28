---
near_miss: "NM-3257"
symbol: "Pilly"
contract: "0x23AF5aAF85F77BeD31e2747D26dA7F79883cf268"
detected_at: "2026-12-21T19:50:30-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.40 (need >=0.82)"
margin_diff: -0.423
margin_diff_pct: -51.59
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 103.354
max_drawdown_pct: -0.831
chg_30m_pct: 100.831
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.07
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3257 Pilly

Coin: [[Pilly-23aff268]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.40 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +104% (need +50..+300), 1h +130% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.40 (need >=0.82)
- [[Rule F3]] PASS: liq $30,683 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 73/30=2.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 103.354%, max drawdown -0.831%, 30m change 100.831%, first touch TP, hypothetical exit TP 24.07% → WIN
