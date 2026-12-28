---
near_miss: "NM-2392"
symbol: "goldcoin"
contract: "0xa8D9043c8AdcB3C82158555d93Cf4B06c14dA0cd"
detected_at: "2026-12-19T16:44:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 117/82=1.43 (need >=2)"
margin_diff: -0.573
margin_diff_pct: -28.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.041
max_drawdown_pct: -6.509
chg_30m_pct: -6.509
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.36
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2392 goldcoin

Coin: [[goldcoin-a8d9a0cd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 117/82=1.43 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +1003% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.70 (need >=0.82)
- [[Rule F3]] PASS: liq $33,669 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 117/82=1.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.041%, max drawdown -6.509%, 30m change -6.509%, first touch neither, hypothetical exit F6_TIME -8.36% → LOSS
