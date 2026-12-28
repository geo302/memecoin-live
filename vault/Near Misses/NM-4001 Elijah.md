---
near_miss: "NM-4001"
symbol: "Elijah"
contract: "0x357E920F82e8444A186Da283f4ada564453e6b34"
detected_at: "2026-12-23T18:00:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/55=1.16 (need >=2)"
margin_diff: -0.836
margin_diff_pct: -41.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.409
max_drawdown_pct: 0.0
chg_30m_pct: 5.049
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 2.969
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4001 Elijah

Coin: [[Elijah-357e6b34]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/55=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $38,510 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/55=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.409%, max drawdown 0.0%, 30m change 5.049%, first touch neither, hypothetical exit TIME_30M 2.969% → WIN
