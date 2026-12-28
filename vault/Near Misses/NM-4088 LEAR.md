---
near_miss: "NM-4088"
symbol: "LEAR"
contract: "0xCeD089e92B4F0B9F646D5E7aB2eD0740C35C1409"
detected_at: "2026-12-23T23:30:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/66=1.23 (need >=2)"
margin_diff: -0.773
margin_diff_pct: -38.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.68
max_drawdown_pct: 0.0
chg_30m_pct: 25.68
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.08
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4088 LEAR

Coin: [[LEAR-ced01409]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/66=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $40,325 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/66=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.68%, max drawdown 0.0%, 30m change 25.68%, first touch TP, hypothetical exit TP 20.08% → WIN
