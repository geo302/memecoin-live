---
near_miss: "NM-3962"
symbol: "VIOLET"
contract: "0x63836eEf659783065Ef295C953003D40e9DEd9c1"
detected_at: "2026-12-23T15:40:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/68=1.03 (need >=2)"
margin_diff: -0.971
margin_diff_pct: -48.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 74.734
max_drawdown_pct: 0.0
chg_30m_pct: 74.734
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 67.587
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3962 VIOLET

Coin: [[VIOLET-6383d9c1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/68=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $36,106 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/68=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 74.734%, max drawdown 0.0%, 30m change 74.734%, first touch TP, hypothetical exit TP 67.587% → WIN
