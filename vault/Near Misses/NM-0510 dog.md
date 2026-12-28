---
near_miss: "NM-0510"
symbol: "dog"
contract: "0x66e7f0AF9Cfeb1Cb0FAe9f757c35A4266366c7B9"
detected_at: "2026-12-12T17:13:36-05:00"
failed_check: "F1"
failed_detail: "5m +407% (need +50..+300), 1h +407% (need <= +3500)"
margin_diff: 107.0
margin_diff_pct: 35.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.78
max_drawdown_pct: 0.0
chg_30m_pct: 23.055
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.039
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0510 dog

Coin: [[dog-66e7c7b9]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +407% (need +50..+300), 1h +407% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +407% (need +50..+300), 1h +407% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $21,483 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/29=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.78%, max drawdown 0.0%, 30m change 23.055%, first touch TP, hypothetical exit TP 23.039% → WIN
