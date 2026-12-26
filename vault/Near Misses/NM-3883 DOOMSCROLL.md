---
near_miss: "NM-3883"
symbol: "DOOMSCROLL"
contract: "0x4C5D011dD364810A397207890cd268899cE5F44d"
detected_at: "2026-12-23T10:27:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/59=1.10 (need >=2)"
margin_diff: -0.898
margin_diff_pct: -44.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.174
max_drawdown_pct: 0.0
chg_30m_pct: 33.174
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.537
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3883 DOOMSCROLL

Coin: [[DOOMSCROLL-4c5df44d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/59=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $36,266 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/59=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.174%, max drawdown 0.0%, 30m change 33.174%, first touch TP, hypothetical exit TP 30.537% → WIN
