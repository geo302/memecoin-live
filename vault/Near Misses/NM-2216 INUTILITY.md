---
near_miss: "NM-2216"
symbol: "INUTILITY"
contract: "0xBf1ed8DAAa3c7ebd4fb153679A1FE494a5A81a09"
detected_at: "2026-12-19T08:02:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 126/77=1.64 (need >=2)"
margin_diff: -0.364
margin_diff_pct: -18.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 52.05
max_drawdown_pct: 0.0
chg_30m_pct: 52.05
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.507
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2216 INUTILITY

Coin: [[INUTILITY-bf1e1a09]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 126/77=1.64 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +669% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.11 (need >=0.82)
- [[Rule F3]] PASS: liq $28,164 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 126/77=1.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 52.05%, max drawdown 0.0%, 30m change 52.05%, first touch TP, hypothetical exit TP 34.507% → WIN
