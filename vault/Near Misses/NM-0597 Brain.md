---
near_miss: "NM-0597"
symbol: "Brain"
contract: "0x300B81265D6730963024c2B9D77A6C8d05EaA1d6"
detected_at: "2026-12-13T07:12:58-05:00"
failed_check: "F1"
failed_detail: "5m +395% (need +50..+300), 1h +395% (need <= +3500)"
margin_diff: 95.0
margin_diff_pct: 31.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.784
max_drawdown_pct: 0.0
chg_30m_pct: 33.967
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.143
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0597 Brain

Coin: [[Brain-300ba1d6]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +395% (need +50..+300), 1h +395% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +395% (need +50..+300), 1h +395% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $21,334 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 51/25=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.784%, max drawdown 0.0%, 30m change 33.967%, first touch TP, hypothetical exit TP 35.143% → WIN
