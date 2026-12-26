---
near_miss: "NM-3102"
symbol: "ADA"
contract: "0xe1B52d6306e20bd14081E2Cb0E8F0752F4a1a559"
detected_at: "2026-12-21T09:50:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/68=1.22 (need >=2)"
margin_diff: -0.779
margin_diff_pct: -38.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.365
max_drawdown_pct: 0.0
chg_30m_pct: 4.365
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.298
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3102 ADA

Coin: [[ADA-e1b5a559]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/68=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $37,179 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/68=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.365%, max drawdown 0.0%, 30m change 4.365%, first touch neither, hypothetical exit F6_TIME 2.298% → WIN
