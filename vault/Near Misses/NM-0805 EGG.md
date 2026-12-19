---
near_miss: "NM-0805"
symbol: "EGG"
contract: "0x43647a7641fe837398f70E2172C2E604a0d82d67"
detected_at: "2026-12-15T11:47:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/75=1.17 (need >=2)"
margin_diff: -0.827
margin_diff_pct: -41.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.044
max_drawdown_pct: 0.0
chg_30m_pct: 12.044
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.825
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0805 EGG

Coin: [[EGG-43642d67]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/75=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $34,772 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/75=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.044%, max drawdown 0.0%, 30m change 12.044%, first touch neither, hypothetical exit TIME_30M 9.825% → WIN
