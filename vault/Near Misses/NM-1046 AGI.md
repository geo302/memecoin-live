---
near_miss: "NM-1046"
symbol: "AGI"
contract: "0x2533F0D5Fd14140245f7ecd5998F914bb3361A4F"
detected_at: "2026-12-16T06:51:44-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.31 (need >=0.82)"
margin_diff: -0.51
margin_diff_pct: -62.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 126.957
max_drawdown_pct: 0.0
chg_30m_pct: 88.513
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.472
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1046 AGI

Coin: [[AGI-25331a4f]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.31 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +218% (need +50..+300), 1h +218% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.31 (need >=0.82)
- [[Rule F3]] PASS: liq $35,281 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 25/6=4.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 126.957%, max drawdown 0.0%, 30m change 88.513%, first touch TP, hypothetical exit TP 20.472% → WIN
