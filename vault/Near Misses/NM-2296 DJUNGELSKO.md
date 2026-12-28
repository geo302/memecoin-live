---
near_miss: "NM-2296"
symbol: "DJUNGELSKO"
contract: "0x3B77bB3aAD862E03659B606066DEC9614df58713"
detected_at: "2026-12-19T11:29:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 114/77=1.48 (need >=2)"
margin_diff: -0.519
margin_diff_pct: -25.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2296 DJUNGELSKO

Coin: [[DJUNGELSKO-3b778713]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 114/77=1.48 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +855% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.45 (need >=0.82)
- [[Rule F3]] PASS: liq $31,499 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 114/77=1.48 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
