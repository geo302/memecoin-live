---
near_miss: "NM-4471"
symbol: "COINCHAIN"
contract: "0x3e395877B2ea7CC91D8E6d3a6BeC3de91d8d7FAA"
detected_at: "2026-12-24T20:53:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/44=1.32 (need >=2)"
margin_diff: -0.682
margin_diff_pct: -34.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.119
max_drawdown_pct: 0.0
chg_30m_pct: 47.119
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.436
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4471 COINCHAIN

Coin: [[COINCHAIN-3e397faa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/44=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $39,717 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/44=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 47.119%, max drawdown 0.0%, 30m change 47.119%, first touch TP, hypothetical exit TP 22.436% → WIN
