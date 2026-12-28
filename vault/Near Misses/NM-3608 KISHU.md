---
near_miss: "NM-3608"
symbol: "KISHU"
contract: "0xfab595455a7f1ccaC398c226a11df02092c07986"
detected_at: "2026-12-22T17:19:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/64=1.09 (need >=2)"
margin_diff: -0.906
margin_diff_pct: -45.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 56.57
max_drawdown_pct: 0.0
chg_30m_pct: 56.57
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 53.47
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3608 KISHU

Coin: [[KISHU-fab57986]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/64=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $39,129 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/64=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 56.57%, max drawdown 0.0%, 30m change 56.57%, first touch TP, hypothetical exit TP 53.47% → WIN
