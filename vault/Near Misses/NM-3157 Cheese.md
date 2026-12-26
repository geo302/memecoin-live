---
near_miss: "NM-3157"
symbol: "Cheese"
contract: "0x2a4b60330Fd742CcADc6FE1b43BEFd5566EbEa76"
detected_at: "2026-12-21T12:59:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/53=1.13 (need >=2)"
margin_diff: -0.868
margin_diff_pct: -43.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.798
max_drawdown_pct: 0.0
chg_30m_pct: 48.798
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 45.851
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3157 Cheese

Coin: [[Cheese-2a4bea76]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/53=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $35,472 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/53=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.798%, max drawdown 0.0%, 30m change 48.798%, first touch TP, hypothetical exit TP 45.851% → WIN
