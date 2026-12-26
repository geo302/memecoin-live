---
near_miss: "NM-2383"
symbol: "INSTAR"
contract: "0xfaC0e3eFD7e9f82a895Ca0DdC949Fef4c5347FF9"
detected_at: "2026-12-19T16:15:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 132/88=1.50 (need >=2)"
margin_diff: -0.5
margin_diff_pct: -25.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.079
max_drawdown_pct: 0.0
chg_30m_pct: 10.079
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.899
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2383 INSTAR

Coin: [[INSTAR-fac07ff9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 132/88=1.50 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +68.17% (need +50..+300), 1h +744% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.33 (need >=0.82)
- [[Rule F3]] PASS: liq $29,482 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 132/88=1.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 10.079%, max drawdown 0.0%, 30m change 10.079%, first touch neither, hypothetical exit F6_TIME 7.899% → WIN
