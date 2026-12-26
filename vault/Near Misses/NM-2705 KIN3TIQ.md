---
near_miss: "NM-2705"
symbol: "KIN3TIQ"
contract: "0xC5b556356452d414Cb6B784a02454B22a09aa509"
detected_at: "2026-12-20T09:24:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/73=1.29 (need >=2)"
margin_diff: -0.712
margin_diff_pct: -35.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.049
max_drawdown_pct: -8.742
chg_30m_pct: 0.049
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.933
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2705 KIN3TIQ

Coin: [[KIN3TIQ-c5b5a509]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/73=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +255% (need +50..+300), 1h +255% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $43,647 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/73=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.049%, max drawdown -8.742%, 30m change 0.049%, first touch neither, hypothetical exit F6_TIME -1.933% → LOSS
