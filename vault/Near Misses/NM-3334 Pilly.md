---
near_miss: "NM-3334"
symbol: "Pilly"
contract: "0x2E85331393F70BDd5833f316AAD2193C8B3F18d0"
detected_at: "2026-12-22T00:19:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/57=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.286
max_drawdown_pct: 0.0
chg_30m_pct: 16.286
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.983
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3334 Pilly

Coin: [[Pilly-2e8518d0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/57=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +213% (need +50..+300), 1h +213% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $39,610 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/57=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.286%, max drawdown 0.0%, 30m change 16.286%, first touch neither, hypothetical exit TIME_30M 13.983% → WIN
