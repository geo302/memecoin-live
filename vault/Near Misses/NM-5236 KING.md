---
near_miss: "NM-5236"
symbol: "KING"
contract: "0x51626a9c0a05dbf1787Ba016a54a5fA1caB402c6"
detected_at: "2026-12-26T17:26:00-05:00"
failed_check: "F3"
failed_detail: "liq $19,601 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -399
margin_diff_pct: -1.99
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.979
max_drawdown_pct: -1.131
chg_30m_pct: -1.131
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.445
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5236 KING

Coin: [[KING-516202c6]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $19,601 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +268% (need +50..+300), 1h +268% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] FAIL: liq $19,601 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 73/29=2.52 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.979%, max drawdown -1.131%, 30m change -1.131%, first touch TP, hypothetical exit TP 25.445% → WIN
