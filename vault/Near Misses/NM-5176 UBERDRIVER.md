---
near_miss: "NM-5176"
symbol: "UBERDRIVER"
contract: "0x84736e92918Cdb4B67f234A3B6f16891a7784c01"
detected_at: "2026-12-26T14:30:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 110/63=1.75 (need >=2)"
margin_diff: -0.254
margin_diff_pct: -12.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.128
max_drawdown_pct: 0.0
chg_30m_pct: 36.128
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.851
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5176 UBERDRIVER

Coin: [[UBERDRIVER-84734c01]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 110/63=1.75 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $41,909 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 110/63=1.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.128%, max drawdown 0.0%, 30m change 36.128%, first touch TP, hypothetical exit TP 25.851% → WIN
