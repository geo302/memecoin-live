---
near_miss: "NM-5009"
symbol: "Freenet"
contract: "0xdd66f5B3548dE7DBdEF930da6Dcb2c8640650CFE"
detected_at: "2026-12-26T04:55:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/54=1.39 (need >=2)"
margin_diff: -0.611
margin_diff_pct: -30.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.203
max_drawdown_pct: 0.0
chg_30m_pct: 36.203
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.593
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5009 Freenet

Coin: [[Freenet-dd660cfe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/54=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $39,911 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/54=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.203%, max drawdown 0.0%, 30m change 36.203%, first touch TP, hypothetical exit TP 28.593% → WIN
