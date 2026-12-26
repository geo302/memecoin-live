---
near_miss: "NM-2304"
symbol: "SQUATTERCO"
contract: "0x47f7cb350b9eabaed3ed942483520d74102fed65"
detected_at: "2026-12-19T11:49:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 52/44=1.18 (need >=2)"
margin_diff: -0.818
margin_diff_pct: -40.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2304 SQUATTERCO

Coin: [[SQUATTERCO-47f7ed65]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 52/44=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132.48% (need +50..+300), 1h +132.48% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $25,562 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 52/44=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit TIME_30M -1.98% → LOSS
