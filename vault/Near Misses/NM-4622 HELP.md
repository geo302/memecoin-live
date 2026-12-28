---
near_miss: "NM-4622"
symbol: "HELP"
contract: "0x0c231ABc6A24BeFCF95C38bA2eFE82bFBc07B235"
detected_at: "2026-12-25T05:55:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 52/48=1.08 (need >=2)"
margin_diff: -0.917
margin_diff_pct: -45.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 103.244
max_drawdown_pct: 0.0
chg_30m_pct: 103.244
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 42.538
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4622 HELP

Coin: [[HELP-0c23b235]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 52/48=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +103% (need +50..+300), 1h +103% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $34,620 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 52/48=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 103.244%, max drawdown 0.0%, 30m change 103.244%, first touch TP, hypothetical exit TP 42.538% → WIN
