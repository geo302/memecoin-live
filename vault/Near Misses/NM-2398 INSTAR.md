---
near_miss: "NM-2398"
symbol: "INSTAR"
contract: "0x3ecec796Eb838536e8333A4e4670c5d11e7BE3Ee"
detected_at: "2026-12-19T17:00:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/72=1.24 (need >=2)"
margin_diff: -0.764
margin_diff_pct: -38.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.259
max_drawdown_pct: -2.262
chg_30m_pct: 7.259
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.135
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2398 INSTAR

Coin: [[INSTAR-3ecee3ee]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/72=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +224% (need +50..+300), 1h +224% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $42,246 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/72=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.259%, max drawdown -2.262%, 30m change 7.259%, first touch neither, hypothetical exit F6_TIME 5.135% → WIN
