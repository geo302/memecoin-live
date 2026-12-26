---
near_miss: "NM-3328"
symbol: "GOOSE"
contract: "0xea7274E422e868701430954909b0a0bB98182335"
detected_at: "2026-12-21T23:53:20-05:00"
failed_check: "F1"
failed_detail: "5m +15.83% (need +50..+300), 1h +1384% (need <= +3500)"
margin_diff: -34.17
margin_diff_pct: -68.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 49.398
max_drawdown_pct: 0.0
chg_30m_pct: 19.143
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.015
hypothetical_outcome: "WIN"
smart_wallet_count: 44
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3328 GOOSE

Coin: [[GOOSE-ea722335]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +15.83% (need +50..+300), 1h +1384% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +15.83% (need +50..+300), 1h +1384% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $100,781 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 296/114=2.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 49.398%, max drawdown 0.0%, 30m change 19.143%, first touch TP, hypothetical exit TP 19.015% → WIN
