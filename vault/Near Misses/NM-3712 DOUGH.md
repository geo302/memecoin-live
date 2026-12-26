---
near_miss: "NM-3712"
symbol: "DOUGH"
contract: "0xCeaf7E896F81FD0dD2b50FFf3335e289297BB1Bc"
detected_at: "2026-12-22T23:34:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/70=1.33 (need >=2)"
margin_diff: -0.671
margin_diff_pct: -33.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.09
max_drawdown_pct: -1.468
chg_30m_pct: 19.09
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.732
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3712 DOUGH

Coin: [[DOUGH-ceafb1bc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/70=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +269% (need +50..+300), 1h +269% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $44,004 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/70=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.09%, max drawdown -1.468%, 30m change 19.09%, first touch neither, hypothetical exit TIME_30M 16.732% → WIN
