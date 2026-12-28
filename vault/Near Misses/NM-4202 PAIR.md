---
near_miss: "NM-4202"
symbol: "PAIR"
contract: "0xc70aF860A7Ff8207e13f399d3A456f504D3283be"
detected_at: "2026-12-24T05:27:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/61=1.21 (need >=2)"
margin_diff: -0.787
margin_diff_pct: -39.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.352
max_drawdown_pct: 0.0
chg_30m_pct: 12.352
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.127
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4202 PAIR

Coin: [[PAIR-c70a83be]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/61=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $40,902 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/61=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.352%, max drawdown 0.0%, 30m change 12.352%, first touch neither, hypothetical exit TIME_30M 10.127% → WIN
