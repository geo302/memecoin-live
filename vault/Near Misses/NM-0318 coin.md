---
near_miss: "NM-0318"
symbol: "你好"
contract: "0x1978F15667Eb8c5E731597f83dD0dcFf887e0777"
detected_at: "2026-12-09T08:03:19-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.67 (need >=0.82)"
margin_diff: -0.152
margin_diff_pct: -18.54
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.966
max_drawdown_pct: 0.0
chg_30m_pct: 18.966
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.61
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0318 coin

Coin: [[coin-19780777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.67 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +102% (need +50..+300), 1h +225% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.67 (need >=0.82)
- [[Rule F3]] PASS: liq $21,313 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 89/41=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.966%, max drawdown 0.0%, 30m change 18.966%, first touch neither, hypothetical exit TIME_30M 16.61% → WIN
