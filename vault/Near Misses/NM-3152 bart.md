---
near_miss: "NM-3152"
symbol: "bart"
contract: "0xCAcBEDe897db63F72015873bdc667Bba99352E36"
detected_at: "2026-12-21T12:40:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/59=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.203
max_drawdown_pct: -6.304
chg_30m_pct: -6.304
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.159
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3152 bart

Coin: [[bart-cacb2e36]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/59=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $39,432 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/59=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.203%, max drawdown -6.304%, 30m change -6.304%, first touch neither, hypothetical exit F6_TIME -8.159% → LOSS
