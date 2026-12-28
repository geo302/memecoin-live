---
near_miss: "NM-3715"
symbol: "SOLG"
contract: "0xA5E324050Be87b8D03C0f174E225db240e6dCD92"
detected_at: "2026-12-22T23:52:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/67=1.04 (need >=2)"
margin_diff: -0.955
margin_diff_pct: -47.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.657
max_drawdown_pct: 0.0
chg_30m_pct: 16.657
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.347
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3715 SOLG

Coin: [[SOLG-a5e3cd92]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/67=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +213% (need +50..+300), 1h +213% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $40,620 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/67=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.657%, max drawdown 0.0%, 30m change 16.657%, first touch neither, hypothetical exit TIME_30M 14.347% → WIN
