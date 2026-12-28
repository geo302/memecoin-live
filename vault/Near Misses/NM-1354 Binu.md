---
near_miss: "NM-1354"
symbol: "Binu"
contract: "0x0C769fb506Ea5042AAe473a95102C94Ec7Df5f3C"
detected_at: "2026-12-17T06:37:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/66=1.14 (need >=2)"
margin_diff: -0.864
margin_diff_pct: -43.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.316
max_drawdown_pct: 0.0
chg_30m_pct: 14.316
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.052
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1354 Binu

Coin: [[Binu-0c765f3c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/66=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $34,891 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/66=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.316%, max drawdown 0.0%, 30m change 14.316%, first touch neither, hypothetical exit TIME_30M 12.052% → WIN
