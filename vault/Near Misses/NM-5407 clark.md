---
near_miss: "NM-5407"
symbol: "clark"
contract: "0x23d384876FE2020f03c796aDcD19924ae9F90626"
detected_at: "2026-12-27T11:14:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 122/84=1.45 (need >=2)"
margin_diff: -0.548
margin_diff_pct: -27.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.705
chg_30m_pct: -15.705
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.374
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5407 clark

Coin: [[clark-23d30626]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 122/84=1.45 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +295% (need +50..+300), 1h +295% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.30 (need >=0.82)
- [[Rule F3]] PASS: liq $47,854 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 122/84=1.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.705%, 30m change -15.705%, first touch SL, hypothetical exit STOP -17.374% → LOSS
