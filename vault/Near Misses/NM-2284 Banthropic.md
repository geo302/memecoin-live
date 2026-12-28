---
near_miss: "NM-2284"
symbol: "Banthropic"
contract: "0x227Fd8fb7cCf72E25341BC1870087aec8136C50A"
detected_at: "2026-12-19T10:50:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/57=1.09 (need >=2)"
margin_diff: -0.912
margin_diff_pct: -45.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.118
max_drawdown_pct: 0.0
chg_30m_pct: 44.118
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.264
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2284 Banthropic

Coin: [[Banthropic-227fc50a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/57=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,100 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/57=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.118%, max drawdown 0.0%, 30m change 44.118%, first touch TP, hypothetical exit TP 41.264% → WIN
