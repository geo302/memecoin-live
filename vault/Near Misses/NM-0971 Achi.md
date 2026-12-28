---
near_miss: "NM-0971"
symbol: "Achi"
contract: "0x020C4e5301516c23C6d52e5c89Ea52C1bedbAd72"
detected_at: "2026-12-16T01:23:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/53=1.19 (need >=2)"
margin_diff: -0.811
margin_diff_pct: -40.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.137
max_drawdown_pct: 0.0
chg_30m_pct: 40.137
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.867
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0971 Achi

Coin: [[Achi-020cad72]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/53=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +122% (need +50..+300), 1h +122% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $31,428 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/53=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.137%, max drawdown 0.0%, 30m change 40.137%, first touch TP, hypothetical exit TP 19.867% → WIN
