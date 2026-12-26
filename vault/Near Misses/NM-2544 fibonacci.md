---
near_miss: "NM-2544"
symbol: "fibonacci"
contract: "0xEA77E9d2eA684FE83876F9C9E47afFd0263dD9e3"
detected_at: "2026-12-20T00:46:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/70=1.24 (need >=2)"
margin_diff: -0.757
margin_diff_pct: -37.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.902
max_drawdown_pct: -0.676
chg_30m_pct: 3.902
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.845
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2544 fibonacci

Coin: [[fibonacci-ea77d9e3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/70=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +231% (need +50..+300), 1h +231% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $42,246 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/70=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.902%, max drawdown -0.676%, 30m change 3.902%, first touch neither, hypothetical exit F6_TIME 1.845% → WIN
