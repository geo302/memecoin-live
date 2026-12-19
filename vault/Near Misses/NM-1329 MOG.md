---
near_miss: "NM-1329"
symbol: "MOG"
contract: "0x270F9916f2a26B02D673bF4cD0b37a38e25E8288"
detected_at: "2026-12-17T05:19:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/75=1.15 (need >=2)"
margin_diff: -0.853
margin_diff_pct: -42.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.142
max_drawdown_pct: 0.0
chg_30m_pct: 21.142
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.744
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1329 MOG

Coin: [[MOG-270f8288]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/75=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $35,994 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/75=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.142%, max drawdown 0.0%, 30m change 21.142%, first touch neither, hypothetical exit TIME_30M 18.744% → WIN
