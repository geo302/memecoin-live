---
near_miss: "NM-1915"
symbol: "TRD"
contract: "0x768de678cE90e856f5220b926f07752c88b65C5b"
detected_at: "2026-12-18T17:14:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/84=1.04 (need >=2)"
margin_diff: -0.964
margin_diff_pct: -48.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.822
max_drawdown_pct: 0.0
chg_30m_pct: 4.822
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.746
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1915 TRD

Coin: [[TRD-768d5c5b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/84=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $38,273 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/84=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.822%, max drawdown 0.0%, 30m change 4.822%, first touch neither, hypothetical exit F6_TIME 2.746% → WIN
