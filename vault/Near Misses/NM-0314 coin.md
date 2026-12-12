---
near_miss: "NM-0314"
symbol: "土狗"
contract: "0xEd02777272e43e171A0Cd681D5e965E349a0D777"
detected_at: "2026-12-09T07:42:39-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.218
margin_diff_pct: -26.59
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.472
max_drawdown_pct: 0.0
chg_30m_pct: 34.472
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.808
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0314 coin

Coin: [[coin-ed02d777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $20,255 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 80/38=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.472%, max drawdown 0.0%, 30m change 34.472%, first touch TP, hypothetical exit TP 21.808% → WIN
