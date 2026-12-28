---
near_miss: "NM-2936"
symbol: "DAUGHTER"
contract: "0xAB7c03faa5d55166Fcd2B410D291cF412Ff0080C"
detected_at: "2026-12-20T21:00:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/57=1.16 (need >=2)"
margin_diff: -0.842
margin_diff_pct: -42.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.745
max_drawdown_pct: -0.694
chg_30m_pct: 30.745
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.156
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2936 DAUGHTER

Coin: [[DAUGHTER-ab7c080c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/57=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $38,054 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/57=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.745%, max drawdown -0.694%, 30m change 30.745%, first touch TP, hypothetical exit TP 28.156% → WIN
