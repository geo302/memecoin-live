---
near_miss: "NM-1767"
symbol: "RTM"
contract: "0x37f77D7F6891dC0E5971d3Ae62582b2C86536f8F"
detected_at: "2026-12-18T09:44:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/72=1.11 (need >=2)"
margin_diff: -0.889
margin_diff_pct: -44.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.415
chg_30m_pct: -15.415
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.035
hypothetical_outcome: "LOSS"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1767 RTM

Coin: [[RTM-37f76f8f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/72=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +231% (need +50..+300), 1h +231% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $39,486 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/72=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.415%, 30m change -15.415%, first touch SL, hypothetical exit STOP -14.035% → LOSS
