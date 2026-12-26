---
near_miss: "NM-1744"
symbol: "KUMAMON"
contract: "0xDB9Cc5d6843C0847F4bEBd6c54cB1e0e1407A224"
detected_at: "2026-12-18T08:30:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/86=1.05 (need >=2)"
margin_diff: -0.953
margin_diff_pct: -47.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.104
max_drawdown_pct: 0.0
chg_30m_pct: 11.104
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 8.904
hypothetical_outcome: "WIN"
smart_wallet_count: 32
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1744 KUMAMON

Coin: [[KUMAMON-db9ca224]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/86=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +213% (need +50..+300), 1h +213% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $37,989 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/86=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.104%, max drawdown 0.0%, 30m change 11.104%, first touch neither, hypothetical exit TIME_30M 8.904% → WIN
