---
near_miss: "NM-3661"
symbol: "Sophistica"
contract: "0x5C7d7c7d370e9202bEa2F8B712519797Ed845682"
detected_at: "2026-12-22T20:46:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/69=1.16 (need >=2)"
margin_diff: -0.841
margin_diff_pct: -42.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.962
max_drawdown_pct: 0.0
chg_30m_pct: 10.259
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.31
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3661 Sophistica

Coin: [[Sophistica-5c7d5682]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/69=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $39,428 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/69=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.962%, max drawdown 0.0%, 30m change 10.259%, first touch TP, hypothetical exit TP 31.31% → WIN
