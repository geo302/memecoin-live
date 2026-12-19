---
near_miss: "NM-1608"
symbol: "SUMI"
contract: "0x50faFb1bd778C9DDF329A7CfA8a3ea10faDb805D"
detected_at: "2026-12-17T22:14:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/62=1.19 (need >=2)"
margin_diff: -0.806
margin_diff_pct: -40.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -16.12
chg_30m_pct: -16.12
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.781
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1608 SUMI

Coin: [[SUMI-50fa805d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/62=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +243% (need +50..+300), 1h +243% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $39,550 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/62=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -16.12%, 30m change -16.12%, first touch SL, hypothetical exit STOP -17.781% → LOSS
