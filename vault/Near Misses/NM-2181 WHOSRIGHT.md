---
near_miss: "NM-2181"
symbol: "WHOSRIGHT"
contract: "0xaB5B5FbF4beB84d63a9619aDBc8B85740799D5B2"
detected_at: "2026-12-19T06:20:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/71=1.24 (need >=2)"
margin_diff: -0.761
margin_diff_pct: -38.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.561
max_drawdown_pct: -4.668
chg_30m_pct: 9.561
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.392
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2181 WHOSRIGHT

Coin: [[WHOSRIGHT-ab5bd5b2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/71=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $40,941 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/71=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.561%, max drawdown -4.668%, 30m change 9.561%, first touch neither, hypothetical exit F6_TIME 7.392% → WIN
