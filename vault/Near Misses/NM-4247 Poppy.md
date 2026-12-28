---
near_miss: "NM-4247"
symbol: "Poppy"
contract: "0xb4D9b91113362DC710559F582184F6D20675Cc2D"
detected_at: "2026-12-24T08:03:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/54=1.26 (need >=2)"
margin_diff: -0.741
margin_diff_pct: -37.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.943
max_drawdown_pct: 0.0
chg_30m_pct: 46.943
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.033
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4247 Poppy

Coin: [[Poppy-b4d9cc2d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/54=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $39,154 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/54=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 46.943%, max drawdown 0.0%, 30m change 46.943%, first touch TP, hypothetical exit TP 44.033% → WIN
