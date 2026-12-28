---
near_miss: "NM-3357"
symbol: "oli"
contract: "0xc11DBFdC4A0267F4Ea39452247DD5514653afdF8"
detected_at: "2026-12-22T01:50:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/72=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.835
max_drawdown_pct: 0.0
chg_30m_pct: 23.835
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.383
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3357 oli

Coin: [[oli-c11dfdf8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/72=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $38,263 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/72=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.835%, max drawdown 0.0%, 30m change 23.835%, first touch TP, hypothetical exit TP 21.383% → WIN
