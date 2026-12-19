---
near_miss: "NM-0262"
symbol: "你好"
contract: "0x5640418aCc4ff7E7e25A42a53c46D1532d3cD777"
detected_at: "2026-12-08T05:34:03-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.214
margin_diff_pct: -26.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.567
max_drawdown_pct: 0.0
chg_30m_pct: 4.567
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.497
hypothetical_outcome: "WIN"
smart_wallet_count: 31
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0262 coin

Coin: [[coin-5640d777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +126% (need +50..+300), 1h +296% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $23,025 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 95/43=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.567%, max drawdown 0.0%, 30m change 4.567%, first touch neither, hypothetical exit F6_TIME 2.497% → WIN
