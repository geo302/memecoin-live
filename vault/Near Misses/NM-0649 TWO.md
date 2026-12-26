---
near_miss: "NM-0649"
symbol: "TWO"
contract: "0x4f1A977920540138E17C506b808D2bd84a46782F"
detected_at: "2026-12-13T15:06:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/52=1.67 (need >=2)"
margin_diff: -0.327
margin_diff_pct: -16.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.79
chg_30m_pct: -0.79
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.755
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0649 TWO

Coin: [[TWO-4f1a782f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/52=1.67 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +241% (need +50..+300), 1h +632% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.57 (need >=0.82)
- [[Rule F3]] PASS: liq $25,947 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/52=1.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.79%, 30m change -0.79%, first touch neither, hypothetical exit F6_TIME -2.755% → LOSS
