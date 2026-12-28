---
near_miss: "NM-1722"
symbol: "RoboClaw"
contract: "0x53471837175b35c1C797588025Ce0b5f63b33757"
detected_at: "2026-12-18T06:54:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/79=1.08 (need >=2)"
margin_diff: -0.924
margin_diff_pct: -46.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.907
max_drawdown_pct: 0.0
chg_30m_pct: 21.907
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.493
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1722 RoboClaw

Coin: [[RoboClaw-53473757]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/79=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,689 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/79=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.907%, max drawdown 0.0%, 30m change 21.907%, first touch TP, hypothetical exit TP 19.493% → WIN
