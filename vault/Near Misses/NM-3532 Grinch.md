---
near_miss: "NM-3532"
symbol: "Grinch"
contract: "0xbF89377cd64017431a6efd345499F6f6ABB6e645"
detected_at: "2026-12-22T12:22:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/46=1.24 (need >=2)"
margin_diff: -0.761
margin_diff_pct: -38.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 60.535
max_drawdown_pct: 0.0
chg_30m_pct: 60.535
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.826
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3532 Grinch

Coin: [[Grinch-bf89e645]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/46=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +131% (need +50..+300), 1h +131% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $33,471 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/46=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 60.535%, max drawdown 0.0%, 30m change 60.535%, first touch TP, hypothetical exit TP 18.826% → WIN
