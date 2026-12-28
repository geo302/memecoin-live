---
near_miss: "NM-3911"
symbol: "humanso"
contract: "0x65F66A3A7C3cC820692AE2DC06B8E7190C68882E"
detected_at: "2026-12-23T12:24:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/73=1.22 (need >=2)"
margin_diff: -0.781
margin_diff_pct: -39.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.17
max_drawdown_pct: -0.827
chg_30m_pct: 8.17
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.028
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3911 humanso

Coin: [[humanso-65f6882e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/73=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +242% (need +50..+300), 1h +242% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $41,900 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/73=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.17%, max drawdown -0.827%, 30m change 8.17%, first touch neither, hypothetical exit F6_TIME 6.028% → WIN
