---
near_miss: "NM-1035"
symbol: "Matrioshka"
contract: "0x34D1029C774CfAF24B58c91c16df899A6fb34065"
detected_at: "2026-12-16T06:11:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/71=1.11 (need >=2)"
margin_diff: -0.887
margin_diff_pct: -44.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.455
max_drawdown_pct: 0.0
chg_30m_pct: 36.927
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.713
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1035 Matrioshka

Coin: [[Matrioshka-34d14065]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/71=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +129% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $31,173 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/71=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.455%, max drawdown 0.0%, 30m change 36.927%, first touch TP, hypothetical exit TP 35.713% → WIN
