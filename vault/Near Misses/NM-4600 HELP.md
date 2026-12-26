---
near_miss: "NM-4600"
symbol: "HELP"
contract: "0x65A9bDd0a21a6928508cFae257f9A094093D3C0d"
detected_at: "2026-12-25T04:24:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/57=1.30 (need >=2)"
margin_diff: -0.702
margin_diff_pct: -35.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.606
max_drawdown_pct: 0.0
chg_30m_pct: 41.606
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.624
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4600 HELP

Coin: [[HELP-65a93c0d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/57=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $42,864 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/57=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.606%, max drawdown 0.0%, 30m change 41.606%, first touch TP, hypothetical exit TP 23.624% → WIN
