---
near_miss: "NM-3418"
symbol: "FABLET"
contract: "0x74175b86a5c2C3b4E1e7dA829f51EecFc6730B07"
detected_at: "2026-12-22T05:10:46-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.45 (need >=0.82)"
margin_diff: -0.371
margin_diff_pct: -45.24
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 458.903
max_drawdown_pct: 0.0
chg_30m_pct: 154.452
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.046
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3418 FABLET

Coin: [[FABLET-74170b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.45 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.45 (need >=0.82)
- [[Rule F3]] PASS: liq $31,834 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 53/12=4.42 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 458.903%, max drawdown 0.0%, 30m change 154.452%, first touch TP, hypothetical exit TP 22.046% → WIN
