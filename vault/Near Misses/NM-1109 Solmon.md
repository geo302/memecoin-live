---
near_miss: "NM-1109"
symbol: "Solmon"
contract: "0x7439D4F05E0FfBEe0045efaBAD44170b5f44329e"
detected_at: "2026-12-16T13:10:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/63=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.289
max_drawdown_pct: 0.0
chg_30m_pct: 6.578
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 4.468
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1109 Solmon

Coin: [[Solmon-7439329e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/63=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +205% (need +50..+300), 1h +205% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $34,515 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/63=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.289%, max drawdown 0.0%, 30m change 6.578%, first touch neither, hypothetical exit TIME_30M 4.468% → WIN
