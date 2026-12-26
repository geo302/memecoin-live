---
near_miss: "NM-3789"
symbol: "CHIRPTO"
contract: "0xf10B2438623F2c141fCa10586bbF6DB4D732EE17"
detected_at: "2026-12-23T04:29:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/57=1.23 (need >=2)"
margin_diff: -0.772
margin_diff_pct: -38.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.609
max_drawdown_pct: 0.0
chg_30m_pct: 9.583
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.122
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3789 CHIRPTO

Coin: [[CHIRPTO-f10bee17]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/57=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +223% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $41,085 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/57=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 6.9%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 25.609%, max drawdown 0.0%, 30m change 9.583%, first touch TP, hypothetical exit TP 23.122% → WIN
