---
near_miss: "NM-4232"
symbol: "PAIR"
contract: "0xcCc9EE0d64D8C2E44F33d48FE6020D154e6EfD2e"
detected_at: "2026-12-24T07:13:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/52=1.27 (need >=2)"
margin_diff: -0.731
margin_diff_pct: -36.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.945
max_drawdown_pct: 0.0
chg_30m_pct: 19.717
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.392
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4232 PAIR

Coin: [[PAIR-ccc9fd2e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/52=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $39,047 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/52=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.945%, max drawdown 0.0%, 30m change 19.717%, first touch TP, hypothetical exit TP 21.392% → WIN
