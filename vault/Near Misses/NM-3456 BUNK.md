---
near_miss: "NM-3456"
symbol: "BUNK"
contract: "0x2ed028b42133933B8Eb9318D01F9724AEAeBfC5d"
detected_at: "2026-12-22T07:03:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/48=1.23 (need >=2)"
margin_diff: -0.771
margin_diff_pct: -38.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.391
max_drawdown_pct: 0.0
chg_30m_pct: 59.391
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.009
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3456 BUNK

Coin: [[BUNK-2ed0fc5d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/48=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $34,931 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/48=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 59.391%, max drawdown 0.0%, 30m change 59.391%, first touch TP, hypothetical exit TP 44.009% → WIN
