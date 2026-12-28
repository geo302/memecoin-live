---
near_miss: "NM-4790"
symbol: "FLOOD"
contract: "0x75c9dF57BBB44DAaaD5f63D62e7AABAEc90b62F9"
detected_at: "2026-12-25T17:27:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/57=1.28 (need >=2)"
margin_diff: -0.719
margin_diff_pct: -35.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.024
chg_30m_pct: -2.024
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.964
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4790 FLOOD

Coin: [[FLOOD-75c962f9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/57=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $37,739 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/57=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.024%, 30m change -2.024%, first touch neither, hypothetical exit F6_TIME -3.964% → LOSS
