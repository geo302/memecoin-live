---
near_miss: "NM-4689"
symbol: "REPL"
contract: "0x933D650F0d71911BEa025491676D83DEa8Bb4319"
detected_at: "2026-12-25T10:07:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/64=1.11 (need >=2)"
margin_diff: -0.891
margin_diff_pct: -44.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.502
max_drawdown_pct: 0.0
chg_30m_pct: 18.502
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.156
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4689 REPL

Coin: [[REPL-933d4319]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/64=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $41,752 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/64=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.502%, max drawdown 0.0%, 30m change 18.502%, first touch neither, hypothetical exit TIME_30M 16.156% → WIN
