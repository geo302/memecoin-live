---
near_miss: "NM-4176"
symbol: "GOAT"
contract: "0x9d92d031221CdaF489F1296EAcdfF8E586E659e7"
detected_at: "2026-12-24T04:03:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/55=1.35 (need >=2)"
margin_diff: -0.655
margin_diff_pct: -32.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.853
max_drawdown_pct: 0.0
chg_30m_pct: 20.263
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.301
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4176 GOAT

Coin: [[GOAT-9d9259e7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/55=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +236% (need +50..+300), 1h +236% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $43,226 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/55=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.853%, max drawdown 0.0%, 30m change 20.263%, first touch TP, hypothetical exit TP 26.301% → WIN
