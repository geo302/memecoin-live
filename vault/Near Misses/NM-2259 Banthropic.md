---
near_miss: "NM-2259"
symbol: "Banthropic"
contract: "0xD06B10733F1871a892b636aDb7d6E5C7643D4B50"
detected_at: "2026-12-19T09:50:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/64=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.35
max_drawdown_pct: 0.0
chg_30m_pct: 23.751
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.65
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2259 Banthropic

Coin: [[Banthropic-d06b4b50]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/64=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,008 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/64=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.35%, max drawdown 0.0%, 30m change 23.751%, first touch TP, hypothetical exit TP 33.65% → WIN
