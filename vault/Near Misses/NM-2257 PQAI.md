---
near_miss: "NM-2257"
symbol: "PQAI"
contract: "0x6B2852fFbe34E1590cc94Cfa4F09eD8A6A53Df0C"
detected_at: "2026-12-19T09:40:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/74=1.15 (need >=2)"
margin_diff: -0.851
margin_diff_pct: -42.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.177
max_drawdown_pct: -3.31
chg_30m_pct: 25.177
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.699
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2257 PQAI

Coin: [[PQAI-6b28df0c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/74=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $39,878 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/74=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.177%, max drawdown -3.31%, 30m change 25.177%, first touch TP, hypothetical exit TP 22.699% → WIN
