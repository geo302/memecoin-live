---
near_miss: "NM-0943"
symbol: "Popcat"
contract: "0xA925BB7032f23657d161E9CFF8C19c9668F1A5E4"
detected_at: "2026-12-15T23:19:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/58=1.19 (need >=2)"
margin_diff: -0.81
margin_diff_pct: -40.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.801
max_drawdown_pct: 0.0
chg_30m_pct: 44.801
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.368
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0943 Popcat

Coin: [[Popcat-a925a5e4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/58=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $33,286 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/58=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.801%, max drawdown 0.0%, 30m change 44.801%, first touch TP, hypothetical exit TP 31.368% → WIN
