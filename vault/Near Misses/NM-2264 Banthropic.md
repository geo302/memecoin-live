---
near_miss: "NM-2264"
symbol: "Banthropic"
contract: "0x42Df7852c29d8C259A6731bC641CFb2787174D9b"
detected_at: "2026-12-19T10:00:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/71=1.11 (need >=2)"
margin_diff: -0.887
margin_diff_pct: -44.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.08
max_drawdown_pct: 0.0
chg_30m_pct: 5.871
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 3.775
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2264 Banthropic

Coin: [[Banthropic-42df4d9b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/71=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $38,948 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/71=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.08%, max drawdown 0.0%, 30m change 5.871%, first touch neither, hypothetical exit TIME_30M 3.775% → WIN
