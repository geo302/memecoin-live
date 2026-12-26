---
near_miss: "NM-4023"
symbol: "BRO"
contract: "0xc237D156E2895321f90e3F1BC8462101DAf4D3Fb"
detected_at: "2026-12-23T19:45:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/42=1.38 (need >=2)"
margin_diff: -0.619
margin_diff_pct: -30.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 49.135
max_drawdown_pct: -1.246
chg_30m_pct: 49.135
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.873
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4023 BRO

Coin: [[BRO-c237d3fb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/42=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $36,474 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/42=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 49.135%, max drawdown -1.246%, 30m change 49.135%, first touch TP, hypothetical exit TP 39.873% → WIN
