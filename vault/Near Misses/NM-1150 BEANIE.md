---
near_miss: "NM-1150"
symbol: "BEANIE"
contract: "0x4f6b11B430D07273d148667e724a40050586E818"
detected_at: "2026-12-16T15:51:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/66=1.09 (need >=2)"
margin_diff: -0.909
margin_diff_pct: -45.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.315
max_drawdown_pct: 0.0
chg_30m_pct: 39.59
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 47.339
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1150 BEANIE

Coin: [[BEANIE-4f6be818]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/66=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $32,140 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/66=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 50.315%, max drawdown 0.0%, 30m change 39.59%, first touch TP, hypothetical exit TP 47.339% → WIN
