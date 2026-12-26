---
near_miss: "NM-3248"
symbol: "Pilly"
contract: "0xcD2be3B930041d5AE2C7998B810e16be36668E88"
detected_at: "2026-12-21T19:14:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/47=1.28 (need >=2)"
margin_diff: -0.723
margin_diff_pct: -36.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.163
max_drawdown_pct: 0.0
chg_30m_pct: 12.163
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.942
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3248 Pilly

Coin: [[Pilly-cd2b8e88]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/47=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +213% (need +50..+300), 1h +213% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $39,446 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/47=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.163%, max drawdown 0.0%, 30m change 12.163%, first touch neither, hypothetical exit TIME_30M 9.942% → WIN
