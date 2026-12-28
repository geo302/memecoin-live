---
near_miss: "NM-1020"
symbol: "Achi"
contract: "0x1818264b0044aA03d708701A686cDa683c379EA5"
detected_at: "2026-12-16T05:04:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/77=1.23 (need >=2)"
margin_diff: -0.766
margin_diff_pct: -38.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.892
max_drawdown_pct: 0.0
chg_30m_pct: 11.892
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.677
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1020 Achi

Coin: [[Achi-18189ea5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/77=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $35,391 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/77=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.892%, max drawdown 0.0%, 30m change 11.892%, first touch neither, hypothetical exit TIME_30M 9.677% → WIN
