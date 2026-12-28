---
near_miss: "NM-0547"
symbol: "BEAT"
contract: "0xfde203cDfdaD97561B295E0bF4225b2278f989B1"
detected_at: "2026-12-12T22:43:56-05:00"
failed_check: "F1"
failed_detail: "5m +502% (need +50..+300), 1h +502% (need <= +3500)"
margin_diff: 202.0
margin_diff_pct: 67.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.315
max_drawdown_pct: -0.043
chg_30m_pct: 10.315
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.131
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0547 BEAT

Coin: [[BEAT-fde289b1]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +502% (need +50..+300), 1h +502% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +502% (need +50..+300), 1h +502% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $23,521 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/29=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.315%, max drawdown -0.043%, 30m change 10.315%, first touch neither, hypothetical exit F6_TIME 8.131% → WIN
