---
near_miss: "NM-2241"
symbol: "INUTILITY"
contract: "0x6eA9298f55A7ed9a8bC0Dba2A9dD4f2a10456c69"
detected_at: "2026-12-19T09:06:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 120/74=1.62 (need >=2)"
margin_diff: -0.378
margin_diff_pct: -18.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.619
max_drawdown_pct: 0.0
chg_30m_pct: 21.029
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.012
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2241 INUTILITY

Coin: [[INUTILITY-6ea96c69]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 120/74=1.62 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +131% (need +50..+300), 1h +702% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.08 (need >=0.82)
- [[Rule F3]] PASS: liq $28,901 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 120/74=1.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.619%, max drawdown 0.0%, 30m change 21.029%, first touch TP, hypothetical exit TP 29.012% → WIN
