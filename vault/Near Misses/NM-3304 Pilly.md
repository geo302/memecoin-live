---
near_miss: "NM-3304"
symbol: "Pilly"
contract: "0x9e6B3ea1C3FAfF780347eF95fE47A4f9fe0CD3C5"
detected_at: "2026-12-21T22:41:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/58=1.14 (need >=2)"
margin_diff: -0.862
margin_diff_pct: -43.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.286
max_drawdown_pct: 0.0
chg_30m_pct: 21.286
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.885
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3304 Pilly

Coin: [[Pilly-9e6bd3c5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/58=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +131% (need +50..+300), 1h +131% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $34,405 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/58=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.286%, max drawdown 0.0%, 30m change 21.286%, first touch TP, hypothetical exit TP 18.885% → WIN
