---
near_miss: "NM-4820"
symbol: "Scanny"
contract: "0x8ae976e73B56b8eD9e7aDFf3a7BD5c407b735B52"
detected_at: "2026-12-25T19:09:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/49=1.27 (need >=2)"
margin_diff: -0.735
margin_diff_pct: -36.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.351
max_drawdown_pct: -7.257
chg_30m_pct: 19.292
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.592
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4820 Scanny

Coin: [[Scanny-8ae95b52]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/49=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $40,215 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/49=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.351%, max drawdown -7.257%, 30m change 19.292%, first touch TP, hypothetical exit TP 36.592% → WIN
