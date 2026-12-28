---
near_miss: "NM-4952"
symbol: "FlyTrader"
contract: "0xb842adcc03D781f3EcC9DCc8496e5B8a5Bb7199d"
detected_at: "2026-12-26T01:30:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/65=1.15 (need >=2)"
margin_diff: -0.846
margin_diff_pct: -42.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 63.351
max_drawdown_pct: 0.0
chg_30m_pct: 63.351
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 57.63
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4952 FlyTrader

Coin: [[FlyTrader-b842199d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/65=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $37,475 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/65=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 63.351%, max drawdown 0.0%, 30m change 63.351%, first touch TP, hypothetical exit TP 57.63% → WIN
