---
near_miss: "NM-3435"
symbol: "솔라나"
contract: "0xF951d6dbF0252773333C9817D0cA2F530823Fa52"
detected_at: "2026-12-22T05:57:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/64=1.11 (need >=2)"
margin_diff: -0.891
margin_diff_pct: -44.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.393
max_drawdown_pct: 0.0
chg_30m_pct: 6.393
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.286
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3435 coin

Coin: [[coin-f951fa52]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/64=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $36,895 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/64=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.393%, max drawdown 0.0%, 30m change 6.393%, first touch neither, hypothetical exit F6_TIME 4.286% → WIN
