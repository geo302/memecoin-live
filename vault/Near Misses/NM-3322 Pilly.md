---
near_miss: "NM-3322"
symbol: "Pilly"
contract: "0xAf2Efa3Ed659A950Cd6dE436550425D636d6B2e8"
detected_at: "2026-12-21T23:33:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/58=1.16 (need >=2)"
margin_diff: -0.845
margin_diff_pct: -42.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.251
max_drawdown_pct: 0.0
chg_30m_pct: 8.766
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.791
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3322 Pilly

Coin: [[Pilly-af2eb2e8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/58=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $35,139 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/58=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.251%, max drawdown 0.0%, 30m change 8.766%, first touch TP, hypothetical exit TP 21.791% → WIN
