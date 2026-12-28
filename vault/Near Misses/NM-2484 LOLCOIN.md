---
near_miss: "NM-2484"
symbol: "LOLCOIN"
contract: "0x7C79abE1b0ae5EB27b8E906e4967E50421a65f66"
detected_at: "2026-12-19T21:34:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/76=1.08 (need >=2)"
margin_diff: -0.921
margin_diff_pct: -46.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.9
max_drawdown_pct: -7.102
chg_30m_pct: 18.9
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.546
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2484 LOLCOIN

Coin: [[LOLCOIN-7c795f66]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/76=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $40,335 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/76=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.9%, max drawdown -7.102%, 30m change 18.9%, first touch neither, hypothetical exit TIME_30M 16.546% → WIN
