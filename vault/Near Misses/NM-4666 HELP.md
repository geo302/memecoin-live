---
near_miss: "NM-4666"
symbol: "HELP"
contract: "0xb66354E79f05a5B32d26E29b3aa00ca783Fa220f"
detected_at: "2026-12-25T08:35:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/67=1.24 (need >=2)"
margin_diff: -0.761
margin_diff_pct: -38.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.437
max_drawdown_pct: 0.0
chg_30m_pct: 11.068
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 8.869
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4666 HELP

Coin: [[HELP-b663220f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/67=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $44,557 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/67=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.437%, max drawdown 0.0%, 30m change 11.068%, first touch neither, hypothetical exit TIME_30M 8.869% → WIN
