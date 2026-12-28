---
near_miss: "NM-2307"
symbol: "VYCKA"
contract: "0xd381b26e89eaf75ce68051e9d489cb201f69973b"
detected_at: "2026-12-19T12:09:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/59=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.203
max_drawdown_pct: -1.434
chg_30m_pct: 51.203
tp_before_sl: true
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.386
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2307 VYCKA

Coin: [[VYCKA-d381973b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/59=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164.5% (need +50..+300), 1h +164.5% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $35,140 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/59=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 51.203%, max drawdown -1.434%, 30m change 51.203%, first touch TP, hypothetical exit F6_TIME -3.386% → LOSS
