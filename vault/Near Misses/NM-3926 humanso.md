---
near_miss: "NM-3926"
symbol: "humanso"
contract: "0x3316182a9b497901383B8EbdF829688aEA1BdA12"
detected_at: "2026-12-23T13:23:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/59=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.892
max_drawdown_pct: 0.0
chg_30m_pct: 40.892
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.102
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3926 humanso

Coin: [[humanso-3316da12]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/59=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $37,782 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/59=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.892%, max drawdown 0.0%, 30m change 40.892%, first touch TP, hypothetical exit TP 38.102% → WIN
