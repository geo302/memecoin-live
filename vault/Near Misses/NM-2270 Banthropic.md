---
near_miss: "NM-2270"
symbol: "Banthropic"
contract: "0xbBBE95024e99337784ce3DD79994672691Bb2959"
detected_at: "2026-12-19T10:14:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/68=1.13 (need >=2)"
margin_diff: -0.868
margin_diff_pct: -43.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.372
max_drawdown_pct: 0.0
chg_30m_pct: 17.372
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.047
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2270 Banthropic

Coin: [[Banthropic-bbbe2959]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/68=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $40,850 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/68=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.372%, max drawdown 0.0%, 30m change 17.372%, first touch neither, hypothetical exit TIME_30M 15.047% → WIN
