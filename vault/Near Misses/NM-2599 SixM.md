---
near_miss: "NM-2599"
symbol: "SixM"
contract: "0x6D5f9Fbf39571089dBe8FB6c82A7DEc2aDA36043"
detected_at: "2026-12-20T03:24:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 146/121=1.21 (need >=2)"
margin_diff: -0.793
margin_diff_pct: -39.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.507
max_drawdown_pct: 0.0
chg_30m_pct: 12.507
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.28
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2599 SixM

Coin: [[SixM-6d5f6043]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 146/121=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +284% (need +50..+300), 1h +937% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.71 (need >=0.82)
- [[Rule F3]] PASS: liq $32,404 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 146/121=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.507%, max drawdown 0.0%, 30m change 12.507%, first touch neither, hypothetical exit TIME_30M 10.28% → WIN
