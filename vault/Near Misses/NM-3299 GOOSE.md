---
near_miss: "NM-3299"
symbol: "GOOSE"
contract: "0x6A6626408a1cb7244f4482d3f982dCF4Ef352Ad7"
detected_at: "2026-12-21T22:20:25-05:00"
failed_check: "F1"
failed_detail: "5m +9.82% (need +50..+300), 1h +978% (need <= +3500)"
margin_diff: -40.18
margin_diff_pct: -80.36
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.497
max_drawdown_pct: -11.891
chg_30m_pct: -5.452
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.123
hypothetical_outcome: "WIN"
smart_wallet_count: 39
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3299 GOOSE

Coin: [[GOOSE-6a662ad7]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +9.82% (need +50..+300), 1h +978% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +9.82% (need +50..+300), 1h +978% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.30 (need >=0.82)
- [[Rule F3]] PASS: liq $86,883 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 285/123=2.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 6.497%, max drawdown -11.891%, 30m change -5.452%, first touch SL, hypothetical exit F6_TIME 0.123% → WIN
