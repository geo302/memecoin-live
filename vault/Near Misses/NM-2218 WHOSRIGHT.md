---
near_miss: "NM-2218"
symbol: "WHOSRIGHT"
contract: "0x6ef749CD4023ddc2675f481E67ee44aB084FE8ad"
detected_at: "2026-12-19T08:10:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/82=1.09 (need >=2)"
margin_diff: -0.915
margin_diff_pct: -45.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.181
max_drawdown_pct: 0.0
chg_30m_pct: 19.181
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.821
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2218 WHOSRIGHT

Coin: [[WHOSRIGHT-6ef7e8ad]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/82=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $40,094 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/82=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.181%, max drawdown 0.0%, 30m change 19.181%, first touch neither, hypothetical exit TIME_30M 16.821% → WIN
