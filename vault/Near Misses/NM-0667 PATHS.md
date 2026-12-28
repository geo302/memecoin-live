---
near_miss: "NM-0667"
symbol: "PATHS"
contract: "0x51e43863aE7E1df2fac1aC7AE5AeA4D691FB4e4B"
detected_at: "2026-12-13T23:24:40-05:00"
failed_check: "F1"
failed_detail: "5m +537% (need +50..+300), 1h +537% (need <= +3500)"
margin_diff: 237.0
margin_diff_pct: 79.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.662
max_drawdown_pct: 0.0
chg_30m_pct: 9.931
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 7.754
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0667 PATHS

Coin: [[PATHS-51e44e4b]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +537% (need +50..+300), 1h +537% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +537% (need +50..+300), 1h +537% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $24,123 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 62/31=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.662%, max drawdown 0.0%, 30m change 9.931%, first touch neither, hypothetical exit TIME_30M 7.754% → WIN
