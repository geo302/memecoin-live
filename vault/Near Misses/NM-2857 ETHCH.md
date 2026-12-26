---
near_miss: "NM-2857"
symbol: "ETHCH"
contract: "0x8Fe789742E9667b7E5FA64B524ab8D26b54BD15b"
detected_at: "2026-12-20T16:14:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/72=1.07 (need >=2)"
margin_diff: -0.931
margin_diff_pct: -46.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.935
max_drawdown_pct: 0.0
chg_30m_pct: 24.935
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.461
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2857 ETHCH

Coin: [[ETHCH-8fe7d15b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/72=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $37,926 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/72=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.935%, max drawdown 0.0%, 30m change 24.935%, first touch TP, hypothetical exit TP 22.461% → WIN
