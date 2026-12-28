---
near_miss: "NM-4781"
symbol: "TAPP"
contract: "0x9586865f169820a8b372Da5E49d75c63DfF550a5"
detected_at: "2026-12-25T16:50:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/55=1.31 (need >=2)"
margin_diff: -0.691
margin_diff_pct: -34.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.261
max_drawdown_pct: -1.721
chg_30m_pct: -1.721
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.668
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4781 TAPP

Coin: [[TAPP-958650a5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/55=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +222% (need +50..+300), 1h +222% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $42,789 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/55=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.261%, max drawdown -1.721%, 30m change -1.721%, first touch neither, hypothetical exit F6_TIME -3.668% → LOSS
