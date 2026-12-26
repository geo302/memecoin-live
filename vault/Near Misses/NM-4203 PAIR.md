---
near_miss: "NM-4203"
symbol: "PAIR"
contract: "0x0A1467ae7748e14137DfE3De45a33610f3c6f666"
detected_at: "2026-12-24T05:32:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/56=1.20 (need >=2)"
margin_diff: -0.804
margin_diff_pct: -40.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.075
max_drawdown_pct: 0.0
chg_30m_pct: 20.075
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.698
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4203 PAIR

Coin: [[PAIR-0a14f666]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/56=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +199% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $41,930 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/56=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.075%, max drawdown 0.0%, 30m change 20.075%, first touch neither, hypothetical exit TIME_30M 17.698% → WIN
