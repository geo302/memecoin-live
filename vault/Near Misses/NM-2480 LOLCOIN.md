---
near_miss: "NM-2480"
symbol: "LOLCOIN"
contract: "0x6552E70428Cd21a9c68B48989d51ca9c0a2187bb"
detected_at: "2026-12-19T21:15:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 129/92=1.40 (need >=2)"
margin_diff: -0.598
margin_diff_pct: -29.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.438
max_drawdown_pct: -2.901
chg_30m_pct: 0.438
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.551
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2480 LOLCOIN

Coin: [[LOLCOIN-655287bb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 129/92=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +1012% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.79 (need >=0.82)
- [[Rule F3]] PASS: liq $33,808 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 129/92=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.438%, max drawdown -2.901%, 30m change 0.438%, first touch neither, hypothetical exit F6_TIME -1.551% → LOSS
