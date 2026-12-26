---
near_miss: "NM-2923"
symbol: "DAUGHTER"
contract: "0xC24557F6763071c946c2e583aCCcF67E5c083692"
detected_at: "2026-12-20T20:03:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/54=1.22 (need >=2)"
margin_diff: -0.778
margin_diff_pct: -38.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.744
max_drawdown_pct: 0.0
chg_30m_pct: 37.744
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.268
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2923 DAUGHTER

Coin: [[DAUGHTER-c2453692]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/54=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +133% (need +50..+300), 1h +133% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $34,889 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/54=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.744%, max drawdown 0.0%, 30m change 37.744%, first touch TP, hypothetical exit TP 29.268% → WIN
