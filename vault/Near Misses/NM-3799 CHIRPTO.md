---
near_miss: "NM-3799"
symbol: "CHIRPTO"
contract: "0xC207380A8cEc9e7985B8ed7C5b7D9EeD0E51EEfB"
detected_at: "2026-12-23T05:04:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/82=1.10 (need >=2)"
margin_diff: -0.902
margin_diff_pct: -45.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.96
chg_30m_pct: -6.96
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.803
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3799 CHIRPTO

Coin: [[CHIRPTO-c207eefb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/82=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +250% (need +50..+300), 1h +250% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $42,697 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/82=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.96%, 30m change -6.96%, first touch neither, hypothetical exit F6_TIME -8.803% → LOSS
