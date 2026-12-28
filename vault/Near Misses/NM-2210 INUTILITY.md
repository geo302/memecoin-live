---
near_miss: "NM-2210"
symbol: "INUTILITY"
contract: "0xfd6c8cF6359cc7cdd2B423f2025fF996C65C7FA4"
detected_at: "2026-12-19T07:45:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 124/78=1.59 (need >=2)"
margin_diff: -0.41
margin_diff_pct: -20.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.91
max_drawdown_pct: 0.0
chg_30m_pct: 18.91
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.556
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2210 INUTILITY

Coin: [[INUTILITY-fd6c7fa4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 124/78=1.59 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +118% (need +50..+300), 1h +847% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.73 (need >=0.82)
- [[Rule F3]] PASS: liq $31,207 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 124/78=1.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.91 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.91%, max drawdown 0.0%, 30m change 18.91%, first touch neither, hypothetical exit TIME_30M 16.556% → WIN
