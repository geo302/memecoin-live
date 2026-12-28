---
near_miss: "NM-1125"
symbol: "NOAH"
contract: "0x779a5382B554d3B38083b5b602Dc87752a81CffF"
detected_at: "2026-12-16T14:07:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/78=0.97 (need >=2)"
margin_diff: -1.026
margin_diff_pct: -51.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.146
max_drawdown_pct: 0.0
chg_30m_pct: 17.146
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.826
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1125 NOAH

Coin: [[NOAH-779acfff]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/78=0.97 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+300), 1h +114% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $29,527 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/78=0.97 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.146%, max drawdown 0.0%, 30m change 17.146%, first touch neither, hypothetical exit TIME_30M 14.826% → WIN
