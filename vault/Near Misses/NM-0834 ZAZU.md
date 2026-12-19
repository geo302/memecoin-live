---
near_miss: "NM-0834"
symbol: "ZAZU"
contract: "0x9B4A7b8AafF742A5112fa148D8e3b0c0983Cf67F"
detected_at: "2026-12-15T14:22:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/65=1.15 (need >=2)"
margin_diff: -0.846
margin_diff_pct: -42.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.253
max_drawdown_pct: -6.708
chg_30m_pct: 29.253
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.694
hypothetical_outcome: "WIN"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0834 ZAZU

Coin: [[ZAZU-9b4af67f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/65=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $35,039 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/65=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.253%, max drawdown -6.708%, 30m change 29.253%, first touch TP, hypothetical exit TP 26.694% → WIN
