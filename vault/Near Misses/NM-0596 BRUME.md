---
near_miss: "NM-0596"
symbol: "BRUME"
contract: "0xA046D42b34a1825ae2315429799B5FD8022e7c30"
detected_at: "2026-12-13T07:06:31-05:00"
failed_check: "F1"
failed_detail: "5m +450% (need +50..+300), 1h +450% (need <= +3500)"
margin_diff: 150.0
margin_diff_pct: 50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.538
max_drawdown_pct: -1.182
chg_30m_pct: 20.538
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.151
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0596 BRUME

Coin: [[BRUME-a0467c30]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +450% (need +50..+300), 1h +450% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +450% (need +50..+300), 1h +450% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $22,420 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 53/26=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.538%, max drawdown -1.182%, 30m change 20.538%, first touch neither, hypothetical exit TIME_30M 18.151% → WIN
