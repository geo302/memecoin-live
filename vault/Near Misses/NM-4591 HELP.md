---
near_miss: "NM-4591"
symbol: "HELP"
contract: "0x2Ac94226139190E4C94E3B87E79CA47Cd32F2D0a"
detected_at: "2026-12-25T03:59:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/49=1.37 (need >=2)"
margin_diff: -0.633
margin_diff_pct: -31.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.387
max_drawdown_pct: -4.343
chg_30m_pct: 18.387
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.043
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4591 HELP

Coin: [[HELP-2ac92d0a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/49=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $41,225 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/49=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.387%, max drawdown -4.343%, 30m change 18.387%, first touch neither, hypothetical exit TIME_30M 16.043% → WIN
