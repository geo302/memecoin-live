---
near_miss: "NM-4165"
symbol: "GOAT"
contract: "0xf31a0F4036CE6495f02361A91E972795E9d8407E"
detected_at: "2026-12-24T03:36:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/44=1.39 (need >=2)"
margin_diff: -0.614
margin_diff_pct: -30.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.952
max_drawdown_pct: 0.0
chg_30m_pct: 30.952
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.024
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4165 GOAT

Coin: [[GOAT-f31a407e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/44=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $39,311 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/44=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.952%, max drawdown 0.0%, 30m change 30.952%, first touch TP, hypothetical exit TP 19.024% → WIN
