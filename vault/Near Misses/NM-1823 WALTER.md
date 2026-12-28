---
near_miss: "NM-1823"
symbol: "WALTER"
contract: "0x4C24aB95bD6d76d3162216b95D5B3Cc27b8f46B0"
detected_at: "2026-12-18T12:54:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/83=1.07 (need >=2)"
margin_diff: -0.928
margin_diff_pct: -46.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -4.365
chg_30m_pct: -4.365
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.259
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1823 WALTER

Coin: [[WALTER-4c2446b0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/83=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +250% (need +50..+300), 1h +250% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $42,127 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/83=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -4.365%, 30m change -4.365%, first touch neither, hypothetical exit F6_TIME -6.259% → LOSS
