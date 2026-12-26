---
near_miss: "NM-3635"
symbol: "zANT"
contract: "0x1D3A41e936eC28f5bf3229C68a402a60598B97a4"
detected_at: "2026-12-22T19:00:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/68=1.06 (need >=2)"
margin_diff: -0.941
margin_diff_pct: -47.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.206
max_drawdown_pct: 0.0
chg_30m_pct: 4.513
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.444
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3635 zANT

Coin: [[zANT-1d3a97a4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/68=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $39,832 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/68=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.206%, max drawdown 0.0%, 30m change 4.513%, first touch neither, hypothetical exit F6_TIME 2.444% → WIN
