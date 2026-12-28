---
near_miss: "NM-3709"
symbol: "DOUGH"
contract: "0x7107b0962139aCC33CBDC01d9b72F94246Dcf34d"
detected_at: "2026-12-22T23:23:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/56=1.23 (need >=2)"
margin_diff: -0.768
margin_diff_pct: -38.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.065
max_drawdown_pct: 0.0
chg_30m_pct: 2.284
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.258
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3709 DOUGH

Coin: [[DOUGH-7107f34d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/56=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $38,998 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/56=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.065%, max drawdown 0.0%, 30m change 2.284%, first touch neither, hypothetical exit F6_TIME 0.258% → WIN
