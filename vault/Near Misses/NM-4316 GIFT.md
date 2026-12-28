---
near_miss: "NM-4316"
symbol: "GIFT"
contract: "0xBb04ef7Cfc42d3b0a93EBD94aA60C983d363c959"
detected_at: "2026-12-24T12:09:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/44=1.36 (need >=2)"
margin_diff: -0.636
margin_diff_pct: -31.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.076
max_drawdown_pct: -13.126
chg_30m_pct: 10.076
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.847
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4316 GIFT

Coin: [[GIFT-bb04c959]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/44=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $41,807 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/44=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.076%, max drawdown -13.126%, 30m change 10.076%, first touch SL, hypothetical exit STOP -14.847% → LOSS
