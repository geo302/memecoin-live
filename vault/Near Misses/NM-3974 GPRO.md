---
near_miss: "NM-3974"
symbol: "GPRO"
contract: "0x811ADC0aDA699E48FEf4205752Cde394FAbdb6EF"
detected_at: "2026-12-23T16:23:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/62=1.13 (need >=2)"
margin_diff: -0.871
margin_diff_pct: -43.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.391
max_drawdown_pct: 0.0
chg_30m_pct: 62.101
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 59.176
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3974 GPRO

Coin: [[GPRO-811ab6ef]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/62=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $35,511 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/62=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 62.391%, max drawdown 0.0%, 30m change 62.101%, first touch TP, hypothetical exit TP 59.176% → WIN
