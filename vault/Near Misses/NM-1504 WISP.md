---
near_miss: "NM-1504"
symbol: "WISP"
contract: "0x43CCB733F9Fa3C6508f6d9E9289E0699ca4a587d"
detected_at: "2026-12-17T15:44:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/52=1.73 (need >=2)"
margin_diff: -0.269
margin_diff_pct: -13.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.453
max_drawdown_pct: 0.0
chg_30m_pct: 1.453
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.556
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1504 WISP

Coin: [[WISP-43cc587d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/52=1.73 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +599% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.58 (need >=0.82)
- [[Rule F3]] PASS: liq $25,642 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/52=1.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.453%, max drawdown 0.0%, 30m change 1.453%, first touch neither, hypothetical exit F6_TIME -0.556% → LOSS
