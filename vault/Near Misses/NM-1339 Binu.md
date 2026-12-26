---
near_miss: "NM-1339"
symbol: "Binu"
contract: "0x536293893Aa49063Ee417bEd1FD7478795406474"
detected_at: "2026-12-17T05:50:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/72=1.15 (need >=2)"
margin_diff: -0.847
margin_diff_pct: -42.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.855
max_drawdown_pct: 0.0
chg_30m_pct: 27.855
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.323
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1339 Binu

Coin: [[Binu-53626474]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/72=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $35,028 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/72=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.855%, max drawdown 0.0%, 30m change 27.855%, first touch TP, hypothetical exit TP 25.323% → WIN
