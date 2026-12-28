---
near_miss: "NM-4348"
symbol: "bankrupt"
contract: "0xcD37550E241fF814Ce27940248892304CFd75413"
detected_at: "2026-12-24T14:03:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/62=1.26 (need >=2)"
margin_diff: -0.742
margin_diff_pct: -37.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.478
max_drawdown_pct: 0.0
chg_30m_pct: 42.478
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.657
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4348 bankrupt

Coin: [[bankrupt-cd375413]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/62=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $40,962 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/62=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.478%, max drawdown 0.0%, 30m change 42.478%, first touch TP, hypothetical exit TP 39.657% → WIN
