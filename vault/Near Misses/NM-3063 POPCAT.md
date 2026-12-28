---
near_miss: "NM-3063"
symbol: "POPCAT"
contract: "0x3946d51023E842382E02397BDF6Cc34DAcc43fE9"
detected_at: "2026-12-21T06:55:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/76=1.13 (need >=2)"
margin_diff: -0.868
margin_diff_pct: -43.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.667
max_drawdown_pct: 0.0
chg_30m_pct: 18.462
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.238
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3063 POPCAT

Coin: [[POPCAT-39463fe9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/76=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $41,913 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/76=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.667%, max drawdown 0.0%, 30m change 18.462%, first touch TP, hypothetical exit TP 20.238% → WIN
