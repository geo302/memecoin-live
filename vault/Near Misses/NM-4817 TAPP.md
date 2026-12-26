---
near_miss: "NM-4817"
symbol: "TAPP"
contract: "0x4f9861C25C2a8BDec9c3E044ca4E80885470c0c4"
detected_at: "2026-12-25T19:00:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/64=1.33 (need >=2)"
margin_diff: -0.672
margin_diff_pct: -33.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.541
max_drawdown_pct: 0.0
chg_30m_pct: 24.324
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.758
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4817 TAPP

Coin: [[TAPP-4f98c0c4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/64=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $42,039 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/64=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.541%, max drawdown 0.0%, 30m change 24.324%, first touch TP, hypothetical exit TP 37.758% → WIN
