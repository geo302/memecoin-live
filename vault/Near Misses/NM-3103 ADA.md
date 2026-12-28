---
near_miss: "NM-3103"
symbol: "ADA"
contract: "0x698E2B08f0Ec1cfe4eBDA52B00c7679A5DddCffd"
detected_at: "2026-12-21T09:54:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/80=1.11 (need >=2)"
margin_diff: -0.887
margin_diff_pct: -44.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.248
max_drawdown_pct: 0.0
chg_30m_pct: 4.681
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 2.609
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3103 ADA

Coin: [[ADA-698ecffd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/80=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $36,941 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/80=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.248%, max drawdown 0.0%, 30m change 4.681%, first touch neither, hypothetical exit TIME_30M 2.609% → WIN
