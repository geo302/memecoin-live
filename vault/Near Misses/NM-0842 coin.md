---
near_miss: "NM-0842"
symbol: "벨라"
contract: "0x059f633d49324be2853e4eE7a412be09F1A82e79"
detected_at: "2026-12-15T15:01:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/77=1.12 (need >=2)"
margin_diff: -0.883
margin_diff_pct: -44.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.278
max_drawdown_pct: 0.0
chg_30m_pct: 10.278
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.094
hypothetical_outcome: "WIN"
smart_wallet_count: 42
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0842 coin

Coin: [[coin-059f2e79]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/77=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,232 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/77=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.278%, max drawdown 0.0%, 30m change 10.278%, first touch neither, hypothetical exit F6_TIME 8.094% → WIN
