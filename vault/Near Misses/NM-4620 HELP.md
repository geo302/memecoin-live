---
near_miss: "NM-4620"
symbol: "HELP"
contract: "0xe75016240153571cc7535FDD2178Af6A9Edf2098"
detected_at: "2026-12-25T05:49:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/57=1.19 (need >=2)"
margin_diff: -0.807
margin_diff_pct: -40.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.133
chg_30m_pct: -7.133
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.972
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4620 HELP

Coin: [[HELP-e7502098]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/57=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +246% (need +50..+300), 1h +246% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $45,252 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/57=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.133%, 30m change -7.133%, first touch neither, hypothetical exit F6_TIME -8.972% → LOSS
