---
near_miss: "NM-0355"
symbol: "Engrave"
contract: "0x7D667129fB1C2123B0f0235F21fd5b66B5aA84Bf"
detected_at: "2026-12-10T01:15:48-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.216
margin_diff_pct: -26.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.234
max_drawdown_pct: 0.0
chg_30m_pct: 3.91
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.852
hypothetical_outcome: "WIN"
smart_wallet_count: 46
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0355 Engrave

Coin: [[Engrave-7d6684bf]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +244% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $22,080 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 90/42=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.234%, max drawdown 0.0%, 30m change 3.91%, first touch neither, hypothetical exit F6_TIME 1.852% → WIN
