---
near_miss: "NM-1664"
symbol: "NETWORK"
contract: "0x37Ec61D2241d1fC8B1fEBDF779b717C2c88bFA4D"
detected_at: "2026-12-18T02:40:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/68=1.16 (need >=2)"
margin_diff: -0.838
margin_diff_pct: -41.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.224
max_drawdown_pct: 0.0
chg_30m_pct: 28.224
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.685
hypothetical_outcome: "WIN"
smart_wallet_count: 18
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1664 NETWORK

Coin: [[NETWORK-37ecfa4d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/68=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $36,167 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/68=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.224%, max drawdown 0.0%, 30m change 28.224%, first touch TP, hypothetical exit TP 25.685% → WIN
