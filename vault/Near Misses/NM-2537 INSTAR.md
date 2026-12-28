---
near_miss: "NM-2537"
symbol: "INSTAR"
contract: "0xd8c1039819b73B215BB3494F878A9Dde0dE3E6B9"
detected_at: "2026-12-20T00:24:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 137/108=1.27 (need >=2)"
margin_diff: -0.731
margin_diff_pct: -36.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.617
max_drawdown_pct: 0.0
chg_30m_pct: 10.617
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.427
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2537 INSTAR

Coin: [[INSTAR-d8c1e6b9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 137/108=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +111% (need +50..+300), 1h +826% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.98 (need >=0.82)
- [[Rule F3]] PASS: liq $30,495 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 137/108=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.617%, max drawdown 0.0%, 30m change 10.617%, first touch neither, hypothetical exit F6_TIME 8.427% → WIN
