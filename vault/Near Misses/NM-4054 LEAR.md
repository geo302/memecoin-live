---
near_miss: "NM-4054"
symbol: "LEAR"
contract: "0x81F0DE4eBAB9A953aeb52565A9673853dC6aAE43"
detected_at: "2026-12-23T21:40:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/59=1.34 (need >=2)"
margin_diff: -0.661
margin_diff_pct: -33.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.123
max_drawdown_pct: 0.0
chg_30m_pct: 16.108
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.586
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4054 LEAR

Coin: [[LEAR-81f0ae43]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/59=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +227% (need +50..+300), 1h +227% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $41,622 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/59=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.123%, max drawdown 0.0%, 30m change 16.108%, first touch TP, hypothetical exit TP 25.586% → WIN
