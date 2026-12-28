---
near_miss: "NM-3154"
symbol: "perc"
contract: "0x2b33c652f0930795A0b8bC195B82e9B6e7b2CD05"
detected_at: "2026-12-21T12:46:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 56/46=1.22 (need >=2)"
margin_diff: -0.783
margin_diff_pct: -39.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.481
max_drawdown_pct: 0.0
chg_30m_pct: 44.481
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.62
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3154 perc

Coin: [[perc-2b33cd05]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 56/46=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +107% (need +50..+300), 1h +107% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $33,033 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 56/46=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.481%, max drawdown 0.0%, 30m change 44.481%, first touch TP, hypothetical exit TP 41.62% → WIN
