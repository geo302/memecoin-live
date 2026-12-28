---
near_miss: "NM-1685"
symbol: "CatFi"
contract: "0x92a98d9eee6dCba511D66575de6769C8475Fc85A"
detected_at: "2026-12-18T04:20:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/67=1.21 (need >=2)"
margin_diff: -0.791
margin_diff_pct: -39.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.203
max_drawdown_pct: 0.0
chg_30m_pct: 32.203
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.068
hypothetical_outcome: "WIN"
smart_wallet_count: 9
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1685 CatFi

Coin: [[CatFi-92a9c85a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/67=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $36,416 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/67=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.203%, max drawdown 0.0%, 30m change 32.203%, first touch TP, hypothetical exit TP 23.068% → WIN
