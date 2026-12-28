---
near_miss: "NM-1554"
symbol: "Worgl"
contract: "0x01ac0ac1d5e33bc23f7F23D08AC245965967acBD"
detected_at: "2026-12-17T18:34:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/85=1.01 (need >=2)"
margin_diff: -0.988
margin_diff_pct: -49.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.862
max_drawdown_pct: 0.0
chg_30m_pct: 12.862
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.627
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1554 Worgl

Coin: [[Worgl-01acacbd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/85=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $38,790 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/85=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.862%, max drawdown 0.0%, 30m change 12.862%, first touch neither, hypothetical exit TIME_30M 10.627% → WIN
