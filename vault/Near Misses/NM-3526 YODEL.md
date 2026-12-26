---
near_miss: "NM-3526"
symbol: "YODEL"
contract: "0x002d7ac5698bDe9B1CF5bE63128F7029850FcCcc"
detected_at: "2026-12-22T11:57:42-05:00"
failed_check: "F3"
failed_detail: "liq $16,606 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3394
margin_diff_pct: -16.97
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 55.063
max_drawdown_pct: -73.81
chg_30m_pct: -73.447
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 51.992
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-3526 YODEL

Coin: [[YODEL-002dcccc]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,606 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +137% (need +50..+300), 1h +539% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,606 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 136/56=2.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 55.063%, max drawdown -73.81%, 30m change -73.447%, first touch TP, hypothetical exit TP 51.992% → WIN
