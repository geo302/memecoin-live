---
near_miss: "NM-3975"
symbol: "GPRO"
contract: "0x88264A0183baFdbCe6Ac84E874970Ba34A11EcA1"
detected_at: "2026-12-23T16:28:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/48=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 60.04
max_drawdown_pct: 0.0
chg_30m_pct: 60.04
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 46.765
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3975 GPRO

Coin: [[GPRO-8826eca1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/48=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,776 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/48=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 60.04%, max drawdown 0.0%, 30m change 60.04%, first touch TP, hypothetical exit TP 46.765% → WIN
