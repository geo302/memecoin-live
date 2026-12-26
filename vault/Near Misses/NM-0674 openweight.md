---
near_miss: "NM-0674"
symbol: "openweight"
contract: "0x02437fC2efA04A129ea2f3b48fc20D0863A00e7c"
detected_at: "2026-12-14T00:15:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/46=1.80 (need >=2)"
margin_diff: -0.196
margin_diff_pct: -9.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.087
max_drawdown_pct: -3.996
chg_30m_pct: -3.996
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.897
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0674 openweight

Coin: [[openweight-02430e7c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/46=1.80 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +290% (need +50..+300), 1h +608% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.50 (need >=0.82)
- [[Rule F3]] PASS: liq $25,561 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/46=1.80 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.087%, max drawdown -3.996%, 30m change -3.996%, first touch neither, hypothetical exit F6_TIME -5.897% → LOSS
