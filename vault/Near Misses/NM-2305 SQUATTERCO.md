---
near_miss: "NM-2305"
symbol: "SQUATTERCO"
contract: "0xea341681802014e9a45ab278e431c3f4c2e7fdb5"
detected_at: "2026-12-19T11:52:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 48/39=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.05
max_drawdown_pct: 0.0
chg_30m_pct: 16.025
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.728
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2305 SQUATTERCO

Coin: [[SQUATTERCO-ea34fdb5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 48/39=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149.61% (need +50..+300), 1h +149.61% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $26,709 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 48/39=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.05%, max drawdown 0.0%, 30m change 16.025%, first touch neither, hypothetical exit TIME_30M 13.728% → WIN
