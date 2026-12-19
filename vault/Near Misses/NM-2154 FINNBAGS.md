---
near_miss: "NM-2154"
symbol: "FINNBAGS"
contract: "0x830cbAa0381d6199176b0B00c335f8c0886CCdb9"
detected_at: "2026-12-19T05:07:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/54=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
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
# Near miss NM-2154 FINNBAGS

Coin: [[FINNBAGS-830ccdb9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/54=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $36,705 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/54=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
