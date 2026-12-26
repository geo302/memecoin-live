---
near_miss: "NM-2582"
symbol: "RENTR"
contract: "0x2E41b4eFf39DbF375d38927e32f2e9f4055A1DD8"
detected_at: "2026-12-20T02:44:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/79=1.08 (need >=2)"
margin_diff: -0.924
margin_diff_pct: -46.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.136
max_drawdown_pct: 0.0
chg_30m_pct: 12.136
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.915
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2582 RENTR

Coin: [[RENTR-2e411dd8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/79=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $39,567 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/79=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.136%, max drawdown 0.0%, 30m change 12.136%, first touch neither, hypothetical exit TIME_30M 9.915% → WIN
