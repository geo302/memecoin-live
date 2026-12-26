---
near_miss: "NM-1778"
symbol: "KAISIN"
contract: "0xfD0ce101EDb5765DC86a09c654395413102955ED"
detected_at: "2026-12-18T10:23:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/54=1.19 (need >=2)"
margin_diff: -0.815
margin_diff_pct: -40.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.786
max_drawdown_pct: 0.0
chg_30m_pct: 43.786
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.471
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1778 KAISIN

Coin: [[KAISIN-fd0c55ed]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/54=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $35,030 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/54=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.786%, max drawdown 0.0%, 30m change 43.786%, first touch TP, hypothetical exit TP 20.471% → WIN
