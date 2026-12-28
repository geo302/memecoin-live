---
near_miss: "NM-1857"
symbol: "WALTER"
contract: "0xfc3274d36daE83007F8947BDcfD7DEc5765E89F9"
detected_at: "2026-12-18T14:36:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/55=1.65 (need >=2)"
margin_diff: -0.345
margin_diff_pct: -17.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.953
chg_30m_pct: -7.953
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.775
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1857 WALTER

Coin: [[WALTER-fc3289f9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/55=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +145% (need +50..+300), 1h +648% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.35 (need >=0.82)
- [[Rule F3]] PASS: liq $26,661 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/55=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.953%, 30m change -7.953%, first touch neither, hypothetical exit F6_TIME -9.775% → LOSS
