---
near_miss: "NM-4774"
symbol: "WIB&WOB"
contract: "0xF39C5908C593e11CE8De18177329daa03cDc3Da0"
detected_at: "2026-12-25T16:23:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/54=1.31 (need >=2)"
margin_diff: -0.685
margin_diff_pct: -34.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.009
max_drawdown_pct: 0.0
chg_30m_pct: 58.009
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.329
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4774 WIBWOB

Coin: [[WIBWOB-f39c3da0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/54=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $40,688 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/54=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 58.009%, max drawdown 0.0%, 30m change 58.009%, first touch TP, hypothetical exit TP 25.329% → WIN
