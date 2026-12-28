---
near_miss: "NM-2869"
symbol: "ETHCH"
contract: "0xcb4519C3526bfC62eC4fB8c64301d80df2099f00"
detected_at: "2026-12-20T16:50:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/69=1.10 (need >=2)"
margin_diff: -0.899
margin_diff_pct: -44.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.462
max_drawdown_pct: 0.0
chg_30m_pct: 23.462
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.017
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2869 ETHCH

Coin: [[ETHCH-cb459f00]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/69=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +125% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $34,685 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/69=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.462%, max drawdown 0.0%, 30m change 23.462%, first touch TP, hypothetical exit TP 21.017% → WIN
