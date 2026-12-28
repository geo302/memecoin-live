---
near_miss: "NM-3648"
symbol: "SHIELD"
contract: "0xC24846bC0Ab70984deBb2Be3670b09e7193Ff1F5"
detected_at: "2026-12-22T19:52:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/49=1.33 (need >=2)"
margin_diff: -0.673
margin_diff_pct: -33.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.333
max_drawdown_pct: 0.0
chg_30m_pct: 14.637
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.772
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3648 SHIELD

Coin: [[SHIELD-c248f1f5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/49=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $39,620 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/49=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.333%, max drawdown 0.0%, 30m change 14.637%, first touch TP, hypothetical exit TP 26.772% → WIN
