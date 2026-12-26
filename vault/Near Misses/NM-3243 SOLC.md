---
near_miss: "NM-3243"
symbol: "SOLC"
contract: "0xC243315bD9e5f07B3f96224EC11E6079F7092176"
detected_at: "2026-12-21T18:50:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/65=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.466
max_drawdown_pct: 0.0
chg_30m_pct: 36.466
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.487
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3243 SOLC

Coin: [[SOLC-c2432176]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/65=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $36,754 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/65=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.466%, max drawdown 0.0%, 30m change 36.466%, first touch TP, hypothetical exit TP 24.487% → WIN
