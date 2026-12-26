---
near_miss: "NM-2282"
symbol: "Banthropic"
contract: "0x43B8691a052321F7Adb74fF21E17D493b60BB453"
detected_at: "2026-12-19T10:46:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 149/120=1.24 (need >=2)"
margin_diff: -0.758
margin_diff_pct: -37.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.197
max_drawdown_pct: 0.0
chg_30m_pct: 2.197
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.173
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2282 Banthropic

Coin: [[Banthropic-43b8b453]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 149/120=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +122% (need +50..+300), 1h +1003% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.12 (need >=0.82)
- [[Rule F3]] PASS: liq $33,773 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 149/120=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.197%, max drawdown 0.0%, 30m change 2.197%, first touch neither, hypothetical exit F6_TIME 0.173% → WIN
