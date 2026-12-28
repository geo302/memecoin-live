---
near_miss: "NM-3306"
symbol: "Pilly"
contract: "0x7DcE2146adA5a28c619F8c3083cFaf56d849Bf43"
detected_at: "2026-12-21T22:50:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/50=1.10 (need >=2)"
margin_diff: -0.9
margin_diff_pct: -45.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.532
max_drawdown_pct: 0.0
chg_30m_pct: 58.532
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 48.284
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3306 Pilly

Coin: [[Pilly-7dcebf43]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/50=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +107% (need +50..+300), 1h +107% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $32,585 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/50=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 58.532%, max drawdown 0.0%, 30m change 58.532%, first touch TP, hypothetical exit TP 48.284% → WIN
