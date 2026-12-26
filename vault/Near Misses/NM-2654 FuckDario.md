---
near_miss: "NM-2654"
symbol: "FuckDario"
contract: "0xc74C3364961e9041fd84945D926dD4d70321485f"
detected_at: "2026-12-20T06:34:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 127/92=1.38 (need >=2)"
margin_diff: -0.62
margin_diff_pct: -31.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.059
max_drawdown_pct: 0.0
chg_30m_pct: 12.059
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.84
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2654 FuckDario

Coin: [[FuckDario-c74c485f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 127/92=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +939% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.03 (need >=0.82)
- [[Rule F3]] PASS: liq $32,509 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 127/92=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.059%, max drawdown 0.0%, 30m change 12.059%, first touch neither, hypothetical exit TIME_30M 9.84% → WIN
