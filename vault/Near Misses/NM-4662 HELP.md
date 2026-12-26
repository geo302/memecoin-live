---
near_miss: "NM-4662"
symbol: "HELP"
contract: "0x250945F3D774bdd02EA2F6ab2CC757597cE0Ac9e"
detected_at: "2026-12-25T08:22:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/55=1.40 (need >=2)"
margin_diff: -0.6
margin_diff_pct: -30.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.547
max_drawdown_pct: -5.036
chg_30m_pct: 17.143
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.823
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4662 HELP

Coin: [[HELP-2509ac9e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/55=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $44,449 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/55=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.547%, max drawdown -5.036%, 30m change 17.143%, first touch neither, hypothetical exit TIME_30M 14.823% → WIN
