---
near_miss: "NM-3375"
symbol: "auracat"
contract: "0x7e03B41619823f55bcacbc2a9E3fC8d604e64B07"
detected_at: "2026-12-22T02:59:24-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.48 (need >=0.82)"
margin_diff: -0.336
margin_diff_pct: -40.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 235.973
max_drawdown_pct: -9.29
chg_30m_pct: 221.048
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.087
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3375 auracat

Coin: [[auracat-7e034b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.48 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.48 (need >=0.82)
- [[Rule F3]] PASS: liq $26,377 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 82/26=3.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 235.973%, max drawdown -9.29%, 30m change 221.048%, first touch SL, hypothetical exit STOP -11.087% → LOSS
