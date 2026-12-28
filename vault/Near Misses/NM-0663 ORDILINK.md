---
near_miss: "NM-0663"
symbol: "ORDILINK"
contract: "0xC03928f015d8db54F9Cc0d902A0b3FeEB54c5b07"
detected_at: "2026-12-13T21:59:54-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.36 (need >=0.82)"
margin_diff: -0.461
margin_diff_pct: -56.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 183.455
max_drawdown_pct: 0.0
chg_30m_pct: 164.556
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.242
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0663 ORDILINK

Coin: [[ORDILINK-c0395b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.36 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +95.79% (need +50..+300), 1h +110% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.36 (need >=0.82)
- [[Rule F3]] PASS: liq $28,347 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 61/29=2.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.57 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 183.455%, max drawdown 0.0%, 30m change 164.556%, first touch TP, hypothetical exit TP 27.242% → WIN
