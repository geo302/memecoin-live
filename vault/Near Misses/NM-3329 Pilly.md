---
near_miss: "NM-3329"
symbol: "Pilly"
contract: "0x45C4C73492a588A6f54453fcf9f1Ee6D856d687F"
detected_at: "2026-12-21T23:53:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/73=1.21 (need >=2)"
margin_diff: -0.795
margin_diff_pct: -39.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.714
max_drawdown_pct: 0.0
chg_30m_pct: 12.714
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.482
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3329 Pilly

Coin: [[Pilly-45c4687f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/73=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $38,962 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/73=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.714%, max drawdown 0.0%, 30m change 12.714%, first touch neither, hypothetical exit TIME_30M 10.482% → WIN
