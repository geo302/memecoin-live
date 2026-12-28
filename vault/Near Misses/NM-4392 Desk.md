---
near_miss: "NM-4392"
symbol: "Desk"
contract: "0xD53Da97058a65452518ae92F89235f087EF98f84"
detected_at: "2026-12-24T16:36:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/48=1.15 (need >=2)"
margin_diff: -0.854
margin_diff_pct: -42.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.5
max_drawdown_pct: 0.0
chg_30m_pct: 45.5
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.919
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4392 Desk

Coin: [[Desk-d53d8f84]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/48=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +108% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $33,545 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/48=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 45.5%, max drawdown 0.0%, 30m change 45.5%, first touch TP, hypothetical exit TP 40.919% → WIN
