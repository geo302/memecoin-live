---
near_miss: "NM-4508"
symbol: "JELLYT"
contract: "0xa4Ce2540Ffbd16728A358DC50FB4b59cf3e0F7D4"
detected_at: "2026-12-24T23:09:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/49=1.37 (need >=2)"
margin_diff: -0.633
margin_diff_pct: -31.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.585
max_drawdown_pct: 0.0
chg_30m_pct: 20.585
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.197
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4508 JELLYT

Coin: [[JELLYT-a4cef7d4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/49=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $41,700 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/49=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.585%, max drawdown 0.0%, 30m change 20.585%, first touch neither, hypothetical exit TIME_30M 18.197% → WIN
