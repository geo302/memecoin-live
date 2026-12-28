---
near_miss: "NM-4441"
symbol: "WIRED"
contract: "0xc32A6DBE5e6F80323407E49b5c2297dbA4a658bA"
detected_at: "2026-12-24T19:04:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/52=1.13 (need >=2)"
margin_diff: -0.865
margin_diff_pct: -43.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.331
max_drawdown_pct: -3.673
chg_30m_pct: 24.331
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.869
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4441 WIRED

Coin: [[WIRED-c32a58ba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/52=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +123% (need +50..+300), 1h +123% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $35,003 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/52=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.331%, max drawdown -3.673%, 30m change 24.331%, first touch TP, hypothetical exit TP 21.869% → WIN
