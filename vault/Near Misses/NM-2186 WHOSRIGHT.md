---
near_miss: "NM-2186"
symbol: "WHOSRIGHT"
contract: "0xcDEeEeEaC6951a4AE8cB0bfAF3016d4B66C82977"
detected_at: "2026-12-19T06:33:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 128/76=1.68 (need >=2)"
margin_diff: -0.316
margin_diff_pct: -15.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.437
max_drawdown_pct: 0.0
chg_30m_pct: 5.437
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.349
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2186 WHOSRIGHT

Coin: [[WHOSRIGHT-cdee2977]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 128/76=1.68 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +945% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.76 (need >=0.82)
- [[Rule F3]] PASS: liq $32,966 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 128/76=1.68 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.437%, max drawdown 0.0%, 30m change 5.437%, first touch neither, hypothetical exit F6_TIME 3.349% → WIN
