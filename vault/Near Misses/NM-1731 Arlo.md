---
near_miss: "NM-1731"
symbol: "Arlo"
contract: "0xBc8B5DA51c0C5bfb3140D51D7DDEf69A43619e5b"
detected_at: "2026-12-18T07:42:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/70=1.27 (need >=2)"
margin_diff: -0.729
margin_diff_pct: -36.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.779
chg_30m_pct: -1.779
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.724
hypothetical_outcome: "LOSS"
smart_wallet_count: 42
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1731 Arlo

Coin: [[Arlo-bc8b9e5b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/70=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +274% (need +50..+300), 1h +274% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $41,837 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/70=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.779%, 30m change -1.779%, first touch neither, hypothetical exit F6_TIME -3.724% → LOSS
