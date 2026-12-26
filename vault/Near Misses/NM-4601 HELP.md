---
near_miss: "NM-4601"
symbol: "HELP"
contract: "0x040c5A20C5f7A7353E6EAC76ECf596DEc3Bc25A2"
detected_at: "2026-12-25T04:27:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/45=1.29 (need >=2)"
margin_diff: -0.711
margin_diff_pct: -35.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.864
max_drawdown_pct: 0.0
chg_30m_pct: 0.864
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.133
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4601 HELP

Coin: [[HELP-040c25a2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/45=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $36,498 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/45=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.864%, max drawdown 0.0%, 30m change 0.864%, first touch neither, hypothetical exit F6_TIME -1.133% → LOSS
