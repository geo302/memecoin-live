---
near_miss: "NM-4928"
symbol: "FMM"
contract: "0xEcfad6B5E7405A6C6d97cd22f22E63609a637e0D"
detected_at: "2026-12-26T00:20:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/74=1.14 (need >=2)"
margin_diff: -0.865
margin_diff_pct: -43.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.95
max_drawdown_pct: 0.0
chg_30m_pct: 23.95
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.496
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4928 FMM

Coin: [[FMM-ecfa7e0d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/74=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +258% (need +50..+300), 1h +258% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $44,321 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/74=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.95%, max drawdown 0.0%, 30m change 23.95%, first touch TP, hypothetical exit TP 21.496% → WIN
