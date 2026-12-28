---
near_miss: "NM-2995"
symbol: "OFFICENOUN"
contract: "0x6f658d930FA4f9bC2Be4531a64cBef6668f6a486"
detected_at: "2026-12-21T01:19:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/65=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.561
max_drawdown_pct: 0.0
chg_30m_pct: 36.561
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.984
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2995 OFFICENOUN

Coin: [[OFFICENOUN-6f65a486]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/65=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $40,486 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/65=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.561%, max drawdown 0.0%, 30m change 36.561%, first touch TP, hypothetical exit TP 29.984% → WIN
